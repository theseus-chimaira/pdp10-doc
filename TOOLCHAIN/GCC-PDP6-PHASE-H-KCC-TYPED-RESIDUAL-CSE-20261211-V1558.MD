# PDP-6 GCC Phase H: typed residual CSE V1558

2026-12-11. V1549 retains V1535 and recovers both remaining
Packed Mixed Align KCC deficits. The V1134 pure typed residual
REG_EQUAL note already describes the complete pointer adjustment.
V1546 folds it with the existing CSE table's current constant,
only for canonical symbolic native9 P/S, zero I/X and residual
1..3. Reuse existing symbolic ADJBP folding; no raw wrap waiver.
V1546 saves17 resident words per O2/Os mixed-align profile,
while O1 has no global CSE and remains unchanged.

V1549 supplies the same note fold before initial O1 CSE using
the intact CFG, existing immediate dominators and reg_set_p.
REG_N_SETS is only a prefilter: scan actual SETs, clobbers, call
usage and auto-updates. Require exactly one actual constant
SET, proper same-block order or dominance across blocks. Cache
queried definitions; use a linear-sized idom array. Exclude
setjmp and nonlocal label/goto functions. No general GCSE
enablement, no new pointer ABI, no memory access rewriting.
V1554 reuses V142b guest runner; 64 PASS (32 per compiler),
all four origins, residuals1..3, branches/calls, multiple
definitions and loop updates, pointer bits and raw values.
No new ordered physical transaction claim.

144 focused PASS,-208 words/-1035164 ticks/0 stack. Full
H1024 both DAS modes PASS,36 changed,-442 words/-2137424 ticks
vs V1535,0 stack,zero absolute loss. Mixed align12:-208,
packed QI12:-192,complex words4:-14,embedded pair4:-14,
parameter pair4:-14. G462 332 text exact,130 text-only,
all objects exact in both DAS modes (V1555).
V1556 KCC4/814 from6,780 GCC shorter,30 equal. Mixed align
main265->245 vs KCC263 in both O1 architecture profiles.
Remaining bitfield displacement main +1 and at_uchar6 +1
(each base and PDP6). Os4/256(strict32),O2 160/256(strict172),
O1 zero. Cumulative -1498 words/-74226842 no-fold or
-74235042 legacy ticks/-4 stack vs installed V1454.
V1549 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-TYPED-RESIDUAL-CSE-20261211-V1558.json
SHA256 4ca7179e220da0a3d0536e366e636e5b93cab55192f1e05a239092293a215b99.
