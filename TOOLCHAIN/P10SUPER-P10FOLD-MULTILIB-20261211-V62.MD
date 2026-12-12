# Complete Libgcc multilib folding census V62

2026-12-11. Research only; production integration deferred. Enumerate
all four installed GCC multilibs, separate architecture and integer ABI.
Reuse V61 byte-preserving DARC member extraction, V295 reader, V49
P10SUPER/P10FOLD and V37 exact selector. No change in admission Policy.

| Multilib | Members | TEXT | DATA | BSS | Zero-cost fold words | Sites |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base native71 |56|2322|170|4|29|7|
| PDP-6 native71 |56|1808|170|4|32|7|
| Base raw72 |54|2147|170|4|29|6|
| PDP-6 raw72 |54|1639|170|4|32|6|

All decimal words. 220 member instances,7916 TEXT. ABI tags native71
0/71, raw72 0/72; no mixed tagged ABI links. Eight exact min1/min2
searches complete and match greedy scores. P10SUPER global score0 in
all four archives. Four branch directions per archive, one advisory
peephole word per PDP-6 archive; none transformed. Savings conditional
on coexistence of selected donor and anchor, not archive-size savings.

## Paired arithmetic fixture

Reuse V61 C test (positive, negative, zero double mul/div). Compile
separately with target arch and ABI flags. For each variant four
explicit members in original extraction order reproduce archive-linked
DXR/map byte-identically. Regenerate min1 member-only plan. Base
native71/raw72: common 15-word prefix, image662->647. PDP-6
native71/raw72: common18-word suffix, image366->348. BSS519 each.
No extra JRSTs. Twelve DXRCHECK PASS; initial command-line ordering
error corrected (fold option before inputs). All16 native standalone
reference/folded runs on PDP-6 and KA10 PASS and each DXR exactly
matches paired fixture image. Raw72 fixture has no long-long arithmetic;
this validates selected double helpers, not the complete raw72 ABI.
Remaining14 words per archive not natively qualified. No new archive
resolution machinery, no installed libgcc modification, no timing
or full application qualification. V61 PDP-6 gain reproduced, not new.

Evidence daimos-tools/research/p10super-p10fold-20261211-v62/:
reusable extractor, four manifests and hashes, plans, exact groups,
reports, matrix, links, input hashes, native log, SQLite versioned
snapshot dsh-functions-super-fold-v62.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10fold-multilib-20261211-v62.sh
reuses V61 C fixture and checks exact image identity.
No production changes, installation, merge or DSH guest work.
