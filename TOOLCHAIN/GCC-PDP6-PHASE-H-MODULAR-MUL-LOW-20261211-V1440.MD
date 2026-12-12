# PDP-6 GCC Phase H: modular low multiplication V1440

2026-12-11. V1434 replaces the allocated MUL/canonicalize pair for
positive (2^a+1)*2^b constants by MOVE/LSH/ADD and optional LSH when
its high AC is dead, the input equals the high AC and the low result
is the adjacent AC. The exact modulo-36-bit result does not require
MUL sign reconstruction. No new registers, spill slots or runtime
helpers. Native speed pricing remains unchanged; optimized local
Type166 fallback only. V1179 broad ADD price is not retained.

V1427 and V1430 functionally passed H1024 but introduced respectively
2 and 6 absolute H losses; V1427 also 3 G size losses. Rejected.
V1434 H1024 248 exact/740 reused/36 fresh PASS,60 changed objects,
-272 resident words/-75141566 modeled ticks/0 stack vs V1418,
zero absolute losses vs V1418/V1038. G462 all object identical
(332 assembly exact/130 text changes). V1438 64 paired model runs,
459 independent modular products per run; 12 coefficients reached
new pattern in base O1/O2 for both ABIs. V1439 existing observer:
24 paired cells,2688 stores/8064 exact requests,all put_h bodies
match H1024 modulo labels. Not an exhaustive physical-access proof.

V1434 private candidate,-22275 summed H words vs production V1038.
General early cost tuning deferred. No rank census or production
installation. V1291 unimplemented, valid-domain and release gates
remain open; policy unchanged.

Manifest PDP6-GCC-PHASE-H-MODULAR-MUL-LOW-20261211-V1440.json
SHA256 39f5f2af4887f479398a240b998ab09a61cf4f79736ee51cfefa83bc6fe5bfba.
