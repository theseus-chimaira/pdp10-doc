# Exact weighted suffix selection V58

2026-12-11. Report-only object-size research; integration deferred.
Reuse V37 connected-component exact selector with a single optional
per-donor weight deduction. V57 exact range/shape census and min1
baseline conflicts retained. All V57 input hashes match. No new
instruction admission, source verifier or Policy. Existing cross-domain
JRST-COLD analysis requires explicitly named cold functions and emits
no fold plan. Current P10FOLD1 linker format supports FOLD, not a
retained-JRST replacement. No existing approved cold list found for
these three programs; do not infer coldness from an epilogue's shape.

## Exact selection in the reported search space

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

## Size versus number of added jump sites

Synthetic penalty weight k: maximize sum(length-k), k=1..6. k=1
maximizes net words; larger k discourages short folds. Net words always
sum(length-1), not the artificial objective. Not measured execution
cost or a complete cardinality-constrained Pareto frontier. DLINK
k=1:64 words/21 sites; k=2:62/19; k=3:48/12; k=4:36/8; k=5:20/4.
All18 searches complete. Tie breaking is inherited from V37 and does
not promise minimum site count among equal objectives. Frequency and
hotness must still be established by the existing Policy.

## Evidence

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
