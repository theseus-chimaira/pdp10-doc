# P10OBJOPT reviewed register copies V102

2026-12-11. Extend V101 source preparation with R025, preserving the
V92 census and exact V296 marker binding. MOVEI temp,ea / MOVE dest,temp
becomes MOVEI dest,ea only with an explicit reviewed exact source/object
pair, dead temporary, no preceding skip or interior entry. Preserve the
original octal constant or direct indexed address. No new verifier or
admission rule. R023 and R025 can coexist in one source alternative.

V92 historical corpus contains 82 R025 sites and zero R024 sites.
Many R025 matches preserve a live value; e.g. MAKE's indexed address
in AC6 is used later, and u_text_space has a preceding skip. Do not
apply blanket retargeting. Review the two MAKE variants of the same
stack-address site and the previously accepted V94 DSH script-copy.

Mixed R023/R025 generation reproduces eight historical DSH sites in
three byte-identical DOBJ files (V93 lexer/env and V94 mask2 execution).
All three V101 native R023 candidates also reproduce byte-identically.
Empty review, stale source hash and wrong rule regressions PASS.
Four scores and four links, DXRCHECK 4/4 PASS; two baseline DXR hashes
and maps match V90. Selected results:

| Domain | V90 image | V102 candidate | BSS | Fold |
| --- | ---: | ---: | ---: | ---: |
| Optimized MAKE |8561|8560|903|5|
| Reference-source MAKE |8644|8643|903|3|

One word per alternative build, not additive. No new branch, helper or
stack allocation. No new application runtime, peak or timing test.
DSH V100 remains the current image candidate.

Compiler investigation: recompiling current userland/exec/make.c with
the installed PDP-6 GCC and V81 flags reproduces R025 in make_expand_value.
The actual postreload/peephole2 RTL contains MOVEI (UNSPEC_ADDRESS,
SP-20), an AND with 262143 (RIGHT_HALF), then MOVE to AC1 and IOR of
the byte-pointer descriptor. The AND is still present in the machine
reorganization dump but absent in final ASM. The existing two-insn
stack-address/copy peephole cannot match the separated pair. The
existing pdp10.c upper-bit analysis already recognizes the actual local
MOVEI pattern; do not infer zero upper bits for all UNSPEC_ADDRESS uses.
The next compiler experiment should remove the redundant mask before
copy retargeting, using existing RTL liveness and address semantics,
with full-width/live-register/extended-addressing negative controls.
No compiler source change was made: the GCC checkout contains other
uncommitted changes. This is a reproduced missed optimization, not a
demonstrated incorrect-code defect.

Research p10super-p10fold-20261211-v102 retains generator, exact review,
compiler command/RTL evidence, selected plans and cumulative SQLite.
All 9012 V101 input hashes match; 9093 V102 inputs recorded; database
integrity OK. Regression in daimos-testkit/tests/experiments/
daimos-p10objopt-source-alternatives-20261211-v102.py.
No Policy, KCORE/MRES, production installation or merge change.
