# GCC PDP-6 Phase H: named scalar store coordinates V2106

## Policy

For local Type166 O2 and Os, admit full scalar-word stores from
named word-addressed allocations with memory RTL (or RTL not yet
set), byte-aligned fields, dynamic byte stride and a proven even
byte displacement. Reuse the established two-position physical
coordinate and store helpers. Do not construct and decode a byte
pointer. Preserve raw word representation and physical store order.
Existing legality and target guards remain in force.

## Experimental boundaries

V2087 regmove weighted reference bound2 is object-neutral; bound4
retains four native timing losses. V2088 constant-position loads
save98 words/171658300 ticks but have two one-word absolute losses.
Stores save274 words/68331412 ticks with no losses. Dynamic V2090
loads and stores save150/110926260 and116/21399366 respectively,
without absolute losses but with relative size deficits. V2091
proven-cross branch omission causes20 absolute losses; V2095 broad
Os dynamic loads12 losses. Neither is adopted. V2092 combined
constant stores and union loads at O2 saves362 words/228197192 ticks;
V2096 extends to Os, saves208 words/50149348 ticks. Both focus
matrices have zero absolute losses but combined size rank has eight
deficits totaling14 words. V2094 separate full-word first-slice mask
elision saves96 words/7865230 ticks across512 O2/Os profiles with
no absolute losses; its interaction with V2096 is not qualified.
V2093 retains only the shared store rule.

## Qualification

V2102/V2103 H1024 each PASS,24 changed (12 O2,12 Os), relative
to V2086 nofold -498 resident words/-131442760 model ticks/0 stack;
legacy -498/-131463780/0. No absolute regressions. All462 G assemblies
match V2086. V373 reproduces eight expected control failures and
eight corrected passes. V202/V203 transaction objects are exact in
both H modes; retain previous physical observations by identity,
not fresh observation of the changed scalar stores. Initial
qualification argv error corrected in V2101 before testing.

O1 and Os satisfy all256 comparisons. Os38 ties nofold,40 legacy.
O2 remains116 violations,20 ties,120 wins. Positive gap2960303586
ticks nofold,2961817946 legacy. Independent KCC, scalar-specific
physical observation and consolidated clean release remain open.
V2093 is a private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-NAMED-SCALAR-STORE-20261212-V2106.json
SHA256 bd9fc8e675c9f6da22ebd8211292ade993b6f1ded7297e50133d0c79c623ce18.
