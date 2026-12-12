# PDP-6 GCC Phase H: crossword common store V1544

2026-12-11. V1535 retains V1516 and recovers all twelve
KCC crossword store deficits. For a constant 9/18/27-bit field
offset in a live native9 continuous indirect record, direct IBP
preserves the actual byte origin under the V1236 valid-object
bounds contract. General typed pointer arithmetic, raw wrap and
address-taking are unchanged. Existing known-origin constant
slices and nonvolatile Os byte-deposit paths remain available.

V1529 removed three instructions per accessor. V1531 kept P-27
as the negative residual and reused the final data pseudo but
allocation alone gave no further improvement. V1533 LSHC raw
pair produced extra callee saves and absolute losses; rejected.
V1535 joins the aligned store and final crossing store, using
one address and value. The crossing path reads/writes first
word, reads second word, updates value and address, and falls
through to the common MOVEM. The aligned path writes once.
No extra memory request, no split of a volatile word access.

144 focused pass, -456 words/-26042680 ticks/0 stack. Full
H1024 both DAS modes pass,36 changed vs V1516: -496 words,
-28701060 no-fold/-28692860 legacy ticks,0 stack,zero losses.
Crossword -36/-34/-32 per O1/O2/Os profile; mixed align -4
per profile; SF param -3/-3/-4. G462 332 text exact,130
text-only changes, all objects exact in both DAS modes (V1541).
V1540 reuses the unchanged V202 observer with independent raw
word oracle: 24 model runs (12 paired),5184 marked stores,
17496 ordered requests. All 144 accessor bodies match H corpus
modulo local label names. All four byte origins, three offsets,
nine data values, both volatile modes. Exact paired traces,
including nonvolatile Os deposits. Aligned volatile one write,
crossing volatile R/W/R/W. AAP and SIMH value oracle PASS.

V1542 KCC6/814 from18 (778 GCC shorter,30 equal). All 12
crossword bodies now equal KCC25/26/27 words in O1 text counts;
the original V1291 experiment was not adopted. Remaining
mixed align main +2,bitfield displacement main +1,at_uchar6 +1
(each base and PDP6). Os4/256(strict32),O2 160/256(strict172),
O1 zero. Cumulative -1056 words/-72089418 no-fold or
-72097618 legacy ticks/-4 stack vs installed V1454.
V1535 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-CROSSWORD-COMMON-STORE-20261211-V1544.json
SHA256 249fcc1cd9f3f2c29a57fff47c44305e4ebe884fb0bfd968044a7b4f80b4d808.
