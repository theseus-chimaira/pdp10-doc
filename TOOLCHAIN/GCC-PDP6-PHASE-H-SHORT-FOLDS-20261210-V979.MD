# PDP-6 GCC Phase H: native loads and single residual steps V979

2026-12-10. V967 extends the existing physical accumulator
extension proof to the explicit UNSPEC_NATIVE_BYTE load/forwarding
contract. LDB clears all bits above the native byte width, so the
existing pre-shortening elision pass can remove a redundant extension.
V969 enables the already qualified single residual IBP for two-slot
pointers in every optimized Type166 mode. After the zero-remainder
test, no countdown or back branch is needed. Unknown selectors keep
carry protection; no record pointer is assumed to have word origin.
V968 generalized symbolic folding and V970 proposed a tied HRLI
combine pattern; neither adds focused savings. Excluded from V971.

V967: H1024, -248 resident words, no absolute/rank regressions.
V969: 908 exact,48 reused,68 fresh PASS;116 smaller/faster,4 lower
stack,-964 summed words, no absolute regression. O2 rank improves
4 dynamic-scalar-member profiles, O1/Os ranks unchanged.
V971 clean build reproduces all1024 V969 objects. Runtime/ABI unchanged.
V973 448 extra G assemblies exact,12 more objects exact,2 changed
short16 pointer scaling. V974 first replay used wrong startup;
V975 correct existing crt0.s and semantic_fail_id,4 guest PASS.
V972 native9/16/18 load and signed displacement fixture:32 candidate,
32 clean-build,32 installed guest PASS. V974 four prior fixtures128
guest PASS,1984 observed intervals/3400 requests,4 actual spills.
V976 only cc1 installed;116 postinstall exact,freestanding PASS.
V978 new registered8/8 PASS.

V966/V977 KCC label inventory: 814 spans, GCC shorter721->729,
KCC shorter71->65, equal22->20. Counts are textual instructions
not actual encoded words. All80 native71 GCC O1 faster,77 smaller;
Os smaller80/80. Short-window exploratory scan finds 222 adjacent
HRRZ-self/TLO windows in repeated optimized profiles; V970 does not
cover their actual RTL forms. Continue general 2--5 instruction
folds, preserving flags, memory accesses, skip boundaries and liveness.

Commit d959effe9b51967822b41dd5981340a3caa67d2c, not pushed.
cc1 SHA256 28d140aa2dc31ca4be15a69cc1a7c4abe1c4915752b0996639436687ed2803f4.
Manifest PDP6-GCC-PHASE-H-SHORT-FOLDS-20261210-V979.json SHA256 81cbc2d5a2eeb0586cd75ad4c1e221c283a7b2b99f22b8523c48494be5bd1beb.
