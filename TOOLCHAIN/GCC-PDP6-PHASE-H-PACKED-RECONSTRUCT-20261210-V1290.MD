# PDP-6 GCC Phase H: reuse normalized packed16 loads V1290

2026-12-10. V1283 expresses exact16 conversion as AND but does not
eliminate the masks. V1284 preserves the full SI load result in a
conversion, but compare normalization adds another mask. V1285
uses AND in both normalizers, removes one mask in change() but
relocates/adds other masks. Assembly-only trials, not retained.

V1286 shares the established indirect packed scalar load helper for
unsigned 16-bit fields. Require optimized local Type166, actual
unsigned precision16, recognized field width16 and byte-aligned
nonvolatile indirect origin without dynamic displacement. Widening
into a larger integer container can use its normalized SI result.
Comparison operand helper accepts a direct field or one preserving
integer widening; bypass duplicate normalization only on success,
retain comparison mode/sign logic. Otherwise use ordinary expansion.
No change to the byte load algorithm, no memory widening or repeated
operand evaluation.

H1024:548 exact/464 reused/12 fresh PASS; -40 summed resident words,
-750780 ticks,unchanged stack,no absolute regression vs V1278.
G462 exact assembly. V1289 reuses V1261 fixture and V142b runner:
48 guest runs,82 input words per run,328 record calls and902
comparison calls; all24 change bodies match H1024 modulo labels.
Selected controls, not exhaustive arbitrary expression contexts
or field layouts. change() O1 86->83 (KCC83), O2 72->68, Os76->73.
KCC shorter34/814,Os22/256,O2 152/256. Largest remaining KCC gaps
are v186 crossing stores and v59x main, five instructions each.
Total -11235 summed resident words vs V1038. V1286 private
candidate; no production installation or policy change.

Manifest PDP6-GCC-PHASE-H-PACKED-RECONSTRUCT-20261210-V1290.json
SHA256 04919b2ed1c9d944c5623cc2cad5a915c9c859fadb2095722d800114f871aff8.
