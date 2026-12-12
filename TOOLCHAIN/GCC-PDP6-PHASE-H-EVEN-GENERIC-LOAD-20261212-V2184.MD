# GCC PDP-6 Phase H: generic-cost two-position loads V2184

## Policy

Extend the local O2 V2167 two-position same-word load rule under
the existing generic PDP-6 cost model. Admit named volatile
fields, and byte-aligned nonvolatile parameter fields of nine
bits. Keep the existing named-byte eligibility on both cost
models, the proven even displacement and same-word requirements,
and the earlyclobber protection of predicate and effective address.
Exactly one load executes. Preserve signed extension, Os admission
and all store predicates. No new verification scheme.

## Experimental boundaries

V2173 named volatile generic loads pass256 O2 profiles, two
changed,-12 words/-80005576 ticks/-4 summed stack peaks. Ordinary
parameter loads on both cost models produce two native size/stack
losses. Generic parameter admission without the volatility guard
produces two base stack losses. Reject both broad alternatives.
V2175 combines the generic named volatile rule and nonvolatile
aligned parameter byte loads;256 O2 PASS, four changed,
-14/-83006716/-4,zero absolute losses.

## Qualification

V2176/V2177 H1024 each PASS, four changed exclusively base O2.
Relative to V2172: nofold -14 resident words/-83006716 model ticks/
-4 summed stack peaks; legacy -12/-82921296/-4. All462 G assemblies
exact. V373 eight corrected passes and eight expected control
failures reproduced. V202/V203 exact objects in both H modes;
previous physical evidence rebound by identity, not a fresh
observation of changed scalar loads.

O1 and Os satisfy all256 comparisons. Os48 ties nofold,50 legacy.
O2 remains82 violations,20 ties,154 wins. Positive gap116292704
ticks nofold,117804504 legacy. Most timing savings occur in
already-winning cells. Independent KCC compilation, scalar-specific
physical observation and consolidated clean release remain open.
V2175 is a private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-EVEN-GENERIC-LOAD-20261212-V2184.json
SHA256 ed8ebb3df8f9878c6093411d2dc7b958eabc2844f37f0f64f0febae3e0946c40.
