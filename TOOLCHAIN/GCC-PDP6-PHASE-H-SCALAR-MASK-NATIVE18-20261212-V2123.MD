# GCC PDP-6 Phase H: scalar mask and native18 selector V2123

## Policy

For local Type166 O2/Os full scalar-word loads, omit the first
physical word's suffix mask when the following left shift discards
all unwanted high bits. Preserve word accesses and raw representation.
On O2 extend the existing V1587 native18 scalar-member deferred
selector rule, using the established typed adjustment helper. The
canonical initial left half is installed after the word-coordinate
addition; the existing residual carrier preserves Y wrap semantics.
No new verification scheme or ABI change.

## Experimental boundaries

V2107 mask elision on V2093 passes512 O2/Os profiles,88 changed,
-96 words/-7848570 ticks/0 stack,zero absolute losses. Combining
with V2096 union loads gives four absolute size/time losses.
V2109 known-cross branch omission causes eight timing losses in
each size/shared variant. Neither alternative is adopted. The
initial V2110 nofold reuse path error was corrected by V2114.
V2115 extends deferred native18 selector to O2;256 profiles PASS,
12 changed,-60 words/-8952144 ticks/0 stack relative to V2107.

## Qualification

V2117/V2118 H1024 each PASS,100 changed (56 O2,44 Os). Relative
to V2106: nofold -156 resident words/-16800714 model ticks/0
stack; legacy -156/-16791434/0. No absolute regressions. G458
exact assembly, four changed pointer-word lowering cells replayed
using V169/V588 oracles: V2116 16 PASS,zero metric changes in
both DAS modes. V2119 G462 exact to V2107. V373 eight corrected
passes and eight expected control failures reproduced.

V2121 reuses V1593 defined C fixture:64 PASS, all optimization
levels, both ABIs and architectures, both emulators, control and
candidate. V2122 reuses V1594/V142b synthetic wrap oracle:
64 PASS,30720 checks,zero expected mismatches; four O2 emitted
address bodies changed. V202/V203 transaction objects are exact
in both H modes; retain previous physical observations by identity,
not fresh observation of the changed scalar accesses.

O1 and Os satisfy all256 comparisons. Os42 ties nofold,44 legacy.
O2 has112 remaining violations,20 ties,124 wins. Positive gap
2960072812 ticks nofold,2961584612 legacy. Fresh KCC, scalar-specific
ordered physical observations and consolidated clean release remain
open. V2115 is a private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-SCALAR-MASK-NATIVE18-20261212-V2123.json
SHA256 77f3c208589b89414f0ecd03248e2465903ca362c9184b9e596aafaa38dba60e.
