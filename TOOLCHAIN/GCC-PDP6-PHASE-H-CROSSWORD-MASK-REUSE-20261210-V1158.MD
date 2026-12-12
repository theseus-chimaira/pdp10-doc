# PDP-6 GCC Phase H: complementary crossing masks V1158

2026-12-10. V1154 changes the optimized full-width dynamic store in
pdp10_physical_scalar (expr.c). For residual b in 1..35, a low mask
(~0 >> b) clears the first word through its complement and directly
preserves the second word. The old second mask shift/complement is
redundant. Aligned stores bypass both preserving accesses. Widths
less than36 retain original lowering. No physical access count or
ordering change, including volatile.

H1024 vs private V1134:152 changed objects, fresh AAP/SIMH PASS;
600 exact and272 historical reuses against fixed production control.
-1022 summed resident words, -98763954 ticks, -28 summed stack words;
no absolute regressions. G462 assembly exact to V1134. V1157 uses
unchanged V202 observer:12 changed cells,192 marked accesses,576
ordered physical requests exact. KCC shorter52/814; Os18/256 and
O2 156/256 relative deficits unchanged.

V1154 is private candidate, not installed. Existing absolute policy
and outstanding V1143 layout decision unchanged. Clean production
and legacy DAS qualification not performed in this scope.

Manifest PDP6-GCC-PHASE-H-CROSSWORD-MASK-REUSE-20261210-V1158.json
SHA256 aea26ebeeff93b73543fe580b9748a6eda4cef02db7a1e97e045e1906cbe7537.
