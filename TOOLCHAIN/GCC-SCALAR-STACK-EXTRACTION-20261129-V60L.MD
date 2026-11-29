# Narrow scalar stack extraction (v60l)

GCC `785cb021` repairs unsigned ZERO_EXTRACT of QI/HI scalar
stack slots. A DPB or HRRM initializes only the meaningful low bits;
scalar memory attributes do not prove the remaining bits are zero.
The old MOVE instruction selection therefore returned stale stack
bits when copying promoted arguments into unoptimized local homes.
The new local QI extraction uses LDB, HI uses HRRZ, and the extended
QI path uses MOVE/ANDI with an accurate two-instruction length.
No extra stack storage, library code or ABI changes.

The original pdp10-large-struct-return-v1.c passes 16/16 (four
historical O0 failures repaired). Testkit `4ff17e1a` adds
`gcc-scalar-extract-v60l.c`, using reused stack words and testing
byte and halfword parameters, mutation and aggregate return.
Baseline 33/44 PASS; candidate 44/44 PASS; installed combined 60/60.
Guard comparison 540 cells per version: 360 PASS, 72 compile_only,
108 pre-existing run_fail, identical exact status keys.

An additional experimental addressed-parameter source exposed an
independent optimized HI mixed-mode RTL ICE, preserved as
`gcc-addressed-stack-parm-ice-v60m.c` in the evidence directory.
It is not a passing regression and is not included in the 60-cell
acceptance. The original source was retained for follow-up.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h,
scalar-extract-before-v60l-v2, scalar-extract-stage-v60l-v2,
struct-return-stage-v60l, scalar-extract-guards-before-v60l,
scalar-extract-guards-stage-v60l, scalar-extract-installed-v60l,
install-v60l. Compiler-only local.tar.gz SHA256:
a97cff5de17104c0f8a3f0ef8a105c969f12609957bea0ab3c8b3cd17239cdfd
Installed cc1 SHA256:
e0344f95b29b46d1fd231591e9435f3759a778d8207654d8514860f5b5136e5c
No DAIMOS changes; extended execution and full-matrix sweep not tested.
