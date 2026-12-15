# PDP-6 GCC Phase H control flow and allocation

The records cover loop counters, branch layout, liveness, CSE, PRE and register/stack allocation. Historical results bind to their measured profiles, not an unrestricted optimization policy.

Current campaign results: [O2](GCC-PDP6-O2-OPTIMIZATION.MD) and [Os](GCC-PDP6-OS-OPTIMIZATION.MD). The following original records retain their historical candidate identities, measurements, commands and scope.

## Doloop spill

Historical record: PDP-6 GCC Phase H: spilled doloop counter V918.

2026-12-10. V915 isolates the backend correctness fix discovered by
V912 loop analysis. The old register-only doloop_end cannot reload a
spilled counter across a taken branch (find_reloads ICE). Admit an
in-memory counter and emit SOSL followed by JRST; register SOJGE
unchanged. Length is one or two words respectively. No ABI/runtime
or benchmark source change.

V911 known-native halfword store: addressed-stack-parm O1 699->625
resident words versus KCC650; O2 698->624, Os647->624. Twelve changed
cells pass both models, but four new strict O2/Os ties. V912 recognizes
constant unsigned unit-stride loops after sign-bit bias; O2 620 words,
2147885 ticks versus 2867063. Full H: 820 exact, 178 fresh PASS,
20 reused PASS, six ICEs; four size, twelve time and sixteen stack
regressions among passing cells. V913 malformed SOSL operand printing
was corrected in V914. All20 targeted V914 cells pass both models,
including six former ICEs; the combined optimization still has
regressions and is not promoted. Preserve all trials for further work.

V915 clean isolated build; V916 1024 H exact, 450 G assembly exact
and12 G object-identical; all runtime archive hashes unchanged.
V917 installs only cc1; sixteen postinstall exact objects and existing
freestanding selector PASS. No separate forced-spill guest case on
isolated V915 or other CPU requalification. H ranks and KCC inventory
unchanged. Phase H remains open.

Commit b5f6f77947d5df4eff5e74a2a8af6ee484c16b95, not pushed.
cc1 SHA256 a0e77a02ea5d2daf16e1ad2c7b6772c7b30deb8d28c99a855042d1e3b44a06ae.
Manifest PDP6-GCC-PHASE-H-DOLOOP-SPILL-20261210-V918.json SHA256 62aa2f6ccc820a6604a46afa09cb74026a9a6cfa446403b43d48b9ca8cf08e13.

## Doloop spill regression

Historical record: PDP-6 GCC Phase H: independent doloop spill regression V924.

2026-12-10. Completes the independent forced-spill test left open by
V918. V919 derives a separate signed-counter fixture from the existing
packed-param-pair V196 test; original workloads and compiler flags are
unchanged. The signed counters trigger the old loop conversion without
requiring the experimental unsigned-loop analysis. Both 71/72 ABIs
and base/PDP6 targets, O0/O1/O2/Os, pass 32 AAP/SIMH guest runs. All
four O2 profiles emit SOSL on a stack slot followed by JRST. The
retained V910 cc1 fails all four O2 negative controls with the same
doloop_end find_reloads ICE. V920 registered SIMH 8/8 PASS.

Installed V918 cc1 and source remain unchanged. No new observer or
verification policy. The fixture is registered in COMPILER_MATRIX.tsv.

Manifest PDP6-GCC-PHASE-H-DOLOOP-PRESSURE-20261210-V924.json
SHA256 ce5a7be706465727a47f2af1a12df50780be14295eeb361334c8674b88cb8876. The same manifest records unpromoted V922/V923
optimization experiments separately from the completed regression.

## Bounded residual cse

Historical record: PDP-6 GCC Phase H: bounded base comparison and residual CSE V1272.

2026-12-10. V1263 retains one/three-step residual equivalences;
H1024 -164 words,-3346568 ticks,+4 stack,4 Os stack regressions.
V1264 retains two/three-step equivalences; all H1024 objects equal
V1258. Neither retained. V1268 builds on V1263 and V1258 lowpart
proof. If FULL is BASE plus positive constant D, BASE has a valid
explicit ZERO_EXTEND equivalence into at most B truncation bits,
0 < D <= 2^B-1, and B < SI width minus one, the upper-bit-zero
comparison on FULL is equivalent to BASE <= (2^B-1)-D. Inverse
for inequality. Sum fits positive signed SI. Use existing branch
patterns; no general modular or signed-overflow assumption.
In change(), BASE is proved <=0777 before the final test, so the
incremented value need not stay live; compare BASE to 0776.

H1024:548 exact/464 reused/12 fresh PASS; -192 summed resident
words,-4158956 ticks,-4 stack,no absolute regression vs V1258.
G462 exact assembly. V1271 reuses V1261 fixture and V142b runner:
48 guest runs,82 input words per run,328 record calls and902
comparison calls; all24 change bodies identical modulo local labels.
Selected boundary controls, not exhaustive arbitrary RTL graphs
or increment values. Separate CSE feature guard and integration
review remain. change() O1 98->89 (KCC83), O2 93->73, Os93->77.
KCC shorter36/814,Os22/256,O2 152/256 (4 recovered).
Total -11175 summed resident words vs V1038. V1268 private
candidate; no production installation or policy change.

Manifest PDP6-GCC-PHASE-H-BOUNDED-RESIDUAL-CSE-20261210-V1272.json
SHA256 398663122473b3b56c160f73c3c8b3c9714eba0caab6e2098a8694249f46fdf4.

## Range sign jump

Historical record: PDP-6 GCC Phase H: zero-endpoint interval branches V1303.

2026-12-11. V1292 shortens the existing unsigned-range register
branch when the sorted signed interval is tested for membership and
one endpoint is zero. For [0,H), skip on >=H then JUMPGE; for [L,0),
skip on <L then JUMPL. Both preserve the source AC. Use CAIGE for
18-bit immediate H, CAMGE for a larger constant, CAML for L<0.
Shared predicate in the instruction length and printer selects two
words instead of four. Restrict to optimized local Type166.
Keep memory operand and Boolean result paths unchanged. V1291
crossword coordinate experiment remains blocked, not implemented.

H1024:320 exact/116 reused/588 fresh PASS,-9184 summed resident
words,-5659786960 ticks,unchanged stack,no absolute regression.
G462:276 exact assembly,186 changed TUs,330 exact immediate
branch substitutions with all other code/data text identical after
removing comments/spacing. V1295/V1297 reuse V300 printer/guest
oracle,108 length-checked branch cases including immediate and
sign boundaries. V1296 covers71 actual G462 ABI/AC/bound groups.
358 model runs,1647 boundary vectors per model PASS.

V1299/V1302 cover174 paired complete programs (696 model runs),
-660 words,-162829745 ticks,0 stack separately. V1298 selected
incorrect strict DAS for FP; V1299 restored historical commands,
128 pairs PASS. Remaining46 needed original startup roots and
historical SIMH FP executable; V1301 accidentally mutated archive
list across variants, corrected V1302 all46 PASS. Current SIMH FP
behavior is not requalified; historical FP model is hash-bound.
No compiler padding, no new policy exception. Bounded replay
results, not all RTL graphs or hardware timing.

v59x main O1 67->63 (KCC62), KCC shorter28/814 (was34),
Os22/256,O2 152/256. Total -20419 summed words vs V1038;
extra program delta not added to H1024. V1292 private candidate,
production unchanged; clean/legacy/release qualification open.

Manifest PDP6-GCC-PHASE-H-RANGE-SIGN-JUMP-20261211-V1303.json
SHA256 9ac6d9f3aeb6a9917abe2fe1604bb7a9efb83534f761f1cd91b556f664ed4441.

## General pair liveness

Historical record: PDP-6 GCC Phase H: general complete-pair liveness V1426.

2026-12-11. V1418 corrects complete simultaneous two-word
integer pseudo definitions independently of the source operation.
The full pair is killed once for liveness; both explicit SETs
contribute to definition/reference counts. Scan actual source
uses independently. Unconditional PARALLEL only, distinct full
word subregs of the same two-word pseudo; optional independent
SCRATCH clobber. No auxiliary liveness storage, no inferred
coverage for partial or conditional writes.

Signed variable DIV retains a read/write DI pair with earlyclobber
against the divisor. A constant divisor only reads one SI dividend.
V1412 permits the SI operand to overlap either result AC; copy into
the quotient AC before destructive writes, omit unnecessary copies.
For divisor +1 copy the quotient if needed and clear remainder.
V1418 exposes the original SI dividend in typed local Type166
adjustment rather than preinitializing the result pair. Other CPU
and compact floor-DIV paths retain their existing initialization.

V1406 had 8 H1024 and 4 G462 absolute losses vs V1401; V1412 had
8 H and 2 G losses. Both functionally passed but were rejected.
V1418 H1024:248 exact/764 reused/12 fresh PASS;28 changed objects
vs V1401,-512 summed resident words,-10117728 model ticks,-140
stack words,zero absolute losses. G462:332 exact assembly,116
text-only changes,14 changed objects; all14 paired AAP/SIMH
programs PASS,-124 words/-2031114 ticks/-24 stack,zero new losses.
Short16: base/pdp6 O0 each -12 words/-40 ticks/-4 stack; O2 each
-15/-31224/-4; Os each -15/-43993/-4. All former movement losses
resolved. Signed/unsigned tests 64 paired model runs each
(62/121 vectors per run); V1425 32 model runs,23040 synthetic
narrow address checks, including signed count extremes and Y wrap.
These are lowering controls, not arbitrary out-of-object C access.

V1418 private compiler, total -22003 summed H resident words
vs V1038. General complete-pair correction qualified for tested
scope; no KCC/rank census. V1179,V1291,valid-domain proof and
fresh production build/legacy qualification remain open. Existing
Policy unchanged; no production installation or physical timing
claim.

Manifest PDP6-GCC-PHASE-H-GENERAL-PAIR-LIVENESS-20261211-V1426.json
SHA256 bf547be21ab6dc6d85961436bce2fb52c4c276d986c53e8f79bcfa4531c48290.

## Os terminal chain

Historical record: PDP-6 GCC Phase H: size terminal chain V1493.

2026-12-11. V1486 retains V1476 and adds a late CFG size
rotation. RH18 had a redundant dispatch JRST in each of four
accessors. Diagnostic -freorder-blocks removes all four, but
global speed-driven reordering remains disabled for Os.

Use the existing CFG layout infrastructure for a terminal pair:
last block has explicit return with sole normal EXIT edge;
preceding block has sole fallthrough to return; its old physical
predecessor has no fallthrough. Find an earlier simple side-effect-
free unconditional jump with sole edge to the pair, prefer higher
frequency. Rotate pair immediately after that jump; no existing
fallthrough is broken. Reject abnormal/EH/complex edges and
computed/table jumps. Existing cleanup removes the adjacent JRST
and may simplify/invert subsequent conditional branches. No new
branch policy, no changes to register allocation or ABI. Target
feature guard limits default invocation to local Type166 Os.

48 focused cases pass. Both H1024 DAS modes pass,24 changed vs
V1476, -104 words/-1544618 ticks/0 stack, no absolute loss.
RH18 -4 each (four profiles), wide-grid -12 each, narrow-stack
-5 each, indirect record -2 each, fixed SC root -2 each, fixed
SC parameter -1 each. Assembly differences outside JRST and
labels consist only of condition inversion in indirect record and
narrow-stack cases. No new physical access claim. G462 exact
assembly bytes, retain V1482 cross-mode audit with identical
assembler hashes and V1492 corpus rebinding.

Cumulative vs production V1454: -292 words, -8145414 no-fold
/-8141414 legacy ticks, unchanged stack. Actual Os8/256 from10
(strict36 from38), O2 160/256 (strict172), KCC26/814 unchanged.
Remaining Os: unaligned complex4x2 and dynamic scalar4x1.
V1486 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-OS-TERMINAL-CHAIN-20261211-V1493.json
SHA256 fbcf73e00dd08579952e99b335efea2420a235189ae25fcc928e8d8d3c2464d2.

## O2 stack pressure

Historical record: PDP-6 GCC Phase H: native O2 stack pressure V1835.

V1811 refines V1804 cheap constant rematerialization using actual
two-use loop depth. Keep the existing REG_EQUIV and -2 allocation
marker. Do not move a constant into a deeper loop. SF Parameter
stack deficits gone without Indirect Root time losses. 256 O2
PASS, two remaining Volatile Pair stack deficits.

V1813 prevents hoisting cheap one-word SUBREG copies across a
call-containing loop when the invariant full pair remains used.
Single direct copy, no dependencies or forced/multi-insn motion.
Avoid redundant call-spanning homes without rereading volatile
source objects. All eight original native stack deficits gone.

V1828 restricts initial spill-home sharing to one physical word.
Original global interference matrix proves each previous owner
disjoint; no shared allocno, no declared variable, no wider
reference, no setjmp/nonlocal-label function, no later reload
sharing change. Contiguous groups, most recent first, one
linear scan per allocation; no second conflict matrix or separate
slot object. Sparse entries freed after initial allocation.

H1024 both modes PASS,48 O2 object changes vs V1763, no absolute
losses. Nofold -2604 words/-867133087 ticks/-26 stack; legacy
-2604/-868426952/-26. Cumulative vs V1454 nofold
-17264/-6117003837/-478; legacy -17274/-6123363893/-478.
V1828 exact to V1813 in both complete H matrices; G462 assembly
exact to V1813. G461 object exact to V1763; one packed-pointer
movement replay both DAS/models PASS, metrics identical.

V1833/V1834 symbolic/frame32 PASS each. V1821/V1822 existing
physical observers12 PASS,192 intervals/588 requests, rebound by
exact H object identity. V1832 all128 native O2 H object replays
PASS,12 actual one-word slot shares,12 pairwise conflict checks,
24 retained pair-word copies. These are scoped observations, not
a universal proof of spill aliasing or all physical accesses.

Policy V1809: absolute gates unchanged; non-strict relative ranks
are phase completion gates, not individual change gates. O2
first; then freeze reference and minimize Os, reconcile O2.
O2 139/256 (12 ties),Os23/256 (34 ties),O1 0/256,KCC0/814
(30 ties). Relative Os deficits deliberately deferred.
Private V1828 candidate, clean release pending. V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-O2-STACK-PRESSURE-20261211-V1835.json
SHA256 562e4ac827b6b0a09c382fcccec914c1a3f0af791cb6e530c5590e5b79644a8d.

## Os supplemental pre

Historical record: PDP-6 GCC Phase H: supplemental size PRE V1860.

Operator prioritizes Os relative rank before further O2 rank work.
Keep the absolute size, model-time and peak-stack gates unchanged.
Reference V1828/V1835; installed V1454 unchanged.

V1847 supplemental PRE retains classic GCSE and hoisting, rebuilds
CUID/register-set data, and admits no expression requiring new CFG
edge computations. Os256 nofold passed, -904 words/-489841300 ticks,
but eight time losses (DI and Pair Access) and four +5 stack losses
(SF Parameter) prevented promotion. V1850 dumps locate the repeated
symbolic native9 selector UNSPEC30; SF roots spans four calls.

V1851 compares repeated-deletion and call-span filters. V1852 requires
at least two eliminated occurrences and rejects call-spanning layout
intervals; Os256 PASS with no absolute losses. Call-only V1853 retains
the eight time losses. V1854 replaces the linear interval estimate
with actual predecessor traversal, stopping at retained available
definitions, following transparent blocks, and checking calls in
the relevant endpoint intervals. Reject all expressions requiring new
edge computations. Existing PRE legality and copy handling remain.
Reuse one worklist, two bitmaps and first/last call CUID arrays; no
second liveness matrix. The two-deletion threshold is a conservative
profitability policy, not an exact size or allocation guarantee.

V1855 Os256 assembly and objects exactly match V1852. H1024 nofold
V1856 and legacy V1857 PASS; 36 changed Os objects, all other levels
object exact. No absolute regressions against V1828. Summed changes
in resident words/model ticks/peak stack: nofold
-428/-465407598/0, legacy -428/-465404672/0. G462 V1858 assembly
exact to V1828, retaining both earlier DAS-mode object identities.

Os rank 23 -> 15/256 deficits; excess words 238 -> 164 in nofold,
legacy remaining 172. Os32 ties. O2 rank 139 -> 147/256 deficits
because improved Os wins additional cases; O2 code unchanged, 12 ties.
O1 zero deficits. No independent KCC rerun in this increment.

V1854 separate selector minimum-size price experiment (five words,
untied alternative six) gives no size change in the 33 focused cases;
not integrated. The generic one-word UNSPEC estimate remains open.
No new physical-access observer run for the changed H objects;
scoped physical rebind, further rank work, clean release and production
promotion remain open. No policy waiver or installation.

Manifest PDP6-GCC-PHASE-H-OS-SUPPLEMENTAL-PRE-20261211-V1860.json
SHA256 f13b12aa07e2b10a439cfda8c6de77f0bcefd87e970918b6a60baaaf6147ce71.

## Os join pre cse

Historical record: PDP-6 GCC Phase H: bounded single PRE deletion and loop-free CSE.

V1900 broad lifetime and single-deletion experiments reduce linked
size, but V1901/V1902 show 12/8 absolute losses. Additional CSE
without a loop gate (V1903) has four mixed-byte losses. V1905/V1906
a 24-CUID bound alone retains DI time losses.

V1907/V1909 preserve the existing no-edge-insert restriction and
PRE legality. A single deletion needs a CFG join, zero static call
exposure and a bounded union of relevant RTL intervals (24 CUIDs).
The threshold is empirical, not a register-pressure proof. Existing
multiple-deletion policy remains unchanged. One additional CSE
cleanup after GCSE is allowed for local size optimization only in
functions without loop-begin notes. This gate preserves the input
of the existing loop pass; it is not an acyclicity proof. General
expensive optimization policy is unchanged.

V1908 Os256 PASS. V1910/V1911 H1024 both DAS modes PASS,16 changed
Os objects, all other levels object exact. Delta against V1892 in
both modes: -88 resident words/-2057944 model ticks/-4 summed peak
stack. No absolute regressions. V1912 G462 assembly identical.
Os rank2/256 deficits (29 ties),30 excess words both DAS modes,
all in Base DI Roots (15 per ABI). O2 rank154/256 (12 ties) solely
due to improved Os; O1 zero deficits. Cumulative nofold resident
savings1016 words versus V1828.

V1909 is a private candidate. Rebuild with the exact source overlay
files gcse.c and toplev.c on the manifest-complete V1892 source root.
No new physical observer or independent KCC rerun in this increment.
Absolute gates unchanged; clean release and production promotion
open, V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-OS-JOIN-PRE-CSE-20261211-V1913.json
SHA256 413fc88d6b6f7d3ba88ec989a01ed37484a1d4f81586e1356263b38040633c3d.

## Os frame copy

Historical record: PDP-6 GCC Phase H: dead frame index copies V1960.

V1948 matched a copy followed by the original frame native9 operation.
V1950 Os256 is object-identical: the backward peephole traversal has
already replaced the later operation with V1892 before visiting the
copy. V1951 matches the actual destructive form. Retarget its index to
the original register when both registers die after the sequence, are
distinct allocatable hard registers (not fixed or global), and neither
overlaps the effective address or result. Reuse existing peephole2
liveness and the V1892 instruction; no new verifier or pseudos.

V1952 Os256 PASS. V1954/V1955 H1024 both DAS modes PASS, eight
changed Os objects: Pair Parameter four at -1 word each, sc-root-
parameter four at -2 words each. Delta -12 resident words/-269820
model ticks/0 summed peak stack in both modes. No absolute regressions.
V1956/V1958 G462 exact objects both modes,454 assembly exact and eight
BLT debug-comment deltas independently assembled. V1957 existing
frame oracle32 PASS. V202/V203 objects unchanged, so prior scoped
physical evidence retained; no independent observation of all stack
requests.

Os rank2/256,4 excess words in Base DI Roots (2 per ABI),35 ties.
O2 rank150/256,12 ties; O1 zero deficits. V1951 private candidate.
Absolute gates unchanged; independent KCC comparison, relative rank
reconciliation and consolidated clean release remain open. Production
V1454 unchanged. Manifest-complete source root is source-v1948.

Manifest PDP6-GCC-PHASE-H-OS-FRAME-COPY-20261211-V1960.json
SHA256 f2b7ef8f9e0e365e2e7f9387b04c804a757e758cd0c359f69faef6b5afc91699.

## O2 skip layout

Historical record: PDP-6 GCC Phase H: short Boolean skip-chain layout V1977.

V1966 flag diagnostics on the six largest O2 gap families (24 profiles
per variant) show no-force-mem -36 words/-187203804 model ticks/0 stack,
and no-reorder-blocks -24/-3140853442/0, both without absolute losses.
The latter removes 73 percent of the positive gap within these families.
No-expensive has16 absolute losses, no-strength-reduce24, no-rerun-loop-opt20.
The branch-on-count-reg option is not recognized in this compiler; its
combined flag probe is invalid too. These are diagnostics, not a qualified
change of global default options.

V1967 broadly retaining all old fallthrough edges gives116 absolute
losses over O2/256; reject. V1968 CFG dump of the two-word equality
comparison shows the common join moved before the comparison chain,
turning a one-word skip into a skip plus JRST and adding compensation.
V1969 misses a generated header dependency; V1970 corrects that build
but is too broad (three wide-grid time losses). V1971 restricts the
profitability preference to original adjacent, unplaced forward chains
of conditional jumps to a common join, with no other real instructions
in interior tests and a single recognized one-word Boolean register SET
at the end. Normal edges only. Prefer this structure to a guessed hot
edge on local Type166 O2 without measured branch probabilities. Preserve
other reordering and PGO. Existing recognizer and layout machinery reused;
Makefile generated-header dependencies included in the overlay.

V1972/V1973 H1024 both DAS modes PASS,32 changed exclusively O2;
nofold -64/-124225940/0, legacy -64/-124217574/0 resident words/model
ticks/peak stack against V1959. Zero absolute losses. Os0/256 deficits
(35 ties), O1 zero, O2 rank148/256 (12 ties) in both modes. Initial
diagnostic count146 missed suffix-named profiles; final group-based
count148 is authoritative. Os remains object-identical.

V1974 G454 assembly exact,8 changed lowering cells (BLT Crossover and
Unsigned Divisor One). V1975 used the wrong startup for fixtures without
an exit symbol. V1976 reuses upstream CRT and existing V169/V588 oracles:
32 control/candidate profiles,64 normal AAP/SIMH runs plus32 AAP profiles
PASS. Both modes each -16 words/-2970280 ticks/0 peak stack, zero absolute
losses. Existing V202/V203 transaction objects unchanged; independent
physical observation of newly changed H objects not performed.

V1971 private candidate. Next investigate equally probable diamonds:
generic greedy layout exchanges which arm pays JRST despite equal
estimated frequency. Keep all absolute gates and the relative Os rank.
Independent KCC comparison and consolidated clean release remain open;
production V1454 unchanged. Rebuild with exact manifest overlays,
including bb-reorder.c and Makefile.in, on the V1960 source root.

Manifest PDP6-GCC-PHASE-H-O2-SKIP-LAYOUT-20261211-V1977.json
SHA256 d5c1af3420fd78152acd78feb36b54b66ab87f4a0f75d9697c0f94d3e194e409.

## O2 return cam bitfield

Historical record: GCC PDP-6 Phase H: V2002.

### Qualified changes

- V1981 emits a direct POPJ for a recognized bare return that is also reachable by fallthrough. The original return and label remain intact. This removes a redundant jump without increasing the instruction count.
- V1990 folds a dead ordinary word load into a memory CAM comparison after reload, retaining the original comparison operand order. The address-update variant uses the original effective address through -1(AC). Volatile operands, special packed loads, fixed/global register clobbers and unsafe address changes are excluded. Existing recognition and liveness rules provide the legality checks.
- V375 corrects physical-to-storage-unit conversion of constant bitfield offsets in expmed.c. This independently installed production correction is retained in the private candidate.

### Qualification

Both H matrices (nofold and legacy) pass all 1024 cells each. Relative to V1977, the candidate saves 56 resident words summed across the matrix and 87,270,697 modeled ticks in nofold (87,719,488 in legacy). Stack usage is unchanged. No absolute regressions are admitted. O1 and Os satisfy all 256 relative comparisons; O2 has 137 remaining violations, 16 ties and 103 wins in each mode.

G qualification: 436 of 462 assemblies are identical to the V1971 reference. The 26 changed cells were replayed in both modes, including floating-point cases, against the control and candidate (104 profiles). Both modes save 35,644,800 modeled ticks without size or stack regressions. All 462 assemblies are unchanged by the final CAM and V375 rebase relative to the qualified return stage. The existing V1095 clean SIMH build is used for floating-point replay because the installed simulator reproduces the known control failure. Physical observation passes 16 profiles, covering 256 marked intervals and 792 ordered requests; scope remains V202/V203, not arbitrary H programs. The final candidate retains exact V202/V203 objects. V373 passes all eight corrected compiler cases across O0/O1/O2/Os and both simulators; the historical compiler reproduces the eight expected failures.

### Reproducibility and rejected alternatives

The broad equal-frequency diamond policy is rejected (60 absolute losses); disabling force-mem is rejected (14 losses). Reversed CAM operand folding caused two timing losses and is excluded. Selective ALU and comparison variants did not qualify. A hybrid return rebase unexpectedly changed eight G assemblies, consistent with mixed generated objects, and was rejected. The complete V2000 return rebuild restored exact G assembly identity. The final CAM candidate uses consistent generated objects and the exact V375 source overlay.

The V385 production integration installed V375 during the investigation. The historical V1454 harness therefore uses a private frozen prefix whose 48 manifest-bound files are verified. The installed V375 compiler produces identical objects in all 1024 nofold H cells relative to the V1454 production baseline. No live installation was changed by this optimization task.

The source and executable bindings, patches, matrix reports, simulator identities and regression evidence are recorded in the testkit manifest `PDP6-GCC-PHASE-H-O2-RETURN-CAM-BITFIELD-20261212-V2002.json` (SHA-256 `ad4316446625b094ddabee3a04c05fa476f473cb1aaecf5035fa980571c325bc`).

### Remaining work

O2 rank closure remains open. Concentrate on removing dynamic control-flow and MOVE costs without redistributing them to other paths. Absolute gates remain unchanged. Independent KCC comparison, broader physical observation and consolidated clean release remain open. V2002 is a private scoped candidate, not an installed release.

## O2 two save frame

Historical record: GCC PDP-6 Phase H: two-word save frames V2011.

### Selection policy

V2005 shares the pure-save selection between prologue and epilogue.
For local Type 166 O2 frames saving two callee-saved words, with
single-word MOVE and no local, outgoing, pretend-argument or static
chain storage, use two PUSH/POP pairs instead of fixed-slot moves and
the two explicit stack adjustments. One-word, Os, larger fixed-slot
and BLT frame policies otherwise remain unchanged. V2003 two-word
probe passes O2/256, saving114 words and18,247,772 model ticks. Extending
the rule to three saved words gives two DI timing regressions and is
rejected despite greater aggregate savings; nominal prices are not
an exhaustive data-dependent timing guarantee.

The two-word policy alone creates two one-word Os rank deficits.
V2004 bypasses the four-byte store and repeated typed byte adjustment
only for an already proved short_crossword access using native IBP.
Reuse the existing physical common-final-word-store lowering. Other
origins and volatile policy are unchanged. Os256 passes,8 objects
changed,-20 words/-3,593,356 ticks/0 stack. V2005 combines both rules
and closes the size rank again.

### Qualification

H1024 per DAS mode PASS (V2006/V2007),46 changed objects (38 O2,8 Os).
Relative to V2002: nofold -134 resident words/-21,841,128 model ticks/0
stack; legacy -134/-21,867,112/0. No absolute regressions. O1 zero,
Os0/256 (35 ties),O2 rank133/256 (16 ties), both modes.

G434 assembly exact,28 changed residual/lowering/floating cells replayed
on both DAS modes using existing V169/V588 oracles and qualified V1095
SIMH. V2010:112 control/candidate profiles PASS; each mode -84 words,
-15,006,651 ticks,0 stack. Independent V132 frame oracle requalified as
V2009:20 configurations and40 guest checks PASS, including true SP and
saved-register sentinel checks. The changed expected O2 frame shape
admits two saved words, not three. V373 regression passes all eight
corrected cases and reproduces all eight expected control failures.
V202/V203 transaction objects are identical to V2002; previous physical
observation is retained by exact identity, not a fresh observation.

Private V2005 candidate; installed V375 unchanged. Independent KCC,
broader physical observations, O2 rank closure and consolidated release
remain open. Absolute gates unchanged.

Manifest PDP6-GCC-PHASE-H-O2-TWO-SAVE-FRAME-20261212-V2011.json
SHA256 d21513d59253511ef79ea846b6a5f2a42bcf60ff0db4bf982e6bf6f2500131f3.

## Terminal local checks

Historical record: GCC PDP-6 Phase H: shared terminal check-chain layout V2064.

### Policy

For local Type166 O2 without measured branch probabilities, retain
the original adjacent forward check-chain suffix when its taken
edges converge on a shared unplaced terminal return with at least
four predecessors. All continuation fallthroughs must be adjacent;
exclude complex edges and backward predecessors. Exclude calls in
the continuation after the earliest shared-terminal check. Reuse
existing CFG layout, preserving labels and control-flow semantics.
This avoids premature placement of the shared epilogue and the
compensating jump on the final fallthrough path.

V2056 requiring three remaining checks was metric-neutral because
greedy placement moved the epilogue ahead of the final suffix.
V2057 preserved that suffix and closed twelve ranks but caused two
Wide Grid71 timing losses. V2058 excludes call-containing continuations
and removes both absolute losses. GIV call-preservation penalties
of one/two copy-cost units (V2055) caused24/40 absolute losses;
neither is adopted.

### Qualification

V2059/V2060 H1024 each PASS,16 changed exclusively O2. Compared
with V2054: nofold -28 resident words/-902860 model ticks/0 stack;
legacy -28/-902500/0. Zero absolute regressions. G456 exact assembly,
six changed lowering cases (pointer words and nested VLA argument)
replayed with existing V169/V588 oracles and qualified V1095 SIMH.
V2063 passes24 control/candidate profiles, each mode -8 words,
-188155 ticks,0 stack. V373 reproduces eight expected control
failures and eight corrected passes. V202/V203 transaction objects
remain exact in both H modes; retain previous physical observations
by identity, not a fresh observer run.

O1 and Os satisfy all256 comparisons; Os38 ties. O2 has120 violations,
20 ties and116 wins. Positive gap3282621354 ticks nofold and3284161102
legacy. Four largest test families (Pair Access, DI, Volatile Pair,
Mixed Pair Words) accounted for79.7 percent of the V2054 gap. Their
register-pressure and dynamic instruction costs remain a priority.
Independent KCC comparison, broader physical observations and
consolidated clean release qualification remain open. V2058 is a
private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-TERMINAL-LOCAL-CHECKS-20261212-V2064.json
SHA256 79ffecc17b5b2dc9a812e13211ccee2ff8401881bb435b21b6ceee89462ce1d3.

## Regmove byte leaf

Historical record: GCC PDP-6 Phase H: leaf native-byte regmove profitability V2136.

### Policy

For local Type166 O2, suppress the backward regmove destructive
addition and restoration when its sole immediate use is a native
QI sign or zero extension in a leaf function. Preserve the existing
temporary result for coalescing with the extension. The other
regmove transformations and size policy remain unchanged.

### Experimental boundaries

V2125 failed to link because CONST_INT_P is not available in this
GCC version; corrected V2127 shared assignment/exit chain layout
changes52 objects but yields no metric gain. V2128 three-word
pure-save leaf PUSH/POP saves120 words/16236641 ticks but causes
two Pair Access timing losses of252152 ticks each and two relative
Os one-word deficits. The nonleaf variant is object-neutral.
Retain the existing two-word speed-frame policy. V2129 native-QI
guard saves12 words/1849620 ticks but four native timing losses
remain. V2130 restricts the rule to leaf functions and passes256
O2 profiles, four changed QI Array profiles, -4/-96180/0, no
absolute regressions. None of the rejected alternatives is adopted.

### Qualification

V2131/V2132 H1024 each PASS, four O2 changes. Both DAS modes
-4 resident words/-96180 model ticks/0 stack relative to V2123.
G462 exact assembly, V373 eight corrected passes and eight expected
control failures. V202/V203 transaction objects exact; previous
ordered observations rebound by identity, not a fresh observer run.
V2135 repeats existing V1826 textual mnemonic inventory against
candidate O1 and frozen KCC objects:80 cells,814 matched labels,
784 GCC shorter,30 ties,0 KCC shorter. This is not a new independent
KCC compilation, proof of workload layout equivalence, or runtime
comparison. O1 objects unchanged since V1815.

O1 and Os satisfy all256 comparisons. Os46 ties nofold,48 legacy.
O2 retains112 violations,20 ties,124 wins. Positive gap2959976632
ticks nofold,2961488432 legacy. Fresh independent KCC comparison,
scalar-specific ordered physical observation and consolidated clean
release remain open. V2130 private scoped candidate; V375 installed
compiler unchanged.

Manifest PDP6-GCC-PHASE-H-REGMOVE-BYTE-LEAF-20261212-V2136.json
SHA256 f9e5ff222e957d212812e5c6b60b4e38519cf71671948e3f543a36b459085b7d.

## Reuse of reduced GIVs in biased inner-loop initializers

Native local Type166 O2 may recompute a register-only affine sum
after strength reduction has copied its already reduced GIV to the
original destination. During GIV rescan, reuse that recurrence for
an immediately adjacent, exactly matching word-register sum. Limit
the profitability rule to a constant bias applied to the duplicate
result immediately before the inner-loop begin note. The original
definition and copy must be single SETs, neither destination may
overlap the expression inputs, and the GIV must be nonreversed and
uncombined in a nested-loop region. Preserve the constant bias and
use the existing recognizer validation and dead-code elimination.
No additional recurrence or register is introduced.

General GIV-copy equivalence notes and unrestricted adjacent reuse
are not adopted: they increased costs or register pressure in other
profiles. The restricted rule saves four resident words and 39289
model ticks in each native Indexed Bitfield Words ABI profile, with
unchanged peak stack. Both H1024 modes pass without absolute losses;
461 frozen G462 assemblies are identical to the predecessor, and the
single changed lowering assembly binds to the measured H1024 objects
in both assembler modes. This qualifies the private optimization,
not production promotion or broader physical coverage.

## Shared terminal skip

For native local Type166 O2, an immediate inequality may branch
directly to an epilogue while its fallthrough executes one SETZB
and an unconditional jump to the same epilogue. Redirect the
inequality to a local label before the shared jump. Existing branch
shortening then emits a one-word skip over SETZB, eliminating the
redundant transfer. The conditional word store and register result
are unchanged. Require an exact one-word parallel zero assignment,
no intervening labels, a matching simple unconditional jump and a
short straight-line return target. No new instruction pattern or
verification mechanism is required.

The private candidate saves one resident word and 560 model ticks
in each of the four Packed QI Array profiles, with unchanged peak
stack. Both H1024 assembler modes pass without absolute losses;
all 462 frozen G462 assemblies are identical to the predecessor.
Only the two generic Mixed Stride O2 timing comparisons remain
open, at 900 ticks each. Production qualification remains separate.
