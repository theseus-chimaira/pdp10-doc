# GCC PDP-6 Phase H: two-position named byte loads V2172

## Policy

For local Type166 O2, reuse the existing V793 mutually exclusive
skip/LDB sequence when a named allocation has a byte-aligned
9-bit field, proven even dynamic byte displacement and both
possible positions within one physical word. The earlyclobber
destination protects the predicate and effective address until
the second skip. Exactly one LDB executes; preserve existing
signed extension. Keep the original Os admission and all store
predicates unchanged. No new verification scheme.

## Experimental boundaries

V2162 coarse regmove suppression by parameter-frame criteria has
68/44/80 absolute losses (leaf/large/args). V2163 broad even-field
loads save248 words/293204230 ticks, but six absolute stack losses
and two relative size deficits remain. Initial V2164 probe-script
replacement assertion corrected in V2165. The volatile-only and
aligned-byte-only broad variants each have six absolute losses.
Named volatile loads pass absolute gates but open two Os deficits.
V2166 named byte-aligned 9-bit loads pass256 O2 profiles,16 changed,
-154 words/-69559394 ticks/0 stack,zero absolute losses. Unsigned
restriction saves fewer words and ticks; single-stride restriction
is object-neutral. V2167 restricts the MD change to loads and
preserves the original Os predicates; reproduces V2166 metrics.

## Qualification

V2168/V2169 H1024 each PASS,16 changed exclusively O2, both modes
-154 resident words/-69559394 model ticks/0 stack vs V2161.
All462 G assemblies match V2161. V373 eight corrected passes and
eight expected control failures reproduced. V202/V203 transaction
objects remain exact in both modes; previous physical evidence
rebound by identity, not a fresh observation of changed byte loads.

O1 and Os satisfy all256 comparisons. Os48 ties nofold,50 legacy.
O2 has82 remaining violations,20 ties,154 wins. Positive gap
119293844 ticks nofold,120805644 legacy. Nofold gap down32.7
percent from V2161. Parameter Array31063028 and Mixed Stride
30488294 ticks account for51.6 percent of the remaining gap.
Independent KCC compilation, scalar-specific physical observation
and consolidated clean release remain open. V2167 private scoped
candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-EVEN-NAMED-BYTE-LOAD-20261212-V2172.json
SHA256 680bfccaf9ff4bd9aa5fc757b94f1fab952de5d0afbc748a21af76b43dc90bf5.
