# PDP-6 GCC Phase H baselines and qualification

These dated records preserve the historical baseline, no-fold transition, acceptance boundaries and deployment decisions. They are not a current release decision. Early relative ranking rules were superseded by the existing absolute-loss policy; see the current O2 and Os result documents.

Current campaign results: [O2](GCC-PDP6-O2-OPTIMIZATION.MD) and [Os](GCC-PDP6-OS-OPTIMIZATION.MD). The following original records retain their historical candidate identities, measurements, commands and scope.

## Baseline

Historical record: PDP-6 GCC Phase H initial optimization-quality baseline (V587).

User policy 2026-12-09: O1 faster than O0 and comparable KCC; O2
fastest; Os smallest. Strict improvement for nontrivial cases.
Equality is allowed for explicitly justified trivial cases.

Measure elapsed Type166 AAP model time over identical workload
and observation boundaries. Do not equate step counts with time.
Compare GCC variants of the same source, CPU profile and ABI;
compare KCC where equivalent ABI, supported source, workload,
runtime assumptions and boundaries can be established. Missing
or incompatible KCC cases are explicit gaps, not passes.
For Os, compare resident 36-bit words (TEXT+DATA+BSS) among GCC
levels. Track dynamic stack/heap separately; never hide a RAM
regression. Report KCC size too when comparable. RAM remains the
primary optimization objective. The user explicitly requires
these mode-specific optimization goals in Phase H, not in G.
Do not declare a tie trivial solely because the measurements
are equal. Keep a reason for each admitted equality.
No arbitrary percentage tolerance or artificial workload changes.

### Initial retained screen

V586 binds the natural corpus to installed GCC V570. 924 image
cells, 256 matched source/ABI/CPU groups, 176 complete four-level
groups. The following are comparisons on the 176 complete groups.
AAP step counts are an initial diagnostic only, not a speed verdict.

| Comparison | Better | Equal (review) | Worse |
| --- | ---: | ---: | ---: |
| O1 vs O0, AAP steps | 176 | 0 | 0 |
| O2 vs all other GCC levels, AAP steps | 100 | 4 | 72 |
| Os vs all other GCC levels, resident words | 73 | 29 | 74 |

For the Os/O2 pair across all 256 groups, 131 smaller, 33 equal,
92 larger. These are exact resident-image comparisons; O2/O1/Os
step ordering still requires actual simulated elapsed times.
The other 80 groups lack at least one optimization level.
No KCC comparison or trivial-case disposition yet; no H acceptance.

Reuse the retained linked images and existing AAP timing observer
for missing elapsed-time measurements. Recompile only missing
or changed variants and the equivalent KCC cases not already
qualified. Classify real violations by source/RTL/assembler
cause; repair actual bugs, not benchmark-specific workarounds.
Keep G correctness and unsupported-instruction checks as
regression requirements. Do not start a new broad GCC/KCC sweep
merely to repeat existing results.

Manifest: PDP6-GCC-PHASE-H-BASELINE-20261209-V587.json
SHA256 88af72d57db1c12a07c1f5a855c68ed342cdfc3ca3230afef56284fe36927a49.

## Matrix

Historical record: PDP-6 GCC Phase H complete GCC baseline (V591).

2026-12-09. Installed V570 unchanged. Phase G remains closed in its
finite V54 scope. H optimization-quality acceptance is open.

### Measurement

V588 measured 425 unique retained DXR/map pairs covering all 924
existing cells. Exact image/map identity, prior stop/step count and
zero guest results verified. No recompilation of these cells. V589
compiled only the 100 missing optimization cells with the identical
source, non-optimization options, startup and runtime archive choices;
100 independent link replays, 100 AAP and 100 SIMH passes. The complete
256 source/CPU/ABI groups now have O0/O1/O2/Os (1024 cells).
V591 rechecks the measurement artifacts and merges the complete matrix.

Use the installed AAP batch V3 profiler, model ID
33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.
Complete outer IT0 intervals exclude terminal HALT; includes modeled
memory-bank interaction, noninterleaved private Type161C modules.
Ticks are logical model time, not physical hardware calibration.
All 1024 cells have observed stack high-water at instruction boundaries;
reserved BSS includes the startup stack. Record memory requests and
opcode counts/time separately. Do not equate step counts with time.
20 pairwise rank reversals between instruction steps and elapsed time.

| Rule | Strictly better | Equal, needs classification | Worse |
| --- | ---: | ---: | ---: |
| O1 vs O0, time | 256 | 0 | 0 |
| O2 vs other GCC levels, time | 140 | 12 | 104 |
| Os vs other GCC levels, resident words | 119 | 41 | 96 |

O1/KCC remains unmeasured. Equal results are not automatically
trivial; explicit dispositions required. No correctness failures.
Os exceeds the best other level by 1763 resident words summed across
96 cases, spanning 29 test families; repeated ABI/CPU cases are not
independent program savings. Maximum per-image excess 72 words,
packed-sf-param-v197. O2 deficits span 27 test families, maximum
relative deficit about 6.99 percent (packed-param-array-v189).
The earlier 92 Os/O2 excess cases are all TEXT differences.

### First Os policy investigation

Exploratory V590: for three largest Os-vs-O2 deficits in the retained
corpus (packed-sf-param-v197, packed-mixed-stride-v193 and
packed-mixed-byte-v194), PDP6 ABI71, compile/link all 16 combinations
of re-enabling the four flags suppressed by the target's Os
OPTIMIZATION_OPTIONS policy: expensive-optimizations, force-mem,
reorder-blocks, branch-count-reg. 48 exact link replays, baseline
identity checked. No combination reduces any of the three sizes
below current Os. Some increase TEXT. This rules out simply restoring
these flags as the repair for these cases; it does not prove which
lowering or generic size-mode decision is responsible. No candidate
guest qualification, no production patch. Initial exploratory script
had a Path/string hash-call error; corrected before actual runs.
Retained experiment script and report: HOME/tmp/
gcc-phase-h-os-policy-v590.pK8b8T (report SHA256
5da049c14a91b286f3cabbccb0d19d3b3a3b6613ff96f61fb54930fd9b861fed).

Next: establish equivalent KCC workload/ABI/boundary comparisons;
classify ties; inspect actual lowering, RTL and final instruction
differences of the worst Os and O2 cases, prioritizing shared causes.
Do not globally change flags on evidence from only three cases.
G correctness remains mandatory. No production changes or commits.

Manifests: PDP6-GCC-PHASE-H-TIMING-20261209-V588.json,
PDP6-GCC-PHASE-H-MISSING-20261209-V589.json,
PDP6-GCC-PHASE-H-MATRIX-20261209-V591.json
SHA256 ba7131e8d1d379fba4055af13f87ef119bd4c276c4b62e279d1a96dadd0313f9.

## Expmed production

Historical record: PDP-6 GCC Phase H: arithmetic synthesis production V611.

2026-12-09. V598 restricts the Type 166 -Os register-add synthesis
price to two instruction words (ADD and possible MOVE) in init_expmed.
General RTL costs and other optimization levels are unchanged. V596 and
V597 global alternatives were rejected for size regressions.

### Production qualification

V603 clean full build from the qualified sources in an isolated prefix.
All 11 generated machine-description files and four libgcc archives
are identical to V570. V604 matches 1024/1024 Phase H target objects
against V598/V591. V607 matches 462/462 extra Phase G objects (450
assembly identical, 12 object identical). V605 runs 78 historical
formatter/sink/console links with both AAP and SIMH, all 156 pass.
The six rebuilt stdio archives preserve exports, ABI tags, DATA and BSS.
Per ABI, TEXT shrinks 944->938, 978->972, 1916->1905 words for V1/V2/V3.
V608 rebinds six formatter objects to exact DAS instruction provenance.
V609 joins four additional actual encoded forms using the existing
Type 166 bounded policy: 181/181 vectors pass. No universal unknown-EA
timing claim. Formatter execution time is not separately benchmarked.

V610 promotes cc1 and 12 formatter archive/source files with verified
backup and rollback on failure. Original prefix-specific driver,
collect2 and tradcpp0 remain installed. All 12 postinstallation object
checks pass, as does the installed freestanding selector audit.
Source commit: fee1ce82c1ac3b7e0f7b9a2026af5a1b08a35d8c. Not pushed.

### Phase H quality status (256 groups)

| Criterion | Strict win | Equal, unclassified | Deficit |
| --- | ---: | ---: | ---: |
| O1 vs O0 time | 256 | 0 | 0 |
| O2 vs other levels time | 130 | 12 | 114 |
| Os vs other levels resident words | 129 | 43 | 84 |

60 Os cases smaller and faster than V570, 28 lower stack peaks;
no size/time/stack regressions in the H matrix. Ten new O2 ranking
violations result from faster Os, not slower O2. Measurements retain
the V591 exact AAP IT0 and resident-word contracts.

V606 tests 15 flag policies on each of four largest remaining families
(PDP6 ABI71). Disabling GCSE saves 14 words in packed-di-roots-v199
but adds 21 in packed-mixed-byte-v194; expensive optimizations save 8
in packed-mixed-grid-v194 but add 12 in packed-volatile-grid-v188.
No common tested policy resolves the four deficits. No new flag change.
Largest remaining deficits: packed-mixed-byte-v194 59 words,
packed-di-roots-v199 57 words (ABI72), packed-volatile-grid-v188 42
words, packed-mixed-grid-v194 37 words. Continue with local lowering
and cost analysis. H remains open; no KCC performance criterion.

Manifest: PDP6-GCC-PHASE-H-PRODUCTION-20261209-V611.json
SHA256 68ffbf93a65df41a40a8c577fc5ba4f38f45a6d08f6b8f54ea393c07efe03775.

## No fold transition

Historical record: PDP-6 Phase H optimizer-free DAS transition V1006.

2026-12-10. New host DAS copied from the user's worktree. No DAS
source or installed files changed. V992 reassembles all1024 V985
no-F objects with exact binary identity. V994 replays80 native71
KCC cells with new DAS, all80 PASS both models; GCC O1 faster80/80,
smaller77/80; Os smaller80/80. V997 private clean V979
GCC/runtime build:14 archives identical,9 changed; all libgcc
variants exact. V999 independent link replay shows1024 GCC and80
KCC images and maps exact with rebuilt archives. V1004 reuses G4
stdio78 caller links/156 guest PASS plus21 libc AAP PASS.
Unexercised archive members and native DAS remain outside this
qualification. Actual DAS installation remains user-owned.

Manifest PDP6-GCC-PHASE-H-NO-FOLD-TRANSITION-20261210-V1006.json SHA256 98c94eceadffea903a7c1dd75f8824490f5b19f11e359c4ccc6f44f9556ba4b6.

## Extra no fold

Historical record: PDP-6 Phase H additional no-fold qualification V1021.

2026-12-10. V1013 compares the 462 retained V979 non-natural
Phase-G objects under their original assembler commands against V1007
using the new optimizer-free DAS. 436 exact,26 changed (16 residual373
+10 residual372). V1016 reuses original crt0-upstream-v1, V169
independent link and guest oracles, private V1007 archives. All26
links and52 AAP/SIMH runs PASS. Initial V1012 missing hash key and
V1015 wrong startup corrected without altering the fixtures.
This closes the additional object transition gate, not all runtime
members or native DAS. Installed GCC/DAS unchanged.

Manifest PDP6-GCC-PHASE-H-VOLATILE-HALFWORD-STORES-20261210-V1021.json SHA256 85a19f5c0d8a84bdd22f5b0e7e0523ffc4f8affc94ac366580683e21661abe9c.

## Volatile halfword production

Historical record: PDP-6 Phase H production V1038.

2026-12-10. V1022 installed from clean build V1028 as V1035.
Source commit c22505ee794f2bd919755fc9df0aa6b3a03f2154. Compiler SHA256 6e1326a90b048b161df8957d527445a00c7d85bf39cf159add7a223473646664.
Only cc1 replaced. Old DAS and installed archives retained.
No-F:1024 PASS,884 exact/116 fresh/24 reused,-974 resident
words summed,120 smaller,140 faster,4 lower stack; no absolute
or rank losses. Legacy -F:1024 PASS,924 exact/100 fresh,-742
words,36 smaller,100 faster,4 lower stack, no absolute/rank losses.
V1031 exact1024 no-F objects; extra G462 object-identical with
each assembler;160 boundary/156 stdio guest PASS;1984 observer
intervals.140 post-install smoke pairs exact;48 installed hashes
verified. KCC O1 smaller79/80,faster80/80,Os smaller80/80; KCC
shorter65/814 textual spans, stack lower19/80. V1023 private.
Ranks O1 256/0/0,O2 98/12/146,Os208/30/18. Phase H open.
Backup /home/theseus/tmp/gcc-phase-h-volatile-halfword-production-v1028.hk6Q66/promotion-v1035/cc1-v979.

Manifest PDP6-GCC-PHASE-H-VOLATILE-HALFWORD-PRODUCTION-20261210-V1038.json SHA256 32370a697ec9ef6a830846c93dafb8828b9bd4a64b3b7f7d83694bf2ee3820b6.

## Production

Historical record: PDP-6 GCC Phase H production V1454.

2026-12-11. - V1434 rebuilt from clean source with regular autotools regeneration
  as V1443. H1024 and G462 identical to qualified candidate.
- H1024 no-fold: 248 exact/776 reused, -22275 words,
  -51761385013 ticks/-654 summed stack vs V1038. Legacy DAS:
  248 exact/776 fresh PASS, -22215 words/-51652520716 ticks/-654
  stack. Zero absolute losses in both H matrices. G462 legacy audit
  220 changed/242 unchanged; all 430 nonresidual cross-mode objects
  identical in each respective compiler; 32 residual pairs replayed
  PASS, -772 words/-6286481 ticks/0 stack, zero losses.
- Record-domain 64 model runs PASS (32 per compiler), including
  member addresses, valid negative indices and one-past pointers.
  Existing V1236 policy: bounded DAIMOS VM extent, no universal
  proof for arbitrary freestanding placement; V1230 diagnostic retained.
- stdio 78 links/156 runs PASS; 80 boundary cells (16 exact,
  64 fresh PASS), 1984 marked intervals/2840 physical requests PASS.
- Installed clean cc1 only; original runtime/DAS hashes preserved.
  All 776 changed H cells recompiled postinstall, exact with both
  assemblers; installed freestanding audit PASS. Nine source files
  applied, verified; V1038 compiler/source backups retained.
  One formatting-only blank line at MD EOF recorded. No commit/push.
- Deferred: Next: fresh KCC and Os rank census against V1454; optimize actual
  losses, not historical counts. V1291 not implemented; broad early
  cost tuning deferred. Existing bounded scope, no all-CPU claim.
  Manifest PDP6-GCC-PHASE-H-PRODUCTION-20261211-V1454.json
  SHA256 ab2ae469bedfffb22c1576e8fa4b02005df228a7151377613a360bb2628eac92.

### Defined record domain

The DAIMOS vm_space_create path rounds to 02000 words;
mm_alloc_aligned_noreclaim rejects a nonzero high half of extent
size. A successful extent is at most 0776000 words. vm_user_words
checks the logical lower bound 020 and the exclusive extent end;
BRK rejects an unrepresentable or rounding-overflowing end. Hence
valid member addresses and representable one-past endpoints in this
allocation domain stay within Y. For valid signed displacements
within the object the resulting Y does not carry/borrow into LH.
The defined negative-index fixture also exercises typed adjustment.
This does not prove arbitrary freestanding image placement at the
address-space limit; V1230 remains a synthetic diagnostic under
V1236. No expansion of qualification to all CPUs.

### Installation

cc1 SHA256 6530cc3b5f6917e13e2db333dc9b4e0e5689bd83f977aa3edfdf3eddbd1e679c.
Backup: /home/theseus/tmp/gcc-release-regressions-v1397.F7Q5Wnlu/promotion-v1454/cc1-v1038.

The first fresh --no-regen build lacked generated configure files;
normal regeneration succeeded. The stdio scratch import and boundary
CRT harness errors were corrected before qualification. The
source-format warning is one blank line at MD EOF, retained for
exact source hash identity.

## Os rank closure

Historical record: PDP-6 GCC Phase H: Os relative size rank closure V1932.

V1915 increases the single-deletion static CUID exposure limit from
24 to 32. The 32/40/48 focused probes give the same size results;
64 introduces four absolute stack losses. Keep the existing CFG
join, no-call and no-new-edge policy. V1918/V1919 H1024 both DAS
modes PASS,12 changed exclusively Os; nofold -64/-16936704/0,
legacy -64/-16917027/0 resident words/model ticks/peak stack against
V1909. V1920 G462 assembly identical. Os2/256 deficits,18 words.

V1921 unrestricted indexed native18 load selection eliminates size
deficits but V1922 identifies four mixed-align time losses (+36940
ticks each). V1923 selects the existing indexed physical-word shift
path at local Os only for direct declaration origins (PARM_DECL or
VAR_DECL). Retain the native LDB path for other origins and native
stores. Signed extension and the existing physical word contract
remain unchanged. This structural gate preserves mixed-align code.

V1924/V1925 H1024 both DAS modes PASS,12 changed exclusively Os;
nofold -168/-171184622/0, legacy -168/-171202553/0 vs V1915.
Zero absolute losses. V1926 G462 assembly exact. Os227 wins/29 ties/
0 deficits in both modes. O1 zero deficits, O2 154 deficits/12 ties.
Cumulative nofold resident savings1248 words vs V1828 (summed across
profiles, not a single image). O2 code unchanged throughout.

V1927/V1928 initial test layouts did not reach the new path. V1929
corrected the layout but lacked the test exit symbol; V1930 fixes
that fixture error. Reuse existing V202 observer with signed and
unsigned 18-bit fields in direct declaration roots, seven patterns
and all four byte positions. V1931 replay from testkit: eight
profiles,16 AAP/SIMH guest runs PASS,448 marked read intervals,
560 expected physical requests, no additional/reordered requests.
Actual new lowering reached in both global and by-value parameter
accessors. Parameter values checked; their stack accesses were not
independently observed. No new observer or access policy.

Freeze V1923 as private Os reference for further O2 rank work.
Retain all absolute gates, reconcile relative ranks afterward.
Fresh independent KCC comparison and consolidated clean release
remain open. Rebuild with manifest overlays gcse.c, toplev.c, expr.c
on the manifest-complete V1892 root. Production V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-OS-RANK-CLOSURE-20261211-V1932.json
SHA256 e32ab8a699f15b45eed6b03eec65e549e1363b3b5d2044b57ec5f48234187a7c.

## Os rank reclosure

Historical record: PDP-6 GCC Phase H: Os size rank reclosure V1965.

V1959 revisits the single-deletion PRE interval limit on V1951.
The 56 and 64 CUID variants produce identical objects in all 256 Os
profiles, with no absolute losses. The earlier V1917 stack losses
do not recur with current lowering and allocation. Retain the smaller
tested useful limit of 56. This remains an empirical profitability
heuristic, not a proof of register pressure. Existing CFG join,
no-call and no-new-edge restrictions and PRE legality are unchanged.

V1961/V1962 H1024 both DAS modes PASS; four changed Os DI Roots
objects, each five resident words smaller. Delta against V1951:
nofold -20/-464840/0 and legacy -20/-453715/0 resident words/model
ticks/peak stack. No absolute regressions. V1963 G462 assembly exact.
Os221 wins/35 ties/0 deficits in both modes. O1 zero deficits;
O2 rank150/256 with 12 ties. Non-Os objects unchanged. Prior scoped
frame and V202/V203 physical evidence retained by object identity;
new DI Roots objects not independently physically observed.

V1964 diagnostic of existing V1951 instruction profiles: six packed
families account for 4301034992 of 4697884731 positive model-tick
rank gap. Across those 24 profiles, opcode 200 MOVE executes 1930066
more times (+8751483062 ticks), opcode 201 MOVEI 1811160 fewer times
(-7204614958 ticks), and opcode 254 JRST 667396 more times
(+4015479928 ticks). These are aggregate opcode deltas, not causal
proof. Investigate register-copy/immediate cost and loop/CFG layout
before introducing further specialized pointer rules.

V1959 span56 is the new private Os reference for O2 rank work.
Absolute gates unchanged; reconcile relative sizes after O2 changes.
Independent KCC comparison and consolidated clean release remain
open. Production V1454 unchanged. Rebuild with the exact gcse.c
overlay on the V1960 source root.

Manifest PDP6-GCC-PHASE-H-OS-RANK-RECLOSURE-20261211-V1965.json
SHA256 c5f3f5aba464d17132434ad1fe93858e94f59d57365a8b6621e6bb616371d44b.
