# KCC ADD retargeting lifetime and dependency repair (V177)

## Qualified scope

V174 fixed the native V173 indexed-store witness by protecting incoming
ABI registers. V175 requalified the V174 host compiler in 48 PDP-6
matrix cells (12 existing fixtures, optimized/unoptimized, SIMH/AAP),
passed the complete hosted phase byte-identity suite (138 input/mode
cases, 24 separate-TU execution cells, 24 identifier and 24 UCN linkage
profiles, 180 constraint and 40 translation-limit diagnostics), and
built fresh KINIT/KCORE for the V172 D6FS snapshot with KCC. The kernel
was linked, not booted. Those broader phase and kernel results apply
only to V174.

A directed actual-producer test exposed additional wrong-code windows
in foldplus: MOVE from SP followed by cascaded additions; an allocated
source VREG, nonadjacent MOVE/ADD swaps, self-addition, an operand
reading the reordered destination, and a still-live intermediate AC.
V174 passes 68/140 of the bounded register/immediate controls. V176
consolidates the five destructive MOVE-source retargeting guards and
the early guard; it also checks discarded intermediate AC liveness and
operand dependencies before ADD reassociation. V176 passes 140/140.
Extending the controls to fixed AC15/AC16 exposes 16 further failures
(208/224). V177 uses the actual allocator range, not a special-case
SP exclusion: destructive reuse requires an allocator-owned, unreserved,
free AC, adjacent unskipped MOVE/ADD, no indirection and no address
read of the old destination. Reassociation requires a dead intermediate
AC and an independent operand. Reuse Register_Nopreserve, rfree,
before and rbinaddr; positive free-AC retargeting controls remain green.

## V177 verification

- Actual foldplus host producer, 16/64-entry rings, seven patterns,
  both ring starting positions, eight source/lifetime combinations:
  224/224 PASS, including wrap and positive optimization controls.
- Original V173 native C witness: 4/4 PASS (-O=gen/all, SIMH/AAP).
- Original V172 provider outcomes: 48/48 PASS (GCC/KCC x SIMH/AAP).
- Existing native PDP-6 matrix: 48/48 PASS, independent output directory.
- Existing V66X inactive-secondary-register and preserved-operand
  actual producer controls: 130/130 PASS.
- New test registered in pdp10-testkit, shared producer fixture harness
  reused. Script ownership audit: 1463 scripts, zero issues.

V177 host compiler relinks the clean V176 build with only ccopt.o
recompiled. SHA256 dbc1e5ae66d4d3d3238ce80a4a23bf9fbffd3be2dde483b77456e96ebc283dee.
Source patch against 3f7bc1f SHA256
c7bb1de6536b0fe4e1555b79e3a86783d2a4576f8128fd7a90d8e171d4b2b48d.
Exact corrected ccopt.c adopted in regular KCC checkout. No commit,
installation or native compiler self-hosting claim. Directed windows
exercise the actual optimizer and bounded register semantics, not an
exhaustive proof or a natural-C reproducer for every additional pattern.

Evidence HOME/tmp/kcc-v175-qualification.mMepW4FE (phase.log,
kernel-build.log, foldplus-v176-v174.log, foldplus-v177-v176.log,
foldplus-v177.log, permanent-v177.log, inactive-v177.log, matrix-v177.log,
source-v177.patch), HOME/tmp/kcc-index-store-v173.CKyRar and
HOME/tmp/d6fs-record-outcomes-v172.rqmCkY. Remaining: independent clean
V177 rebuild, phase and kernel rebind, affected assembly/linked size
and execution cost comparison; full matrix/native bootstrap and final
installation policy remain separate. V172 itself remains private.
