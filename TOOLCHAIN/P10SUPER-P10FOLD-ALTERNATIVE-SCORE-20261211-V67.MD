# Folding-aware alternative scoring V67

2026-12-11. Research only; production integration deferred. V66
selected Libgcc members in both PDP-6 ABIs, with independently
qualified alternatives and one three-way comparison-routine slot.
Reuse V49 admitted group generation and V37 exact selection unchanged.
No automatic transformation, new instruction admission or verifier.
All recorded V66 inputs checked unchanged.

Score = sum(TEXT + DATA + BSS of selected members) minus exact
zero-cost fold words. Fixed fixture roots omitted from score. This
is not measured peak RAM, linker stripping, execution cost or a
universal link-size prediction. Exhaustively enumerate supplied
alternatives; no need to retain all plans. All 1152 searches complete.

| ABI | Combinations | Reference folded member words | Local minimum before fold | Best after fold | Worst locally minimal after fold |
| --- | ---: | ---: | ---: | ---: | ---: |
| native71 |768|964|981|949|951|
| raw72 |384|832|851|819|821|

Two equally small local choices per ABI; one global minimum per ABI.
Both best member lists and exact plans reproduce V66 fold-aware
selection byte-for-byte. Relinked DXRs/maps identical to V66 exact
links, images1857/1728, BSS553. Two DXRCHECK PASS. No new native runs;
V66 focused native qualification remains the relevant evidence.

Compare each alternative to its reference while holding all other
choices fixed. V65 cmpdf2 saves one local word but loses two fold
words: net -1 in all256 native71 and128 raw72 contexts. V66 cmpdf2
net +1 in all those contexts. Every other changed member's marginal
net gain equals its local gain throughout this particular search.
These findings are conditional on fixed V66 selected member sets;
not a claim for arbitrary archive extraction or new instruction
alternatives. Base multilibs, timing and broader corpus still open.

Research daimos-tools/research/p10super-p10fold-20261211-v67/:
score/marginal scripts, 1152 score rows, 19 marginal rows, alternatives,
best lists/plans, exact link hashes, SQLite versioned snapshot
 dsh-functions-super-fold-v67.sqlite3 (integrity ok).
No production changes, installation, merge or DSH guest work.
