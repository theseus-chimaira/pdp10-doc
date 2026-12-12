# P10OBJOPT production span reconciliation V86

2026-12-11. V37 operator decision retires strict 8K/9K fixed KCORE
size goals. Preserve approximately9.5KW production kernel. Operator
explicitly distinguishes already optimized fixed KCORE from immature
MRES. Primary benchmark24 domains: DSH V73,17 native programs and
variants,4 Libgcc multilibs,2 fixed KCORE representatives. KINIT7
separate boot domains;32 MRES representatives secondary exploratory
only, excluded from primary statistics. Preserve all63 object lists
and historical profile aliases. No new size-only KCORE campaign.

V80 already contains V35 compatible-subset selection. Rebuild V80;
compare production V35, unified greedy and exact across63 domains at
min1/2/20. 189 comparisons,166 byte-identical plans,23 improved
unified savings, no regressions,4 further exact improvements.
Primary72 comparisons:64 identical,8 improved (Libgcc),4 exact
improvements. Boot21:9 identical,12 improved. Secondary MRES96:
93 identical,3 improved. No lower unified scores.
Isolate existing V36 span correction on current production p10fold.c
in versioned research source; all189 bridge/unified plans identical.
V35 and V36 native fixtures PDP6/KA10 pass for both tools (8 tests);
bridge V1277 field regression passes. No new admission rules.

RAW PURE secondary experiment: original min20 plan empty, resident3253.
Reuse original module link, KCORE map and exports. Exact min20/16/12/8/4
saves197 words (5 folds, resident3056), min3 saves200 (6 folds), min2/1
saves202 (7 folds, resident3051). All8 links/DXRCHECK PASS. No new
JRST, BSS0. No runtime qualification or production policy change.
The min20 bridge/unified greedy score also197. Do not mix MRES gains
with primary score or change production minimum. No new boot/guest
qualification. No production source, tool or installed image changed.

V85 historical hashes preserved;2827/2828 match, sole drift census-v85.py
recorded old/new hashes in drift-v86.tsv. No recorded object/binary drift.
V86 research contains source, existing patch, comparative tables, plans
in recorded private directory, tiered manifest and cumulative SQLite.
