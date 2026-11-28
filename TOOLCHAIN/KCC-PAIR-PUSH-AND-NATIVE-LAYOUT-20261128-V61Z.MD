# KCC v61z: pair-push operand correctness and native large layout

KCC 01fe517, testkit 2cd55e2a, based on v61y.

## Optimizer defect

rrpre2 in cccode.c folds an adjacent DMOVE R,S followed by PUSH P,R
into a high-word push and a low-word load. The PTA_REGIS branch
incremented the load source but failed to redirect the PUSH from
the removed destination to the original source. Both historical
990525-1.c and pdp10/strct-1.c reproduced this after store forwarding.
Set np->Pr2 to the original p->Pr2 before incrementing it. Require
the unskipped high-word destination to be the pushed operand.
No optimization is disabled; no calling convention is changed.

In both optimized PDP-6 historical programs, the entire assembly
difference is PUSH 17,6 -> PUSH 17,3; all other instructions unchanged.
Native application text remains 55 and 58 words respectively.

## Layout and target assumptions

The original 991014-1.c uses 8*sizeof(size_t) for its bit-width
calculation and compares a null-derived word pointer converted to an
integer against a C-byte count. The emitted sizeof(union) and
sizeof(struct) constants equal the test's expected sizes. The word
offset of the int member is half the short-array element count;
the expected C-byte displacement is twice that count, a factor
of four. The synthetic displacement also exceeds a local 18-bit
address. This is not a valid test of a PDP-10 byte-linear pointer
representation. Preserve the original source and failure identity.

The independent kcc-large-layout-v61z.c fixture uses CHAR_BIT,
sizeof and the existing _KCC_offsetof operator to check large type
sizes and C-byte offsets without allocating the huge object or
constructing an unrepresentable address. Passes all 22 configurations
on both baseline and candidate. The installed minimal stddef.h lacks
offsetof; full standard offsetof support is not implemented here.

980526-2.c also assumes 32-bit truncation (0x15800078). The mathematical
shift/or result is 0x48d15800078, whose 36-bit unsigned residue is
0xd15800078; its original signed left shift overflows. Do not change
native integer width to satisfy that oracle. Original source retained.

990127-2.c remains failing in optimized configurations: constant folding
emits a host-precision double result, whereas the unoptimized program
executes target arithmetic. Investigate target-precision floating
constant evaluation separately; no numeric fix in this batch.

## Verification

Focused original aggregate tests: 22/44 -> 44/44.
New independent kcc-pair-push-v61z.c: 11/22 -> 22/22; includes
full-width unsigned words, initialized local and compound literal
aggregates, split ABI and stack-only arguments.
The two final fixtures together: 33/44 -> 44/44.
Initial fixtures were corrected and replayed separately (the first
pair fixture did not reproduce the bug, and the first layout fixture
used the absent offsetof macro).

Runtime replay 416 cells: 303 pass / 101 run_fail / 12 timeout ->
325 pass / 79 run_fail / 12 timeout. Exact 22 recovered identities,
all original aggregate failures, none added.
Historical 1042-cell replay unchanged: 892 pass, 84 compile_fail,
66 run_fail; all 150 exact failure identities unchanged.

Host-built KCPP/KCC1 assembly identical to integrated compiler on both
new fixtures, opt/noopt. Full KCPP/KPARSE/KGEN/KOPT output identical
without optimization; all four full-phase programs execute on PDP-6.
Existing exact 27-bit floating phase transport passes opt/noopt.

## Native footprint

Same v61y cross-compiler, PDP-6, native text words:
cccode 7307 -> 7324 (+17); data 1 and BSS 0 unchanged.
No permanent state or generated application growth. Full native
self-hosting, peak RAM and timing remain unmeasured.

Evidence: HOME/tmp/kcc-large-layout-v61z.iMmxpW.
The oversized 4926-cell paired guard sweep was stopped due to CPU
oversubscription; not included in acceptance coverage. A fresh
narrower 48-source, 762-cell paired guard replay uses the final fixtures.

Final guard results: 762 cells, baseline 692 pass, 22 compile_only,
44 run_fail, 2 link_fail, 2 policy_fail; candidate 725 pass,
22 compile_only, 11 run_fail, 2 link_fail, 2 policy_fail.
Exactly 33 failure identities removed, none added. Remaining failures:
990127-2.c (11), pdp10/strct-varg-1b.c (2 link), abi-first-call-lifetime.c
(2 policy). The 33 recovered cells include the 22 historical aggregate
cells and 11 new pair regression cells, not 33 additional original failures.
Runtime remainder recorded in
pdp10-testkit/manifests/PDP10-KCC-RUNTIME-REMAINING-20261128-v61z.tsv.
The split-phase guards are registered by testkit 238acd3b.

Installed integrated compiler via install-v61z/local.tar.gz in PDP10_PREFIX.
Executable SHA256 ffa5d1b7da651cbccac2543d5ea44b84cfb8d816bfb240a9fadcd2a651a41794.
Archive SHA256 10eeb9610f939fd0dd4c9621ed29bb15c874024712634ae786ee2211447cf5e1.
Previous executable retained at install-v61z/previous-kcc-v61y.
Native phase executables and runtime libraries not replaced.
