# Phase H: optimized KCC comparison V644

The user restored the optimized KCC comparison. O1 must be faster than
O0 and comparable optimized KCC; the existing O2 and Os criteria remain.
Use the same frozen source, native71 ABI, CPU profile, startup and AAP V3
observation interval. KCC has all normal optimizations enabled by default.
The 128 raw72 groups are not comparable without an independent ABI proof.

V642 screened all 128 native71 groups. 68 passed both emulators, all faster
under GCC O1 (1.20 to 76.68 percent less model time, median 44.31 percent).
GCC O1 was smaller in 50 and larger in 18 of those comparisons. 44 compile
gaps and 16 guest failures are excluded from timing acceptance. V643 confirms
all 16 failing AAP results on SIMH. Distinguish unsupported GNU extensions,
layout incompatibility and compiler defects. Repair confirmed compiler bugs
directly. Successful self-checks alone do not prove all semantic equivalence.
Weak wins <=15 percent are diagnostic only. No H completion claim.

Manifest: PDP6-GCC-PHASE-H-KCC-POLICY-20261209-V644.json
SHA256 cdb099014e88f189a9cd5659133c3abff707c9c79051b6261a18eb9115a4fb27.
