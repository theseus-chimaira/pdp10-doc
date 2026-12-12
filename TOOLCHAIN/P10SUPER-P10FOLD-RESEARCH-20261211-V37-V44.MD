# P10SUPER and P10FOLD research V37-V44

2026-12-11. Host research only. No installation or merge. Word counts
are decimal 36-bit words unless explicitly octal. DSH-specific size
optimization remains paused as recorded in DAIMOS project state V344.

## Exact selection and search scalability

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

## Shared shape code and negative results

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

## Evidence

Versioned research trees in daimos-tools/research/p10super-p10fold-
20261211-v37, -v38-v41, -v42 and -v44. Latest SQLite snapshot
-v44/data/dsh-functions-super-fold-v44.sqlite3, integrity_check ok.
Existing testkit V36 and V1277 tests reused; V37 exact selector test
in tests/experiments/daimos-p10fold-selection-20261211-v37.py.
All changes remain experimental, not installed or merged.
