# DSH literal-pool sharing V71c

2026-12-11. Targeted optimizer research on V70 combined retained32
objects. No productive source or tool changes. V70 input hashes
verified. Reuse V222 unexported end-of-explicit-TEXT marker and V295
DOBJ reader. All32 marker objects reproduce the originals byte-exact.
148 automatic TEXT literal words,127 absolute,21 relocated;23 raw
value duplicate groups,32 duplicate absolute words (22 groups spanning
objects). Counts are accounting, not an arbitrary aliasing permission.

## Explicit frame descriptor pool witness

14 repeated numeric [n,,n] descriptors used by MOVE AC0/AC7 or
ADD/SUB AC17, 143 read operands in13 consumers; append14 constants to
permanent frame helper TEXT after its final JRST, before reclaimable
startup DATA. Keep all other literals, no new instructions or calls.
Initial V71 and V71b generator variants REJECTED: DAS numeric pair
literals [10,,10] and [010,,010] both assemble octal halves, but .word
10,,10 assembles decimal halves. V71 incorrectly emitted bare .word
numbers; V71b incorrectly changed bracket input radix. Targeted DAS
probe establishes actual behavior. V71c retains bracket octal parsing
and emits explicit leading-zero octal .word halves. Invalid variants
and measurements preserved separately; never select them by size.
All143 V71c new symbol operands have same original opcode/AC and
same actual original literal value in DOBJ (125 TEXT and18 executable
DATA locations), zero symbol addends. This is a fixed witness regression,
not a new general aliasing verifier or admission rule.

| Variant | Image | BSS | Fold words |
| --- | ---: | ---: | ---: |
| V70 reference |10339|830|41|
| V71c plain |10358|830|0|
| V71c folded |10317|830|41|

Raw TEXT9309->9287. Exact and greedy plans agree, DXR identical.
Three corrected DXRCHECK PASS, existing V359 startup adjacency
conditions PASS including non-PURE condition. Common constants are
permanent resident before startup DATA. No extra jump instructions.
Existing V127 standalone native getopt fixture with actual V70
reference and V71c shared pool sources, PDP-6/KA10 4/4 PASS.
No claim of full DSH guest, frame/heap pressure, timing or peak RAM
qualification; native test runner assembler settings not proven equal
to the full link's DAS -F -C. Need77 more words to <=10240,78 strictly
below; 18 words to strictly below10300. V359 integrated remains10343.

## Recomputed suffix census after pooling

V49 P10SUPER global score0, one remaining advisory peephole word.
Reuse V45/V58 shape and selection.161 exact pairs,266 one-JRST
directions,63 compatible donor intervals,87-word interval-only bound.
Exact26 sites/59 net words (718 nodes), all six penalty runs complete.
Projected10317-59=10258; not linked. Cold-symbol Policy still applies;
no automatic literal transformation or retained-JRST plan. All other
potential duplicate constants require separate review. Prefer existing
Policy and explicit literal provenance over a new verification scheme.

Research daimos-tools/research/p10super-p10fold-20261211-v71/:
marker census, corrected and rejected source variants, 143 fixed
operand comparisons, link records, suffix reports, hashes, native log,
SQLite dsh-functions-super-fold-v71.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-dsh-literal-pool-20261211-v71.sh.
No production changes, installation, merge or DSH guest work.
