# GCC PDP-6 Phase H: scalar parameter stores V2212

## Policy

Extend the established V2190 physical word-coordinate path to
nonvolatile full scalar-word stores with the same word-addressed
parameter memory home, byte-aligned field and proven even byte
displacement. Admit stores at Os and under the existing native
PDP-6 O2 speed cost model. Preserve V2190 loads, generic O2 stores
and volatile stores. No new verification scheme.

## Experimental boundaries

V2203 shared-load alternatives leave two nofold Os deficits.
V2204 ordinary and volatile byte-field admission each produces four
absolute one-word losses in Parameter Pair; combined admission
passes absolute gates but leaves two Os deficits and increases the
positive timing gap. V2206 moving the constant frame displacement
past the dynamic index causes four/eight absolute losses. Reject
these alternatives. V2207 Os-only store admission saves60 words
and8544960 ticks but increases the positive timing gap. Native
O2 plus Os admission passes512 focus profiles, six changed,
-86 words/-13377860 ticks/0 stack, zero absolute losses.

Generic O2 shared stores remain unqualified: V2196 leaves two
one-word legacy Os deficits. The new policy does not repair that
generic transformation; it limits store admission to the qualified
cost-model scope without special-casing fixtures or DAS modes.

## Qualification

V2208/V2209 H1024 each PASS, six changed (four Os, two native O2).
Both modes relative to V2202: -86 resident words/-13377860 model
ticks/0 stack. No absolute regressions. All462 G assemblies match
V2202. V373 eight corrected passes and eight expected control
failures reproduced. V202/V203 objects exact in both modes;
previous ordered physical evidence rebound by identity, not a
fresh observation of scalar parameter stores.

O1 and Os satisfy all256 comparisons. Os48 ties in each mode.
O2 remains80 violations,20 ties,156 wins. Positive gap87275178
ticks nofold,88999768 legacy. Independent KCC compilation,
scalar-specific physical observation and consolidated clean release
remain open. V2207 private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-SCALAR-PARAM-NATIVE-STORE-20261212-V2212.json
SHA256 6df42d801553d6b428a00e2eb23b4a120656c9b8a17908b92a070c3cb71515c5.
