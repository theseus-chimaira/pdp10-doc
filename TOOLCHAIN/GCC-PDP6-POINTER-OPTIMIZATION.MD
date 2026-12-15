# GCC PDP-6 pointer optimization

Preserve full pointer representation, address wrapping and selector semantics. RAM and execution improvements must not remove necessary corrections. The historical experiments below distinguish accepted changes from private candidates.

Historical record commands, symbols and evidence paths remain unchanged except for documentation cross-references. Current naming policy is in [GCC-CLEANUP.MD](GCC-CLEANUP.MD).

## Pointer clamps

Historical record: GCC PDP-6 pointer, shift and clamp coverage v321.

Complete the outstanding bounded dynamic root tests on
unchanged private v301. Codes363/418/420/613-616. Four
base/PDP-6 native71/raw72 profiles, 312 accepted printer
cases and 144 intentional peephole guard rejections, no
length deviations. Constant ADJBP counts +/-2,7,19; canonical
local pointers of sizes 1/6/7/8/9/16/18/36, first and last
positions, address zero/interior/last; tied/disjoint register
and direct memory. Correct initial oracle for raw positive
IBP rollover: carry can propagate from Y into index bits,
unlike the backwards emulation's Y-only adjustment. No
out-of-object C pointer semantics claim. Shift fusion tested
with nonoverflowing signed inputs. Four late clamp peepholes
exercise the real generated peephole() matcher, verify
rewritten instruction chain, extract actual operands and print
the result. AC0 and limits outside -1..1 correctly reject.
156 positive and 14 negative groups pass on both models:
340 successful outcomes and 5112 positive vector/model checks.
Delete 2715 obsolete first-attempt files. One manual test
registered; 36 existing ownership issues.

Manifest PDP6-GCC-POINTER-CLAMPS-20261208-V321.json.
SHA256 63fe753cfc203659a172eaeec3c511f8235f9301bb67116f5f71406364a108c4.

Reconcile original 121 dynamic IDs, 38 prior bounded
observations and 83 v313-v321 obligations, with no omission
or duplicate. 115 bounded PASS, four confirmed failing
roots (100/101/147/390), two direct mismatches requiring
metadata-domain/reachability investigation (56/57).
Zero outstanding roots without a bounded test or failure
reproduction. This does not imply full dynamic-context
qualification. The original source ledger also contains 387
other obligations (semantic and lowering), plus independent
instruction forms/cost and deployment gates. Do not equate
bounded dynamic coverage with complete v300 or Phase G.

Dynamic ledger manifest:
PDP6-GCC-DYNAMIC-COVERAGE-LEDGER-20261208-V321.json.
SHA256 65563b6c3da5b82c5fc46288952a6e911a5a4ea8ccbe65140d99a98f0ce299d1.

User's requested 53-root test-first milestone is reached.
Next combined target repair, investigate metadata candidates,
reconcile measured conservative lengths and resolve all
36 ownership issues across 18 scripts. Rebuild a private
candidate and revalidate affected contexts. No target repair,
installation, commit or KA10 work in this block.
source_complete=false, deployment_ready=false.

## In place typed pointer residual merge

Historical record: PDP-6 GCC Phase G private pointer-size experiment v352.

2026-12-08. Optimize the typed residual IBP merge in a private copy
of the backend. Replace the intermediate sum and final move with
an in-place ADD and restoration of the carrier's complete left half.
Preserve the zero-Y carrier and original pointer wrap correction.
Relink against the retained v322 objects, not a full fresh GCC build.

Eight candidate heap and stdio archives save 160 TEXT words relative
to the corrected v322 baseline, unchanged DATA/BSS. Per ABI: heap
-3, stdio v1/v2 -15 each, stdio v3 -47. Older installed archives
remain smaller; this is not justification for unsafe pointer wrap.

Full v142b: 116856 candidate synthetic checks, ten expected old
mismatches, 72 ordinary C cells with 144 model runs. All pass.
All 102 optional caller pairs independently linked with corrected
v322 and private v352 archives and executed on both models: 408
PASS runs. Resident words 262592 -> 259870 (-2722), AAP instruction
steps 16160508 -> 15925568 (-234940); 90 images shrink and 90 have
fewer steps, no increase in either measure. This is aggregate over
the test corpus, not the footprint of one program or elapsed time.

Verify 2180 output artifact hashes, oracle source and tool identities,
HALT and zero result markers. SIMH's HALT is recorded in its log,
not the AAP-specific report field. Consolidation corrected that
format assumption and a Python import path; neither was a target
failure. No source merge or installed changes. Full clean build and
broader current evidence rebind remain prerequisites to acceptance.

Manifest PDP6-GCC-PHASE-G-POINTER-SIZE-20261208-V352.json.
SHA256 1e6863ac24f1e421baf37f2611d7ff1b416caec615fa8883b7340156a96eb454.
Evidence HOME/tmp/gcc-phase-g-pointer-size-v352.kZLVhD3k.

## Dynamic word sum destination selection

Historical record: PDP-6 GCC Phase G private pointer-size experiment v353.

2026-12-08. Extend v352 by choosing the dynamic word sum as the
result and restoring the original pointer's full left half. A separate
sum pseudo preserves the source when it overlaps the requested result.
Commutative ADD allocation may reuse a dead displacement AC. Preserve
18-bit wrapping, selector and I/X bits; do not remove the correction.
Relink the private compiler against retained v322 build objects.

Per ABI corrected v322 -> v353 TEXT words: heap 301 -> 295;
stdio v1 962 -> 944; v2 996 -> 978; v3 1972 -> 1916. Total 196
words saved across eight archives, 36 more than v352. DATA/BSS
unchanged. All 116856 candidate synthetic checks and ten expected old
mismatches, 72 C cells/144 model runs, 102 optional caller pairs/408
model runs pass. Aggregate resident words decrease by 3212 and AAP
steps by 316186 relative to corrected v322. 90 images shrink and 90
have fewer steps; no individual word or step regression versus either
v322 or v352. Aggregate figures are not one application's footprint
or elapsed execution time. All 2180 output artifact hashes verified.

Both local test processes exited. Prefer v353 for clean rebuild and
broader qualification. No source merge, live installation change,
new classification or full Phase G acceptance. Older installed
archives remain smaller; 482 aggregate TEXT words of the original
size regression remain. No target defect observed.

Manifest PDP6-GCC-PHASE-G-POINTER-SIZE-20261208-V353.json.
SHA256 8f4f0f01a912c1a85eb70ee0d18b2cf42e345f209ca0c76c5625d1d4063cd35d.
Evidence HOME/tmp/gcc-phase-g-pointer-size-v353.1cg6Bb9V.

## Phase g constant pointer

Historical record: PDP-6 GCC Phase G symbolic constant pointer experiment v357.

2026-12-08. Four v354 O2 stack-pointer-insert images grew by two
words each. For variable local byte-pointer word displacement from a
symbolic pointer constant, use the known encoded LH with existing
HRLI rather than retain a second literal pointer register. Restrict
to the nonextended symbolic local byte-pointer domain. Retain the
ordinary corrected wrap algorithm for other operands. This experiment
requires the existing right-half-only symbolic relocation invariant;
broader relocation-context qualification remains open.

| Optimization | Resident delta per ABI/architecture vs v354 |
|---|---:|
| O0 | 0 |
| O1 | -4 |
| O2 | -2 |
| Os | -4 |

All sixteen v60t profile pairs pass independent linking and both
PDP-6 models (64 model executions). Aggregate -40 resident words,
-160 AAP steps, no increase in this matrix. The four O2 regressions
relative to v348 are eliminated. Verify 224 source/assembly/object/
image/map/log artifact checks. Private backend relinked against
retained build objects; not a new clean compiler build. No source
merge or installation. Further affected-corpus, symbolic relocation,
runtime and cost checks are prerequisites to acceptance. No new
machine pattern or classification.

Manifest PDP6-GCC-PHASE-G-CONSTANT-POINTER-20261208-V357.json.
SHA256 39837b0706dc46bd27aaa4be11058aaeb7cbe07d217ed8e97a94a3d7c5983ed9.
Evidence HOME/tmp/gcc-phase-g-constant-pointer-v357.0EJBb5u0.

## Phase g pointer selection

Historical record: PDP-6 GCC Phase G cost-aware local pointer selection v359/v360.

2026-12-08. Restrict symbolic immediate LH restoration to optimized
code and valid canonical local P/S encoding with zero I/X. At O0,
retain the memory-capable existing expansion; HLLM can update a
spilled result without the extra load/store required by HRLI.
This is cost-based expansion selection, not a semantic exception.
Do not infer arbitrary encoded pointer metadata from the C type.

All 924 natural assemblies and root objects exactly match qualified
references: 236 O0 cells match v354; 688 optimized cells match v358.
All 1848 ordinary model outcomes retained; all 96 ordered-request
images and maps match v355 exactly. 14 rebuilt archives match v354.
6468 artifact checks. Aggregate -598 resident words and -72116 AAP
steps vs v354, no individual size or step increase vs v354. These
counts are corpus aggregates, not elapsed execution time. Prior
v354 step regressions against installed compiler remain a separate
cost review. The four original size regressions are eliminated in
this natural corpus. No new guest execution is needed for exact
identity. v360 covers the two additional keys and all three exact
words with 253 bounded independent result/timing intervals and an
identical repeat. Three negative controls reject. Classification
unchanged. Private candidate relink, not final clean build, no
source merge or installation. Affected other contexts, final clean
build, deployment and G6/G7 acceptance remain open.

Manifest PDP6-GCC-PHASE-G-POINTER-SELECTION-20261208-V360.json.
SHA256 0cf0c1b69599c60e23374669164f2f36763bb1fa445722f3c1062ad0eeb4f950.
Evidence HOME/tmp/gcc-phase-g-constant-pointer-v359.KRQjkpt1;
HOME/tmp/gcc-phase-g-pointer-price-v360.peqG80s7.

## Phase h bytepointer production

Historical record: PDP-6 GCC Phase H: local bytepointer production V638.

2026-12-09. V618 proves a local pointer selector in a bounded
straight-line RTL scan; the carrier is omitted only when residual IBP
cannot carry out of Y. Unknown definitions and control boundaries
fail closed. The symbolic word-coordinate ADD installs P/S once.
V624 additionally removes the countdown when slots == 2: the prior
zero test establishes exactly one IBP. Unknown selectors still use
the established carry-protection path. Changes restricted to Type 166
size mode. No new optimization flag or workaround.

### Production qualification

V629 clean full build. All 11 generated machine-description files and
all runtime files are exact to installed V611. V632: 1024/1024 H
objects identical to qualified V624/unchanged V611 levels. V633:
462/462 extra G objects exact to V630 (450 assembly, 12 object exact).
The two changed short16 objects vs V618 pass four AAP/SIMH runs V635.
V634 directly checks 4094 RTL cases on the actual production cc1.
V637 replaces only cc1; original prefix-specific host tools retained.
16 post-install objects exact; installed freestanding audit passes.
Source commit 097b44f149dfd1c20ecce61d12b43f592e16434d. Not pushed.

### Matrix results vs installed V611

152 Os images smaller, 104 exact, 148 faster, four slower. Sum of
resident differences across the 256 repeated profiles is -4822 words;
not a saving for a single program. V624 adds 356 words of savings
across 24 profiles over V618, all 24 faster. Stack peaks unchanged
in 248, four lower, four higher. In frame-slots-v176a, saving AC16
adds one stack word (21->22) in check_uh/check_sh, while resident size
falls 72 words and time falls 95728080 ticks vs V611. Accepted as
an explicit size-mode trade-off, not hidden as zero stack regression.

Volatile-grid-v188: -30 resident words, +154320 logical ticks
(0.018%), unchanged 158432 steps, all opcode execution counts and
memory request totals. Per-opcode timing difference: ADD +120510,
MOVE +32670, MOVEM -4320, BLT +3300, SUB +3220, POPJ -1040,
PUSHJ -20. Exact microarchitectural contribution remains open;
AAP models operand-dependent carry and memory-bank occupancy.
Retain the size-mode gain under the RAM-first priority; revisit
speed and stack effects rather than inventing a tolerance.

| Criterion | Strict win | Equal | Deficit |
| --- | ---: | ---: | ---: |
| O1 vs O0 time | 256 | 0 | 0 |
| O2 vs other levels time | 92 | 12 | 152 |
| Os vs other levels resident words | 190 | 32 | 34 |

O2 objects unchanged; additional rank deficits arise because Os is
faster. Phase H remains open.

### Weak and equal-size cases

V636 tracks 140 cells in 36 families (previously 152/39): 32 ties
(12 exact object, 20 distinct object), 50 small wins vs best other
level, 104 unchanged vs V611, 28 small improvements vs V611.
Categories overlap. Small means <=5 words OR <=1 percent solely
for investigation. No tie approved as trivial.
V624 improves dynamic-scalar-member by 12, halfword-member-array by
5 additional words and stack-pointer-insert by 3. V627 changes the
HI ASHIFT cost to two words but produces all 256 objects exact to
V624; rejected as ineffective. V631 tests 7 flag configurations on
39 weak primary families (273 successful links, no guest acceptance).
Expensive optimizations remove two words in narrow-register-truncation
but worsen four families; with force-mem three families regress.
No common tested policy is adopted. Next isolate the early Combine
simplification of narrow shifts and classify equal-sized objects.

Manifest PDP6-GCC-PHASE-H-BYTEPOINTER-PRODUCTION-20261209-V638.json
SHA256 a01d6463248fb627156850f2b58aae14a61abc71d0bee9887093f94f5e2c8bea.

## Phase h pointer fullset

Historical record: PDP-6 GCC Phase H: full pointer halfword SET V765.

2026-12-09. V754 expresses restored pointer left half as a full RTL SET
of (old & RIGHT_HALF) | (carrier & LEFT_HALF). The new pattern emits
one HLL, retaining the old address and restored P/S/I/X. Existing CSE
can now identify repeated pointer computations. No global policy change;
Type166 optimized modes only, O0 and other targets unchanged.

| packed-record-byte-position PDP6 ABI71 | V752 words | V754 words | Saved ticks |
| --- | ---: | ---: | ---: |
| O1 | 874 | 869 | 96151 |
| O2 | 854 | 849 | 97176 |
| Os | 838 | 833 | 97736 |

V754 1012 exact and 12 reused independently qualified passes, all
smaller/faster, -60 summed words, stack unchanged, no regressions.
V755 332 exact assemblies and 130 object identical. V756 existing
selector proof 4094/4094; V757 and V762 32 guest passes each on V740.
V758 clean build runtime byte-identical and all 11 generated files
candidate-exact (8 changed vs V752). V760 1024 H and V761 462 G exact
objects. V763 installed cc1 only, 16 postinstall exact and freestanding
selector PASS. Commit 468901dc5c0394bb6fe90146816f39b81da12dc9, not pushed.

V753 refreshed inventory for V752; V759 for V754. Both 814 matched
labels, 682 GCC shorter, 22 ties, 110 KCC shorter. change O1 now 125
instructions vs previous 130 and KCC83. Textual triage only. KCC remains
unchanged: all 80 comparable O1 cases faster in GCC. KCC smaller 14,
lower stack19. H ranks unchanged O1 256/0/0, O2 92/12/152,
Os 198/32/26. 32 ties and 54 small wins open. No new isolated physical
rollover guest test or non-PDP6 qualification. Continue physical
byte coordinates and partial byte masks. Phase H open.

Manifest PDP6-GCC-PHASE-H-POINTER-FULLSET-20261209-V765.json
SHA256 362e2384406d1c04e2020b7dd9f20241e2e6b547e7c6af92054d1e085485b164.
