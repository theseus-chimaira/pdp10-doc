# GCC PDP-6 Phase H: scalar parameter load coordinates V2202

## Policy

For local Type166 O2, a full scalar-word load from a word-addressed
parameter memory home with a byte-aligned field and proven even
dynamic byte displacement can use the existing physical word
coordinate path. Require PARM_DECL with established memory RTL.
Reuse the two-position physical load, avoiding construction and
decoding of an architectural byte pointer. Preserve raw scalar
representation, volatility, physical access order, all stores
and the Os load policy. No new verification scheme.

## Experimental boundaries

V2190 load-only passes256 O2 profiles, four changed SF Parameter
cells (both cost models and ABIs), 0 words/-16944240 ticks/0 stack.
O2 store-only saves108 words/15348960 ticks but opens four size
ranks totaling58 words. Ordinary-only combined loads/stores opens
two size ranks totaling28 words. Retain the load-only rule.

V2196 shared stores without the nonvolatile restriction leave two
size ranks totaling six words. Restricting to nonvolatile stores
passes512 O2/Os cells, eight changed,-118/-18237010/0 vs V2190.
Full V2198/V2199 H1024 each pass the absolute gates, G462 exact,
V373 PASS. Nofold size rank closes, but legacy has two one-word
size deficits for generic SF Parameter at both ABIs. The combined
manifest assertion correctly rejected that candidate. Do not adopt
the shared store before closing both rankings.

## Qualification

V2192/V2193 H1024 each PASS, four O2 changes. Relative to V2189:
nofold 0 resident words/-16944240 model ticks/0 stack; legacy
0/-16940640/0. No absolute regressions. All462 G assemblies match
V2189. V373 eight corrected passes and eight expected control
failures reproduced. V202/V203 transaction objects remain exact
in both modes; previous physical evidence rebound by identity,
not fresh observation of changed scalar loads.

O1 and Os satisfy all256 comparisons. Os48 ties nofold,50 legacy.
O2 has80 violations,20 ties,156 wins. Positive gap87835598 ticks
nofold and89560188 legacy. Independent KCC compilation,
scalar-specific physical observation and consolidated clean release
remain open. V2190 private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-SCALAR-PARAM-LOAD-COORDINATE-20261212-V2202.json
SHA256 5fa8a28bc60d3f3c1b18d33b800bec2d40e6cfccee65fe7801b16004468553c1.
