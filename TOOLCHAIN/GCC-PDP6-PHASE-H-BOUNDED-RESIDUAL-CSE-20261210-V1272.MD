# PDP-6 GCC Phase H: bounded base comparison and residual CSE V1272

2026-12-10. V1263 retains one/three-step residual equivalences;
H1024 -164 words,-3346568 ticks,+4 stack,4 Os stack regressions.
V1264 retains two/three-step equivalences; all H1024 objects equal
V1258. Neither retained. V1268 builds on V1263 and V1258 lowpart
proof. If FULL is BASE plus positive constant D, BASE has a valid
explicit ZERO_EXTEND equivalence into at most B truncation bits,
0 < D <= 2^B-1, and B < SI width minus one, the upper-bit-zero
comparison on FULL is equivalent to BASE <= (2^B-1)-D. Inverse
for inequality. Sum fits positive signed SI. Use existing branch
patterns; no general modular or signed-overflow assumption.
In change(), BASE is proved <=0777 before the final test, so the
incremented value need not stay live; compare BASE to 0776.

H1024:548 exact/464 reused/12 fresh PASS; -192 summed resident
words,-4158956 ticks,-4 stack,no absolute regression vs V1258.
G462 exact assembly. V1271 reuses V1261 fixture and V142b runner:
48 guest runs,82 input words per run,328 record calls and902
comparison calls; all24 change bodies identical modulo local labels.
Selected boundary controls, not exhaustive arbitrary RTL graphs
or increment values. Separate CSE feature guard and integration
review remain. change() O1 98->89 (KCC83), O2 93->73, Os93->77.
KCC shorter36/814,Os22/256,O2 152/256 (4 recovered).
Total -11175 summed resident words vs V1038. V1268 private
candidate; no production installation or policy change.

Manifest PDP6-GCC-PHASE-H-BOUNDED-RESIDUAL-CSE-20261210-V1272.json
SHA256 398663122473b3b56c160f73c3c8b3c9714eba0caab6e2098a8694249f46fdf4.
