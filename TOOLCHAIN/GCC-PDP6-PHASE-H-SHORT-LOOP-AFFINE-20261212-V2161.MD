# GCC PDP-6 Phase H: short affine scalar products in loops V2161

## Policy

For generic local Type166 O2, a modular scalar product expanded
as a MUL pair and low-word canonicalization may obscure its
affine form before the loop pass. Recover a recognized MULT:SI
from an exact REG_EQUAL note on the copy of the low word of a
DI pseudo, within loop notes. Require a register multiplicand
and constant coefficient with the existing V1434 shift/add
decomposition, positive final shift and total shift count at most
two. This is the shortest even non-power-of-two coefficient
class. Validate the replacement and use existing dead-code
removal before normal GIV analysis. The V1434 recognizer now
admits generic O2 before reload; native cost selection and Os
remain unchanged. Preserve modular word semantics, ABI and
memory access order. No new verification scheme.

## Experimental boundaries

V2149 broad early affine expansion passes256 O2 cells,32 changed,
-580 words/-61354374 ticks/-94 stack but10 absolute losses and
eight relative Os deficits. V2151 restricts recovery to loop
notes and existing REG_EQUAL,256 PASS,12 changed,-242/-80206162/-72
but six absolute losses. Neither is adopted. V2153 short even
class passes256 O2 profiles, four changed base profiles,
-238 words/-81421094 ticks/-66 summed stack peaks,zero absolute
losses. Native cost eligibility alone is object-neutral. Native
RTL already expands the coefficient to shifts and addition;
V2159 recovery from the final ASHIFT introduces four native
size/time losses (Mixed Stride +7 words/+1522605 ticks and
Parameter Array +2/+521120 per ABI). Do not adopt.

## Qualification

V2154/V2155 H1024 each PASS, four changed exclusively base O2
profiles, Mixed Stride and Parameter Array at both ABIs. Both
DAS modes relative to V2147: -238 resident words/-81421094
model ticks/-66 summed stack peaks. No absolute regressions.
All462 G assemblies exact. V373 eight corrected passes and eight
expected control failures reproduced. V202/V203 transaction
objects exact to V2147 in both H modes; retain previous physical
observations by identity, not a fresh parameter-specific observer.

O1 and Os satisfy all256 comparisons. Os46 ties nofold,48 legacy.
O2 remains84 violations,20 ties,152 wins. Positive gap177243598
ticks nofold,178755398 legacy; nofold gap down31.5 percent from
V2147. Independent KCC compilation, parameter-specific ordered
physical observation and consolidated clean release remain open.
V2153 private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-SHORT-LOOP-AFFINE-20261212-V2161.json
SHA256 2987528e5af98cd29098e56970369d206e5d4380b1b011746e1cb7d38549847f.
