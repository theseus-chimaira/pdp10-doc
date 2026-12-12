# PDP-6 GCC Phase H: carrier reuse with HRR V1253

2026-12-10. V1249 extends V1119's bounded zero-Y carrier algebra
for the postreload allocation where the second result occupies
the first carrier. The second scratch is distinct from the original
base, first result and carrier, and dead after the sequence. Keep
the first five operations. Advance its carrier once, add original
base to the carrier in the second scratch, and restore only Y to
the carrier with HRR. This preserves the new LH and accumulates
both word increments modulo 18 bits; no type-derived I/X assumption,
new pseudo, extra scratch or stack slot. The original source and
first result are unchanged. V1248 was inspection only.

H1024:548 exact/472 reused/4 fresh PASS; -4 resident words,
-76296 ticks,unchanged stack,no absolute regression vs V1237.
All changes are O1 packed-record-byte-position-v48d. G462 exact
assembly. V1252 reuses V142b for 3540 checks on AAP/SIMH; both
results, canonical native widths 1/6/7/8/9/16/18, five Y values,
three X values. Exact emitted sequence matches all4 H1024 cells.
Not exhaustive of arbitrary encoded P/S or I=1. KCC change()
PDP6 O1 107->106 vs83; KCC shorter36/814,Os22/256,O2 156/256.
Total -10907 summed resident words vs V1038. V1249 private
candidate; production unchanged, no new policy exception needed.
Clean/legacy/release qualification remains open.

Manifest PDP6-GCC-PHASE-H-CARRIER-HRR-20261210-V1253.json
SHA256 e0adcd8d8d89d52c9a91d939284bc2c75d629538ac4bdc4bc11a57bc9da54750.
