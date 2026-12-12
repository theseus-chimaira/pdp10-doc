# PDP-6 GCC Phase H: narrow slot construction V1198

2026-12-10. In pdp10_dynamic_addr_expr_byte_pointer, the local
register/memory origin path used HRRZ, full-word ADDI, TLO. Carry out
of 18-bit Y can leak into I/X before installing P/S. V1190 uses
MOVEI of the indexed address, which prevents this, but generic
address materialization caused28 absolute performance regressions.
V1193 names and directly emits the existing masked indexed MOVEI
pattern (sum AND RIGHT_HALF) for nonextended local origins. It
also extends the existing V613 bounded no-carry proof to optimized
native6..8-bit residual runs, only where the actual P/S/I/X proof
succeeds. The at_uchar6 slot3 still requires the guarded carrier.

V1192 reuses V142b divmod oracle with exact emitted narrow functions
and raw synthetic pointer words, not out-of-object C accesses.
V1183 expected mismatches1728/12960; V1190 12960 exact checks.
V1193 V1195/V1197 17280 exact checks on AAP/SIMH across16 profiles;
all emitted bodies match H1024. H1024 548 exact/380 reused/96 fresh
changed PASS; -504 summed words,-35513106 ticks,unchanged stack,
zero absolute regressions. G462 exact assembly. at_char7 O1 24->18,
at_char8 16->12,at_uchar6 unchanged22. KCC shorter44/814; Os26/256
(8 additional relative losses), O2 156/256. Total -9811 summed
resident words vs V1038. Private candidate, production unchanged;
clean/legacy and remaining release gates open.

Manifest PDP6-GCC-PHASE-H-NARROW-SLOT-WRAP-20261210-V1198.json
SHA256 a5398ae68f9fdce050cbe37740813a831b6afef18146ca054be0f500040360b5.
