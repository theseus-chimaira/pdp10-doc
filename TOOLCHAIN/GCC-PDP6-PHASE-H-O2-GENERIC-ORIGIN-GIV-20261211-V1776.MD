# PDP-6 GCC Phase H: generic origin and GIV grouping V1776

V1761 global allocation priority for call-preserved pairs, on the
broad V1744 branch:256 O2 PASS, -5796 words/-1834102501 ticks/
-74 stack vs V1749;12 absolute losses. Rejected.

V1763 applies proved symbolic origin recovery, selector CSE expiry,
frame rematerialization and profitable identical constant-scale GIV
grouping in generic timing/size selection. Native PDP6 speed
selection retains V1749. GIV pass examines remaining groups after
ordinary combine_givs, reuses combine_givs_p and the existing
reduction benefit/lifetime test. No global allocator change.

H1024 both modes PASS,44 Base O2 and16 Os objects changed. Native
PDP6 O2 and O0/O1 object exact. Nofold -3334 words/-1472748677
ticks/-112 stack vs V1749; legacy -3336/-1473889030/-112. Zero
absolute losses vs V1749 or V1454. Cumulative nofold
-14660/-5249870750/-452; legacy -14670/-5254936941/-452.
G462:462 text and object exact in both DAS modes.

V1768 symbolic wrap/live-index32 PASS,132 raw cases/run. V1769
dynamic frame one-past32 PASS. V1771 V202/V203 observer8 PASS,
128 intervals/396 physical requests; V1772 exact SC parameter
V206 observer4 PASS,64 intervals/192 requests. V1773 dump audit
52 hash-bound natural H sources, normalized emitted assembly
identity,52 GIV admissions in20 cells. Scope is finite measured
fixtures, not all possible programs or physical accesses.

Policy V1099/V1709 unchanged. O2 deficits166->148,12 ties;
aggregate remaining nofold4929265318 ticks (legacy4929574870).
Os17/256,183 words in sum,33 ties; absolute Os -124 words/
-221338020 ticks/-36 stack in nofold. New relative size losses
are recorded, not used to suppress absolute O2 improvements.
O1 0/256,KCC0/814 (30 ties). Native PDP6 O2 remaining gap
2927094712 ticks; broad V1744 eight stack losses unresolved.
Private candidate, clean release pending; V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-O2-GENERIC-ORIGIN-GIV-20261211-V1776.json
SHA256 23af6d80606adc8dc16e60f4b2e81a93d80913acf2f98e7deaa10659a1dc654a.
