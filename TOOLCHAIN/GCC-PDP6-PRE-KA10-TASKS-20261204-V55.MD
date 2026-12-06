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

## Task F status update (v70)

F0 and F1 complete. Explicit -march=pdp6/166 selects native arithmetic,
not a separate -mpdp6-float switch. Keep canonical 62-bit D-compatible
storage; compare and qualify architecture-specific runtime selection
without introducing an incompatible format. See
GCC-PDP6-NATIVE-DF-REPRESENTATION-20261204-V70.MD. F2-F9 and G open.

## Task F2 status update (v73)

F0-F2 complete; shared architecture normalization and D-compatible
ABI qualification complete, including the multiword-member layout
repair. See GCC-PDP6-ARCH-ABI-20261204-V73.MD. F3-F9 and G open.

## Task F3 status update (v78)

F0-F3 complete in their qualified domains. Canonical constant encoding,
exact decimal conversion, direct software DF rounding and native Type
166 SF folding repaired; unsafe strict SF identities restricted.
17964 assembled constant checks, 3016 constant integer casts, 156 paired
emulator guest configurations and 162 unchanged architecture controls
pass. See GCC-PDP6-CONSTANT-FOLDING-20261204-V78.MD for scope and evidence.
F4 next (runtime conversion, movement and comparisons); F4-F9 and G open.
Production unchanged.

## Task F4 status update (v85)

F0-F4 closed for their qualified PDP6 domains. Correct exact DF-to-SF
rounding, unsigned narrow normalization and native71 unsigned-wide
helper selection; retain existing representation and pair ABI.
752 native integer conversion runs, 160 pair runs, 672 narrowing runs
across native/base/KA10/KI10, 6856 direct helper calls and 48 compact
regression runs pass. Separate pre-existing KI10 continuation sign
issue recorded, not resolved. See
GCC-PDP6-RUNTIME-CONVERSIONS-20261204-V85.MD. F5-F9 and G open.

## Task F5.1 status update (v87)

Actual independently extractable native MUL/DIV members implemented
and qualified in private archives for both integer ABIs. Combined
resident text 493 -> 228 words; matched AAP modeled speedups
6.34x/11.70x; 33888 direct calls, 272 guests and 28 compiler-generated
directed DF configurations pass. See
GCC-PDP6-NATIVE-MULDIV-20261204-V87.MD. F5.2 ADD/SUB/NEG next; F5.3,
F6-F9 and G open. No architecture-aware production selection yet.

## Task F5.2 status update (v91)

Native ADD/SUB 132 words and separate NEG 29 words qualified in both
private integer ABI archives. All native arithmetic members now 389
words versus original portable 841. 35728 direct calls, 288 guest runs,
188 adjacent native compiler controls pass. Repaired pre-existing
portable carry-normalization sticky-bit loss (306-word ADD/SUB member);
304 native/portable carry guest runs and 48 compact regression runs
pass, all 24 old-runtime controls fail as intended. See
GCC-PDP6-NATIVE-ADDNEG-20261204-V91.MD. F5.3 next; F6-F9 and G open.

## Task F5 status update (v94)

F0-F5 closed for qualified PDP6 domains. Final native arithmetic 395
words versus corrected portable 903; both normalize noncanonical
fractions before arithmetic. Portable noncanonical cancellation repaired.
254064 direct calls, 2016 guests; mixed native/portable 192 guests and
61440 intermediate checks; compact regression 48/48. Raw long-result
instructions cannot directly replace canonical DF arithmetic. Runtime
result-bit policy, not hardware flag equivalence. See
GCC-PDP6-ARITHMETIC-DOMAIN-20261204-V94.MD. F6 next; F6-F9 and G open.

## Task F6.1 status update (v96)

User chose architecture-specific static linking without dispatch.
Four standard-built and privately installed libgcc combinations;
canonical driver selection, strict missing-archive diagnostics and
p10run architecture propagation qualified. See
GCC-PDP6-STATIC-MULTILIB-20261204-V96.MD. F6.2 remaining fixture and
link-format qualification, F7-F9 and G open.

## Task F6 status update (v99)

F0-F6 closed for their qualified domains. Static multilib build,
selection, installation, archive replay and supported MRES packaging
qualified. Ordinary matrix now forwards the compilation architecture
rather than silently selecting by emulator CPU. See
GCC-PDP6-STATIC-LINK-20261204-V99.MD. F7-F9 and G open; optional
shared-library runtime selection separately deferred in DAIMOS P7.

## Task F7.1 status update (v102)

Shared portable optional libraries rebuilt byte-identically for both
integer ABIs. Native/portable arithmetic selection with actual optional
archives passes 160 emulator executions and 40 negative links.
DAIMOS native71 init and KCORE links use the requested static archive,
4/4 real build/link controls pass. See
GCC-PDP6-OPTIONAL-LIBRARIES-20261204-V102.MD. F7.2/F7.3, F8-F9 and G
remain open.

## Task F7.2 status update (v105)

Cross-TU public library ABI and canonical finite formatting/math tests
pass 64/64 final guest executions, both integer ABIs and architecture
pairs. Shared KCC-private conversions pass 5668 exact calls across
112 guest executions. Correct FLT_DIG and DECIMAL_DIG precision
contracts and target float-header build dependency; no runtime body
changes. See GCC-PDP6-LIBRARY-ABI-20261204-V105.MD. F7.3, F8-F9 and G
remain open.

## Task F7 status update (v108)

F7.3 and F7 closed within existing library domains. DAIMOS unsigned
36-bit zero-precision rounding limit and carry rejection corrected
without resident size growth. All nine mixed KCC/GCC base/GCC PDP6
formatter combinations and two optional console probes pass in a real
SIMH DAIMOS boot. See GCC-PDP6-DAIMOS-FORMAT-20261204-V108.MD.
F8, F9 and G remain open.

## Task F8.1 status update (v110)

Architecture-specific static arithmetic price tables calibrated from
1028 exact matched call/control pairs. Both integer ABIs agree.
Final compiler 24/24 arithmetic configurations pass, images and model
costs unchanged; 32 later-CPU assembly controls identical. Existing
native/portable stack and resident savings reproduced. See
GCC-PDP6-DF-PRICES-20261204-V110.MD. F8.2/F8.3, F9 and G remain open.

## Task F8.2 status update (v114)

Shared bare signed/unsigned DF-to-SI conversion eliminates redundant
arithmetic dependencies, 40 words versus previous 216 native/411
portable. 782 matched conversion/comparison pairs pass before and after.
Five measured inline conversion prices integrated; 225 matched pairs
and 304 assembled call-site inventories pass, no pricing-only size
change. Final conversion/pair and static multilib checks pass. See
GCC-PDP6-CONVERSION-COST-20261204-V114.MD. F8.3, F9 and G open.

## Task F8 status update (v117)

F8 complete within bounded cost policy. Composed programs pass 192/192
AAP/SIMH runs with exact results and independent archive/image replay.
Native combined O2 saves 508 TEXT words, 30 observed stack words and
has 2.56x modeled speed versus portable. Natural and synthetic prices
verified, source-form supplement retained for Task G. See
GCC-PDP6-COMPOSED-COST-20261204-V117.MD. F9 and G remain open; Task F
not yet closed.

## Task F final acceptance (v120)

Task F closed for the qualified bare Type166 canonical D-format ABI.
Two independent clean compiler builds, installed archive parity, strict
relocation fix, focused exact-result and cost regressions, and actual
DAIMOS native71 boot/console checks pass. See
GCC-PDP6-TASK-F-ACCEPTANCE-20261204-V120.MD. Task G remains open;
source completeness and production deployment are not yet established.

## Task G1 inventory (v122)

G0 planning and G1 structural inventory/direct profile-guard review
complete for bare local small canonical D-format profiles. 575 MD
definitions, 570 reconciled generated rows, 709 output paths and 64
actual initialized compiler profiles. 87 definitions excluded by their
guards, 482 remain candidates. Two full manifest generations match;
three negative controls reject. See
GCC-PDP6-MD-INVENTORY-20261204-V122.MD. G2-G7 and deployment remain open.

## Task G2 interim emission inventory (v123)

G2.1 complete: all 394 static output paths classified, all 119 dynamic
roots and 106 generated lowering roots inventoried. 52 dynamic roots
reviewed (66 alternative paths); 67 roots / 124 paths remain unresolved.
187 spelling encodings verified with actual staged DAS, six negative
controls rejected and two manifest generations byte-identical. See
GCC-PDP6-EMISSION-20261204-V123.MD. G2.2/G2.3 and G3-G7 remain open.

## Task G2.2 bitfield subset (v124)

34 additional dynamic roots / 38 alternatives reviewed through 16
shared byte, halfword and bitfield helper families. All 36 subset
spellings encode correctly; 1332/1332 local POINT size/position and
direct/indexed data-word cases pass. Combined 86/119 dynamic roots,
104/190 alternatives reviewed. 33 roots / 86 paths remain. See
GCC-PDP6-BITFIELD-EMISSION-20261204-V124.MD. G2-G7 remain open.

## Task G2.2 arithmetic subset (v125)

Nine additional movement and integer arithmetic/shift roots (44 paths)
reviewed; 39 spelling encodings pass. Focused native71/raw72 arithmetic
and shift replay: 16/16 base/native166 AAP/SIMH cells at -O2 pass.
Combined 95/119 dynamic roots, 148/190 alternatives reviewed;
24 roots / 42 paths remain. See
GCC-PDP6-ARITHMETIC-EMISSION-20261204-V125.MD. G2-G7 remain open.

## Task G2.2 constant ADJBP repair and rebase (v127)

Two MD output patterns repaired; private build and 3258/3258 direct
template cases plus 12/12 C guard configurations pass. Source rebase
preserves 573 unchanged definition IDs and all 64 initialized profiles.
Candidate domain now 582 paths, 543 mapped; dynamic roots 96/119,
alternatives 150/189. Earlier execution evidence remains historical.
See GCC-PDP6-ADJBP-REPAIR-20261204-V127.MD. G2-G7 remain open.

## Task G2.2 signed dynamic ADJBP and control closure (v128)

Reproduced negative packed logical C pointer adjustment failure and
repaired signed dynamic ADJBP. 6814 dynamic and 3258 constant direct
template cases PASS, 48 new signed C witness cells across integer ABIs,
12 existing pointer guard cells, 16 control guest checks and four
cyclic goto compile/assemble checks PASS. Remaining 23 dynamic roots /
39 paths reviewed. G1 source rebase 575 stable IDs / 570 generated rows,
64 profile states unchanged. All 582 candidate MD output paths mapped;
221 spellings / 220 numeric opcode fields. G2.2 CLOSED at template-family
level; G2.3 and G3-G7 remain open. See
GCC-PDP6-CONTROL-EMISSION-20261204-V128.MD.

## Task G2.3 comparison lowering subset (v129)

29/106 generated lowering roots reviewed, including setcc, compare
state, bcc and six branch peephole2 rules. Actual optab dispatch
confirms unsigned-to-signed sign-flip lowering. Independent 121-pair
comparison oracle: 32/32 guest checks PASS across both ABIs and models,
O0/O1/O2/Os. 340 final cbranchsi occurrences use only the six supported
codes; universal optimizer reachability remains unproved. 77 lowering
roots and the overlapping non-MD writer inventory remain. See
GCC-PDP6-COMPARE-LOWERING-20261204-V129.MD. G2.3 and G3-G7 open.

## Task G2.3 movement and packed fields (v130)

20 additional lowering roots mapped; cumulative 49/106, 57 remain.
Five existing packed-field/pointer fixtures pass 60/60 guest checks
on v128, native71 base/native166 AAP/SIMH O0/O2/Os. Six semantic
obligations retained, notably POP combine liveness, alias and left-half
updates. No new compiler failure established. See
GCC-PDP6-MOVEMENT-LOWERING-20261204-V130.MD. G2.3 and G3-G7 open.

## Task G2.3 scalar POP repair (v131)

Confirmed scalar pointer and live-value miscompilation at -Os.
Removed two invalid POP patterns and two peepholes; ordinary stack
POP remains. Old negative controls reproduce 6/6, repaired guest
checks 32/32 and stack guards 4/4 PASS. Stable-ID rebase preserves
571 surviving definitions, 566 generated rows, all 64 profiles,
580/580 output paths and 47/104 reviewed surviving lowering roots.
57 lowering roots remain. See GCC-PDP6-POP-REPAIR-20261204-V131.MD.
Remaining semantic obligations, G2.3 and G3-G7 open.

## Task G2.3 remaining generated lowering roots (v132)

57 additional roots mapped, cumulative 104/104 surviving roots after
v131 POP repair. 86 branch descriptions, 21 helper bodies and 105
candidate downstream output families. Eleven selected regression
fixtures/generators pass 136/136 guest checks on v131 (both ABIs,
base/native166, AAP/SIMH, O2/Os). Generated body and stable ID
reconciliation complete at the source-family level. Semantic and
transitive generic lowering obligations and non-MD writers remain.
See GCC-PDP6-REMAINING-LOWERING-20261204-V132.MD. G2.3/G3-G7 open.

## Task G2.3 priority POP and frame audit (v132)

Independently replayed v131 scalar POP repair: 6 old failures confirmed,
32 repaired and four stack guard checks PASS. New true frame POP oracle
40/40 guest checks PASS, 52 actual compiler-generated frame POPs,
full SP and AC10..16 verified. Additional dynamic allocation and
sibling-call guards 32/32 PASS. Five overlapping frame roots reconcile
with the separate 104/104 generated-lowering ledger; do not double count.
Ownership audit restored to 782 scripts, zero issues. Raw negative
register ADJSP producer domain and other semantic obligations remain.
See GCC-PDP6-POP-FRAME-AUDIT-20261204-V132.MD. G2.3/G3-G7 open.

## Task G2.3 stack-adjustment domain and repack removal (v133)

Four stack-adjust callers traced; valid dynamic allocations nonnegative,
negative fixed adjustment constant, restoration via saved SP. Arbitrary
negative raw register ADJSP remains outside the identified producer
domain. Removed obsolete aggregate-repack BLT peephole and four late
recognizers plus seven helpers; v60s source aggregate repair retained.
84/84 byte-identical assembly cells, 168/168 guest checks PASS, 502 BLT
occurrences retained, all 20 runtime archives identical. 570 surviving
definitions, 565 generated rows, all 64 profiles unchanged, 580/580
output paths and 103/103 surviving lowering roots mapped. See
GCC-PDP6-REPACK-REMOVAL-20261204-V133.MD. G2.3/G3-G7 open.

## Task G2.3 AOS/SOS clamp and shift-mask repair (v134)

Confirmed four legacy min/max peephole range guards accept unsupported
constants; ordinary C max(++*p,5) fails on both models. Correct OR to
AND; retain valid -1/0/1 fusions. Four separate update/compare peepholes
now exclude volatile memory. Correct signed host mask arithmetic in
LSHC_right_71 and raw72 ashrdi3. 48/48 compiler cells, 96/96 guest
checks PASS, all 32 preincrement/shift cells assembly-identical, ten
clamp cells changed. All 20 archives identical. Ten MD definitions
changed, 560 unchanged, 565 rows, all 64 profile states unchanged;
580/580 output paths and 103/103 lowering roots mapped. See
GCC-PDP6-AOS-SHIFT-REPAIR-20261204-V134.MD. G2.3/G3-G7 open.

## Task G2.3 non-MD writers and numeric printer (v135)

Repair signed host mask shift in pdp10_print_number. Classify all
401 original writer sites (147 direct, 254 stream), distinguish
109 excluded sites, 152 previously reviewed helper sinks, operand
fragments, data, directives and seven executable-related sites.
Ten additional symbol/address wrappers separately inventoried.
Pin 11 generic final/varasm/function entry bodies; local executable
trampoline and direct entry identified separately. 84/84 compiler
cells assembly and DOBJ identical to v134, 168/168 guest checks
PASS, 20/20 target archives unchanged. All 64 actual profile states,
580/580 output paths and 103/103 mapped lowering roots retained.
See GCC-PDP6-WRITERS-20261204-V135.MD. Original writer queue
classified; generic transitive lowering, operand domain and prior
semantic obligations remain. G2.3/G3-G7 open.

## Task G2.3 generic dispatch and DFSC rejection (v137)

Complete the v136 live-table investigation in v137. Reproduce
pre-KI10 explicit __builtin_dfsc compiler crash; diagnose unsupported
builtin rather than return null RTL or introduce software DFSC.
12/12 old crashes and 12/12 clean rejection controls; KI10/XKL2
compile-only outputs identical. 109 generated registrations, 64
live profiles, 25,481 direct slots per profile, 96 native71/92 raw72
populated direct entries, 143 optab and 96 implicit libfunc slots.
34 generic bodies pinned; library initialization not reachability.
72/72 assembly-identical ordinary C cells, 144/144 guest checks PASS,
20/20 target archives identical; 66 observed final named patterns
all candidate, 940 combined branches use supported relations.
See GCC-PDP6-OPTABS-DFSC-20261204-V137.MD. G2.3/G3-G7 open.

## Task G2.3 scalar-store peephole repair (v138)

Confirmed live promoted char/short result corruption from late store
peepholes, both volatile and nonvolatile scalar destinations. Remove
four late peepholes and two unsafe raw SI-store peephole2 rules; use
three post-reload rules with dead-result and EA-dependency guards.
Retain narrow stores; exact full-word HI zero extension selects HRRZM.
8/8 old failure controls and 80/80 repaired guest checks PASS across
both integer ABIs and models. All 20 archives byte-identical. 567 MD
definitions, 562 generated rows, all 64 profiles, 576/576 output paths
and 104/104 lowering roots mapped. See
GCC-PDP6-SCALAR-STORE-20261204-V138.MD. G2.3/G3-G7 remain open.

## Task G2.3 assignment-combine repair (v139)

Confirmed changing-index EXCH miscompilation on AAP/SIMH, including
volatile C witness. Add post-reload death, alias, side-effect and
EA-dependency guards. SETZB retains memory-before-register order;
guard constant halfword addresses and adjacent-address source death,
use canonical plus_constant. 4/4 old negative and 80/80 repaired C
guest checks PASS, 24 adjacent cells assembly-identical, 256 BLTs
retained. Actual 220 predicate and 32 generated constructor/recog
checks plus eight literal-pair guest configurations PASS. No separate
C failure of other three rules established. All 20 archives identical,
64 profiles unchanged, 576/576 output paths and 104/104 lowering roots
mapped. See GCC-PDP6-ASSIGNMENT-COMBINE-20261205-V139.MD. G2.3/G3-G7 open.


## Task G2.3 split pair memory repair (v140)

Reproduce omitted volatile DI/DF reads and repeated volatile pointer
evaluation; preserve MEM attributes and source-before-destination order.
Correct physical-word versus C-unit offsets in generic store_field.
Eight old negative compiler cells, 68 repaired cells, 136 guest checks;
80 additional field-offset cells, 160 guest checks PASS. All 20 archives,
567 MD definitions, 562 generated rows and 64 profiles unchanged;
576 output paths and 104 lowering roots mapped. See
GCC-PDP6-VOLATILE-PAIR-20261205-V140.MD. G2.3/G3-G7 open.
Current source reconciliation is V140A (same compiler; includes both
replays and verified retained DOBJ size controls).

## Task G2.3 signed constant ADJBP count repair (v141a)

Full signed 36-bit count and overflow-safe slot decomposition retained
through constant folding and related constant expansion paths. Rejected
v141 numeric constant regression fixed in v141a. Nine old folding
failure controls, 2116 repaired fold checks, 412 constructor and 64
emission checks, 144 guest checks PASS. All 72 C assembly cells and 20
archives identical. MD structure, profiles and generated tables unchanged.
See GCC-PDP6-ADJBP-COUNT-20261205-V141A.MD. G2.3e/G3-G7 open.

## Task G2.3 typed local pointer wrap (v142d)

G2.3e closed: isolate Y, preserve metadata, bounded residual adjustment,
raw IBP unchanged. 116856 repaired synthetic cases, ten old mismatch
checks, 2352 direct constructors and 144 ordinary C guest checks pass.
Raw constant/dynamic templates and optional archive replays pass.
568 definitions, 563 rows, 64 profiles, 577 output paths, 104 roots.
Eight optional archives change; four libgcc archives unchanged.
See GCC-PDP6-TYPED-POINTER-WRAP-20261205-V142D.MD.
G2.3 closed in bounded scope; G3-G7 remain open.

## Task G3a host DAS optimizer (v143)

Repair immediate-sign handling and opaque-word/I/O skip barriers.
23 result cases across five output modes and both models: 230 repaired
comparisons pass; 108 expected old mismatches. Standard GCC -c:
72 byte-identical objects, all 20 archives unchanged. Existing DAS
suites pass after correcting a stale whole-unit layout guard oracle.
48 optimizer functions and 22 rewrite families mapped. See
GCC-PDP6-DAS-OPTIMIZER-20261205-V143.MD. G3b encoder/strict-base
and G3c relocation/link review remain open; G4-G7 remain open.

## Task G3b1 DAS base-profile encoding (v144)

Shared strict-profile instruction validation; correct ADJBP/ADJSP
classification, later aliases and canonical IBP/XCT forms. Explicit
early JRST masks and raw numeric data unchanged. 457 spellings,
8226 unrestricted comparisons and 2742 strict checks per assembler
version pass; 520 old strict acceptances rejected. G3a replay passes;
72 GCC objects and 20 archives unchanged. Native DAS2 saves three
words; existing native size failures remain. See
GCC-PDP6-DAS-BASE-ENCODING-20261205-V144.MD.
G3b2 operand parsing defects confirmed; G3c and G4-G7 open.

## Task G3b2a DAS operand fields and data directives (v145b)

Shared bounded AC/index/device parser, indexed literal EA and
suffix validation, nested POINT address and BYTE width parsing,
missing BYTE field rejection. 4495 candidate words, 512 literal
relocations, six positive controls, 145 invalid mode rejections
(115 old acceptances), 50 candidate guest comparisons and 20 old
mismatches. G3a/G3b1 replays pass, 72 GCC objects and 20 archives
unchanged. DAS1 grows 37 words, DAS2 saves 37 vs v144; existing
native size failures remain. See
GCC-PDP6-DAS-OPERANDS-20261205-V145B.MD. G3b2b exact mnemonic and
alias/literal resolution defects confirmed; G3c and G4-G7 open.

## Task G3b2b DAS exact mnemonic and literal symbols (v146b)

Exact mnemonic keys, common packed fixed-AC alias table, nested
operator and mutable-symbol distinction, SIXBIT text protection
and padding. 457 spellings, 8226 unrestricted comparisons, 2742
strict checks per version, 457 collision checks (35 old failures),
240 malformed-name rejections (180 old acceptances), 45 additional
controls and 90 candidate guest comparisons pass. G3a/G3b2a replay,
72 GCC objects and 20 archives unchanged. Final native DAS1 +105,
DAS2 +42 words vs v145b, 283 words saved vs initial v146 candidate;
DAS1 process exceeds 16K by 473 words. See
GCC-PDP6-DAS-MNEMONICS-20261205-V146B.MD. G3b2c quoted bracket
scanning defects confirmed; G3c and G4-G7 remain open.

## Task G3b2c1 DAS quoted text and literal boundaries (v147e)

Shared delimiter recognition, reader raw text/C-comment protection,
direct text without phantom literals, WORD-wrapped SIXBIT, quoted
punctuation and LONG separators. 170 mode controls pass (95 old
failures), 1415 matrix words and 315 relocations, 90 guest comparisons.
G3a/G3b2a/G3b2b replays pass; 72 GCC objects and 20 archives
unchanged. DAS1 +439, DAS2 +265 words vs v146b; existing native
size gates remain unmet. See GCC-PDP6-DAS-QUOTED-LITERALS-20261205-V147E.MD.
G3b2c2 macro and mixed multiword field boundary defects confirmed;
G3c and G4-G7 open.

## Task G3b2c2 DAS mixed literal fields (v148c)

Shared literal pair layout/emission, mutable symbol boundaries,
macro arguments and template comment recognition; exact reader
field context preserves ordinary C comments. 180 mode controls
(95 old failures), 2520 words, 630 relocations, 90 guest comparisons.
All prior G3a/G3b2 replays pass; 72 GCC objects and 20 archives
unchanged. DAS1 +343, DAS2 +211 words vs v147e; native DAS1
process 17639 words, 1255 over budget. G3b2 closed in bounded
compiler-facing scope; G3c relocation/link next. See
GCC-PDP6-DAS-MIXED-LITERALS-20261205-V148C.MD.

## Task G3c1 DLINK LH18 DXR representability (v149)

Actual integrated host linker identified by byte-identical rebuild.
Host/native DXR reject relative LH18, fixed-base and absolute LH18
unchanged. 378 link cells, 72 previously silent losses rejected,
306 identical valid images, six guest comparisons. Existing DOBJ1,
DOBJ3 and RH18 suites pass; 80 archive cells and 40 negative links
pass, actual GCC driver selects private candidate. Native DLINK
+4 words; no native guest qualification. Paired MRES output requiring
relative LH18 now rejects its unrepresentable DXR companion; ordinary
RH-only pair unchanged. See GCC-PDP6-DLINK-LH18-20261205-V149.MD.
G3c2 dot section identity defect confirmed, remaining G3c/G4-G7 open.

## Task G3c2a DAS dot section identity (v150a)

Explicit source section for dot; preserve leading dots in raw
data/literal expressions. 242 object cells (186 old failures),
246 relocations, 1186 independently reconstructed linked images,
60 candidate guest comparisons. Prior replays pass; 201 v149
link fixture objects, 72 GCC objects and 20 archives unchanged.
Native DAS1/DAS2 process savings 44/64 words; DAS1 remains
1211 words above 16K. G3c2b addend representability and
external EQU relocation identity defects confirmed; remaining
G3c/G4-G7 open. See GCC-PDP6-DAS-DOT-SECTION-20261205-V150A.MD.

## Task G3c2c1 direct DXR RH18 validation (v152)

G3c2b closed in v151. Explicit DXR relocatable RH18 fields now
validated before masking. 315 direct cases, 90 old failures and nine
unchanged controls; earlier G3 replays pass. 201 link fixtures, 72 GCC
objects, 20 archives unchanged. Native size optimization deferred;
native guest execution outstanding. G3c2c2 forward local EQU next.
See GCC-PDP6-DAS-DIRECT-RH18-20261205-V152.MD.

## Task G3c2c2 forward assignment identity (v153)

Private spill-backed forward anchors resolve before phase export,
retaining local/import identity and SET literal snapshots. 288 assignment
cells, 212 linked images, 30 guest comparisons PASS; 174 old failures.
Earlier G3 replays pass; 201 link fixtures, 72 GCC objects and 20 archives
unchanged. Native size work deferred. G3c3 remaining relocation/link
coverage and G4-G7 open. See
GCC-PDP6-DAS-FORWARD-ASSIGNMENT-20261205-V153.MD.

## Task G3c3a imported absolute WORD36 constants (v154)

Full-width absolute WORD36 anchors and symbol maps repaired in host
and native DLINK. 224 DXR, 14 MRES, 32 guest comparisons; resident
harness 112 positive and 20 negative cases PASS. Prior LH18 and
archive suites pass; 1398 prior linked images, 72 GCC objects and
20 archives unchanged. DAS size work deferred. Remaining G3c3
and G4-G7 open. See GCC-PDP6-DLINK-WORD36-ABSOLUTE-20261205-V154.MD.

## Task G3c3b named TEXT fold addends (v155)

Original symbolic target offset plus addend remapped through fold plan.
336 fold cells, 56 MRES and 12 guest comparisons PASS. 1398 previous
images, 72 GCC objects and 20 archives unchanged. Native DLINK unchanged.
Remaining relocation/output inventory and G4-G7 open. See
GCC-PDP6-DLINK-FOLD-ADDEND-20261205-V155.MD.

## Task G3c3c1 absolute import map validation (v156)

Complete unsigned-octal tokens validated; 18-bit address-only contract
retained. 240 valid configurations, 20 MRES cases and 17 malformed
controls PASS. Prior regression images, GCC objects and archives
unchanged. Native DLINK unchanged; optional output and UUO audit open.
See GCC-PDP6-DLINK-ABSOLUTE-MAP-20261205-V156.MD.

## Task G3c3c2a relocation-aware PURE check (v157)

Direct writing instructions use existing RH bitmap to distinguish
relative TEXT offsets from unmarked AC addresses. 1728 host and 416
resident candidate cases PASS; prior images, objects and archives
unchanged. Resident DLINK +28 image words; BSS unchanged. Remaining
optional output/UUO audit open. See GCC-PDP6-DLINK-PURE-20261205-V157.MD.

## Task G3c3c2b1 resident UUO references (v158)

Exact native direct-call predicate used during archive resolution and
relocation. 124 host and 320 resident candidate cases PASS; PURE and
WORD36 replay PASS. Host identity unchanged. Native image +98 words,
BSS unchanged. Paired halfword, full veneer table and remaining
optional output coverage open. See GCC-PDP6-DLINK-UUO-REFERENCES-20261205-V158.MD.

## Task G3c3c2b2 paired UUO relocations (v159)

Exclusive relocation ownership required for whole-instruction rewrite.
224 host and 124 native candidate cases PASS; all 29 veneer entries
verified. Prior image, object and archive replays unchanged. Native
image +161 words; BSS unchanged. Remaining optional output coverage
and final relocation inventory open. See
GCC-PDP6-DLINK-UUO-PAIRED-20261205-V159.MD.

## Task G3c3c2c DXR extent validation (v160a)

Host BSS and fixed-base extent guards; native empty image guard.
Large unmarked host DXR2 compatibility retained. 120 DXR, 33 XIP
and resident layout/header tests PASS. Prior images, objects and
archives unchanged. Final relocation inventory open. See
GCC-PDP6-DLINK-DXR-LIMITS-20261205-V160A.MD.

## Task G3c3d1 relocation inventory (v161)

15 source families, 17 replay and 11 suite identities, 201 fixture
objects, 72 GCC objects, 263 archive members mapped. 150 distinct
archive objects. Confirmed malformed DARC count and length acceptance;
repair and final G3 reconciliation remain open. See
GCC-PDP6-RELOCATION-INVENTORY-20261205-V161.MD.

## Task G3c3d2a DARC framing (v162a)

Host/native framing and selected length checks, writer guards.
36 host and 72 resident candidate cases PASS; all 20 archives
reconstructed byte-identically. Remaining index/member semantics,
resident writer qualification and final G3 reconciliation open.
See GCC-PDP6-DARC-FRAMING-20261205-V162A.MD.

## Task G3c3d2b DARC index semantics and G3 closure (v163)

Selected index definition consistency, complete historical resident
UUO replay and resident writer qualification pass. Final source-bound
relocation inventory reproducible. G3 closed within the bounded
compiler-facing domain. Next G4: member-body and build-input mapping
for 263 archive instances. See
GCC-PDP6-DARC-INDEX-G3-FINAL-20261205-V163.MD.

## Task G4a runtime build provenance (v164)

All 220 libgcc and 43 optional member instances independently
recompiled/reassembled from canonical source and actual recipes.
All 20 archives exact, two identical build manifests. G4b executable
versus data classification and semantic coverage remain open. See
GCC-PDP6-RUNTIME-BUILD-20261205-V164.MD.

## Task G4b1 runtime stored-word provenance (v165)

263 exact strict-base reassemblies; 19021 instruction words,
377 literals and 328 inline data words. 121 instruction opcodes.
All relocation sites classified. Two identical trace manifests.
Dependency and semantic review remain open. See
GCC-PDP6-RUNTIME-WORDS-20261205-V165.MD.

## Task G4b2 runtime dependency and operand review (v166)

263 member roots, 306 architecture/ABI profiles, 612 exact
image/map links. 19 imports and 177 semantic operand/address
categories mapped; all 121 numeric instruction opcodes sampled.
Two identical manifests. G4c semantic/execution coverage remains
open. See GCC-PDP6-RUNTIME-DEPENDENCIES-20261205-V166.MD.

## Task G4c1 integer runtime semantics (v167)

190 exact image/map links, 380 AAP/SIMH guest runs, 33352
integer oracle calls PASS. 84 directly exercised member instances,
44 distinct object identities. Two identical revalidation ledgers.
Floating/conversion and remaining runtime semantics open. See
GCC-PDP6-RUNTIME-INTEGER-20261205-V167.MD.

## Task G4c2 floating runtime semantics (v168)

112 exact links, 224 guest runs, 20352 floating oracle calls.
Cumulative 159/263 member instances and 91/150 object identities
directly exercised. G4c3 terminal, table, compatibility and remaining
library semantics open. See GCC-PDP6-RUNTIME-FLOAT-20261205-V168.MD.

## Task G4c3a libgcc compatibility and termination (v169)

88 exact links, 176 guest runs, 76 terminal links and 2144 table
endpoint checks. All 220 libgcc member instances have export
dispositions. Compatibility/data scope distinguished from execution.
40 optional member instances remain for G4c3b. See
GCC-PDP6-RUNTIME-COMPAT-20261205-V169.MD.

## Task G4c3a remaining libgcc contracts (v169)

All 220 libgcc instances accounted for. Two runs of 80 exact
links and 160 guest executions; 68 terminal cases per run.
28 static member classifications, extended pointers excluded.
40 optional member instances remain for G4c3b. See
GCC-PDP6-RUNTIME-REMAINING-20261205-V169.MD.

## Task G4c3b1 core libc and ctype (v170a)

74 exact links, 148 guest results; 25 additional member instances
and 13 identities. Cumulative 248/263 instances, 135/150 identities
with dispositions. 15 optional members remain for G4c3b2. See
GCC-PDP6-RUNTIME-CORE-20261205-V170A.MD.

## Task G4c3b2 remaining optional runtime and G4 closure (v171a)

102 exact links, 204 guest runs, all 15 remaining member
instances. 263 instances, 150 distinct identities accounted for.
G4 closed in bounded compiler-facing scope, G2/G5-G7 open.
See GCC-PDP6-RUNTIME-OPTIONAL-FINAL-20261205-V171A.MD.

## Task G5a1 scalar domain and named record array repair (v172a)

Confirmed old direct dynamic halfword selector mismatch on both
models. Shared coordinate eligibility repaired, 104 exact links
and 208 guest results pass. All 20 runtime archive hashes unchanged.
Compiler-wide evidence rebase and G5 cost domains remain open. See
GCC-PDP6-SCALAR-DOMAIN-20261205-V172A.MD.

## Task G5a2 compiler evidence rebase (v173)

568 unchanged definitions, 64 profiles, six identical generated
tables. 72 G3 objects recompiled, 60 identical and 12 changed;
24 guest results pass. G1/G3 bounded rebase done; G2 semantic
parent and remaining G5-G7 open. See
GCC-PDP6-SCALAR-DOMAIN-REBASE-20261205-V173.MD.

## Task G5a3a direct scalar store pricing (v174a)

Three direct-symbol standalone scalar store prices added to both
hooks. 444 probes per compiler, 104 exact links and 208 guest
results pass; 104 semantic objects, 72 G3 objects and all 20
archives unchanged. General scalar predicate and other pricing
domains remain open. See GCC-PDP6-SCALAR-PRICE-20261205-V174A.MD.

## Task G5a3b1 scalar field insert repair (v175a)

Full-word nine-bit insertion preserves other bits. 120 exact links,
240 guest results; 104 prior semantic and 72 G3 objects unchanged.
All 20 archives identical; general metadata and pricing still open.
See GCC-PDP6-SCALAR-FIELDS-20261205-V175A.MD.

## Task G5a3b2a scalar metadata and frame qualification (v176a)

240 shapes, 12 profiles, 2880 probes; 96 exact links, 192 guest
results pass. General-only producer provenance and remaining
pricing open. See GCC-PDP6-SCALAR-METADATA-20261205-V176A.MD.

## Task G5a3b2b bounded scalar provenance (v177)

200 exact assembly replays, 1444 accepted calls at 15 sites,
all scalar flag. Both frame fallback positive controls pass.
Unobserved producers and remaining pricing open. See
GCC-PDP6-SCALAR-PROVENANCE-20261205-V177.MD.

## Task G5a3c preserving field-store pricing (v178a)

Three full-word field-store forms explicitly priced; 480 probes per
compiler, 120 exact links, 240 guest runs pass. Prior 120 semantic
objects, 72 G3 objects and 20 archives unchanged. Remaining
indexed/indirect and uncertain metadata pricing open. See
GCC-PDP6-FIELD-PRICE-20261205-V178A.MD.

## Task G5a3d1 indexed and indirect HRRZM (v179b)

1512 probes per compiler; 40 prices corrected, 120 exact links,
240 guest runs pass. Prior 120 semantic objects, 72 G3 objects
and 20 runtime archives unchanged. Remaining narrow/field store
indexed prices open. See GCC-PDP6-INDEX-STORE-20261205-V179B.MD.

## Task G5a3d2 indexed narrow scalar stores (v180a)

2112 probes per compiler, 48 corrected prices, 120 exact links
and 240 guest runs pass. Prior 120 semantic and 72 G3 objects
and all 20 runtime archives unchanged. Indexed preserving
field stores remain open. See GCC-PDP6-NARROW-INDEX-20261205-V180A.MD.

## Task G5a3d3 indexed preserving field stores (v181a)

1392 probes per compiler, 96 corrected prices, 120 exact links
and 240 guest runs pass. Prior 120 semantic and 72 G3 objects
and all 20 runtime archives unchanged. Remaining symbolic-indexed,
indirect and ambiguous domains open. See
GCC-PDP6-FIELD-INDEX-20261205-V181A.MD.

## Task G5a3d4 symbolic indexed stores (v182b)

1080 probes per compiler, 140 corrected prices, 120 exact links
and 240 guest runs pass. Prior 120 semantic and 72 G3 objects
and all 20 archives unchanged. Indirect reconstruction and
remaining metadata domains open. See
GCC-PDP6-SYMBOL-INDEX-20261205-V182B.MD.

## Task G5a3d5a indirect field reconstruction (v183a)

10584 probes per compiler, 164 changed prices, 120 ordinary exact
links and 240 guest runs pass. Actual emitter fragments pass on
both PDP-6 models. All prior 120 semantic and 72 G3 objects and
20 archives unchanged. Optional ADDI reconstruction and remaining
producer/metadata domains open. See
GCC-PDP6-REBUILD-FIELD-20261205-V183A.MD.

## Task G5a3d5b displaced field selector (v185a)

HRLI eliminates ADDI carry into pointer selector. Both models
pass 189 stores and 189 readbacks; old/new control passes.
4320 cost probes, 120 ordinary links, 240 guest runs pass.
Natural producer reachability and AC0 alias/interference open.
See GCC-PDP6-SELECTOR-20261205-V185A.MD.

## Task G5a3d5c AC0 field reconstruction provenance (v186)

284 traced configurations, 3508 actual emitter calls, 44 nested
reconstructions without AC0 data operands. 84 new exact links
and 168 guest runs PASS. Synthetic AC0-source collision confirmed
on both models; natural split-store/derived producer reachability
remains open. No compiler change. See GCC-PDP6-AC0-PROVENANCE-20261205-V186.MD.

## Task G5a3d5d named packed scalar lowering (v187c)

Two natural defects repaired by early physical slices in expr.c.
316 candidate exact links, 632 guest runs pass; six old/mid
controls reproduce both failures. 284 prior assemblies, 72 G3
objects and 20 archives unchanged. Nested AC0/derived reachability
remains open. See GCC-PDP6-PACKED-NAMED-20261205-V187C.MD.

## Task G5a3d5e volatile packed array and parameter lowering (v188a)

Three natural regression families repaired in expr.c. 364 candidate
links and 728 guest runs pass; five old controls reproduce failures.
316 prior assemblies, 72 G3 objects and 20 archives unchanged.
Natural nested AC0/derived reachability remains open.
See GCC-PDP6-PACKED-VOLATILE-ARRAY-20261205-V188A.MD.

## Task G5a3d5f dynamic packed parameter subobjects (v189a)

Memory-home continuous packed parameter dynamic stride repaired
in expr.c. 380 candidate links, 760 guest runs pass; three old
controls reproduce the failure. 364 prior assemblies, 72 G3
objects and 20 archives unchanged. Natural nested AC0/derived
reachability remains open. See GCC-PDP6-PACKED-PARAM-ARRAY-20261205-V189A.MD.

## Task G5a3d5g packed subobjects of named enclosing aggregates (v190a)

Volatile packed scalar guard corrected for word-addressed named
enclosing records and unions. 396 candidate links, 792 guest
runs pass; three old controls reproduce the enclosing-record failure.
380 prior assemblies, 72 G3 objects and 20 archives unchanged.
Natural nested AC0/derived reachability remains open.
See GCC-PDP6-PACKED-NESTED-ROOT-20261205-V190A.MD.

## Task G5a3d5h packed indirect and parameter enclosing roots (v191a)

Word-addressed indirect and parameter scalar paths corrected in
expr.c. 428 candidate links, 856 guest runs pass; four old
controls reproduce the failures. 396 prior assemblies, 72 G3
objects and 20 archives unchanged. Natural nested AC0/derived
reachability remains open. See GCC-PDP6-PACKED-INDIRECT-ROOT-20261205-V191A.MD.

## Task G5a3d5i packed union root qualification (v192)

Unchanged v191a compiler: 32 additional exact links, 64 guest
executions PASS; 700 traced calls without late split or nested
reconstruction. Natural nested AC0/derived reachability remains
open. See GCC-PDP6-PACKED-UNION-20261205-V192.MD.

## Task G5a3d5j packed byte-stride subobjects of word roots (v193a)

Mixed-stride scalar coordinate repair in expr.c. 476 candidate links,
952 guest runs pass; three old controls reproduce the failure.
460 prior assemblies, 72 G3 objects and 20 archives unchanged.
Natural nested AC0/derived reachability remains open.
See GCC-PDP6-PACKED-MIXED-STRIDE-20261205-V193A.MD.

## Task G5a3d5k combined packed word/byte strides (v194)

Unchanged v193a compiler: 32 additional exact links, 64 guest
executions PASS. Combined dynamic strides and narrower fields
qualified in bounded scope. Mixed-stride pair fields and natural
nested AC0/derived reachability remain open. See GCC-PDP6-PACKED-MIXED-GRID-20261205-V194.MD.

## Task G5a3d5l mixed-stride D-format pair fields (v195b)

DFmode mixed-stride repair in expr.c. 540 candidate links,
1080 guest runs pass; three old controls reproduce the failure.
508 prior assemblies, 72 G3 objects and 20 archives unchanged.
Independent physical word oracle passes. Other pair modes and
natural nested AC0/derived reachability remain open. See GCC-PDP6-PACKED-MIXED-PAIR-20261206-V195B.MD.

## Task G5a3d5m volatile and memory-home D-format pairs (v196a)

Volatile and memory-home DFmode access repaired in expr.c.
572 candidate links, 1144 guest runs pass; six old controls
reproduce two failures. 540 prior assemblies, 72 G3 objects and
20 archives unchanged. Volatile raw-word and final RTL checks
pass. Other pair modes, repeated shared-word accesses and natural
nested AC0/derived reachability remain open. See GCC-PDP6-PACKED-VOLATILE-PAIR-20261206-V196A.MD.

## Task G5 emitted forms and ordinary indexed word price join (v209)

The v197-v208 packed access, SCmode, RH18 and emitted-form
checkpoints are detailed in the individual TOOLCHAIN reports and
GCC TODO. Unchanged v205a: v208 recorded 2149 forms in 924 natural
configurations and all 263 runtime members. v209 assigns bounded
word/EA formulas to all 745 context-address forms; 22790 isolated
intervals/results pass, two reproducible runs. 886 family and 32
relocation forms remain, plus out-of-fixture policy and remaining
source families. G2/G5-G7 remain open. See
GCC-PDP6-ADDRESS-PRICE-20261206-V209.MD.

## Task G5 control instruction price join (v210)

Unchanged v205a: all 614 v208 control forms assigned bounded
word/EA and jump formulas, 83618 isolated intervals/result/PC
checks pass, including 96 JFCL flag probes and 74 historical
branch rechecks. Two reproducible runs; four negative controls.
304 contextual forms remain, plus out-of-fixture policy and
remaining source families. G2/G5-G7 remain open. See
GCC-PDP6-CONTROL-PRICE-20261206-V210.MD.

## Task G5 shift instruction price join (v211)

Unchanged v205a: all 138 emitted shift forms assigned the existing
count/EA model. 73208 isolated intervals/result/flag/PC checks pass,
24576 historical samples revalidated, two reproducible runs.
Concurrent native DAS changes do not alter host code generation;
stripped host binaries match. Native requalification remains open.
166 contextual forms remain, plus out-of-fixture policy and missing
source families. G2/G5-G7 open. See
GCC-PDP6-SHIFT-PRICE-20261206-V211.MD.

## Task G5 byte instruction price join (v212a)

Unchanged v205a: all 70 emitted byte forms assigned bounded
byte/EA formulas with actual inner unit-index carry. Initial fixed
calibration extrapolation failed 26580 timing checks; v212a passes
145758 intervals/result/PC checks, revalidates 266400 historical
samples/400 components, and repeats byte-identically. Existing GCC
cost tables unchanged. 96 contextual forms remain, plus out-of-fixture
policy and missing source families. G2/G5-G7 open. See
GCC-PDP6-BYTE-PRICE-20261206-V212A.MD.

## Task G5 multiply/divide price join (v213)

Unchanged v205a: all 45 emitted multiply/divide forms assigned
bounded Booth/non-restoring division and EA models. 28030 new
intervals/result/PC checks, 16344 historical and 5376 additional
wide samples replay exactly; two identical executions. 51 contextual
forms remain, plus out-of-fixture policy and missing source families.
G2/G5-G7 open. See GCC-PDP6-MULDIV-PRICE-20261206-V213.MD.

## Task G5 BLT price join (v214)

Unchanged v205a: all ten emitted BLT forms assigned the existing
EA/transfer schedule. 22408 isolated probes, 649189 word transfers,
5442 historical transfer and 16128 callee-save timing rows exact;
two byte-identical executions. 41 contextual forms remain, plus
out-of-fixture policy and missing source families. G2/G5-G7 open.
See GCC-PDP6-BLT-PRICE-20261206-V214.MD.

## Task G5 stack price join (v215)

Retained v205a: all nine emitted stack forms assigned bounded
transfer/EA model. 21180 isolated probes, including full executive
PUSHJ saved return word and 1765 PDL overflow cases; 5442 historical
rows revalidated, two identical final runs. All 886 context-family
forms joined; 32 unlinked relocation forms remain. Current DAS
stage-partition sources not rebound; old copies verify exact retained
hashes. Out-of-fixture policy, other source families and G2/G5-G7
remain open. See GCC-PDP6-STACK-PRICE-20261206-V215.MD.

## Task G5 relocation price join (v216)

Retained v205a: all 32 ordinary relocation forms assigned conditional
word timing; 611 sites, 336 retained G4 link configurations, 5004
resolved instruction instances exact; 51570 isolated probes pass.
All 1663 v208 contextual forms assigned bounded formulas. Current DAS
sources remain unqualified; consolidated evidence, explicit policies,
native floating and other source families, G2/G5-G7 remain open.
See GCC-PDP6-RELOCATION-PRICE-20261206-V216.MD.

## Task G5 consolidated emitted price ledger (v217)

Retained v205a: all 2149 v208 forms individually bound to evidence
and bounded/outside-domain policies. 464786 isolated rows, eight
regenerated exact vector hashes, five negative controls, two identical
final reports. No exact price extrapolation or source-completion claim.
Current DAS requalification, native floating, remaining source families,
policy applicability and G2/G5-G7 remain open. See
GCC-PDP6-PRICE-LEDGER-20261206-V217.MD.

## Task G5 current host DAS requalification (v218)

Current DAS V3 source qualified in finite host compiler-facing domain.
1133 exact object reassemblies, 932 exact traces, 72 current GCC
old/new object pairs, four driver profiles, 16/16 fast groups. Repair
stale native WORD36 mock section context; both old/new pass. DAS2
unchanged, private v218 prefix. Native overlay acceptance separate.
Native floating, other source families, policy applicability, G2/G5-G7
remain open. See GCC-PDP6-DAS-HOST-REQUALIFICATION-20261206-V218.MD.

## Task G5 floating evidence rebind (v219)

Retained F77 156 TUs/78 paired links exact; 48 F115 current programs,
96 fresh guest passes. 126 image/map replays, 426 root objects, v116
16 traces/384 checks exact. 678 supplemental forms, 103 new exact
joins pending (20 FP, 83 other); union 2252. RAM/speed regression
in F115 requires investigation, O0 frame increase already at v196a.
No compiler changes or full sweep. G2/G5-G7 open; native DAS separate.
See GCC-PDP6-FLOATING-REBIND-20261206-V219.MD.

## Task G5 split-pair frame repair (v220b)

v140 MEM/MEM split pair spills fixed using two SI pseudos, preserving
metadata and read-before-write. Frame 22->12; all F115 observed stack
occupancies equal F119. 924 recompiles, 844 exact/80 changed, 160 new
changed guests; 392 focused v220b and 392 experimental guest passes.
All F77 assemblies and F120 hook outcomes exact. Four O2 +1 TEXT,
eight O0 F115 +13 vs F119 remain. Runtime/G3, provenance/transaction,
synthetic and current form rebind pending; retained v218 DAS, V4
source drift open. See GCC-PDP6-FRAME-REPAIR-20261206-V220B.MD.

## Task G5 runtime and host rebind (v221)

20 rebuilt archives/263 member instances, 72 G3 objects and six
generated tables exact. V4 host DAS and DAS2 requalified; later
native descriptor fix host-neutral. 263 runtime traces, 201 G3
objects, 924 natural and 126 floating image/map replays exact.
2253 current forms, 2141 retained bounded policies, 112 pending.
Synthetic/observer rebind, remaining source/policy joins, G2/G5-G7
open; native DAS separate. No production install. See
GCC-PDP6-RUNTIME-REBIND-20261206-V221.MD.
