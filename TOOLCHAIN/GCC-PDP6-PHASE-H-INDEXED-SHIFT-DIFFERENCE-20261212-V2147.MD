# GCC PDP-6 Phase H: indexed logical shift difference V2147

## Policy

For local Type166 O2, a dead shift-count register holding C-R
can instead hold -R when the existing V1171 indexed LSH supplies
the constant displacement C. The postreload rule matches a
straight-line constant initialization, subtraction, constant
shifted-value initialization and tied logical shift. Require
ordinary complete SETs, a nonfixed/nonzero count AC, a dead count
after the shift, a bounded constant and no intervening block
boundary. Reuse existing RTL and effective-address shift semantics.
No additional pseudo, scratch AC or data access is introduced.

Example (octal): MOVEI 4,043; SUB 4,7; MOVEI 5,1; LSH 5,0(4)
becomes MOVN 4,7; MOVEI 5,1; LSH 5,043(4).

## Experimental boundaries

V2138/V2140 common-address complementary bit-update diamond
produced two short skips instead of the original branches. Each
variant passed256 O2 profiles,56 changed,-168 words/-3104691227
ticks/0 stack, but12 absolute timing losses and four relative
Os deficits totaling six words. Reject both. The extra test on
the formerly cheaper arm is data-dependent. Do not select rules
according to fixture names or observed test input distributions.

V2141 eliminates one instruction from the matched shift-count
sequence without changing the branch policy. Full O2 focus
256 PASS,36 changed,-36/-4750062816/0,zero absolute losses.
Much of the removed aggregate timing gap originates in common
oracle bit-update helpers; this is a general instruction-sequence
optimization, not evidence of an equal speedup in individual
packed accessors. Retain the full H workload and all absolute gates.

## Qualification

V2142/V2143 H1024 each PASS,36 changed exclusively O2. Compared
with V2136: nofold -36 resident words/-4750062816 model ticks/0
stack; legacy -36/-4750372412/0. No absolute regressions. All462 G
assemblies exact to V2136. V373 eight corrected passes and eight
expected control failures. V2146 reuses the established V202/V203
observer:32 PASS,512 marked intervals,1584 ordered memory requests;
all16 candidate whole objects match nofold H exactly.

O1 and Os satisfy all256 comparisons. Os46 ties nofold,48 legacy.
O2 has84 remaining violations,20 ties,152 wins. Positive gap
258664692 ticks nofold and260176492 legacy, down91.3 percent
in nofold from V2136. Mixed Stride108592890 and Parameter Array
82240390 ticks comprise73.8 percent of the remaining nofold gap.
Fresh independent KCC comparison, scalar-specific ordered physical
observations and consolidated clean release remain open. V2141
private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-INDEXED-SHIFT-DIFFERENCE-20261212-V2147.json
SHA256 8cfbbafd5a86d504e3058e61e68c226df7c7fc18ac8f5db4025df42d7a1d8275.
