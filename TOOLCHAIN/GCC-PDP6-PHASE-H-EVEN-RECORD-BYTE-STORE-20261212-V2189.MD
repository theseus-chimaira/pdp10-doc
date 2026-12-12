# GCC PDP-6 Phase H: two-position record byte stores V2189

## Policy

For local Type166 O2, admit the existing V793 mutually exclusive
skip/DPB store for a named RECORD_TYPE allocation and a byte-aligned
9-bit field. Require proven even dynamic byte displacement and both
possible positions within one physical word. Exactly one DPB executes.
Reuse the existing store pattern, preserving its memory operand,
predicate and source value. Retain the original Os predicate and
the V2175 load rules. No new verification scheme.

## Experimental boundaries

V2180 broad named byte stores and named volatile stores each cause
four stack losses relative to V2175 and reopen relative Os deficits.
Reject both. V2181 record-only aligned byte stores pass256 O2 cells,
12 changed,-212 words/-19025798 ticks/0 stack,zero absolute losses.
Ordinary-only restriction passes but saves less (-128/-8580024/0).
V2183 uses matching source and generated build, extends the original
store MD condition without altering Os eligibility, and reproduces
V2181 focus metrics.

## Qualification

V2185/V2186 H1024 each PASS,12 changed exclusively O2. Both DAS
modes relative to V2184: -212 resident words/-19025798 model ticks/
0 stack. No absolute regressions. All462 G assemblies match V2184.
V373 eight corrected passes and eight expected control failures
reproduced. V202/V203 exact objects in both H modes; retain previous
ordered physical observations by identity, not a fresh observation
of changed scalar stores.

Combined V2184/V2189 improvement over V2172: nofold -226 resident
words/-102032514 ticks/-4 summed stack peaks; legacy -224 words/
-101947094 ticks/-4. O1 and Os satisfy all256 comparisons. Os48
ties nofold,50 legacy. O2 remains82 violations,20 ties,154 wins.
Positive gap97930786 ticks nofold,99442586 legacy. Parameter Array
27684952, SF Parameter13396156, Mixed Stride12503312 and AC0
Crossword11934144 ticks are the largest remaining nofold gaps.
Independent KCC compilation, scalar-specific ordered physical
observation and consolidated clean release remain open. V2183
private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-EVEN-RECORD-BYTE-STORE-20261212-V2189.json
SHA256 1ccda3607a6cb109565b4e6c85065dae9779183906ab4d83e7844d8720930ad4.
