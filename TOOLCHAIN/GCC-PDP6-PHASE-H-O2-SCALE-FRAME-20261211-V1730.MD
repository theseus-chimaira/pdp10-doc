# PDP-6 GCC Phase H: O2 modular scale and frame destination V1730

V1710 extends proved symbolic origins, rematerialization and CSE
expiry to O2: 256 PASS, -6316 words/-2355005993 ticks/-72 stack
vs V1693, 20 stack losses. V1712 adds single-register GIV grouping
and attempts atomic scale for O2: -6504/-2414566391/-108, eight
stack losses and two mixed-grid size/time losses. Both rejected.

V1715 isolates atomic scale selection, separates V1434 coefficient
decomposition from its legacy post-reload guard, and uses the
existing native timing cost model for profitability and RTL costs.
256 PASS, -268/-47291929/-36, four copy-related losses. V1718
post-reload peephole matches a dead modular product, transfer and
frame selector. It computes the product in the final selector AC,
requires dead intermediate registers, disjoint source/destination
and independent address; existing scratch reused. Removes two
copies per matched sequence without extra live registers.

H1024 both modes PASS,20 O2 objects changed,zero absolute losses
vs V1693 and V1454. Nofold -280 words/-47527399 ticks/-36 stack;
legacy -280/-47527649/-36. Cumulative vs V1454 nofold
-11312/-3773729225/-340; legacy -11320/-3777655063/-340.
G462:459 text exact,1 comment-only change,460 object exact;
two short16 O2 changes each -13 words/-66625 ticks/-4 stack,
replayed both DAS modes and both emulators.

V1723 32 guest PASS,612 products/run. 16 coefficients reach new
atomic RTL at candidate base O2 and both Os architectures; native
PDP6 O2 standalone fixture does not reach that pattern. V1727
reuses V206 observer and exact measured SC parameter H objects,
8 PASS,128 intervals,384 requests, including private parameter
storage. Other object accesses/selector table reads not observed.

Policy V1709 unchanged. Os0/256 (28 ties),O1 0/256,O2 166/256
(12 ties),KCC0/814 (30 ties). Next: resolve broad symbolic/GIV
stack losses and prevent new relative Os deficits, then requalify.
Private candidate; V1454 installation unchanged; clean release
still pending. Earlier experiments retained in manifest.

Manifest PDP6-GCC-PHASE-H-O2-SCALE-FRAME-20261211-V1730.json
SHA256 8456c2b31dbf7d385680969496f374dfc77464e9f80b68ea5d5cee3ba55bf4e4.
