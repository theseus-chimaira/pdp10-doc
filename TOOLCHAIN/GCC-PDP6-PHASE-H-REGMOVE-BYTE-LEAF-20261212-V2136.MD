# GCC PDP-6 Phase H: leaf native-byte regmove profitability V2136

## Policy

For local Type166 O2, suppress the backward regmove destructive
addition and restoration when its sole immediate use is a native
QI sign or zero extension in a leaf function. Preserve the existing
temporary result for coalescing with the extension. The other
regmove transformations and size policy remain unchanged.

## Experimental boundaries

V2125 failed to link because CONST_INT_P is not available in this
GCC version; corrected V2127 shared assignment/exit chain layout
changes52 objects but yields no metric gain. V2128 three-word
pure-save leaf PUSH/POP saves120 words/16236641 ticks but causes
two Pair Access timing losses of252152 ticks each and two relative
Os one-word deficits. The nonleaf variant is object-neutral.
Retain the existing two-word speed-frame policy. V2129 native-QI
guard saves12 words/1849620 ticks but four native timing losses
remain. V2130 restricts the rule to leaf functions and passes256
O2 profiles, four changed QI Array profiles, -4/-96180/0, no
absolute regressions. None of the rejected alternatives is adopted.

## Qualification

V2131/V2132 H1024 each PASS, four O2 changes. Both DAS modes
-4 resident words/-96180 model ticks/0 stack relative to V2123.
G462 exact assembly, V373 eight corrected passes and eight expected
control failures. V202/V203 transaction objects exact; previous
ordered observations rebound by identity, not a fresh observer run.
V2135 repeats existing V1826 textual mnemonic inventory against
candidate O1 and frozen KCC objects:80 cells,814 matched labels,
784 GCC shorter,30 ties,0 KCC shorter. This is not a new independent
KCC compilation, proof of workload layout equivalence, or runtime
comparison. O1 objects unchanged since V1815.

O1 and Os satisfy all256 comparisons. Os46 ties nofold,48 legacy.
O2 retains112 violations,20 ties,124 wins. Positive gap2959976632
ticks nofold,2961488432 legacy. Fresh independent KCC comparison,
scalar-specific ordered physical observation and consolidated clean
release remain open. V2130 private scoped candidate; V375 installed
compiler unchanged.

Manifest PDP6-GCC-PHASE-H-REGMOVE-BYTE-LEAF-20261212-V2136.json
SHA256 f9e5ff222e957d212812e5c6b60b4e38519cf71671948e3f543a36b459085b7d.
