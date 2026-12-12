# PDP-6 GCC Phase H: KCC-guided native halfword access V677

2026-12-09. KCC remains a frozen optimized comparison compiler. V666
matches assembler labels in all 80 non-disqualified native71 cases.
814 matching label spans, 132 KCC shorter, 658 GCC shorter, 24 equal
by textual instruction lines, not object size or execution time.
Review unmatched, cloned and inlined code separately. The highest
positive deltas include scalar-domain local_uh/local_sh (99/96),
packed-record-byte-position change (86), addressed-stack-parm copy_v60l
(71), scalar-domain index_store_sh/uh (68), scalar-store h_address (67).

V667 extends the existing native subword MEM path to dynamic indices
of declared one-dimensional native18 arrays, under Type 166 optimize.
An architectural selector is known, so generic S=1 load/store dispatch
is unnecessary. No pointer conversion ABI change, no global flag
change, no arbitrary pointer inference. Keep constants and other
representations on prior paths. V639 narrow HI Combine candidate
(V645) included, separately qualified and committed.

| Fixture | Level | V638 words | V667 words | Saved |
| --- | --- | ---: | ---: | ---: |
| scalar-domain-v172 | O1 | 2846 | 2303 | 543 |
| scalar-domain-v172 | O2 | 2785 | 2246 | 539 |
| scalar-domain-v172 | Os | 2661 | 2120 | 541 |
| scalar-store-v138 | O1 | 1044 | 880 | 164 |
| scalar-store-v138 | O2 | 1031 | 867 | 164 |
| scalar-store-v138 | Os | 1003 | 839 | 164 |

PDP6 ABI71, repeated base and raw72 profiles show the same word deltas.
All 24 native18 and four Combine cells smaller and faster; 996 exact.
O0 unchanged. Across 1024 repeated cells resident delta -8468 words,
not a single-program savings. Stack 1008 equal, 12 lower, four higher.
The latter scalar-domain Os cases cost one more stack word while
saving 541 resident words and 215088188 model ticks each. Explicit
RAM-first trade-off, no size/time regression vs V638. O2 still not
universally fastest, and all 36 size ties remain open. No tolerance.

| Criterion | Strict win | Equal | Deficit |
| --- | ---: | ---: | ---: |
| O1 vs O0 time | 256 | 0 | 0 |
| O2 vs other levels time | 88 | 16 | 152 |
| Os vs other levels resident words | 190 | 36 | 30 |

KCC O1 comparison: 80/80 remaining candidates faster under GCC;
KCC smaller in 16 instead of 18, KCC lower stack in 19. Scalar-domain
KCC 2620 words vs GCC 2303 (previously 2846); scalar-store KCC 1046
vs GCC 880. GCC modeled time savings increase from 70.30 to 72.57
percent and 57.23 to 60.03 percent respectively. Eight near-miss
cells unchanged, no final equivalence claim. 36 size ties and 50
small wins (<=5 words OR <=1 percent) tracked, none trivial approved.

V668 additional 462 G objects exact. V669 clean full production build;
all runtime files and 11 generated machine files exact. V672 all
1024 H objects exact; V673 462 extra G objects exact. New alias
fixture V670 tests signed/unsigned dynamic indices, odd array lengths,
neighbor preservation, assignment results, escaped pointers, volatile
and stack arrays. First harness link lacked __test_exit, fixed before
V671 and V674: each 16 profiles x two emulators passes. V675 promotes
only cc1 with saved V638, 16 exact postinstall objects and freestanding
selector audit pass. V676 fixture registered; eight regular SIMH
postinstall cells pass. Original host driver/collect2/tradcpp0 retained.
KCC unchanged. Source commits 0a1372556ba42b545219965aee26846136506619 and a8f0672097095a8465d5df2d326e001428d1d1e1, not pushed.

Next examine addressed-stack-parm copy_v60l, scalar-domain local
functions and indirect-record-index direct halfword access. GCC
record pointers may themselves carry selectors; KCC word-coordinate
sequences cannot simply be substituted without representation proof.
Continue the inventory, including weak wins and ties. H remains open.

Manifest PDP6-GCC-PHASE-H-KCC-GUIDED-NATIVE18-20261209-V677.json
SHA256 9d08f337ea9b435add52ed0f163cb7a0c6c9904acfe0099833c381dab9f6c891.
