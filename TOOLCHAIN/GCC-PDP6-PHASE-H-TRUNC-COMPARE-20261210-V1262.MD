# PDP-6 GCC Phase H: lowpart comparison and residual reuse V1262

2026-12-10. V1254 retained three-step typed residual CSE facts but
extended lifetimes of full and truncated integer values, leading to
two additional saved ACs at O2/Os. V1257 tried a depth-limited
lowpart proof; assembly-only, no target function change. V1258
tracks required low bits through explicit lowpart SUBREG and
ZERO_EXTEND operations and valid CSE equivalence classes. Given an
explicit zero extension of the proved lowpart, equality/inequality
with the full SI register is equivalent to an AND/zero test of its
upper bits. Bound recursive exploration; use existing target
AND-zero conditional-jump pattern. Restrict to optimized local
Type166. No additional pointer-origin or alias assumptions.

H1024:548 exact/464 reused/12 fresh PASS; -76 summed resident words,
-1748360 ticks,unchanged stack,no absolute regression vs V1249.
G462 exact assembly. change() O1 106->98 (KCC83), O2/Os100->93.
V1261 uses existing V142b guest runner; 48 runs,82 36-bit input words
per run,328 record calls and902 comparison calls each, including
independent operands, signed extension and changed source controls.
All24 change bodies match original H1024 modulo local labels.
Not exhaustive of arbitrary RTL graphs. Other probes need not
trigger the rule. The private candidate shares an existing target
CSE compile guard; separate feature guard and integration review
remain before production promotion. KCC shorter36/814, Os22/256,
O2 156/256. Total -10983 summed resident words vs V1038. V1258
private candidate; no installation or new policy exception.

Manifest PDP6-GCC-PHASE-H-TRUNC-COMPARE-20261210-V1262.json
SHA256 6fe8528b476e0327f4edfbffa3bb7cb920bcae3eca4e60ce52df9e3ca32bfbf7.
