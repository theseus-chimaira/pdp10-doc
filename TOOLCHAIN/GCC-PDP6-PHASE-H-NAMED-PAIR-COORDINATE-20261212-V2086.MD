# GCC PDP-6 Phase H: named physical pair coordinates V2086

## Policy

For local Type166 O2, a named word-addressed allocation with dynamic
byte stride, byte-aligned full pair and existing memory RTL (or RTL
not yet set) can use the established physical word quotient and bit
residual directly for loads. Avoid constructing and decoding a
byte pointer. Reuse the existing pair transfer, preserving the
aligned branch, raw limb representation and physical access order.
At Os admit only volatile loads whose dynamic byte displacement is
not proved even (highest_pow2_factor <2). Retain the existing path
for other Os loads and all stores. V2079 additionally admitting SCmode
produced identical objects; retain the simpler V2077 rule.

## Experimental boundaries

V2068 O2 loads save656 words/438892875 ticks/0 stack,36 changed
profiles,zero absolute losses, but open16 relative Os ranks (135
excess words). Direct stores cause18 absolute losses. Broad shared
Os loads V2071 cause20 losses; V2078 forcing a shared EA register
does not change objects. V2077 Os guard saves264 words/87462988
ticks/0 stack,16 changed profiles,zero absolute losses and closes
all16 relative ranks. Signed pair-store experiments V2067/V2069
are not adopted: volatile O2 has four timing losses; ordinary O2
has no absolute losses but opens six Os ranks; shared Os has four
timing losses. Initial probe-script formatting and helper-name
link errors were corrected before measurements.

## Qualification

V2080/V2081 H1024 each PASS,52 changed (36 O2,16 Os). Relative
to V2064: nofold -920 resident words/-526355863 model ticks/0
stack; legacy -920/-526360231/0. No absolute regressions. All462 G
assemblies match V2064. V2083 reuses V202/V203 physical observer,
32 PASS,512 marked intervals,1584 ordered memory requests; all16
candidate whole objects match H exactly. V373 eight corrected
passes and eight expected control failures reproduced.

O1 and Os satisfy all256 comparisons; Os38 ties. O2 has116 remaining
violations,20 ties and120 wins. Positive gap2965523650 ticks nofold,
2967059030 legacy. Preserve absolute gates. Independent KCC comparison,
parameter-specific physical observations and consolidated clean release
remain open. V2077 is a private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-NAMED-PAIR-COORDINATE-20261212-V2086.json
SHA256 af32a176e22cadc225e40c2bb5ad55cba368ac26d9ac7e7191335206d6c6aaf6.
