# PDP-6 GCC Phase H: shared signed crossword shift count V1167

2026-12-10. V1159 reuses the negative residual in optimized full-word
crossing stores in pdp10_physical_scalar (expr.c). The complementary
shift count is 36 plus the negative residual, allowing existing LSH
indexed effective-address patterns to encode the addition. V1163
forms that count before the aligned zero test, eliminating the need
to keep the positive residual live across the branch. For the native
byte pointer path combine produces P-27 directly. Aligned stores,
narrower widths and physical access ordering retain their contracts.

V1159 H1024 vs V1154:152 changed objects, -968 words,-76464198 ticks,
0 stack delta; four Os cells +4053 ticks each, rejected under unchanged
absolute policy. V1163 H1024:600 exact/272 historical reused/152 fresh
AAP/SIMH PASS, -1774 resident words,-132950516 ticks,0 stack delta,
zero absolute regressions. Both G462 assembly exact to V1154 and both
V202 observer rebinds12 cells/192 marked accesses/576 requests PASS.
V1163 is the private candidate, 8862 fewer summed resident words than
V1038. KCC shorter48/814 textual label pairs; Os18/256 and O2 156/256
relative losses. Production unchanged; clean and legacy gates open.

Manifest PDP6-GCC-PHASE-H-CROSSWORD-SHIFT-REUSE-20261210-V1167.json
SHA256 4eecd0887ef276f3e3dbeccb579e635dd5589081bbdb0be7b3ecd8b2a20a3d61.
