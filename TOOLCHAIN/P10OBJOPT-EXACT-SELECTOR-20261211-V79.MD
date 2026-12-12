# P10OBJOPT exact zero-cost selector V79

2026-12-11. Continue V78 unified optimizer. Experimental host C99
library p10objopt-select-v79.c/.h, called directly by fold module.
Existing group admission and all instruction/relocation rules retained.
No new verifier or change to Policy. No Python required for selection.

    p10objopt fold --exact -m 1 -P fold.plan object.dobj ...
    p10objopt analyze --exact -m 1 -P fold.plan object.dobj ...

Greedy remains default. Exact mode single-domain only; cross-domain
JRST policy and output unchanged, --exact with anchors rejected.
Collect unique donors and candidate anchors from admitted groups.
Union components across donor overlaps and potential anchor blockers.
Search each independently, branch on longest available donor, reject
branches that destroy every anchor of a selected donor. Weighted
interval scheduling provides an upper bound ignoring future anchor
conflicts. One reused DP scratch array, donor states and recursion;
no per-node conflict matrix. Workspace scales with donors and explicit
anchor alternatives (potentially quadratic in group size); setup and
search still need large-corpus benchmarking. One million node limit;
return nonzero and do not emit partial plans on exhaustion. An existing
output file is not removed on search failure; caller must check status.
Tie directions need not match Python. No additional jump introduced.

## Qualification

2003 exhaustive small cases, two forced search-limit cases, 58 V37
historical group files and16 current V78 domain/minimum combinations
match reference scores. Tests independently check selected intervals
and anchor survival against admitted groups. V37 historical DSH
min1 greedy88 -> exact91, min2 86 ->89, no new historical relink.
All8 current corpora equal greedy scores. Current min1 image/BSS:
DSH10277/933, DLINK5355/73, DARC2194/557, OBJDUMP2676/45.
Four Libgcc multilibs save29/32/29/32 words (base/PDP6/base raw72/
PDP6 raw72) in candidate plans, not newly linked or natively run.
16 DXRCHECK PASS for current greedy/exact min1/min2 links; DSH
startup adjacency checks PASS. Exact DSH23 folds/41 words/54 nodes,
combined analyze emits identical exact plan. Native V36-derived
exact span regression PDP-6/KA10 2/2 PASS; V76 JRST legacy regression
2/2 PASS and V1277 field regression PASS. Source refinement removed
unsafe pointer-to-pointer casts in realloc helper and unused state;
final build repeats selector and current comparisons. No new full DSH
guest run or memory/timing claims. DSH may have different anchor
choices, so equal image sizes do not establish byte identity.

Research daimos-tools/research/p10super-p10fold-20261211-v79/,
standalone Makefile, full versioned sources, selected plans, logs and
SQLite dsh-functions-super-fold-v79.sqlite3 (integrity ok). Tests in
daimos-testkit/tests/experiments/daimos-p10objopt-{select,current,
exact-span}-20261211-v79.*. V78 recorded inputs verified. No installed
tools changed, no git merge. Next: joint instruction/folding scoring,
weighted JRST selection under existing policy, literal pool automation.
