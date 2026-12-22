# P10PERF source and timing model organization

The p10perf analyzer reads measured or nominal timing reports.
Keep the distinction between PDP-6 pulse timing, KA10/KI10 nominal
manual-based estimates, KLH10 diagnostic-class estimates, and the
KS10 RTL execution model. Different model hashes and timing domains
are not interchangeable.

## Compiler timing evidence gate

SIMH SHOW TIME deltas screen large archives but do not qualify compiler
execution-speed regressions or improvements. Use the existing p10perf
model and compare operation on matched successful semantic workloads;
require complete pricing, matching model identity and ABI/runtime,
and fixed companion inputs. Retain linked resident and independently
observed peak stack evidence for RAM acceptance. Unpriced or unmeasured
results remain unverified. This evidence gate does not impose a new
cross-level timing rank or relax absolute per-profile acceptance checks.

The December 20 archive investigation measured 28 selected pairs using
PDP-6 AAP logical ticks or KA10 PCjs nominal ns. Of these, 13 SIMH
slowdowns reversed under the instruction-cost model. Comparisons used
the archived linked images and original HALT/readback oracles. A separate
fresh c99 long-long pair on each target confirmed that Os's division
helper selection can increase linked resident size despite reducing the
caller object. Always account for linked runtime, not only object length.

### Native wide division size-cost correction (December 20)

The GCC native71 DImode signed division expander advertised an insn
that always failed in that ABI. The generic power-of-two expansion
then treated it as a cheap direct operation at Os, falling back to
libgcc instead of the legal bias/shift sequence. Restrict divdi3 to
its supported raw72 ABI and price native71 signed DIV/MOD at Os as
seven caller instructions (six argument/result copies plus PUSHJ,
matching the existing wide-divide timing model). Shared helper text
is not charged once per call; assess first-reference cost after link.

The original c99-long-long test now has 579 resident words at Os
(previously 737, O2 remains 581); PDP-6 AAP logical cost is 298669
(previously 531230, O2 303349), peak AC17 depth 2 (previously 9).
KA10 PCjs nominal cost is 114640 ns (previously 190870, O2 116000).
The linked helper family disappears. The caller grows from 45 to 53
words, illustrating why caller-only size is not resident RAM.

Isolated candidate qualification: 94 matched helper-user cells on
PDP-6 and KA10, 5 changed (all the original regression across CPU
profiles), 89 unchanged assembly. One matched KA10 timeout passed
on both sides with a longer budget; its timing includes unpriced
operations and is not qualified. The new signed-wide-power2 fixture
and original fixture passed 16/16 native71 semantic cells; raw72
fixture passed all four PDP-6 optimization profiles, and focused
codegen passed 32/32 cells. The existing codegen Policy now also checks
that optimized native71 power-of-two quotients do not import division
helpers: baseline failed all five Os profiles, candidate passed all
15 O1/O2/Os profiles. No full compiler sweep or installation is implied. Evidence: pdp10-testkit/workdir/optimization-report/runtime-helper-fix.

### Late native halfword selector proof (December 20)

The local Type 166 HImode store dispatcher has large inline logical
S=1 fallback bodies even when the pointer is actually native. A late
store-only consumer reuses the known-selector construction proof after
CSE and reload. It accepts known complete register definitions across
label-free conditional fallthrough and calls preserving the tracked
allocated AC; it stops at all labels, unknown/partial definitions,
clobbers and setjmp. The original memory operand and source bits are
retained in the existing nativehi_store pattern. This adds no live AC,
stack word or target access; logical and ambiguous pointers retain the
original dispatcher and optimized stream.

Fresh same-runtime native71 base PDP-6 measurements, against the
private wide-division candidate:

| Fixture | Level | Resident words before / after | AAP ticks before / after | Peak stack |
| --- | --- | ---: | ---: | ---: |
| runtime-stackvar-scalar-deref | O1 | 4392 / 4140 | 21590583 / 21538263 | 14 / 14 |
| runtime-stackvar-scalar-deref | O2 | 4324 / 4072 | 21786507 / 21737909 | 17 / 17 |
| runtime-stackvar-scalar-deref | Os | 3892 / 3778 | 21724871 / 21667661 | 18 / 18 |
| runtime-stack-byte-halfword-stores | O1 | 3753 / 3585 | 24817598 / 24779158 | 16 / 16 |
| runtime-stack-byte-halfword-stores | Os | 3330 / 3254 | 24929241 / 24894881 | 16 / 16 |

KA10 base has the same five resident word improvements; its PCjs
profiles include unpriced work and do not supply qualified speed or
peak-stack comparisons. The largest O2 deficit is reduced but not
eliminated; its new Os comparison remains 3778 versus 4072 words.
Further unknown-pointer dispatch optimization requires independent
proof and qualification; do not make genuine S=1 stores slower or
remove required volatile selector reads.

The combined candidate also repairs the POINT radix defect documented
in WEAK-SYMBOLS.MD. Of 231 matched semantic cells, 215 linked images
are identical, ten smaller (five on each CPU), and six formerly
failing dynamic-member-address cells now pass. All 216 PDP-6 dispatch
users and all 15 focused KA10 cells pass. All five changed PDP-6
optimization cells improve measured cost with no stack increase.
The existing codegen Policy rejects all nine baseline fallthrough
store profiles and accepts all nine candidate profiles. Full sweep
and production installation remain open. Evidence: pdp10-testkit/
workdir/optimization-report/native-selector-fix.

### Constant halfword stream preparation (December 20)

A late, bounded straight-line reaching-definition proof recognizes
complete HI/SI register constants after reload. It preserves the
original store operand and native DPB, and never crosses a call,
jump, label, basic-block boundary, inline assembly or partial
definition. Native-selector proof runs first. For unknown or logical
S=1 pointers the speed template prepares one scratch value per run
of identical bits rather than rotating it for each deposit. For Os,
a uniform zero or one stream uses a six-word countdown with the
source bit in its low bit. All variants retain the exact ordered
one DPB and fifteen IDPB operations and the same two saved words;
the original source AC is unchanged. The Os template replaces ten
instruction words and a sentinel literal. Length attributes account
for the exact template word counts. Nonuniform Os and variable
source stores are unchanged.

Same-runtime candidate compared with the private native-selector
and POINT-radix correction, across 222 PDP-6 AAP semantic cells:
151 identical linked images, 71 smaller, 2237 aggregate resident
words saved (O1 1129, O2 1026, Os 82), no RAM or peak stack increase.
Of the changed cells, 38 have lower ticks, three unchanged, and 30
higher ticks, by at most 0.0327%. Every higher-tick pair has identical
executed opcode counts, memory access counts and nominal memory service
cost; the changed instruction sequence is not executed in these pairs.
The measured timing differences remain reported as layout-associated
cost variation, not suppressed or treated as a general speed tolerance.
The existing AAP variable-carry model accounts for address-dependent
arithmetic cost. No new timing acceptance threshold was introduced.

Dedicated native/packed volatile constant-store fixture (base PDP-6,
same matched workload, including crossing fields and neighbours):

| Level | Resident words before / after | AAP ticks before / after | Peak stack |
| --- | ---: | ---: | ---: |
| O1 | 1682 / 1620 | 61961339 / 60774691 | 31 / 31 |
| O2 | 1551 / 1489 | 58635474 / 57447666 | 10 / 10 |
| Os | 1361 / 1349 | 74192990 / 70316130 | 9 / 9 |

Both PDP-6 families pass the focused semantic fixture. Independent
SIMH test passes all 12 PDP-6 and KA10 profiles. Existing codegen
Policy forbids ROT and requires DPB/IDPB for the uniform stream;
all nine applicable base/native local Type 166 profiles pass, whereas
the previous compiler failed all nine. Native KA10 non-Type-166
code generation is not subject to that mnemonic requirement.
KA10 PCjs: 180/180 matched successful semantic cells, 141 identical
images, 39 smaller (1444 aggregate resident words saved); its timing
and peak-stack coverage does not qualify changed pairs.

The base PDP-6 stackvar-scalar-deref benchmark is now O2 3986, Os
3774 resident words, versus the original 4324 and 3892. Of 74
matched O2/Os pairs in this sample, the sole previous size-rank
inversion remains kcc-byteptr-negative-live-v66e (2219 versus 2125
resident words, base profile). The excess is 94 instructions in main,
including repeated selector/coordinate construction across calls.
The uniform store optimization does not repair that distinct defect.
Full-suite qualification and production installation remain open.
Evidence: pdp10-testkit/workdir/optimization-report/native-selector-fix
(constant-store-final-comparisons.tsv and constant-store-ka-audit).

### Repeated native9 selector profitability across calls (December 20)

The size PRE profitability filter previously rejected every fully
redundant calculation spanning more than one call, irrespective of
the instruction count eliminated. A complete symbolic native9
selector costs five or six instructions; its result is pure and can
be retained by PRE's existing reaching-definition and availability
analysis. Account for a replacement MOVE, two spill/reload words
per crossed call, two saved-AC words, and a four-word safety margin.
Limit the exception to at least eight deleted instances of
UNSPEC_SYMBOLIC_NATIVE9_SCRATCH; all other expressions, partial
redundancies and short-chain restrictions are unchanged.

A three-deletion experiment shrank two additional fixtures but
raised peak stack in null-pointer-join. A four-deletion guard
eliminated those changes, but a dedicated six-call mutable-byte
fixture still saved 22 resident words while raising its stack from
five to six. The eight-deletion guard retains the long-chain
improvement and leaves the new short-chain fixture identical to
baseline. No stack-policy relaxation was applied. A separate
attempt to rewrite negative byte-pointer offsets during initial
expansion emitted identical code: the required definitions were
in distinct deferred RTL sequences. It was reverted rather than
retained as dead optimization code.

| Profile, kcc-byteptr-negative-live-v66e | Resident words | AAP ticks | Peak stack |
| --- | ---: | ---: | ---: |
| PDP-6 base/native Os, previous | 2219 | 100882923 | 13 |
| PDP-6 base/native Os, new | 2155 | 96516933 | 13 |
| PDP-6 base O2 | 2125 | 94024304 | 18 |
| PDP-6 native O2 | 2228 | 101282785 | 19 |

The base Os excess of 94 words is now 30 (68.1% removed).
The remaining duplicated calculations concern different adjusted
indices and repeated byte loads, rather than the shared selector.
They need a separate local equivalence or availability proof.

All 157 matched PDP-6 selector-user cells passed; 155 linked
images were identical, two smaller and faster with identical peak
stack. On KA10, 125/127 matched cells pass; 124 images identical,
one smaller (base Os), and two unchanged memcpy-2 PCjs timeouts
remain unqualified. The stricter candidate recompiled all 284
archived cells with byte-identical assembly, including timeout
cases, so the existing measured comparisons apply. KA10 timing
and peak-stack coverage remain incomplete. The new mutable-byte
fixture passes all six PDP-6 AAP profiles and 12 independent SIMH
profiles, with unchanged size, time and stack at Os. Existing
codegen Policy uses a bound on native selector-table reads in the
original long-chain fixture: baseline fails, candidate passes
all three applicable Os profiles. Evidence: pdp10-testkit/workdir/
optimization-report/pointer-pre-fix. No full sweep or production
installation is implied.

### Reuse of locally adjusted native9 coordinates (December 20)

Before GCSE, the already computed typed negative byte-pointer
adjustments and separately built symbolic selectors can represent
the same physical pointer. Prove the origin from the exact
native9 scratch selector, the same unchanged index, symbol and
selector table, and the complete copy/HRRI/zero-Y carrier/IBP/
ADD/left-half merge sequence. Four byte slots per 18-bit word
address form a 20-bit ring, so the coordinate is accumulated
modulo 2^20. Restrict reuse to a bounded call-free basic block,
complete SI pseudos, and an unchanged reaching value. Do not
reuse byte loads or add pseudos, scratch registers or memory
accesses. This proof replaces a redundant selector by a register
copy and lets ordinary DCE remove the dead index calculation.

| PDP-6 base/native Os, kcc-byteptr-negative-live-v66e | Resident words | AAP ticks | Peak stack |
| --- | ---: | ---: | ---: |
| Original | 2219 | 100882923 | 13 |
| Qualified cross-call PRE | 2155 | 96516933 | 13 |
| Local adjusted-coordinate reuse | 2113 | 93734085 | 13 |
| Unchanged base O2 | 2125 | 94024304 | 18 |
| Unchanged native O2 | 2228 | 101282785 | 19 |

The 94-word base Os excess has been eliminated: Os is now 12
resident words smaller than base O2 and 115 smaller than native
O2. The latest candidate saves 42 words and 2782848 logical ticks
per affected PDP-6 profile, with unchanged peak stack. The cost
model records 168 fewer MOVE, 84 fewer HLL, 84 fewer ASH,
84 fewer ANDI and 84 fewer MOVEI intervals; net 504 fewer
instruction intervals, including layout-dependent timing effects.
The reference is the same AAP V3 instruction-cost model and
runtime archive as the prior qualified candidate.

Across all 284 matched selector-user cells, 281 assemblies were
byte-identical and three changed. PDP-6 AAP passes 157/157;
155 images and measurements unchanged, two smaller and faster
with unchanged peak stack. KA10 PCjs passes 125/127, 124 unchanged
and one 42 words smaller. Two unchanged memcpy-2 timeouts remain;
a third transient memcmp timeout passed the isolated retry.
KA10 timing and high-water stack are not qualified. The existing
mutable-byte semantic regression passes all six AAP and 12 SIMH
profiles, with identical Os cost. The strengthened codegen
Policy bounds the table reads at nine instead of 16: previous
candidate fails all three applicable profiles and new candidate
passes all three. No existing same-profile regression gate was
relaxed.

Cross-profile audit caveat: at the time of this measurement,
audit-optimization-quality-v3 applied a nonincreasing RAM rule
from Os to O2, the wrong direction for size optimization. The
December 20 policy correction compares O2 to Os for size metrics
and keeps Os to O2 for execution cost. Historical cross-profile
verdicts are not the same-profile before/after qualification;
the latter is recorded in adjusted-same-profile.tsv. The O2 speed lead is also no longer
present in this particular case, an independent O2 optimization
opportunity. Full sweep and production installation remain open.
Evidence: pdp10-testkit/workdir/optimization-report/pointer-pre-fix
(adjusted-measured-audit, adjusted-corpus-audit,
adjusted-same-profile.tsv, adjusted-mutable-audit and
adjusted-policy).

### Native PDP-6 O2 selector and recurrence pressure (December 20)

Native speed-mode destructive native9 selectors obscure pure repeated
expressions from GCSE. Expose eligible selectors with a private scratch
index before PRE, using the existing native9 profitability threshold:
more than eight distinct call-separated occurrences and no more than
2*(count-1)-3 intervening calls. Repeated occurrences within the same
call-separated region do not justify promotion. Extend the local
adjusted-coordinate proof to the destructive form in speed mode only.
A wider candidate reduced the six-call mutable-byte fixture's resident
size but increased its stack from seven to eight words; it was rejected.

Loop strength reduction can also retain the original BIV while building
independent unit-stride biased GIVs, exceeding the actual allocatable
call-preserved accumulator set. In native PDP-6 speed mode, reject
low-benefit independent multiplier-one constant-bias recurrences in
call-containing loops with a retained single-update +/-1 BIV when the
whole eligible class exceeds that set. Preserve more profitable or
combined GIVs. This removes six spilled recurrence updates in the
long fixture, not a general restriction on strength reduction.

Same-runtime, same-profile AAP V3 instruction-cost measurements for
kcc-byteptr-negative-live-v66e:

| PDP-6 profile | Resident words before / after | Ticks before / after | Peak stack before / after |
| --- | ---: | ---: | ---: |
| Base O2 | 2125 / 2113 | 94024304 / 93432290 | 18 / 13 |
| Native O2 | 2228 / 2115 | 101282785 / 93455184 | 19 / 13 |
| Base/native Os (previously qualified) | 2113 / 2113 | 93734085 / 93734085 | 13 / 13 |

Native O2 is 7.73% faster and 5.07% smaller than its predecessor;
its 13-word peak stack matches Os. Native Os is two resident words
smaller than O2, while base is equal. The two O2 profiles now beat Os
on modeled execution cost. KA10 base O2 also shrinks 2125 to 2113;
KA10 native O2 is unchanged. No qualified KA10 timing or stack data.

The measured candidate passed all 12 AAP, four PCjs and 24 SIMH
focused semantic cells. All eight matched O2 measurements pass the
same-profile comparisons; the short mutable-byte fixture is unchanged.
The strengthened existing codegen Policy checks at most nine selector
reads and forbids stack-resident AOS in the focused fixture; all six
cells pass. An earlier candidate fails one native O2 cell. Final
source-only sweep: 4131/4131 PDP-6 O2 cells compile (two parallel-run
timeouts passed an isolated retry). Of 2043 matched base assemblies,
2041 are identical; only the long semantic and focused codegen
fixtures change. All 2087 matched strict-candidate native assemblies
are identical, and the newly enabled native codegen cell compiles.
All 284 previously qualified Os selector assemblies are identical.
These are compile-only coverage, not a full execution sweep.

Evidence: pdp10-testkit/workdir/optimization-report/pointer-pre-fix
(native-o2-final-audit, native-o2-final-same-profile.tsv,
native-o2-policy-final, o2-full-final-sources-v1,
os-selector-final-sources-v1). Qualification uses the private
compiler build; production installation and full runtime sweep
remain open. The cross-profile auditor's RAM direction is unchanged.

### Floor-divmod pair liveness in size mode (December 20)

The compact 6/7/8-bit byte-pointer floor-divmod pattern previously
used the low SI subreg of its output DI pair as a tied input.
For eight sequential loops in gcc-sparse-static-v60z, life analysis
treated all eight individually defined pairs as partly live at
function entry. It inserted eight zero DI initializations before
__main; global allocation then spilled five pairs and saved six
extra ACs across calls, increasing the main frame from two to
18 words. Disabling GCSE, loop optimization or regmove did not
eliminate the defect.

Use the original scalar dividend as the independent SI operand,
as in pdp10_sdivmodsi4_const, and keep both SI outputs in the
architectural pair. The emitter handles input overlap with either
output AC, and reports the exact six- or seven-instruction length
after reload. The same signed DIV and negative-remainder correction
are retained. No speculative arithmetic or alternative semantics.

| PDP-6 Os fixture/profile | Resident words before / after | AAP ticks before / after | Peak stack before / after |
| --- | ---: | ---: | ---: |
| Sparse static, both base/native | 2332 / 2269 | 185705960 / 167278856 | 20 / 4 |
| Pointer arithmetic 2, both base/native | 829 / 800 | 101828101 / 82878078 | 13 / 5 |
| Runtime array subword, base | 3440 / 3435 | 44245859 / 43962308 | 19 / 19 |
| Runtime byte-pointer diff, base | 5222 / 5209 | 55577669 / 54533833 | 23 / 23 |

Sparse static now saves 63 resident words, 18427104 modeled
ticks and 16 peak stack words (80%); its Os image is 26 words
smaller than base O2 and 40 smaller than native O2. All eight
matched PDP-6 AAP semantic cells pass; six improve and two are
unchanged. All eight SIMH cells and eight KA10 PCjs cells pass;
four KA10 base images shrink and four cells are unchanged (no
qualified KA10 timing or stack). The full matched 4128-cell PDP-6
Os source sweep compiles on both builds, including two isolated
retries per build: 4102 assemblies identical, 26 changed. All
36 affected PDP-6/KA10 codegen Policy cells pass. The new
gcc-floor-divmod-pair-liveness fixture reuses the sparse-static
semantic source and rejects an excessive main frame; the old
compiler fails three of three, the corrected build passes three
of three. Focused O2 measurements are unchanged. No gate was
relaxed and no cross-profile auditor direction changed.

Evidence: pdp10-testkit/workdir/optimization-report/pointer-pre-fix
(floor-divmod-focus-audit, floor-divmod-measure-before-audit,
floor-divmod-measure-after-audit, floor-divmod-ka-before-audit,
floor-divmod-ka-after-audit, floor-divmod-source-comparison.tsv,
floor-divmod-policy, floor-divmod-liveness-verify-before and
floor-divmod-liveness-verify-after). Qualified private compiler
build, not production-installed; full runtime sweep remains open.

## Stack word alignment and same-record byte offsets

The GCC combine pass previously converted SP/FP/AP alignment from bits
into the compiler's nine-bit storage units, then used that value as a
numerical address alignment. PDP-10 stack/frame/argument registers hold
word addresses; a 36-bit aligned object does not imply zero low address
bits. A proposed legacy varargs cursor optimization exposed the defect:
the combine pass changed the local address mask 0777777 to 0777776,
losing the low bit of an odd word address. Correct the conversion after
PUSH_ROUNDING, rather than disabling mask simplification. The isolated
alignment correction improves 52 of 198 measured variadic cells without
increasing resident words, logical ticks or peak stack in that corpus.

A full source comparison exposed three additional -O2 alignment-test
regressions (+3 words, +17432 ticks each). They came from unnecessary
runtime subtraction of two native byte pointers to the same record.
Extend the existing front-end component-address decomposition to accept
an address of a declared record or union as offset zero, restricting the
new case to coordinate-preserving conversions and exact nine-bit field
offsets. The constant difference is now folded before RTL expansion;
no assumptions about the numerical value of a stack address are needed.
The original component-to-component behavior is unchanged.

Same-profile PDP-6 AAP V3 measurements, using identical model, schema,
runtime digest and verified oracle for all 216 matched cells, against
the previous floor-divmod-qualified compiler:

| Metric | Improved | Unchanged | Increased |
| --- | ---: | ---: | ---: |
| Resident words | 70 | 146 | 0 |
| Logical ticks | 70 | 146 | 0 |
| Peak stack words | 6 | 210 | 0 |

| Example, GCC base -O2 | Resident words before / after | Logical ticks before / after | Peak stack before / after |
| --- | ---: | ---: | ---: |
| base_alignas | 563 / 530 | 240900 / 71790 | 4 / 2 |
| gnu-aligned-layout | 688 / 594 | 967746 / 412720 | unchanged |

The 8,265-cell PDP-6 source-only sweep completed without failures.
8,259 cells have matching prior source artifacts, six are new; 70
matched assembly artifacts changed, and all 70 were covered by the
216-cell paired runtime measurement. All 306 KA10 PCjs semantic cells
passed. The focused SIMH alignment/cursor suite passed 92 cells; the
new component-offset semantic test passed 44 cells. The new
semantic-regression/gcc-stack-word-alignment fixture catches the
incorrect low-bit mask in both affected PDP-6 -Os profiles of the
experimental cursor candidate (2 failures of 4), and passes all four
with the corrected combine pass. The separate component-offset test
also checks that two evaluations of a side-effecting address function
are preserved. The existing codegen Policy now requires the constant
member-offset function to use only MOVEI and POPJ; ten selected PDP-6
and KA10 -O2/-Os cells fail without the fold and pass with it.

The biased-cursor and direct-field-extraction experiments are not
accepted. Although they reduce RAM in many legacy varargs cases, each
still increases logical ticks in some same-profile cells; the combined
biased/extraction experiment also increases resident RAM in four cells.
No optimization gate has been relaxed. The older cross-profile audit
RAM direction is unchanged. The qualified cc1 is private, not installed
into the production prefix. Artifacts remain in testkit
workdir/optimization-report/pointer-pre-fix (component-fold-measure-
[ floor-divmod / component-address ]-audit, component-fold-same-profile.tsv,
component-fold-changed-sources.tsv, component-offset-all-policy-
[ alignment-only / component-address ], and related regression runs).

## Private va_copy provenance

The front-end local stack-only va_list proof now follows direct
__builtin_va_copy edges between private automatic cursors. It walks the
whole connected group before assigning the stack-only flag to any
member. An incoming list, legacy register-phase start, assignment,
escaped address, unknown use or variable-sized va_arg still prevents
this proof. References and pointer wrappers on the copy destination
must retain the address of the exact local va_list; source conversions
must preserve its type. In particular equal RTL modes alone are not
a proof of equivalent native pointer encodings. Copy cycles and
reinitialization after va_end are handled by a deduplicated work list.
No external calling convention or va_list representation changes.

The 8,273-cell PDP-6 source-only sweep passed. 8,265 cells match the
prior sweep; only the four base/native -O2/-Os c99-stdarg cells changed
assembly. All four were measured, as part of the 216-cell matched
PDP-6 AAP V3 corpus: four resident and tick improvements, 212 unchanged,
zero increases, all peak stack measurements unchanged. All 306 KA10
PCjs semantic cells passed. Same-profile example (both base and native):

| Test and profile | Resident words before / after | Logical ticks before / after | Peak stack before / after |
| --- | ---: | ---: | ---: |
| c99-stdarg -O2 | 568 / 548 | 245714 / 191698 | 4 / 4 |
| c99-stdarg -Os | 586 / 548 | 245714 / 191698 | 4 / 4 |
| gcc-va-copy-private -O2 | 706 / 657 | 918401 / 790061 | 12 / 12 |
| gcc-va-copy-private -Os | 725 / 664 | 901583 / 792833 | 12 / 12 |

The new semantic fixture checks a three-list copy cycle and an ANSI
callee that copies an incoming tagged legacy cursor through two local
lists. All 44 SIMH cells and four paired PDP-6 AAP measurements pass.
The existing codegen Policy rejects legacy tag dispatch or helper calls
in the straight-line private copy function (10/10 baseline policy
failures, 10/10 corrected passes). No performance gate was relaxed.
The separate variable-sized proof experiment reduced BSS-inclusive
resident size but increased measured stack high-water; it is not part
of the qualified change. The qualified cc1 is private, not installed.
Artifacts: testkit workdir/optimization-report/pointer-pre-fix
(va-copy-proof-audit, va-copy-proof-changed-sources.tsv,
va-copy-private-test, va-copy-private-policy-* and
va-copy-private-measure-*-audit).

## Fixed stack argument exhausting the legacy register window

A fixed stack-passed argument of at least four target words consumes
the complete legacy argument register window, whether the incoming
va_list is tagged or already points into the stack. Normalize the
tagged cursor to its actual stack position and subtract the argument
size once. The existing distance-field decoding is shared with the
general register/stack path; the redundant remaining-slot extraction
and impossible partial-window branch are not emitted. Smaller or
variable-sized arguments retain their existing handling. No ABI or
va_list representation change.

Same-profile PDP-6 AAP V3 measurements for gcc-va-window-exhaustion
(base and native, matching model, runtime and named semantic oracle):

| Profile | Resident words before / after | Logical ticks before / after | Peak stack before / after |
| --- | ---: | ---: | ---: |
| -O2 | 1051 / 1026 | 13686824 / 13185888 | 34 / 34 |
| -Os | 1073 / 1045 | 13956972 / 13392422 | 34 / 34 |

All 220 previous varargs/component cells have unchanged resident
words, logical ticks and peak stack. The new fixture tests four- and
five-word aggregate arguments at each register-window boundary,
including exhausted cursors, by-address consumers, copies, and
subsequent scalar/wide arguments. All 44 SIMH cells and four paired
PDP-6 AAP cells pass. The existing codegen Policy forbids decoding
the remaining register count in the two fixed-aggregate consumers:
10/10 baseline failures, 10/10 candidate passes.

KA10 PCjs: all six semantic profiles pass in both builds. GCC base
-O2/-Os resident extents are 1051/1073 to 1026/1045, native and PDP-10
profiles are 1055/1081 to 1030/1049. These are size measurements,
not KA10 timing or peak-stack qualification. In the complete PDP-6
-O2/-Os source-only selection 8289/8289 cells compile; all 8273
matched previous assembly artifacts are byte-identical. The other
16 cells register the two new semantic/codegen fixture pairs.
No regression gate was relaxed. The compiler candidate is not
installed. Artifacts: testkit workdir/optimization-report/pointer-pre-fix
(va-exhaustion-audit, va-exhaustion-changed-sources.tsv,
va-window-*-audit, va-window-policy-*, va-window-all-targets,
va-exhaustion-sources-sources-v1).

## Largest historical RAM-growth cases: refreshed PDP-6 audit

Select the 30 largest distinct available GCC source tests by absolute
historical linked-word growth, with the corrected O2-to-Os size
direction. The PDP-6 registered base/native selection yields 200
semantic cells across O0/O1/O2/Os. With the qualified private
va_copy compiler all 200 pass, and the 200 cross-level comparisons
have complete AAP V3 stack/model evidence. The corrected auditor
reports 53 resident-size, 51 object-size, 47 tick and 49 stack
violations; the sample is intentionally biased toward large
historical growth and is not the full corpus. The most serious
remaining confirmed linked-size and timing case is
gcc-pdp6-typed-residual-cse-v1554: native -O1 to -O2 resident 875
to 1017 words (+142), ticks 8980868 to 10377851 (+15.6%).
The constant-origin functions retain runtime byte-pointer adjustment
and equality tests at O2, while O1 folds them to direct symbolic
byte loads. This observation identifies the next investigation,
not a new qualified repair. Evidence: current-largest-ram-audit.

## Invariant typed byte-pointer residuals at higher optimization levels

The pre-CSE invariant-folding proof was restricted to -O1, and its
unique-SET requirement rejected literal pseudo-register self-assignments
left by the higher-level sibling-call pass. Enable the proof at every
optimized level. Ignore only exact register self-assignments without
REG_INC; reject all other additional value-changing definitions,
clobbers and updates. The constant definition still has to dominate
the residual note on the intact initial CFG. No global CSE or ABI
change is introduced.

Same-profile PDP-6 native AAP V3, gcc-pdp6-typed-residual-cse-v1554:

| Profile | Resident words before / after | Logical ticks before / after |
| --- | ---: | ---: |
| -O1 | 875 / 875 | 8980868 / 8980868 |
| -O2 | 1017 / 872 | 10377851 / 8846052 |
| -Os | 999 / 863 | 10319858 / 8920894 |

All 200 refreshed large-growth cells pass. Six profile cells improve
resident RAM and ticks; two also reduce peak stack. With the same
auditor and matching runtime/oracle/model identities, resident
violations fall from 53 to 50, tick violations from 47 to 43 and stack
violations from 49 to 48. Eight existing metric violations close and
none are introduced (149 to 141 excluding duplicate object-size
diagnostics; 95 to 94 distinct comparison pairs). This selected
historical large-growth sample is not a full current corpus count.

The complete PDP-6 base/native O1/O2/Os source-only selection passes
12422/12422 cells. Of 12452 assembly files (including companions),
12432 are byte-identical to the previous source selection after
retrying one baseline compile timeout; 20 changed cells correspond
to six source tests. All 27 registered semantic cells of these sources
pass both builds with 18 resident/tick improvements and six stack
improvements, no measured regressions, and matching comparison
identities. The other changed source is a codegen fixture; both
changed cells pass its existing checks. All 33 supported optimized
profiles of the typed residual semantic fixture pass SIMH across
PDP-6, KA10, KI10 and KS10. The new existing-Policy codegen fixture
gcc-constant-byte-pointer-residual forbids IBP/ADJBP in the four
constant-origin functions; 14/16 baseline failures and 16/16
candidate passes. Some non-base PDP-10 O2 and native KI10 profiles
still emit runtime adjustment; those are not claimed fixed.

Source 1da38de7 and testkit d9aa8535 are pushed. On Charybdis the
exact qualified cc1 was published into PDP10_PREFIX using the
existing staged installer; its SHA256 is
445be7168c91be2016a0ab465d2322e2545ce0f49488dcfcc93d1cde83fdbf24.
All 837 tracked gcc source blobs match the committed source, the
driver/specs and all other compared installed library/target files
match the qualified prefix. The post-install AAP sweep passes
39/39 cells with identical model, oracle, size, tick and stack
measurements in all 31 overlapping private qualification cells.
This is not a full runtime sweep or a deployment to another host.

Artifacts: testkit workdir/optimization-report/pointer-pre-fix
(residual-identity-largest-audit, residual-identity-sources-sources-v1,
residual-identity-before-o1-sources-v1, residual-identity-before-o1-retry-sources-v1,
residual-identity-changed-*-audit, residual-identity-semantics-all,
residual-identity-policy-*, residual-identity-charp-codegen,
installed-residual-aap-audit).

## Private byte-deposit extension at size optimization

The existing late PDP-6 deposit fold removes a private register copy
and QI zero extension when the only remaining use is a physical
deposit of at most nine bits, with a matching REG_DEAD and no address
alias. The fold was invoked only in the speed-oriented O2 loop.
Reuse precisely the same proven fold in the Os loop; do not broaden
its legality conditions or change the memory transaction. DPB consumes
only the deposited low bits, so both omitted instructions are wasted.
See P10PERF-GCC-PDP6-COST.MD for the measured deposit instruction costs.

PDP-6 AAP V3, GNU packed-by-value, both base/native Os profiles:

| Metric | Before | After |
| --- | ---: | ---: |
| Resident words | 1078 | 1006 |
| Logical ticks | 6755452 | 6417212 |
| Peak AC17 stack words | 33 | 33 |

O2 remains at 1026 resident words and 6475844 ticks. The four
packed constructors no longer repeatedly clear the upper bits;
mk20 shrinks from 92 to 54 emitted instructions.

Full PDP-6 base/native Os source-only selection 4146/4146 passes.
Of 4135 matched assembly artifacts, 4121 are byte-identical and
14 changed; two added artifacts are the previous residual codegen
fixture. The 14 changed cells represent eight sources. All 12
registered semantic cells pass on both builds with smaller resident
size and lower logical ticks, unchanged peak stack and matched
oracle/runtime/model identity. The two changed codegen cells pass.
The new existing-Policy fixture gcc-deposit-extension limits
repeated ANDI 0777 within mk20: baseline fails both Os cells and
passes both O2 controls; candidate passes all four.

In the 200-cell refreshed large-growth sample, all semantics pass,
two Os cells improve and no same-profile metric worsens. The
cross-level failure count is still 141 (48 resident, 45 tick,
48 stack) across 94 distinct comparison pairs: two Os size
violations close, while two O2 speed comparisons now fail because
Os improved below O2. Do not describe the latter as slower O2
code generation. No full-current-corpus count is implied.

Source 2e728c8a, testkit fccb8b0d. The private candidate cc1 matches
all 837 committed GCC source blobs and was installed on Charybdis
using the staged installer, SHA256
dc767e231b11b7eb6c8e60228b943ea2c84a34e9835b8d3647f2c971be71fdac.
All 12 affected live Os cells pass and exactly reproduce the
private model, oracle, runtime and metric results. Prior cc1 saved
for recovery. Other hosts and runtime libraries remain unchanged.

Artifacts: testkit workdir/optimization-report/pointer-pre-fix
(deposit-extension-largest-audit, deposit-extension-sources-sources-v1,
deposit-extension-changed-*-audit, deposit-extension-changed-codegen,
deposit-extension-policy-*, deposit-extension-installed-audit).

### Direct returning diagnostic call diamonds on PDP-6

At O2 the guessed hot-edge order outlined adjacent conditional
diagnostic calls, requiring a compensation JRST on the returning arm.
Prefer the original contiguous single-entry arm and exclusive
two-edge join only for a recognized register/zero direct conditional
jump on the PDP-6. Preserve measured branch profiles and the existing
shared diagnostic-chain behavior. The instruction cost ledger
(audit-gcc-pdp6-control-price-v210.py and the PDP-6 instruction
reference) prices JUMP alike for both outcomes; JRST is an extra
instruction. Compare-and-skip with JRST is deliberately excluded:
the broader experiment saved 52 words but increased ticks in all
three conversion programs. Correct the missing tm_p.h declaration
and build dependency for bb-reorder.c as part of this source change.

Matched native PDP-6 O2 AAP V3 conversion regression cells:

| Test | Resident before | Resident after | Ticks before | Ticks after |
| --- | ---: | ---: | ---: | ---: |
| pdp10-conversion-gnu71-fixstage | 2242 | 2197 | 7340911 | 7339866 |
| pdp10-conversion-gnu71-stages | 2242 | 2197 | 8175462 | 8175492 |
| pdp10-conversion-original-line | 2234 | 2189 | 26020661 | 26024081 |

All three have identical instruction-boundary interval counts, AC17
peak stack, fast/core access counts and nominal memory service time.
The small timing differences are real in the AAP model (at most
0.014 percent increase), not an additional executed instruction or
memory access. Accept this scoped size gain under the RAM-first
objective; do not claim a timing improvement for all three. No new
cross-level failure was introduced; the 200-cell historical sample
still has 141 resident/tick/stack metric failures across 94 pairs.
All 200 semantic cells passed with matched runtime, oracle and model.

Full PDP-6 base/native O2 source-only selection 4149/4149 succeeds.
Of 4136 matched assembly artifacts, 4133 are byte-identical; only
the above three changed. Four additional artifacts correspond to the
previous constant-byte-pointer and deposit-extension codegen fixtures.
The new guarded-returning-call regression passes 8/8 semantic cells
on both builds; each affected O2 profile saves three resident words
and 55625 logical ticks. Existing codegen Policy rejects both old O2
profiles and passes both new ones. No global gate relaxation.

Compiler source aae5a12c, testkit 9a7fe483. Candidate source was
checked against the 837 tracked GCC blobs; only the two committed
files differed from the previous HEAD. Installed Charybdis cc1 SHA256
ea34272d8e60f8c05dc0cd6e88ac07382530d42005f46cf64e12085d3b6619a3.
All five affected live O2 cells pass and exactly reproduce the
candidate model, oracle, runtime, timing, memory and stack metrics.
The installed O2-only audit has no cross-level partner, hence its
comparison verification is intentionally not claimed. Other hosts
and runtime libraries remain unchanged; full current runtime sweep
is still open.

Artifacts: testkit workdir/optimization-report/pointer-pre-fix
(layout-register-direct-largest-audit,
layout-register-direct-sources-sources-v1,
layout-register-direct-fixture-*-audit,
layout-register-direct-policy-*,
layout-register-direct-installed-measured-audit).

## Standalone assembly optimization ranking

For PDP-10 assembly skill work, first require correctness and the
specified ABI/CPU/side effects. Minimize actual linked RAM plus
simultaneously live stack and scratch; only at equal RAM rank matched
guest execution costs. A smaller routine may win this ranking despite
a timing regression; the existing compiler acceptance gates remain
unchanged. Report the regression rather than relaxing the gate.
Use "smallest tested" unless a lower bound or exhaustive search proves
minimality. See pdp10-testkit/refs/asm-minimal for the tested signed
power-of-two interval examples (2026-12-14): seven routine words
versus two five-word alternatives, equal extra stack, 75 inputs on
PDP-6 SIMH/AAP and KA10 SIMH. The TDZA variant wins equal-RAM
PDP-6 AAP timing (10770761 versus 11087040 full-driver logical
ticks). These model ticks do not establish physical-machine latency.

## Canonical commands and models

In daimos-tools, p10perf.py installs as p10perf. The active JS
adapter p10run-js.cjs loads p10perf-ka10.cjs or p10perf-ki10.cjs.
KA10 floating-point eligibility and costs are in
p10perf-ka10-float.cjs. These are the latest previously active
coverage models, not new timing rules.

The reference tables are in p10perf-reference/*.tsv and install
into share/daimos-tools/p10perf-reference. The PDP-6 detailed sample
reference is pdp6-instructions.tsv (`reference --machine pdp6
--dataset instructions`); it preserves explicit operand/configuration
and model identity, separate from the historical class table and the
runtime timing model. The separate pdp6-traps.tsv dataset (`reference
--machine pdp6 --dataset traps`) records bounded UUO dispatch samples,
including the vector instruction, not handler body time.
The pdp6-faults.tsv dataset (`reference --machine pdp6 --dataset faults`)
records bounded protection/NXM intervals through fixed PI6 entry.
The pdp6-pi.tsv dataset (`reference --machine pdp6 --dataset pi`)
records fixed software-request and JEN hold-release intervals.
The pdp6-pi-sequences.tsv dataset (`reference --machine pdp6 --dataset pi-sequences`)
records fixed nested and deferred interrupt sequences for all channel pairs.
The pdp6-pi-user.tsv dataset (`reference --machine pdp6 --dataset pi-user`)
records pending user PI, JENF return and resumed instruction intervals.
The pdp6-pi-devices.tsv dataset (`reference --machine pdp6 --dataset pi-devices`)
records fixed PTR/PTP ready-request and acknowledgment sequences.
The pdp6-pi-transfers.tsv dataset (`reference --machine pdp6 --dataset pi-transfers`)
records fixed single-byte PTR/PTP completion and interrupt sequences.
The pdp6-pi-block.tsv dataset (`reference --machine pdp6 --dataset pi-block`)
records fixed BLKI/BLKO PI vector sequences with and without count overflow.
The pdp6-io.tsv dataset (`reference --machine pdp6 --dataset io`)
records fixed ordinary executive I/O intervals for all eight functions and six EA forms.
The pdp6-io-traps.tsv dataset (`reference --machine pdp6 --dataset io-traps`)
records fixed unpermitted user I/O dispatch through the physical UUO vector.
The pdp6-io-user.tsv and pdp6-io-attached-traps.tsv datasets record
permitted user I/O and unpermitted I/O with actual attached devices.
The pdp6-pi-contention.tsv dataset records fixed competing PTR/PTP
request sequences for all 49 channel pairs.
See P10PERF-PDP6-INSTRUCTION-REFERENCE.MD for
scope and reproducibility. The current source
extractor p10perf-source.py installs as p10perf-source, including
the corrected cache-loop layout and byte-pointer listing decode.
p10perf-dskfa.py implements DSKFA loop construction and integer
correction rules; p10perf-ks10-seq.py replays observed DEC V117
and FPGA V130R1 sequencer inputs. These are not a physical timing
calibration or a substitute for guest execution.

The older narrow-domain JS models and intermediate RTL modules use
functional suffixes to keep distinct regression domains separate.
The obsolete cache-reversed and word-layout extractors and the
DEC-only sequencer have been removed from the current source tree.
Use the canonical corrected extraction and shared sequencer only.
Existing model schemas (including p10perf-dskfaa0-v3) and historical
source fingerprints are preserved. Files named by function do not
imply equivalent model hashes. Report comparisons still require
matching model identity and an explicitly matched workload.

See P10PERF-KS10-RTL-BATCH.MD for the canonical RTL build and the
separate experimental abort-admission model. Historical qualification
documents retain their original revision labels and evidence.

Detailed nominal timing and compiler price qualification:

- [KA10 dynamic timing](P10PERF-KA10-DYNAMIC.MD)
- [KI10 dynamic timing](P10PERF-KI10-DYNAMIC.MD)
- [GCC PDP-6 execution costs](P10PERF-GCC-PDP6-COST.MD)

The KA10/KI10, combined native-form and reference tests are registered
under unversioned names; see P10PERF-KA10-KI10-INTEGRATION.MD,
P10PERF-PROCESSOR-REFERENCES.MD and P10PERF-KL10-REFERENCES.MD.

The canonical PDP-6 profiling roots are aggregate, calibration, arithmetic
and stack; the KL10 reference observer is kl10-class-observer. See
P10PERF-PDP6.MD and P10PERF-KL10-REFERENCE-PROFILE.MD. The shared
backend fixture runner is test-p10run-backends.py.

## Contiguous terminal fan-in on PDP-6

GCC baa64dd3 preserves isolated contiguous terminal fan-in chains at
O2, avoiding compensation JRST instructions. Testkit fd2ffedc adds
semantic and codegen Policy coverage. The candidate passed 554 semantic
replay cells and 1844 codegen cells (two initial 20-second timeouts
passed on sequential retry without changing limits). Resident words
improved in 331 cells and never increased; ticks improved in 329,
with four slowdowns (at most 1.81 percent), each saving one word.
Stack was unchanged in 548 cells and unverified in six. The RAM-first
priority favors these tradeoffs. There were 230 timing and 87 resident
violations closed, with 12 newly exposed Os size violations because O2
became smaller. Net improvement: 305, excluding duplicate object size.
This is a scoped replay, not a fresh full-corpus audit. Other JRST
causes remain open. The qualified cc1 was installed on Charybdis and
all four installed semantic/codegen fixture cells passed. Other hosts
were not updated.

## Single-word skip diamonds on PDP-6

GCC b0ebcc2a preserves a contiguous single-entry, one-word arm when
its comparison has the target's skip format and a two-word long
branch form. The arm and its join have verified ordinary CFG edges;
recognition, declared instruction lengths and skip attributes are
checked after reload. Measured branch probabilities are not overridden.
The existing direct diagnostic-call diamond shares the CFG check.
A multiword arm, sibling or noreturn call is not a single skip slot.

On DevSpace2 the semantic compile scan used the testkit's normal
compiler helper and compared all 2313 active PDP-6 GCC O2 cells against
baa64dd3; 25 cells in 13 sources changed, with no compile failures.
The existing AAP runner replayed 75 O1/O2/Os cells before and after;
all passed, and all 75 baseline metric, oracle, runtime and model
records matched the previous full-audit/terminal-fan-in overlay.
Testkit c7d863eb adds a recursive returning-call regression and a
fixture exercising both paths of call and arithmetic arms, including
a multiword control. The two codegen fixtures failed on baa64dd3
and passed on b0ebcc2a in both compiler families. The candidate passed
1850 codegen Policy cells and 81 semantic cells, including the six
additional directed cells. No installed compiler was replaced.

All 25 changed cells reduced resident and object size (72 words summed
across independent cells); 18 improved ticks, three were equal and
four increased by 40 or 60 ticks (at most 0.034 percent), each saving
one or two words. Main stack peaks were unchanged. There were 2768
fewer executed JRST intervals, removing 11584312 JRST ticks across
these independent replays. In nestfunc-4.c each O2 family shrank from
4135 to 4133 resident words and 66053365 to 61362765 total ticks;
JRST intervals fell from 999 to 1. The 998 eliminated direct JRSTs
cost 4141700 ticks, exactly 998 times the 4150-tick direct JRST sample
in PDP6-PRICE-CONTROL-20261203-V1.tsv. The remaining O2 versus Os
speed difference in this case is a separate ADD/copy defect.

Existing Policy closed 15 resident and 16 timing violations and
exposed two new Os resident violations because O2 became smaller.
The net reduction is 29, not counting duplicate object-size metrics.
The verified overlay of the 9235-cell original archive now has 628
resident, 1045 timing and 694 peak-stack violations (2367 total, down
334 from the original 2701); the previously unverified comparisons
remain unverified. These are scoped measurements, not a new whole
corpus execution. All sources were published on pdp6-skip-diamond;
main branches and the live RTL sweep prefix remain unchanged.

## Direct register-pair arguments on PDP-6

GCC a98d9581 avoids speculative precomputation of a single nonvolatile
DImode memory argument into a separate pseudo pair outside loops.
On the PDP-6, two word MOVE instructions can load the ABI argument ACs
directly. Partial pseudo definitions may survive reload as additional
moves, spills and larger save frames. Multiple arguments, volatile
loads, loops and small-register-class constraints retain the generic
precomputation logic; expensive optimization remains enabled.

Testkit 8eb37677 uses the existing codegen Policy to detect the
redundant transfers before ashl1; both baseline fixtures fail and
both candidate fixtures pass. DevSpace2 compared all 2315 GCC O2
semantic cells against b0ebcc2a, finding four changed cells in four
sources, with no compile failures. All 12 O1/O2/Os semantic cells
pass in each prefix and all 5522 candidate codegen cells pass.
The baseline measurement, runtime, oracle and model records for all
12 cells match the prior archive overlay.

The O2 resident/peak stack/tick measurements are:

| Test | Resident words | Peak stack words | Ticks |
| --- | ---: | ---: | ---: |
| runtime-reduce-dimode-shift-positive | 831 -> 798 | 29 -> 19 | 2982465 -> 2677936 |
| runtime-reduce-movdi-call-abi | 718 -> 715 | 26 -> 25 | 1776228 -> 1741922 |
| runtime-reduce-movdi-counter-storage | 633 -> 627 | 7 -> 5 | 920631 -> 873911 |
| runtime-reduce-struct-assign-small | 704 -> 702 | 22 -> 22 | 1612123 -> 1603863 |

O1 and Os measurements are unchanged. Existing Policy closes one
peak-stack violation; the affected scope retains 18 violations when
counting duplicate object-size checks. The verified 9235-cell archive
overlay now has 628 resident, 1045 timing and 693 peak-stack violations
(2366 total, excluding duplicate object size). This is a scoped
replay, not a fresh full sweep. GCC and testkit are published on
pdp6-pair-argument; the live RTL sweep prefix is unchanged.

## Direct indexed floating arguments on PDP-6

GCC ba9c1e75 avoids a speculative DFmode argument pair copy for a
nonvolatile indexed memory argument whose address does not overlap
hard argument ACs. The ABI pair is loaded directly. Other modes,
volatile or side-effecting expressions and small register classes
retain the generic handling.

Against a98d9581, all 6940 O1/O2/Os semantic compile comparisons
completed; eight cells in four sources changed. Both prefixes passed
all 24 semantic replays, and the candidate passed all 5526 codegen
Policy cells (testkit 46f0fa27). All 24 baseline measurement, runtime,
oracle and timing-model records match the original archive overlay.
All eight changed cells reduce resident words and ticks; none increases
peak stack. In gcc-math-finite-v1, PDP-6 O2 resident words fall from
2335 to 2301, peak stack from 61 to 49 and ticks from 1212114615 to
1208683190. Existing Policy closes one peak-stack violation; the
verified 9235-cell archive overlay has 628 resident, 1045 timing and
692 stack violations (2365 total excluding duplicate object size).
Published on pdp6-fp-argument; installed tools are unchanged.

## Dead ADD result copies on PDP-6

Independently of the floating argument change, GCC 5ba2882f folds
ADD A,B followed by MOVE B,A into ADD B,A when A dies. The exact
hard-register and destination-marker checks preserve ABI, arithmetic
and flags. Testkit 07360776 uses existing codegen Policy. Against
a98d9581, all 6940 compile comparisons completed (102 changed);
183 semantic cells in each prefix and all 5526 candidate codegen
cells passed. In 99 cells both resident size and timing improve;
no cell regresses in resident size, execution ticks or peak stack.
The sum across independent replays is 110 fewer resident words and
6022997 fewer ticks. All 177 archived baseline records match the
prior overlay; six cells are a new skip-diamond fixture outside it.

Policy closes 16 timing and two resident violations, while exposing
two new Os resident violations in byte_stack_frame_call_more.c
because O2 shrinks to 703 words while Os remains 704. Duplicate
object-size entries are excluded. The ADD branch alone has a net
14 fewer violations (628 resident, 1029 timing, 693 stack, 2352
combined). The floating argument and ADD changed-source sets are
separate. Integrated GCC 09d80743 and testkit 88ad9770 on
pdp6-fp-add completed 6940 compile comparisons (110 changed in 36
sources), 207 semantic replays per prefix and 5528 codegen checks.
All passed; the joint measurements match the disjoint independent
replays in every metric, runtime digest, model and oracle column.
The verified archive overlay has 628 resident, 1029 timing and 692
stack violations (2351 total excluding duplicate object size), down
350 from 2701. The new Os violations remain open and must not be
hidden by weakening Policy. No installation has taken place.

## PDP-6 PRE call-operand register pressure

Local regeneration of a cheap frame coordinate may avoid extending
its lifetime across calls into a saved accumulator. GCC 8f200eaa
(testkit 5f254b4b) restricts this profitability decision to local
argument construction without PRE edge insertion. The compile scan
completed 6940 cells (18 changed); all 54 affected-source semantic
replays per prefix and 5532 candidate codegen cells passed. Across
those independent semantic cells the candidate saves 40 resident
words, 18 peak-stack words and 410814 AAP model ticks, with no
individual metric increase.

GCC 89dff9e0 (testkit 30cadc6d) extends the same local argument policy
to repeated direct nonvolatile loads when each occurrence prepares a
local call argument. PRE edge insertion is again excluded. Of 4627
O2/Os compile comparisons, one changed. Six affected-source semantic
cells per prefix and 5533 candidate codegen cells passed, without
individual metric increase. In the changed PDP-6 O2 cell of
20020527-1.c resident words fall from 611 to 606, peak stack from 6
to 2, and AAP model ticks from 529198 to 528258.

These are scoped branch qualifications, not an installed compiler,
physical timing observation, full semantic sweep, or RTL sweep.
Published on GCC pdp6-loop-cost and testkit pdp6-fp-add. Existing
absolute Policy gates remain unchanged; cross-optimization ranks are
diagnostic. The per-cell sums are not a single program's RAM usage.

GCC 8271d1ba (testkit 8aedb079) retains local extraction of complete
P/S byte-pointer descriptors and word coordinates when PRE would
otherwise carry both parts of the same pointer in separate registers.
Position-only reuse in packed-pointer arithmetic remains eligible,
and no edge insertions are changed. The 4627-cell O2/Os compile scan
found three changes in two sources; all nine affected-source semantic
replays per prefix and 5535 candidate codegen cells passed. The new
frame policy fixture fails both old O2 profiles and passes both new
profiles. Measured AAP results, per changed cell:

| Test | Resident words | Peak stack words | AAP ticks |
| --- | ---: | ---: | ---: |
| Runtime byte-pointer difference (base) | 5343 -> 5329 | 24 -> 21 | 54727163 -> 54684485 |
| Exact32 pointer representations (base and PDP-6, each) | 1290 -> 1281 | 9 -> 7 | 7021760 -> 6965372 |

No individual resident, stack or timing increase versus the prior
qualified branch compiler was observed. The relative cross-option
quality audit still has seven failure entries (including duplicate
object/resident size reports), down from eight. These are not new
absolute performance regressions. The branch is published; full
cross-CPU, physical/RTL and installation qualification remain open.

GCC e9c160f6 (testkit 8078ba5c) retains local extraction of mixed
two-byte and four-byte array index decompositions when PRE would
otherwise carry both complete quotient/remainder pairs. Single-width
reuse and expressions requiring PRE edge insertion are unchanged.
The O2/Os compile scan covered 4627 cells (four changed in two
sources); all twelve affected-source semantic replays per prefix
and all 5537 candidate codegen cells passed. The added frame
policy fixture fails both old O2 profiles and passes both new
profiles.

| Test and profile | Resident words | Peak stack words | AAP ticks |
| --- | ---: | ---: | ---: |
| Native row stride, base and PDP-6 (each) | 1029 -> 1025 | 17 -> 16 | 2966993 -> 2866999 |
| Native narrow index, base | 1803 -> 1801 | 28 -> 25 | 56438881 -> 55911288 |
| Native narrow index, PDP-6 | 1800 -> 1798 | 26 -> 24 | 56101285 -> 55608710 |

No same-profile metric increase was observed. Relative cross-option
audit failure entries fell from seven to two, including duplicate
object/resident-size reports. Summed across independent changed
cells, savings are 12 resident words, seven peak-stack words and
1220156 model ticks; these are not an aggregate live RAM footprint.
The branch qualification is published; no installation, physical
timing, RTL or full cross-CPU semantic qualification is implied.

GCC dd0a41f2 (testkit 809451bd) avoids competing PRE carriers for
positive constant shifts of the same non-pointer user index on the
native PDP-6 speed model. Both expressions must have planned PRE
insertions and deletions, share an insertion edge, and the larger
scale must have greater static net reuse (deletions minus insertions).
The filter cancels both insertion and deletion plans together, leaving
local arithmetic available to subsequent induction optimization.
This is a profitability heuristic, not a dynamic cost or liveness
proof. Generic and size-oriented profiles retain their previous policy.

The 4627-cell O2/Os compilation scan found exactly two changed cells
in two sources, with no compilation issues. All 30 focused semantic
cells and all twelve affected-source semantic cells per prefix passed;
all 5538 candidate codegen cells passed under strict Policy. The new
native O2 frame fixture fails on the baseline and passes on the
candidate. The even_global and even_local static frames each shrink
by one word. AAP results against GCC e9c160f6:

| Test (native PDP-6 O2) | Resident words | Peak stack words | AAP ticks |
| --- | ---: | ---: | ---: |
| Packed coordinate | 2463 -> 2458 | 39 -> 39 | 1886621625 -> 1886588744 |
| Packed even field | 929 -> 925 | 18 -> 18 | 619304792 -> 619295838 |

No same-profile metric increase was observed. Across the two
independent changed cells, savings are nine resident words and
41835 model ticks, with unchanged peak stack. Relative cross-option
quality audit failure entries remain ten, with zero unverified and
12/12 stack coverage; these entries are not new same-profile
regressions. Existing Policy gates are unchanged. Both implementation
and fixture are published on their qualification branches. Compiler
host cost, full RTL and cross-CPU semantic qualification, production
merge and installation remain unqualified; AAP ticks are not physical
timing measurements.

GCC c479b20f (testkit 2bda6361) reduces PRE carrier pressure in
local equality comparisons, as exercised by the va_end pointer
side-effect regression. The speed-oriented filter retains cheap
fixed frame addresses at their uses when at least two distinct
addresses have fully redundant PRE deletions feeding local EQ/NE
branches. A direct nonvolatile frame load can also be retained if
its sole deleted occurrence feeds the same comparison as a qualifying
address. The bounded same-block consumer search permits temporary
copies and constant offsets, but not intervening calls or other
uses of the tracked temporary. Expressions requiring PRE edge
insertions, indirect loads and AP-relative coordinates are excluded.
Size-oriented optimization is unchanged. This is a profitability
heuristic rather than a proof of overlapping live ranges.

Against GCC dd0a41f2, the 4627-cell O2/Os compilation scan found
one changed native PDP-6 O2 cell and no compilation issues. All nine
focused semantic cells and all three affected-source replay cells
per prefix passed. All 5540 codegen cells passed strict Policy.
The frame comparison fixture fails on both baseline O2 codegen
profiles and passes on both candidate profiles. No Policy gate was
relaxed.

| Native PDP-6 O2 va_end regression | Baseline | Candidate |
| --- | ---: | ---: |
| Static function frame (words) | 10 | 6 |
| Resident words | 690 | 687 |
| Peak stack words | 14 | 10 |
| AAP ticks | 676253 | 640014 |

No same-profile metric regression was observed. The affected-source
cross-option audit retains three failure entries on both prefixes;
these are distinct from semantic failures or new regressions.
The separate va-arg-5 copy-propagation opportunity is not addressed
by this PRE change. Compiler host cost, full RTL and cross-CPU
semantic qualification, production merge and installation remain
unqualified. AAP ticks are model measurements, not physical timing.

GCC 8b0a3839 (testkit 72e181e4) preserves indexed frame offsets
for subsequent PDP-6 induction optimization. The partial PRE loop
filter recognizes SImode frame-pointer plus constant expressions
requiring edge insertion. Every deleted occurrence must immediately
feed a same-block indexed addition using a non-pointer user register
inside a loop. At least one affected block must also contain an
unoffset frame addition using the same index. Both PRE insertions
and deletions are cancelled, allowing later induction optimization
to share the indexed frame coordinate. This is a profitability
heuristic, not a proof of induction-pointer sharing. No additional
analysis storage is allocated; compiler host cost is unmeasured.

Against GCC c479b20f, the 4627-cell O2/Os compilation scan found
four changed cells across three sources, with no compilation issues.
All 15 focused semantic cells and all 12 affected-source replay
cells passed. All 5542 codegen cells passed strict Policy. The new
indexed-frame fixture fails both baseline O2 profiles and passes
both candidate profiles using existing Policy checks.

| Affected O2 test and profile | Resident words delta | Peak stack delta | AAP ticks delta |
| --- | ---: | ---: | ---: |
| runtime-insn-blt, base | -2 | 0 | -32840 |
| runtime-reduce-blt-word-copy, base | -11 | -2 | -270658 |
| 921013-1, base | -2 | 0 | -11022 |
| 921013-1, native | -2 | 0 | -11022 |

For the word-copy case, resident words fall from 666 to 655,
peak stack from 40 to 38, and ticks from 4733086 to 4462428
(5.72 percent). Eight replay cells are unchanged and no metric
regresses. The cross-option audit has five baseline and three
candidate failure entries, distinct from semantic failures;
stack coverage is 12/12 and unverified entries are zero.
No Policy gate was relaxed. Full RTL and cross-CPU semantic
qualification, production merge and installation remain outstanding.
AAP ticks are model measurements, not physical timing.

GCC ea6a5b18 (testkit 50348bf4) preserves PDP-6 cursor self-updates during
global copy propagation at O2 and Os on non-extended TARGET_166.
The profitability filter retains the user register in an adjacent
same-block SImode copy, nonzero constant addition and write-back
chain rather than substituting an available private pseudo.
This preserves the common cursor for subsequent optimization and
allocation. No additional analysis storage is allocated; host
compiler cost remains unmeasured. The rule is a local profitability
heuristic, not a general live-range analysis.

Against GCC 8b0a3839, all 171 focused semantic cells passed.
The 4627-cell O2/Os compilation scan found 28 changed cells across
eight sources without compilation issues. All 45 affected-source
semantic replay cells passed; resident words improved in 24 cells,
peak stack in 20, and AAP ticks in 28, with no regressions.
All 5546 codegen cells passed strict Policy. The cursor frame
fixture fails all four baseline O2/Os profiles and passes all four
candidate profiles using existing Policy checks.

For va-arg-5, both affected static frames shrink from nine to seven
words. Resident words fall from 701 to 695, peak stack from 20 to
18, and AAP ticks from 1551242 to 1485694 (4.23 percent), for both
base and native O2/Os profiles. No Policy gate was relaxed.
Full RTL and cross-CPU semantic qualification, production merge
and installation remain outstanding. AAP ticks are model
measurements, not physical timing.

PDP-6 PRE carrier lifetime reduction
-----------------------------------

The frame-address rule keeps fixed frame arguments local when all
available computations and all proposed deletions feed local calls.
MOVEI can supply the argument directly at the cost of a register copy.
The index rule keeps a quotient and remainder local when both have
the same PRE deletion blocks, at least two such blocks, and a single
recorded definition of the user index. The earlier mixed-width rule
still applies independently. Neither new rule permits edge insertion.
Both reuse existing PRE and register-set data without new tables.
These are profitability decisions. They do not prove liveness.
An unrestricted pair rule added three resident words and about four
percent more ticks to runtime-string-char9. The single-definition
guard preserved the baseline output there.

GCC c3c71638 and testkit b3e12fd8 qualify against GCC ea6a5b18. The PDP-6 O2/Os scan of
4627 cells found three frame changes and 16 additional index changes
across ten sources, all at O2. All 57 affected-source AAP profiles
passed on each of the baseline, frame-only and combined builds.
With matching profiles, 19 cells improved resident words and ticks,
nine improved peak stack, and none worsened in any of these metrics.
Cross-option audit findings dropped from 35 to 34 to 30, with zero
unverified cells. These findings remain separate from semantic results.

At base O2, runtime-reduce-blt-word-copy fell from 655 to 651 resident
words, 38 to 36 peak stack words and 4462428 to 4422538 AAP ticks.
For abi2_nested_calls_live_fields, both O2 profiles fell from 670 to
664 resident words, 11 to 9 peak stack words and 1368532 to 1266902
ticks. AAP ticks measure the emulator model, not physical hardware.

Strict codegen Policy passed 5546 frame-only cells and 5548 combined
cells including the repeated-index fixture. The latter rejected both
frame-only O2 profiles as expected. Full RTL and cross-CPU semantic
qualification, production merge and installation remain outstanding.

Additional affected-source qualification on DevSpace2 passed all 57
PDP-6 RTL semantic cells and all 267 SIMH semantic cells covering KA10,
KI10 and KS10 at O1, O2 and Os, with strict Policy and zero blocking
failures. These runs cover the ten changed sources, not a full RTL or
cross-CPU semantic sweep.

The qualified PRE series, the local BLT reload correction a53c30fa and
the narrow-field correction fe435941 have been integrated on GCC
master. Testkit main 2cb81896 contains the corresponding fixtures
and fixed-memory RTL qualification. This does not claim a new full
sweep. See GCC-NARROW-FIELD-INDEX.MD for the combined targeted
qualification and preserved manual-root Policy gate.
