# P10FOLD SUFFIX RESEARCH

Historical research and qualification from 2026-12-11. Measurements, source identities, and reported qualification scope are preserved; they are not current production claims.

<a id="p10super-p10fold-span-20261211-v36"></a>

## P10SUPER and P10FOLD V36: relocation-span search

Date: 2026-12-11. Experimental host optimizer; not installed.

### Exact-match discovery

A short prefix of two otherwise identical relocatable blocks can fail
comparison when a corresponding local forward target is outside the
prefix. A longer span that includes both targets can match. Prefix
failure therefore cannot terminate the search in general.

V36 computes the feasible length interval of each pair of halfwords.
For relative internal targets the lower bound is the target offset plus
one. Equal absolute targets in the same object must stay external, which
places an upper bound on the length. Other relocation constraints are
unchanged. The longest feasible exact span is used in both search modes;
left-dominance uses the actual span length, and cross-domain subranges
are checked with the existing range equality predicate. DLINK's
validation rules are unchanged. Extra working storage per comparison
is constant.

### Measurements

All quantities are decimal 36-bit words unless noted otherwise.
The 25-object older DSH corpus was relinked in identical fixed order,
with the same runtime archive and minimum span 2. Image 18601 -> 18555,
BSS 234 unchanged. Both images pass DXRCHECK; no full boot test was run.
The V339 34-object DSH corpus has image 10475 (minimum 1) and 10480
(minimum 2), BSS 771, with byte-identical V35 and V36 outputs.
V339's previously recorded image was 10477; the two-word gain is
attributable to the V35 baseline, not to the V36 span correction.

The 12-word regression fixture links to 8 words and executes correctly
on simulated PDP-6 and KA10. A deliberately truncated invalid plan is
rejected. Strict C99 warning-free host build and V1277 fold-plan field
regression pass. The expanded search has a modest host CPU cost in
spot measurements; no general speedup is claimed.

A census of 27 existing build groups identified additional selected
fold words in command (+26), old DSH (+46), utility-member-doc (+25),
utility-member-misc (+97), and utility-member-text (+91). Only the DSH
result was confirmed by actual linking; separate program/archive groups
are not a single resident image and these figures must not be summed.

P10SUPER V294 peephole-only census: 390 existing build objects plus
34 V339 DSH and 21 historical KCORE objects, 445 corpus rows including
overlapping versions, 121294 TEXT words. Six REWRITE and four guarded
sum reports remain advisory, with no new rewrite admitted or applied.
Full scheduling census is not complete. The research-only exact donor
selector completed for V339 DSH and the 21-object KCORE subset, at
minimum lengths 1 and 2, without improving the greedy selected word
counts (45/40 and 55/40 respectively). It is not integrated.

### Research records

`daimos-tools/research/p10super-p10fold-20261211-v36/` contains the
patch against V35 snapshot 782929b1, the exact-selector experiment,
collection script, object hashes, reports and a versioned SQLite
backup of the V339 research database with six additional V36 tables.
SQLite integrity_check: ok. The production tree and installed tools
remain unchanged. Regression script:
`daimos-testkit/tests/validation/daimos-p10fold-span-v20261211_36.sh`.

<a id="p10super-p10fold-research-20261211-v37-v44"></a>

## P10SUPER and P10FOLD research V37-V44

2026-12-11. Host research only. No installation or merge. Word counts
are decimal 36-bit words unless explicitly octal. DSH-specific size
optimization remains paused as recorded in DAIMOS project state V344.

### Exact selection and search scalability

V37 partitions the donor/anchor conflict graph and uses a weighted
interval upper bound. All 58 domain/minimum combinations completed;
503 small exhaustive randomized comparisons passed. Old DSH minimum
2: 18555 -> 18552 image words, BSS234 unchanged, DXRCHECK PASS; no
native boot qualification. Other V37 domains did not improve greedy
selection. System-boot exact selection: 165/150 words at min1/min2.
V38 indexes relocations and entries. V39 uses sorted-block binary
search and prunes zero-saving branches. V40 uses an order-independent
64-bit necessary signature (AC ignored, zero forms normalized, RH
relocation marker; LH-relocated regions bypass this filter). Exact
matching is unchanged. V39/V40 all 29 outputs byte-identical; measured
aggregate wall time 25.712 -> 17.116 s. Corpus 445 rows, 121294 TEXT
words, overlapping object sets; not one linked image. No selected
positive scheduling plan. V41 tests a minimum span of two and skip
checks in four domains, no gain.

### Shared shape code and negative results

V42 extracts the existing V36 P10FOLD shape admission into
p10-fold-shape-v42.h, used by both experimental tools. C99 strict
builds, 58 identical fold plans, all 29 P10SUPER outputs identical to
V40, PDP-6 and KA10 span fixture PASS, V1277 plan fields PASS. No
new equivalence proof; DLINK validation unchanged. Three overwritten
MOVEI candidates in d6fs_runtime are the indexed XCT instruction
table d6fs_provider_vtype_ops, not dead stores; all rejected after
source inspection. General computed-entry safety remains open.

V43 toolchain replay of existing V343 DSH 34 inputs, same order and
strip-unused: installed fold43/image10414 -> fold45/image10412,
BSS834 unchanged. Exact selection equals greedy; min2 image10417.
DXRCHECK PASS, no native acceptance. No DSH source change.

V44 all 29 groups: 171 WHOLE pairs (81 historical KCORE, 90
system-boot; 169 one-word and two two-word pairs). Named ranges are
not established functions. 25 pairs pass a preliminary direct-symbol
reference screen of both objects, not a complete Policy V294 or
source-closure qualification. No address aliases enabled.

### Evidence

Versioned research trees in daimos-tools/research/p10super-p10fold-
20261211-v37, -v38-v41, -v42 and -v44. Latest SQLite snapshot
-v44/data/dsh-functions-super-fold-v44.sqlite3, integrity_check ok.
Existing testkit V36 and V1277 tests reused; V37 exact selector test
in tests/experiments/daimos-p10fold-selection-20261211-v37.py.
All changes remain experimental, not installed or merged.

<a id="p10super-p10fold-suffix-20261211-v45"></a>

## P10SUPER/P10FOLD shared suffix census V45

2026-12-11. Report only; no code modification, no generated jump-fold
plan. DSH-specific optimization remains paused (project state V344).

Replay the 29 V42 reports on the V36 input lists and the corresponding
V37 exact zero-cost fold plans (minimum 1). Deduplicate the EPILOGUE-
and CFG-SUFFIX reports and exclude overlapping pairs. A small host
adapter reuses V42 P10FOLD range_equal, removable_block and
jump_foldable_block directly. No new equivalence verifier. Report
both directions; filter any donor overlapping an existing donor or
retained anchor, and any anchor overlapping an existing donor.
Weighted interval selection on distinct candidate donor intervals
bounds the additional savings at one retained JRST per donor. It
ignores conflicts between prospective anchors and donors and cold
classification; the result is an upper bound on this reported search
space, not a proof of savings or a complete suffix census.

Examples (decimal words): system-boot 345, historical KCORE 72,
old DSH 380, DSH V339 81, MAKE 122, DLINK 117, native-tools 92.
Domains overlap; do not sum them into a resident image. The P10SUPER
relocation comparison is deliberately advisory; the stricter P10FOLD
comparison rejects many reported pairs. Existing shape admission is
not a computed-entry proof. The existing cold-list requirement and
V294 source/closed-domain restrictions remain necessary; do not
promote all shape-positive sites to a cold list. No native run or
linked size gain in V45.

Research: daimos-tools/research/p10super-p10fold-20261211-v45/,
C99 report adapter, collection script, per-direction and per-domain
TSVs and dsh-functions-super-fold-v45.sqlite3. SQLite integrity ok.

<a id="p10super-p10fold-branch-suffix-20261211-v46"></a>

## P10SUPER/P10FOLD conditional suffix folding V46

2026-12-11. Experimental host research. No production modification.

### Motif

For an existing direct conditional JUMP over a terminating suffix,
when its local TEXT relocation targets exactly the first word after
that suffix, invert the condition and target an exact retained suffix.
Removing the original suffix makes the old taken target the new
fallthrough. No new instruction, stack allocation, or function address
alias. A matching motif alone is not proof: skip/skip-return entries,
computed targets, source labels, relocation/anchor conflicts and
interrupt/PC observability remain relevant. Reuse existing P10FOLD
range equality and V45 shape reports. The census is report only.

17 pairs, five distinct donor sites (two historical KCORE, three
system-boot). System-boot projected total 10 words before exclusions.
No automatic DOBJ or source rewrite is implemented. No DSH changes.

### Source-bound experiments

Historical system-boot vfs, proc_swap_mres_v481 and file_runtime
reference objects reassembled byte-identically with DAS -F -C.
The donor words for the two same-object experiments have no named
entry, local relocation target or DAS label. Source reviewed for the
ordinary PUSHJ/POPJ return convention of the relevant predicates.

- VFS offset octal 0647 length 5 -> existing suffix 0723 (new private
  label vfs_provider_pop3_v46). JUMPN after vfs_readonly becomes JUMPE.
  The write path still pops AC4 before entering the shared suffix;
  the three-argument mutation path does not. TEXT 1130 -> 1125,
  DATA27 BSS128 unchanged.
- proc_swap_mres_v481 offset octal 01772 length 3 -> existing
  proc_swap_pure_ok_v785 at 01220. JUMPN after
  mm_process_verify_pinned_v792 becomes JUMPE. TEXT 1528 -> 1525,
  DATA0 BSS128 unchanged.

Total 8 assembled TEXT words, not linked KCORE/MRES or RAM acceptance.
file_runtime cross-object candidate remains advisory.

### Existing runner qualification

Reuse native swap preflight V792 witness and extract the original or
candidate function plus its shared tail. PDP-6 and KA10, both variants,
4/4 PASS. The witness tests the success path and existing early refusal
cases; it does not independently force a nonzero final MM callee result.
VFS source-slice regression with existing p10run and stub callees:
CHMOD/UNLINK/WRITE/TRUNCATE success, readonly and busy refusals, provider
operation and arguments, stack restoration; 4/4 PASS across PDP-6/KA10.
No integrated kernel boot, runtime timing comparison or new Policy
qualification. Existing V443 source-shape assertions describe the old
local pop layout and need review before any integration.

Evidence: daimos-tools/research/p10super-p10fold-20261211-v46/,
source patches, report-only census, object/source hashes, native logs,
versioned DB dsh-functions-super-fold-v46.sqlite3 (integrity ok).
Native VFS tests: daimos-testkit/tests/experiments/
daimos-p10super-branch-20261211-v46.sh and .s. No install or merge.

<a id="p10super-p10fold-branch-census-20261211-v47"></a>

## Direct conditional suffix census V47

2026-12-11. Report only; no automatic rewrite or production change.
V47 directly enumerates forward ordinary direct conditional JUMP
instructions over terminating suffixes in each DOBJ. Reuses V42
range_equal and block_ends_path; same-object exact anchors only.
One-word suffixes included, since the existing JUMP can be reused.
Reject named and local relocation targets within the donor, preceding
known skip/I/O words, and overlap with the branch/donor. No new Policy
or computed-entry proof. The anchor need not have been reported by
P10SUPER. All 445 input rows hash-matched the V36 corpus.

29 groups: 20 pairs, 13 sites. Historical KCORE 3 sites/6 words;
system-boot 10 sites/23 words. After V37 min1 fold conflicts (including
the changed branch), 2 sites/4 words and 9 sites/21 words respectively.
These are distinct-donor sums, not conflict-free achievable savings;
prospective anchors may conflict. System-boot includes V46 eight-word
source experiments. No additional assembled or linked savings in V47.
No other domains have matching sites.

Extended V792 fixture forces refusal from the final MM callee and
checks that the callee was actually reached twice. Original and V46
both PASS on PDP-6 and KA10. Versioned V443 source-shape test retains
frame and operation checks and accepts the exact inline or V46 shared
three-POP success path. Both layouts PASS; wrong shared POP rejected.
Original V443 unchanged. New tests in daimos-testkit/tests/experiments:
daimos-p10super-swap-branch-20261211-v47.s and
 daimos-p10super-vfs-frame-20261211-v47.py.

Research daimos-tools/research/p10super-p10fold-20261211-v47/;
C99 report adapter, exact candidate TSVs, regression logs and
versioned SQLite DB integrity ok. No install or merge. V46 full
kernel/MRES linking and source/Policy closure remain open.

<a id="p10super-p10fold-branch-selection-20261211-v48"></a>

## Conditional suffix selection V48

2026-12-11. Experimental host research. No production modification.

Enumerate all subsets of the V47 baseline-compatible candidate pairs.
Reject overlap between changed branch/donor ranges and any other changed
range or retained anchor. Anchor/anchor overlap is harmless here. This
is an exact maximum over the reported candidates and these interval
constraints only, not a proof of semantic admission. Historical KCORE
4 words; system-boot19 words (previous distinct-donor sum21). Two
fs_backing candidates are mutually exclusive. No new Policy verifier.

Five historical system-boot reference objects reassemble byte-identically.
Three further source-bound experiments, all counts decimal 36-bit words:
file_runtime TEXT1282->1278 (two donor ranges, readchar error and
DUP2 cursor promotion); fs_backing TEXT92->90 (root-write completion
reuses direct root-write completion); proc_swap_mres_v481 TEXT1528->1523
(includes V46 preflight three words plus new transfer-success two).
VFS V46 TEXT1130->1125 unchanged. Combined original vs experimental
TEXT4032->4016, 16 words, 8 additional vs V46. DATA/BSS unchanged.
The six transformed donor sites are source-reviewed, not automatically
admitted by the scanner. Remaining fs_mres one word and scheduler two
words not applied; scheduler investigation V344 remains separate.
No linked image or whole-RAM measurement, no timing claim.

Existing swap transfer V800 and backing dispatch DRM V1 fixtures pass
on PDP-6/KA10, reference/candidate, eight runs. Focused source-slice
FILE tests exercise DUP2 promotion success/refusal/missing descriptor,
READCHAR positive/EOF/error and stack restoration; root-backing test
patches actual root callback and checks write/error counters and return
values. Eight more native runs PASS. Stubbed leaf calls; not a full
kernel acceptance or independent coverage of every possible edge.

Research daimos-tools/research/p10super-p10fold-20261211-v48/:
exact small selector, patches, data/source hashes, native logs and
versioned SQLite snapshot dsh-functions-super-fold-v48.sqlite3,
integrity ok. Focused tests in daimos-testkit/tests/experiments/
daimos-p10super-suffix-20261211-v48.sh, -file.s and -backing.s.
Automatic source transformation, source/Policy closure and integrated
link/boot qualification remain open. No installation or merge.

<a id="p10super-p10fold-shared-branch-20261211-v49"></a>

## Shared conditional suffix analysis V49

2026-12-11. Experimental host tools; no production installation.

The V47 same-object conditional suffix enumeration is now a common
header implementation in p10-branch-v49.h, using the existing V42
shape predicates and p10-range-v49.h. The latter factors out the
P10FOLD V42 exact halfword/word/range equality functions; immutable
views borrow existing object and relocation-index storage. Equality
uses the same object identity for noninternal local relocations.
No separate equivalence verifier or new Policy admission.

Both experimental tool variants accept --branch-report, a standalone
advisory mode, streaming one object at a time. Report fields match
V47: path, branch offset, donor offset, anchor offset, decimal word
count, opcode, old target; instruction offsets/opcodes are octal.
No change to the normal plan format, no source or DOBJ rewriting.
Source closure, computed entries, skip-return semantics and existing
Policy still govern whether a reported candidate may be transformed.
The report modes agree on the valid historical corpus; malformed DOBJ
handling is not exhaustively compared between the two existing loaders.

### Evidence

Strict host C99 builds with -Wall -Wextra -Werror both PASS. All29
V36 hash-bound corpus groups have byte-identical branch reports in
both tools, matching all20 V47 candidate pairs. All58 normal V49
P10FOLD plans (min1/min2) byte-identical to prior greedy plans; all29
normal P10SUPER outputs byte-identical to V42. Shared branch report
fixture checks two positive cases (including one-word tail), named
entry, skip predecessor, indexed transfer (three exclusions).
Native PDP-6/KA10 span V36 fixture, invalid truncated plan rejection
and V1277 fold-plan fields all PASS.

Research: daimos-tools/research/p10super-p10fold-20261211-v49/.
Versioned header/tool sources, report and plan hashes, regression
logs, and SQLite dsh-functions-super-fold-v49.sqlite3 (integrity ok).
New regression: daimos-testkit/tests/experiments/
daimos-p10super-branch-report-20261211-v49.sh.

No new size saving in V49. V46-V48 experimental 16-word TEXT saving
stands at object level only; integrated link/boot and automatic
source transformation remain unqualified. DSH-specific work remains
paused. No installation, production source changes or merge.

<a id="p10super-p10fold-weighted-suffix-20261211-v58"></a>

## Exact weighted suffix selection V58

2026-12-11. Report-only object-size research; integration deferred.
Reuse V37 connected-component exact selector with a single optional
per-donor weight deduction. V57 exact range/shape census and min1
baseline conflicts retained. All V57 input hashes match. No new
instruction admission, source verifier or Policy. Existing cross-domain
JRST-COLD analysis requires explicitly named cold functions and emits
no fold plan. Current P10FOLD1 linker format supports FOLD, not a
retained-JRST replacement. No existing approved cold list found for
these three programs; do not infer coldness from an epilogue's shape.

### Exact selection in the reported search space

| Program | V57 upper bound | Directions | Donor intervals | Selected sites | Net words | Search nodes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DARC |35|87|21|11|24|65|
| DLINK |103|224|50|21|64|1521|
| OBJDUMP |31|42|17|8|20|39|

All searches complete. Donor ranges must be disjoint; at least one
anchor survives for each selected donor. Preserve baseline V57 donor
and anchor ranges. One retained instruction per donor is charged in
net_words. Exact only within the given report set and shape predicates;
no computed-entry or runtime qualification. These are projected savings,
not additional linked words. No new production or experimental DXR.

### Size versus number of added jump sites

Synthetic penalty weight k: maximize sum(length-k), k=1..6. k=1
maximizes net words; larger k discourages short folds. Net words always
sum(length-1), not the artificial objective. Not measured execution
cost or a complete cardinality-constrained Pareto frontier. DLINK
k=1:64 words/21 sites; k=2:62/19; k=3:48/12; k=4:36/8; k=5:20/4.
All18 searches complete. Tie breaking is inherited from V37 and does
not promise minimum site count among equal objectives. Frequency and
hotness must still be established by the existing Policy.

### Evidence

Reuse V37 test fixture and exhaustive subset oracle with cost0..3.
2003 comparisons PASS, including conflicts, shared anchors, cycles,
empty cases and random instances. This validates selection arithmetic,
not instruction semantics. No new native runs or linker admission.
Research daimos-tools/research/p10super-p10fold-20261211-v58/:
versioned weighted selector, reproducible census and tradeoff,
40 selected directions,18 tradeoff rows, input hashes, test log,
SQLite dsh-functions-super-fold-v58.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10fold-weighted-selection-20261211-v58.py.
No production edits, install, merge or DSH guest work.

<a id="p10super-p10fold-alternative-score-20261211-v67"></a>

## Folding-aware alternative scoring V67

2026-12-11. Research only; production integration deferred. V66
selected Libgcc members in both PDP-6 ABIs, with independently
qualified alternatives and one three-way comparison-routine slot.
Reuse V49 admitted group generation and V37 exact selection unchanged.
No automatic transformation, new instruction admission or verifier.
All recorded V66 inputs checked unchanged.

Score = sum(TEXT + DATA + BSS of selected members) minus exact
zero-cost fold words. Fixed fixture roots omitted from score. This
is not measured peak RAM, linker stripping, execution cost or a
universal link-size prediction. Exhaustively enumerate supplied
alternatives; no need to retain all plans. All 1152 searches complete.

| ABI | Combinations | Reference folded member words | Local minimum before fold | Best after fold | Worst locally minimal after fold |
| --- | ---: | ---: | ---: | ---: | ---: |
| native71 |768|964|981|949|951|
| raw72 |384|832|851|819|821|

Two equally small local choices per ABI; one global minimum per ABI.
Both best member lists and exact plans reproduce V66 fold-aware
selection byte-for-byte. Relinked DXRs/maps identical to V66 exact
links, images1857/1728, BSS553. Two DXRCHECK PASS. No new native runs;
V66 focused native qualification remains the relevant evidence.

Compare each alternative to its reference while holding all other
choices fixed. V65 cmpdf2 saves one local word but loses two fold
words: net -1 in all256 native71 and128 raw72 contexts. V66 cmpdf2
net +1 in all those contexts. Every other changed member's marginal
net gain equals its local gain throughout this particular search.
These findings are conditional on fixed V66 selected member sets;
not a claim for arbitrary archive extraction or new instruction
alternatives. Base multilibs, timing and broader corpus still open.

Research daimos-tools/research/p10super-p10fold-20261211-v67/:
score/marginal scripts, 1152 score rows, 19 marginal rows, alternatives,
best lists/plans, exact link hashes, SQLite versioned snapshot
 dsh-functions-super-fold-v67.sqlite3 (integrity ok).
No production changes, installation, merge or DSH guest work.

<a id="p10super-p10fold-jrst-plan-20261211-v76"></a>

## P10FOLD1 retained JRST extension V76b

2026-12-11. User explicitly requests extending P10FOLD1. Experimental
host implementation; no production installation or change to DSH.
V73 inputs verified, V75 research database extended.

### Plan contract

Retain P10FOLD1 header. Two six-field tab-separated record kinds:

    FOLD    donor-path    donor-off    anchor-path    anchor-off    words
    JRST    donor-path    donor-off    anchor-path    anchor-off    words

Offsets and lengths are octal, original pre-fold TEXT coordinates.
FOLD unchanged, JRST requires at least two words and saves words-1.
Donor word zero remains at its mapped position and becomes direct
JRST 0,anchor; donor entry and fall-through preserved. Delete remaining
words. Retained first word is not an unchanged anchor. Reject donor
range overlap and any anchor intersecting either donor kind. Existing
halfword relocation equivalence and shared P10FOLD shape admission
reused. Discard original relocation(s) on overwritten first word;
install JRST with final anchor address after ordinary relocation.
For base zero set RH DXR relocation bit or MRES RH relocation code;
fixed base has no new relocation bit. Existing --strip-unused discards
fold if donor or anchor is stripped, leaving retained donor original.
FOLD-only plans remain compatible; old readers reject unknown JRST.
No new verifier or general computed-entry/address-observer proof.

P10FOLD cross-domain -a read-only anchors supports optional -P output.
Existing -C cold-symbol policy unchanged: only explicit cold-list
matches admit one-JRST candidates. Without cold list no JRST emitted.
-x recognizes JRST ranges and conservatively excludes entire changed
donor ranges, including retained word zero. Also avoid overlap of new
donors with those ranges. Cross-domain plan contains selected new rules
only; no automatic combining of earlier plans. Distinct anchor/donor
sets required; DLINK remains final conflict checker. Linker consumes
explicit trusted plans and does not infer coldness. Normal -P without
-a remains zero-cost only. Intra-domain weighted V75 selection remains
report-only; no DSH cold list or per-site policy approved.

### Implementation and qualification

Initial V76 standalone tools based on older daimos-tools main host
sources. New fixture initially differed in local vs symbol relocation,
corrected by moving shared test value into separate object. Both
native JRST tests passed. V73 replay exposed old DLINK lacked
--strip-unused and older folder lacked V36 span fix. V76b selected
base DAIMOS/tools/host/dlink.c with dlink-strip-v1.inc and V49 folder.
Shared V76 jump predicate includes V42 common shape header; resolved
initial duplicate header definitions by reusing that header. Strict
C99 host builds. All changes isolated in versioned research sources
and patches. No production edits or new installation.

V76b testkit tests/experiments/daimos-p10fold-jrst-20261211-v76.sh:
synthetic explicitly cold named suffix, first-word symbol relocation,
entry and fall-through, reference8 -> folded6 image words, fixed and
relative DXR plus MRES relocation bit/code, five DXRCHECK, strip kept
anchor and stripped-anchor fallback, -x overwritten-anchor exclusion,
no-cold-list refusal to emit, short/skip/interior/overlap/changed-anchor/
stale plans rejected, native PDP-6/KA10 2/2 PASS. V1277 legacy parsing
PASS (seven malformed records); V36 span fixture PDP-6/KA10 2/2 PASS.
V73 original FOLD-only DXR10277 BSS933 and symbol map byte-identical
using V76b host linker, DXRCHECK PASS. No new DSH JRST image, coldness
measurement or full MRES runtime execution. Native DLINK unchanged.

Research daimos-tools/research/p10super-p10fold-20261211-v76/:
selected source/dlink-jrst-v76b.c, source/p10fold-jrst-v76b.c,
shared source/p10-fold-shape-v76.h, patches, logs, SHA inputs and
SQLite dsh-functions-super-fold-v76.sqlite3 (integrity ok).
No merge, production installation or Policy change. DSH remains V73
functional reference; V75 suffix coldness and admission open.
