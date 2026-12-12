# P10SUPER/P10FOLD shared suffix census V45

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
