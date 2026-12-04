# PDP-6 pre-KA10 tasks A-G, v55

All seven tasks are mandatory before KA10 compiler integration. Use
historical documentation, independent software models and focused
emulator tests. Physical hardware and formal verification are excluded.
No further full PDP-6 GCC/KCC sweep. The final cross-processor sweep
is deferred until all CPU integration stages are complete. RAM is the
primary optimization objective; modeled execution speed is second.

| ID | Task | Status |
| --- | --- | --- |
| A | Signed SI DIV/MOD memory-divisor costing | CLOSED v55 |
| B | Source-bound host DAS audit revalidation | CLOSED v56 |
| C | Exceptional RTL cost fallbacks within supported shapes | CLOSED v57 |
| D | Shared libc benchmark and optimization | CLOSED v58 |
| E | BLT crossover in resident words and modeled ticks | CLOSED v59 |
| F | Implement and qualify native -mpdp6-float | OPEN |
| G | Source-complete coverage of supported compiler-generated forms | OPEN |

Task F retains portable D-format as default and isolates the native
floating representation and runtime variants. See
GCC-PDP6-NATIVE-FLOAT-FEASIBILITY-20261204-V53.MD.
Task G includes both floating modes, both integer ABIs, relevant
assembler transformations and all shipped target runtime members.
Start its inventory alongside earlier tasks and close it after F;
require zero unresolved supported entries, with explicit exclusions.
See GCC-PDP6-SOURCE-COVERAGE-20261204-V54.MD (7-14 development-day
incremental coverage estimate, overlapping earlier tasks).

## Task A: result

GCC 798c968c; testkit 06b925e0. The v54 suspicion was investigated
in the complete pdp10_speed_cost_v6 caller, divsi3/modsi3 expanders
and pdp10_sdivmodsi4_166 emitter. Both expanders force a nonconstant
memory divisor into a register. The existing cost branch passed the
dividend RTL to pdp10_pdp6_div_ticks_v2, but the preceding guard
requires REG_P(a), so the register-divisor price was already correct.
There was no demonstrated mispricing for this reachable domain.

The refactor introduces pdp10_pdp6_div_register_ticks_v55 and shares
it between the register and memory-divisor cases. The memory branch
adds PDP6_LOAD_CORE and the divisor's PDP6_READ_WORD_V7 address cost.
The existing ordinary register-path estimate includes three MOVE
allowances, ASH35, SETZ, CAIN and DIV plus the arithmetic bound.
The +1 constant shortcut, zero fallback, unsigned and wide operations
are unchanged. No instruction pattern or guest runtime change.

| Divisor class | Nominal ticks | GCC cost units |
| --- | ---: | ---: |
| Register | 84210 | 78 |
| Direct or tested indexed core memory | 92681 | 86 |
| Tested one-level core-indirect memory | 97381 | 90 |

Costs are rounded up using 4351 ticks per four GCC cost units. Indexed
loads can overlap the core wait in the existing request model. These
are model estimates, not measured physical timings. Unsupported
non-register dividends and explicitly 18-bit-aligned SI memory retain
the fallback. The prior 9-bit-alignment synthetic probe used GCC's
default attribute representation and did not actually create an
under-aligned SI MEM; the permanent fixture uses 18-bit alignment.

## Focused validation

The installed v48 cc1 and an incrementally rebuilt candidate from
the retained v48 build tree were compared with the dedicated
pdp10-testkit/tools/test-gcc-pdp6-sdiv-cost-v55.py fixture:

- 220 actual compiled cost-hook assertions (110 per compiler), DIV
  and MOD, eleven operand shapes, native/base and size/KA10 isolation.
  Both integer ABIs are exercised; the exact cases are explicit in the
  test. GDB constructs RTL at an initialized compiler breakpoint.
- 16 real guest configurations: native O0/O2/Os and base O2,
  native71/raw72, AAP/SIMH. 62 signed operand vectors per config,
  six quotient/remainder operations per vector (register, global
  memory and indexed memory): 5952 result checks. All HALT/PASS.
- Eight exact before/after assembly comparisons; explicit driver cc1
  selection checked with -print-prog-name=cc1.
- Script ownership: 725 scripts, zero issues.

The initial guest fixture emitted decimal-minimum-literal warnings;
this was changed to an explicitly signed minimum expression and the
entire focused fixture rerun successfully. The original code-generation
and cost behavior are preserved within this test scope. No performance
improvement is claimed. Production GCC is unchanged; candidate cc1
is retained for subsequent tasks. Task B reconciled the full source review in v56, including the new
cost-helper source hash.

Evidence: HOME/tmp/pdp6-task-a-v55.17N4kF8h (build-v55.log,
task-a-final-v55.log, cc1-before-v55, cc1-after-v55).
Final fixture: HOME/tmp/gcc-pdp6-sdiv-cost-v55.faf66yug.
Baseline cc1 SHA256:
58d7d66b6c749b31f87ebd2453e8f2d4f1c0f4735a30b360d3817fb8d21dd8e0
Candidate cc1 SHA256:
8329bcd2ed3cecec23758e58ae6f1cb607ed746f8cdfaff333adeceb07dba938

## Task B: result

CLOSED v56. Current host DAS and Task A compiler source reviewed.
686 distinct assembler input/output pairs cover all 3720 retained
object references; all reproduce exactly. Full DAS suite, seven layout
cases, six phase filename cases, 103 ABI checks and five multilib
probes pass. V8 audit validates 66 source hashes and all retained
928 executable reconstructions; stale V7 is rejected.
See GCC-PDP6-HOST-DAS-REVALIDATION-20261204-V56.MD.

## Task C: result

CLOSED v57. Review of 32 exceptional RTL declarations completed in
bounded scope. Explicit scalar QI memory sign/zero extension pricing
added, guarded by actual memory and scalar predicates. 780 cost
assertions, 72 recognized patterns, 96 template-result checks,
48 final focused AAP/SIMH configurations PASS. All 24 before/after
AAP assembly, DXR and timing comparisons identical. V9 source-bound
review passes retained evidence; Task G remains open.
See GCC-PDP6-EXCEPTIONAL-RTL-COSTS-20261204-V57.MD.

## Task D: result

CLOSED v58. Four common memory routines shrink 218 -> 189 words,
aggregate modeled ticks decrease 19.3% over the fixed 744-case mix.
Six existing string assembly routines retained after scalar comparison.
3096/3096 benchmark executions, 12/12 compiled C configurations,
common installation and multilib probes PASS. Native/raw common core
rebuilt in the private prefix; production unchanged. BLT threshold
unchanged. See GCC-PDP6-SHARED-LIBC-20261204-V58.MD.

## Task E: result

CLOSED v59. Runtime memcpy/p10bcopy BLT crossover two complete words,
packed fill three, ordinary memset four. Optimized GCC direct/register
builtin copy two, zero/nonzero fill five. KCC P_SMOVE and callee-save
thresholds unchanged. 4928 threshold, 383 static sequence and 1408
actual archive executions PASS. 384 compiler selection assertions,
40 candidate AAP/SIMH exact pairs, eight O0/KA10 controls, 12 compiled
library caller configurations PASS. The focused 40-cell comparison
saves 22 resident words and 260873 ticks, no timing regression.
V11 source-bound audit passes retained evidence. Production unchanged.
See GCC-PDP6-BLT-CROSSOVER-20261204-V59.MD.

Next: Task F. Tasks F-G remain open.
