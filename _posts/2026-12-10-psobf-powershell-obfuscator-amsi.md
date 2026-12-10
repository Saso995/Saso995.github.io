---
title: "Building psobf: a PowerShell obfuscator with four AMSI bypasses"
date: 2026-12-10 10:00:00 +0100
categories: [Red Team, Tooling]
tags: [amsi, powershell, obfuscation, evasion, red-team, tooling]
image:
  path: /assets/img/posts/psobf/psobf-cover.png
  alt: A PowerShell prompt running Invoke-Mimikatz with the message AMSI blocked this content.
---

A while ago I wrote about transformation layers and why, on their own, they do not do what
you think ([three layers that don't do what you think](/posts/three-layers-that-dont-do-what-you-think/)).
That post ended on a limitation:
obfuscation reshapes a payload, but it does nothing about the thing that actually inspects
your script before it runs. This post is the follow-up. I took that tool forward and turned
it into **psobf**, a PowerShell payload obfuscator with an AMSI-bypass preamble and four
implemented bypass techniques.

This time I want to go a bit deeper on the techniques themselves: not into copy-paste
territory, but enough that a defender can reason about what each one leaves behind, and a
red teamer can understand the trade-offs before reaching for one. The implementation details
stay high-level, but the shapes are here.

> **Authorized use only.** psobf is for penetration tests with a mandate, labs, training (for
> example OSEP), and defensive research. Running it against systems you are not explicitly
> authorized to test is illegal. Everything below is written so a blue team gets as much out of
> it as a red team.
{: .prompt-warning }

## What AMSI is, and why a bypass is a study topic

AMSI, the Antimalware Scan Interface, is the hook that lets Defender and other AV/EDR products
inspect script content **before it executes**. In PowerShell it is the reason a known-bad
one-liner is blocked the moment you paste it, even though nothing has run yet. For a defender,
AMSI is one of the most valuable signals on the endpoint. For a red teamer operating under a
mandate, understanding how it is evaded is exactly how you measure whether a client's detection
stack actually holds up, which is the whole point of the exercise.

The relevant export in `amsi.dll` is `AmsiScanBuffer`:

```c
HRESULT AmsiScanBuffer(
    HAMSICONTEXT amsiContext,   // rcx
    PVOID        buffer,        // rdx
    ULONG        length,        // r8
    LPCWSTR      contentName,   // r9
    HAMSISESSION amsiSession,   // [rsp+0x28]
    AMSI_RESULT *result         // [rsp+0x30]  <- verdict written here
);
```

The scan is treated as clean when `*result < AMSI_RESULT_DETECTED (32768)`;
`AMSI_RESULT_CLEAN = 0`. Every technique below works by making that function return `S_OK` with a
clean verdict, for the current process only: nothing is persisted.

psobf treats the problem as two separate jobs: make the payload not look like itself
(obfuscation) and neutralize the scan for the current process (the AMSI preamble). The two are
independent, and the tool lets you combine them or use either alone.

## Four AMSI techniques, and the quiet-versus-robust trade-off

The interesting part of building this was not getting a bypass to work, it was comparing several
of them on the axis that matters on a real engagement: how much noise each one makes against a
modern EDR. psobf implements four, which can be chained for redundancy (each wrapped in
`try/catch` so a failure in one does not abort the rest):

### initfailed: managed reflection flag flip (arch: any, no memory write)

This is the quietest of the four, and the simplest. It flips a private static field inside the
PowerShell runtime:

```powershell
[Ref].Assembly.GetType('System.Management.Automation.AmsiUtils')
      .GetField('amsiInitFailed', 'NonPublic,Static')
      .SetValue($null, $true)
```

When `amsiInitFailed` is set, PowerShell's `AmsiScanContent` path short-circuits and reports the
content as not scanned, so nothing is ever submitted to `amsi.dll`. No native memory is touched,
no `DllImport`, no unmanaged calls, just pure managed reflection. It is also
architecture-agnostic (`any`), since nothing depends on the x64 calling convention.

The catch: it is the oldest and most heavily signatured of the four. AMSI itself flags the string
pattern, and `amsiInitFailed` is a well-known IOC. The randomized encoder in psobf hides the
literal, but behaviorally the technique is well known. Quiet in terms of memory artifacts, loud
in terms of reputation.

![psobf with initfailed: AMSI blocks Invoke-Mimikatz, then the obfuscated payload runs and a reverse shell lands.](/assets/img/posts/psobf/psobf-initfailed.png)
_`--amsi initfailed` with `gzip,aes` and `--stage`. Top left is the baseline: `Invoke-Mimikatz` is blocked by AMSI (`ScriptContainedMaliciousContent`). The staged psobf payload then runs and the reverse shell lands on the listener, `whoami` returning `desktop-vc6i0ov\saso`._

### scanbuffer: in-memory inline patch (arch: x64, writes memory)

The robust one. It resolves `AmsiScanBuffer` and overwrites its prologue so every subsequent call
returns a clean verdict:

1. `GetModuleHandle("amsi.dll")`, then `GetProcAddress("AmsiScanBuffer")`.
2. `VirtualProtect(addr, 22, PAGE_EXECUTE_READWRITE=0x40, &old)`.
3. `Marshal.Copy` a 22-byte x64 stub over the prologue, then restore the original page protection
   with a second `VirtualProtect`.

The stub itself:

```asm
mov  rax, [rsp+0x30]   ; 48 8B 84 24 30 00 00 00   -> pResult (6th arg)
test rax, rax          ; 48 85 C0
je   skip              ; 74 06                     -> if pResult==NULL, skip the write
mov  dword [rax], 0    ; C7 00 00 00 00 00         -> *result = AMSI_RESULT_CLEAN
skip:
xor  eax, eax          ; 33 C0                     -> S_OK
ret                    ; C3
```

The detail that matters, and the one that bit me during development, is the stack offset. The
result pointer is the 6th argument, at `[rsp+0x30]` on entry; arg 5 (`amsiSession`) sits at
`[rsp+0x28]`. Writing to the wrong slot corrupts an AMSI session pointer and raises a
non-catchable `AccessViolationException`, crashing the host. The `test/je` guards the NULL-result
case so the stub never dereferences a null pointer.

Once it lands it is very reliable. But `VirtualProtect` making a page of `amsi.dll` writable and
executable is a strong, commonly-hooked EDR signal, and the altered prologue bytes are a
detectable in-memory artifact. This is the only technique flagged `writes_mem=True` in the
registry.

![psobf with scanbuffer: AMSI blocks Invoke-Mimikatz, then the obfuscated payload executes and calls back.](/assets/img/posts/psobf/psobf-scanbuffer.png)
_`--amsi scanbuffer`, the in-memory inline patch. Same baseline: `Invoke-Mimikatz` is blocked on its own. The obfuscated payload then executes and calls back to the listener._

### veh: hardware breakpoint + vectored exception handler (arch: x64, patchless)

The quiet-but-fiddly one. It emulates a clean return without changing a single byte of `amsi.dll`,
using a CPU debug register and a vectored exception handler:

1. Register a handler with `AddVectoredExceptionHandler(1, handler)`.
2. Allocate a `CONTEXT` with `AllocHGlobal` (this guarantees the 16-byte alignment x64 `CONTEXT`
   requires; mis-alignment was a prior source of flaky `GetThreadContext` failures), zero it, set
   `ContextFlags = 0x100010` (`CONTEXT_DEBUG_REGISTERS`).
3. `GetThreadContext`, then set `Dr0 = &AmsiScanBuffer` and `Dr7` with `L0=1` (local enable,
   execute breakpoint), then `SetThreadContext`, then read the context back and verify `Dr0` to
   confirm the breakpoint armed.

When execution reaches `AmsiScanBuffer`, the CPU raises a debug exception and the VEH runs:

- it confirms the exception code is `STATUS_SINGLE_STEP (0x80000004)` and that `Rip` (context
  offset `0xF8`) equals our breakpoint address (ignoring unrelated exceptions);
- it reads `Rsp` (offset `0x98`), fetches `pResult` from `[Rsp+0x30]`, and writes
  `AMSI_RESULT_CLEAN (0)` to it;
- it emulates `xor eax,eax ; ret`: sets `Rax = 0` (offset `0x78`), sets `Rip` to the return
  address popped from `[Rsp]`, and advances `Rsp += 8`;
- it returns `EXCEPTION_CONTINUE_EXECUTION (-1)`.

The net effect is identical to the inline patch: `AmsiScanBuffer` "returns" `S_OK` with a clean
result, but the module's code is never touched and no page is ever made writable, so it sidesteps
the integrity and hook-based detections the inline patch trips.

The cost is fragility: more moving parts, dependence on debug registers (which other tracers or
debuggers can clobber), and precise `CONTEXT`/stack offsets. The VEH registration and the
`Get/SetThreadContext` calls on self are themselves telemetry a defender can watch for.

![psobf with veh: AMSI blocks Invoke-Mimikatz, then the patchless payload runs and the listener receives the connection.](/assets/img/posts/psobf/psobf-veh.png)
_`--amsi veh`, the patchless hardware-breakpoint bypass. `Invoke-Mimikatz` is blocked at the baseline; the psobf payload then runs without patching `amsi.dll`, and the listener receives the connection._

### veh2: dual VEH, debug registers armed from inside an exception (arch: x64, patchless)

The newest one, and a refinement of veh born from asking which of its signals you can remove. The
attack surface of veh is the arm sequence: `GetThreadContext` and `SetThreadContext` on your own
thread are unusual, commonly-hooked calls. VEH² (the name is literal: two vectored exception
handlers) gets rid of them entirely by arming the debug registers from inside an exception
handler, where a `CONTEXT` is handed to you whether you asked for one or not:

1. Register two handlers with `AddVectoredExceptionHandler(1, ...)`: VEH1 for `EXCEPTION_BREAKPOINT`
   (`0x80000003`), VEH2 for `EXCEPTION_SINGLE_STEP` (`0x80000004`).
2. Trigger `0x80000003` in-process with `RaiseException`. VEH1 catches it, writes
   `Dr0 = &AmsiScanBuffer` and `Dr7 = 1` (execute breakpoint) directly into the exception's
   `CONTEXT`, and returns `EXCEPTION_CONTINUE_EXECUTION`. When the thread resumes, the kernel
   applies the debug registers to it. No `GetThreadContext`, no `SetThreadContext`.
3. From that point on, every call to `AmsiScanBuffer` raises `0x80000004`, and VEH2 does the same
   work as the veh handler above: check `Rip == Dr0`, null-check and force
   `pResult = AMSI_RESULT_CLEAN`, emulate `xor eax,eax ; ret`, continue. `Dr7` stays armed, so
   subsequent calls are covered too.

Two details from development are worth more than the technique itself, because they are the kind of
thing that makes a bypass look dead when it is merely mis-armed:

1. The `CONTEXT` an exception hands you does not necessarily carry `CONTEXT_DEBUG_REGISTERS` in its
   `ContextFlags`. If that bit is clear, you can write `Dr0` and `Dr7` into the structure all day:
   when the thread resumes, the kernel restores registers by the flags and silently drops them. The
   fix is one OR: set the bit in the exception's `ContextFlags` before writing the debug registers.
   My first version verified `Dr0` readback via `GetThreadContext` and came back `0x0` every time;
   the registers were never the problem, the flags were.
2. The shape of the trigger matters. The natural instinct is `DebugBreak()`, since it is the
   canonical way to raise `0x80000003`. But an `int3` in your own instruction stream gives you a
   `Rip` ambiguity: has the kernel already advanced it past the `int3` byte or not, and does every
   dispatch path treat it the same? My first implementation hung reliably inside the trigger.
   `RaiseException(0x80000003, ...)` reaches the same handler with the same code, and leaves `Rip`
   pointing after a clean call boundary, so the resume is unambiguous. Same exception, none of the
   edge cases.

The trade-off against veh: you lose the `Get/SetThreadContext` telemetry (arguably the strongest
signal in the original) but you keep the rest (two VEH registrations, a `RaiseException` from
managed code), you add a second handler and delegate to keep alive, and you still depend on debug
registers that another tracer can clobber. It is a narrower signal footprint, not an invisible one.

![psobf with veh2: AMSI blocks Invoke-Mimikatz, then the dual-handler patchless payload runs and the reverse shell returns the user.](/assets/img/posts/psobf/psobf-veh2.png)
_`--amsi veh2`, the dual-handler patchless variant. Same baseline block, then the staged payload executes and the reverse shell returns `desktop-vc6i0ov\saso`, with no `Get/SetThreadContext` on the arm path._

### The lesson

Putting all four in one tool makes the trade-off concrete: there is no free bypass. "Quiet" and
"robust" pull in opposite directions, and which one you want depends entirely on what the target
is running and how much you can afford to be seen. Because each is wrapped in `try/catch`, you can
chain them (for example `--amsi initfailed,veh2`) so if one approach is already neutralized or
detected, the next still runs. Even veh and veh2 chain, though arming `Dr0` twice from two paths is
redundant rather than complementary; the interesting chains mix different mechanisms.

## Obfuscation: layers and encoders

The obfuscation side is the part that grew out of the earlier post. psobf wraps a payload in a
chain of reversible transformation layers, applied in order, that the generated stub reverses at
runtime before executing the code:

- **gzip**, which compresses and completely changes the byte shape (deterministic: header pinned
  with `mtime=0`);
- **xor**, a byte-wise XOR with a repeating key (`--xor-key` or random);
- **aes**, AES-256-CBC with a 32-byte key derived from a passphrase via PBKDF2 (`--aes-iter`,
  default 10000). Layout: `salt|iv|ciphertext`.

So `--layers gzip,xor,aes` means: compress, then XOR, then encrypt; the stub decrypts, then
de-XORs, then decompresses, then executes.

On top of that, every string literal in the wrapper is rendered by one of several string encoders,
chosen at random per string, so two runs of the same input produce different signatures:

- **charcode**: character-code array like `@(72,105,...) | %{[char]$_} -join ''`. Pure integers, no
  clear-text substring.
- **index**: unique characters in a shuffled dictionary plus an index list that rebuilds the
  string. No contiguous substring.
- **concat**: string split into 1 to 4 character chunks concatenated with `+`.
- **format**: chunks reassembled with the `-f` format operator and a shuffled argument order.
- **reverse**: reversed string rebuilt with `[-1..-n] -join ''`.
- **b64**: base64 wrapped in `[Convert]::FromBase64String(...)`.

The point I made in the earlier post still stands: this changes what the payload looks like, it
does not change what it does, and it does nothing against a scanner that reads the deobfuscated
content. That is why the AMSI preamble exists as a separate stage.

One detail worth calling out: the AMSI preamble uses only `charcode` and `index`, regardless of
`--encoders`. Those are the only encoders that leave no recognizable contiguous token such as
`AmsiScanBuffer` or `VirtualProtect`; the Win32 names live solely inside
`DllImport(EntryPoint="...")` strings that are themselves char-code encoded.

## The parse-time problem, and two-stage assembly

This is the design detail I am most happy with, and it is a neat illustration of why AMSI is hard
to evade naively. AMSI scans at parse time. If your bypass preamble and your payload sit in the
same scan unit, the scanner sees them together and blocks the whole thing before the bypass ever
runs. It is a chicken-and-egg problem: the code that would turn AMSI off is itself caught by AMSI.

psobf solves it with a two-stage assembly (`--stage`). At parse time the only thing presented to
the scanner is the small, obfuscated preamble plus an opaque base64 string. The preamble runs
first, neutralizes the scan for the process, and only then is the second stage decoded and executed
with `Invoke-Expression`, by which point there is nothing left to catch it. Splitting the two into
separate scan units is the whole trick.

`--stage` is incompatible with `--enc`/`--oneliner`, because those would put everything back into a
single blob and defeat the purpose.

## Reproducibility

One quality-of-life feature worth a mention: a seed option (`--seed`) makes the output
deterministic, so the same input and seed produce the same variable names, encoder choices, and XOR
keys. The gzip layer is deterministic too. That matters for testing and for writing repeatable
detections against your own output.

The one deliberate exception is the AES layer, whose salt and IV are generated with `os.urandom`
and do not depend on the seed. The aes layer therefore produces different output on every run even
with the same `--seed`. This is intentional: reusing the same salt/IV across payloads would weaken
AES-CBC. Reproducibility is for convenience, not at the cost of doing the crypto wrong.

## For the blue team

Because the point of a tool like this is to improve detection, here is where each piece tends to
show itself, described at the same high level:

- The inline patch (`scanbuffer`) makes a region of `amsi.dll` writable and then changes its opening
  bytes. Watching for a script-host process flipping memory protections on that module, and for
  in-memory integrity drift on it, catches this class directly.
- The hardware-breakpoint approach (`veh`) does not touch the module, but setting debug registers
  and registering a vectored exception handler from a PowerShell process is itself unusual and
  observable. The `Get/SetThreadContext` calls on self are the giveaway.
- The dual-handler approach (`veh2`) goes further and removes the `Get/SetThreadContext` pair, arming
  the debug registers from inside the exception path instead. What is left to watch for: two
  `AddVectoredExceptionHandler` registrations from the same process, a `RaiseException` with code
  `0x80000003` originating from managed code, and ultimately debug registers set on a thread that no
  debugger owns: `Dr0` pointing at an address inside `amsi.dll` is a strong, checkable in-memory
  IOC. The signal is narrower, so the detection has to be sharper: per-thread register inspection
  rather than API-call telemetry.
- The reflection flag flip (`initfailed`) is pure managed behaviour and is the most signatured of
  the four precisely because it has been around the longest. The `amsiInitFailed` field name is a
  known IOC even when the literal is encoded.
- Script Block Logging is the defender's trump card here: it captures the deobfuscated content
  regardless of how many layers or encoders were used, so none of the obfuscation above helps
  against a host that logs what actually executed. If you take one thing from this post as a
  defender, enable it.

## Wrapping up

psobf is the "do it properly" version of the idea the three-layers post left hanging: obfuscate the
payload, and separately, deliberately, deal with the scanner that would otherwise read it. Building
four AMSI techniques into one tool was the useful part, because it turns an abstract "AMSI bypass"
into a concrete trade-off you can reason about: quiet versus robust, managed versus in-memory versus
patchless, and what each one leaves behind for a defender to find. That trade-off, not any single
technique, is the thing worth understanding. veh2 in particular was a good reminder that the
difference between "clean" and "silent" is often one `CONTEXT` flag.

A note on what is not in the tool: the `writeraid` technique (overwriting the stored
`AmsiScanBuffer` pointer in a writable CLR page, so no `VirtualProtect` and no prologue patch are
needed) is temporarily removed pending a more reliable implementation. And `scanbuffer`, `veh` and
`veh2` are x64-only by construction, because the patches assume the Windows x64 calling convention;
`initfailed` is the only architecture-agnostic one.

## References

- CrowdStrike, [CrowdStrike Investigates the Threat of Patchless AMSI Bypass Attacks](https://www.crowdstrike.com/en-us/blog/crowdstrike-investigates-threat-of-patchless-amsi-bypass-attacks/): the hardware-breakpoint plus VEH patchless bypass, its `NtSetContextThread` telemetry, and the dual-handler VEH refinement that removes that signal. Directly relevant to the `veh` and `veh2` techniques above and to the detection notes for the blue team.
