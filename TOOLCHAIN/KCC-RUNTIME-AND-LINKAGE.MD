# KCC RUNTIME AND LINKAGE

Historical implementation and qualification reports. Original source identities, measurements and scope are retained; old archive names are historical, not installation aliases. See PDP10-COMMON-FREESTANDING-LIBC.MD for the current archive contract.

<a id="standalone-console"></a>

## KCC standalone console support, v65d (2026-11-30)

KCC commit 5d461d9, pdp10-testkit commit 64f0f26b.

The standalone semantic runner selects only required console entry
points (printf, vprintf, puts, putchar). The existing device console
adapter is compiled with the same compiler as the selected formatter,
preserving KCC's variadic ABI. PDP-6, KA10, KI10 and KS10 use the real
console backends. Local definitions take precedence; character-only
output does not require the formatter. This is test support, not a
new hosted stdio implementation. Adapter compilation failure is a
setup failure, not a pass.

KCC self/include/stdio.h now declares vprintf(const char *, va_list).
This fixes a declaration mismatch exposed by the console regression;
it does not add a hosted vprintf implementation to the compiler itself.

### Verification

- Exact historical link replay: 32 pass, 8 link_fail, of 40 cells.
- KCC console regression: 22/22, with exact console transcripts.
- GCC console guard: 44/44, with exact console transcripts.
- Prototype checks: 320/320 with both source and installed headers.
- Freestanding member selection controls passed.
- Existing unsupported matrix cells and original audit manifests retained.
- Source-matched compiler: e3d97f9, staged binary SHA256
  1b0aa682f3d2783536de823f34f0c7908566e6c0e7491234a3f5ca4056f60fd7.

Transition manifest:
pdp10-testkit/manifests/PDP10-KCC-LINK-REPLAY-20261130-v65d.tsv.
Local evidence: $TMPDIR/kcc-link-console-v65d.RI9VyL41/
(replay-v1, oracle-v2, gcc-guard-v1, prototypes-v1.log).

### Installation and memory impact

Header-only local.tar.gz installed in PDP10_PREFIX from
$TMPDIR/kcc-link-console-v65d.RI9VyL41/install-v65d/.
Previous header retained in backup/stdio.h.
Archive SHA256:
ce13265d68fcb3c16ed106aa0d0bf3656c6c8682c4a91baf9256977f43fce02c.
Installed header SHA256:
2c3e5a1f5ab4af04ba3c3856351838f985a73c143c3b766990cd49aefe89d2a2.
Installed KCC binary SHA256 remains
98c6baf40d1b7641561f0a05e90e8509e8990fecd9dc18a40083dfe0666b4799.
No compiler-phase implementation, GCC, assembler, linker, or DAIMOS
code changed. Existing phase memory work is preserved. No new native
build or memory measurement was performed; total fit in 64K words is
not established by this increment.

### Outstanding work

KCC historical failures: 82 compile, 8 link, 260 policy, 133 runtime,
1 timeout (484 total). Original runtime failures were not replayed.
The eight link failures are stdout (4), stderr (2), and
__builtin_printf (2). The 44 symbolic integer initializer compile
failures remain blocked on full-word relocation support. See
KCC-EXTERNAL-VOID-20261128-V61P.MD and
DOBJ1-RELOCATION-BOUNDARY-KCC-INDEX-20261128-V61QRS.MD.
No object-format encoding has been selected in this increment.


<a id="gnu-stdio-streams"></a>

## KCC v65s: GNU stdio builtins and standalone console streams

KCC b456f2b; PDP10-testkit 76bc3541 (includes timeout repair 4312c49d).
Both repositories use kcc-repair-20261130-v65s, isolated from the
concurrent GCC repairs. Main and the shared installation are unchanged.

### Implementation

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

### Validation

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

### Native footprint and staging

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


<a id="noreturn-linkage"></a>

## KCC v65v: noreturn and late static library linkage

KCC 39c5f78; PDP10-testkit adec0346; parent 1203151.
All changes are on kcc-repair-20261130-v65s. Shared main and the
shared toolchain installation remain untouched.

### Contract

The original builtin-noret-1.c calls _exit before a later static
void(int) definition. A plain implicit-int declaration is not the
library ABI. GNU long-identifier GAS mode now provisionally declares
undeclared _exit as void(int), with a noreturn contract. A compatible
late static definition resolves that identity to internal linkage
while retaining its already emitted plain assembler spelling.
GAS/DOBJ can keep a plain-spelled symbol local. Export selection
continues to use the final symbol class. A separate object exporting
_exit does not intercept calls to the local definition. Explicit
external declarations terminate provisional status; ordinary
implicit names and incompatible declarations retain existing
diagnostics. This is a bounded library compatibility rule, not a
general solution for arbitrary late linkage changes or MACRO syntax.

A direct call can carry a noreturn fact from a declared attribute,
or in GNU mode from the compatible external abort, exit, _exit or
_Exit library prototype. Returning local functions of the same name,
indirect calls and incompatible prototypes do not acquire that fact.
The existing statement-fallthrough analysis uses it when optimizing,
with existing alternate-entry label checks. Unoptimized noreturn
suffixes are preserved. Native output may retain parser-only unused
.extern declarations; these are not relocations. Actual linkage is
verified rather than treating those declarations as calls.

KIR8 adds the noreturn call fact and stable binding semantics;
KPCODED v27 carries the stable late-static library binding flag.
Both retain their record layouts. Old-version streams are rejected
rather than silently changing the assembler spelling. The KIR reader
accepts a call's fallthrough proof only with the matching noreturn
flag. No new symbol/node storage fields.

### Verification

- Eight original builtin-noret-1.c cells pass on four CPUs, with the
  optimized profiles explicitly enabling the original __OPTIMIZE__
  oracle so link_failure has no definition. Source unchanged.
- 22 companion semantic executions cover actual late local _exit,
  returning local abort and indirect call, alternate label entry
  after a noreturn call, and a user-declared noreturn function.
- 144 GNU/strict declaration and binding controls.
- 16 complete split-pipeline executions of original and companion,
  with a separate DOBJ provider exporting _exit and returning a
  failing status if incorrectly invoked.
- Two earlier stream-version rejections.
- 224 scope/linkage checks, 82 phase identities and format checks.
- Exact 392 policy guard keys/statuses unchanged (140 pass, 252 fail).

The initial phase check exposed missing KIR consumer validation for
the call fallthrough fact. It was corrected and the complete final
phase gate passed. No source-oracle weakening.

Exact replay manifest:
pdp10-testkit/manifests/PDP10-KCC-NORETURN-REPLAY-20261130-v65v.tsv.
Configured actionable failures: 388 (4 compile, zero link, 252 policy,
132 other runtime, zero timeout). Historical raw audit and 2008
unsupported cells remain intact.

### Native footprint and staging

Decimal 36-bit words, same configuration as v65u:

| Phase | Image | BSS | Total | Delta v65u |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31850 | 3464 | 35314 | 0 |
| KPARSE | 58872 | 3301 | 62173 | +286 |
| KGEN | 59241 | 1400 | 60641 | +27 |
| KOPT | 26013 | 3785 | 29798 | +12 |

All native images link and pass DXR validation. Native compiler
execution and dynamic RAM remain unverified. Size optimization
remains suspended during failure repair. Producer ring 64 and
KOPT window 256 unchanged.

Evidence: $HOME/tmp/kcc-noreturn-v65v.LnbcA6pS/.
Host package install-v65v/local.tar.gz SHA256:
d6d7a60bdfa6e9c2bd2ca5410f5602675f8d495f42f34a1b7f8b646d1cc3b290.
Installed only into isolated prefix-v65v; executable SHA256:
6a4de789e8c2517f0cdcc386ed87cbf52dd6c98ed9cd0f06080abe50b42deed8.
Shared PDP10_PREFIX remains v65q.

### Remaining compilation work

The four remaining historical compilation cells are 980709-1.c and
990826-0.c (pow and floor, PDP-6 opt/noopt). No installed native
math.h or corresponding implementation was found in the KCC
freestanding or DAIMOS libc trees. Provide a genuine mathematical
library implementation and test the floating-point ABI, numerical
accuracy, negative inputs and range behavior; do not substitute
constant results or prototypes alone. Policy and remaining runtime
repair follow the compilation stage.


<a id="finite-math"></a>

## KCC v65w: finite D-format math and exponent-zero repair

KCC 0bbdb40; PDP10-testkit cbb7e900; parent 39c5f78.
Branch kcc-repair-20261130-v65s. Shared main branches and toolchain
installation remain unchanged.

### Implementation

Reuse the portable finite D-format algorithms from the concurrent
GCC math work, compiling with the KCC ABI. The source snapshot was
taken from pdp10-gcc working tree at HEAD a52f1321; see the verified
GCC-FINITE-MATH-20261130-V1.MD contract. Only include paths were adapted
to the KCC target headers. Original source SHA256 values are preserved
in the evidence source-sha256.txt.

The optional libp10math-v1.a has three separately selectable members:
floor, pow and errno. The existing libp10c-v2.a is unchanged.
KCC float.h defines the finite F/D limits and long double aliases;
math.h declares floor and pow, and errno.h adds EDOM and ERANGE.
floor works directly on fraction bits, including numbers outside
native integer range. pow uses bounded exponentiation or range-reduced
log2/exp2 series with the binary exponent kept separate. No heap or
writable tables. Errors use the finite target's established convention:
EDOM with zero; ERANGE with signed HUGE_VAL on overflow, zero on
underflow. A zero base with negative exponent returns HUGE_VAL/ERANGE.
Successful operations preserve errno. This is a finite subset, not
a full hosted libm or correctly rounded pow implementation.

The testkit selects the library members and their compiler-specific
dependencies. Existing KCC D-format arithmetic and signed/unsigned
conversion routines are reused, including when needed by a selected
library member rather than directly by the client.

### Compiler defect

The previous common FP packer incorrectly rejected biased exponent
zero, although a nonzero normalized significand at that exponent is
representable. The numerical companion originally failed its raw
DBL_MIN assertion on all 22 profiles. Correct the common packer and
host conversion paths to reject negative biased exponents instead.
The hexadecimal lexer admits exponent -1 long enough for rounding
carry into exponent zero, matching the decimal path. Existing flush
policy for negative exponents after rounding remains. This does not
claim a general runtime floating exception/status or out-of-range
arithmetic repair. No intermediate-record or symbol-layout change.

### Verification

- Original 980709-1.c and 990826-0.c: four PDP-6 opt/noopt cells PASS.
- All 22 KCC numerical companion profiles PASS; raw F/D/long-double
  limits, exact floor, integer powers, parity, near-unity fractional
  powers, domain/range/errno preservation. Shared independent
  fractional references use 85 decimal digits and 2^-51 relative
  tolerance, not an exhaustive error bound.
- 22740 independent exact constant cases: 1895 per configuration,
  six architecture profiles and both optimization modes. The oracle
  now includes exponent-zero and lower-bin rounding boundaries.
- 2048 simulated executions of the actual compiler FP evaluator.
- Eight genuine DARC extraction checks, including floor-only,
  pow/errno, errno-only and application-provided errno; both modes.
- Member selection controls and 82 standard phase identities PASS.
- All 392 policy guard keys/statuses unchanged (140 pass, 252 fail).

Historical transition:
pdp10-testkit/manifests/PDP10-KCC-MATH-REPLAY-20261130-v65w.tsv.
Configured actionable failures: 384 (0 compile, 0 link, 252 policy,
132 other runtime, 0 timeout), unsupported 2008 unchanged. The
historical compilation cohort is cleared; no full matrix rerun.
Policy failures span 76 source files; next phase is policy repair,
then runtime. Further size reduction remains suspended.

### Native footprint and optional library size

Decimal 36-bit words, same configuration as v65v:

| Phase | Image | BSS | Total | Delta v65v |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31851 | 3464 | 35315 | +1 |
| KPARSE | 58872 | 3301 | 62173 | 0 |
| KGEN | 59241 | 1400 | 60641 | 0 |
| KOPT | 26013 | 3785 | 29798 | 0 |

All native images link and pass DXR validation. Complete native
compiler execution and peak dynamic RAM remain unverified.

Optional archive members: floor 177 text words; pow 1424 text words;
errno one BSS word. These exclude shared arithmetic and conversion
helpers. No default compiler image or core libc archive growth
from the mathematical library.

### Staging and evidence

Evidence: $HOME/tmp/kcc-finite-math-v65w.OtEhBymy/.
Host package install-v65w/local.tar.gz SHA256:
9a92b115b33dfd0677db8e7bfce827cac8a3170118a48e34e800b19d8e35f673.
Compiler SHA256:
1ae23eb1833b7377888dad63fd89f95886ab0cd56fbeee1805c34e1759c7c0d2.
Optional archive SHA256:
1f264cb912f9b494883157dd5791af2be25d538357c3693b000aae75f0e0334f.
Only isolated prefix-v65w updated. Shared installation remains v65q.

