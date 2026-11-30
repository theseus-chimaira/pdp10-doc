# KCC v65s: GNU stdio builtins and standalone console streams

KCC b456f2b; PDP10-testkit 76bc3541 (includes timeout repair 4312c49d).
Both repositories use kcc-repair-20261130-v65s, isolated from the
concurrent GCC repairs. Main and the shared installation are unchanged.

## Implementation

The parser introduces typed prototypes for otherwise undeclared explicit
GNU printf, fprintf, puts, putchar, fputs, fputc and fwrite builtins.
Variadic parameters use the existing function prototype and calling
convention machinery. The KCC target FILE handle is int*, while string
and fwrite payload pointers use the correct byte-pointer conversions.
External builtin references lower to the ordinary real library symbols,
using the existing GNU memory-builtin convention; local definitions
retain their own linkage. No KIR7 or KPCODED v26 format change.

The standalone test runner selects missing KCC stream symbols only.
stdout and stderr are distinct native-word handles to the physical
console. fputs, fputc and fwrite perform real character emission;
fprintf uses the compiler-matched variadic formatter. Invalid streams
and device errors fail, and fwrite returns completed objects rather
than bytes. Byte-only output does not select the formatter. GCC's
existing selector behavior is unchanged. This is bounded standalone
console support, not hosted DAIMOS filesystem stdio.

## Validation

All eight original remaining link cells (stdio-opt-1/2/3 and gofast,
PDP-6 opt/noopt) compile, link and execute with unchanged sources.
The original KCC configurations do not define GCC __OPTIMIZE__;
this is not evidence that GCC-specific stdio peepholes were implemented.
New registered kcc-gnu-stdio-stream-v65s passes all 22 KCC profiles
with exact transcripts, seven builtin spellings, static printf
shadowing, return counts, zero-length writes, invalid stream rejection,
and partial object write failure. Previous standalone console and GNU
memory-builtin shadow suites each pass 22 profiles. Selector controls
pass; 392 policy guard keys/statuses unchanged (140 pass, 252 policy_fail).
82 standard integrated/split-phase checks pass. Initial run from the
long testkit worktree path hit the existing 102-character native input
limit; rerun used unchanged fixtures in the shorter checkout path.

All 38 remaining historical compilation cells reproduced unchanged
(22 conflicting legacy declarations, 8 _exit declaration conflicts,
4 wide literal overflow, 4 missing math.h). Investigate language/ABI
contracts before changing diagnostics or test configurations.
No other runtime cohort replayed. Configured actionable KCC failures:
422 = 38 compile + 252 policy + 132 runtime; zero timeout/link.
Historical raw audit and 2008 unsupported cells remain intact.

## Native footprint and staging

Decimal 36-bit words, same build configuration:

| Phase | Image | BSS | Total | Delta v65q |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31820 | 3464 | 35284 | 0 |
| KPARSE | 58479 | 3301 | 61780 | +256 |
| KGEN | 59214 | 1400 | 60614 | 0 |
| KOPT | 26001 | 3785 | 29786 | +104 |

Native images link and pass DXR validation; execution and dynamic RAM
remain unverified. Size optimization suspended until the correctness
baseline is established. KGEN ring 64 and KOPT window 256 unchanged.

Evidence: $HOME/tmp/kcc-stdio-v65s.MAiPr9xF/.
Host package install-v65s/local.tar.gz SHA256:
1938dd21c9f2fd2200d8b73721fa65c4b22da02aed38449b488cc3a7a860d532.
Installed only into the isolated prefix-v65s; binary SHA256:
b69fd1123b8aee703fbd0a7bfa74b9b0d947aded370077910fbf7341eac7d998.
Shared PDP10_PREFIX remains v65q. Next order: compilation, optimization
policy, runtime; compiler and assembler defects take priority.
