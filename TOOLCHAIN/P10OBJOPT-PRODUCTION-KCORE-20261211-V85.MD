# P10OBJOPT production KCORE recheck V85

2026-12-11. Recheck local production V20261211.35-P1 (HEAD69961388
plus integrated working-tree changes; production diff captured).
V83/V84 kernel measurements superseded. Mutable-memory compression
retired, RAW PURE opt-in retained. No production modification.
Six private profile builds match staged production KCORE and KINIT
DXRs exactly. Initial 32K reconstruction used DCS/GE overrides rather
than the production overlap-boot configuration; rejected reference,
corrected using KINIT_OVERLAP_BOOT_V20261210_5=1. Use recorded configs.

| Profile | Fixed resident | BSS | Configured KCORE+MRES | Strict gap |
| --- | ---: | ---: | ---: | ---: |
| PDP6 GCC lowmem disk |9552|271|17761|1411|
| KA10 GCC lowmem disk |9568|272|17647|1427|
| KA10 KCC lowmem disk |9568|272|17761|1427|
| PDP6 full auto |9552|271|24007|1411|
| PDP6 overlap 32K |9552|271|17761|1411|
| PDP6 RAW PURE tape |9552|271|19766|1411|

All decimal words, configured totals not actual installed/peak memory.
Strict maximum fixed span8141. End022602/022622, still fails strict 8K.
Production V35 compatible-subset folder min1 saves71 words in all six
profiles. V80 exact selection within current scope also saves71;
no additional realized size gain. Candidate KCORE bytes/maps differ
(anchor/donor selection), not interchangeable qualified references.
102 reference links replay byte-identical with maps; 96 KCORE/MRES
candidate links keep sizes, original module plans with new KCORE map.
Existing low-core checks pass. 178 DXRCHECK, V1277 field regression
and V35 native selection PDP6/KA10 2/2 pass on production folder and
current source-built host DLINK. No new full guest run or acceptance
of alternate exact kernel. Previous production 32K guest PASS is
recorded separately in PROJECT-STATE, not a result of V85.

Whole-domain min1 fixed KCORE75 vs71, only four extra words outside
current scope, min2 60. Full configured domains min1 183 vs124
(59 additional, includes KCORE4). Lowmem PDP6 133 vs92 (+41),
KA10 129 vs90 (+39); optional RAW PURE 328 vs114 (+214), including
202 in purev1612 MRES. Report only; no scope expansion. KINIT early
min1 PDP6 lowmem51/full58/RAW PURE57, KA10 GCC51/KCC17, late0.

108 profile analysis domains deduplicated by ordered object bytes
into41 kernel/KINIT representatives, preserving all profile aliases.
Suffix analysis preserves exact existing-scope KCORE plans and
original MRES folds, assumes min1 for KINIT. 17 nonempty representative
domains,102 completed weighted searches,271 sites/670 net words
across distinct representatives (not a single system configuration).
Fixed KCORE78 words/39 JRST sites per CPU, down from V83/84 151/149.
RAW PURE MRES16, swap86, full KINIT early102. No coldness proof or
JRST admission; do not sum overlapping report-only schemes.

All previous22 nonkernel reference domains (DSH V73 primary,17 native,
4 Libgcc) rerun with exact input hashes. DSH still41 fold words min1,
36 min2. No fresh userland source build, guest rerun or new image gain.
Old V84 903 hashes unchanged. New manifest63 unique domains plus108
profile aliases. Historical V84 preserved in cumulative database.
Research directory p10super-p10fold-20261211-v85; source snapshots,
recorded build configs, inputs, plans, logs and SQLite integrity OK.
Production P10FOLD V35 implementation is newer than experimental
P10OBJOPT V80 greedy path; reconcile before productive integration.
No installation, merge, or verification-policy change.
