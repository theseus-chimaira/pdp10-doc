# GCC PDP-6 Phase H: shared terminal check-chain layout V2064

## Policy

For local Type166 O2 without measured branch probabilities, retain
the original adjacent forward check-chain suffix when its taken
edges converge on a shared unplaced terminal return with at least
four predecessors. All continuation fallthroughs must be adjacent;
exclude complex edges and backward predecessors. Exclude calls in
the continuation after the earliest shared-terminal check. Reuse
existing CFG layout, preserving labels and control-flow semantics.
This avoids premature placement of the shared epilogue and the
compensating jump on the final fallthrough path.

V2056 requiring three remaining checks was metric-neutral because
greedy placement moved the epilogue ahead of the final suffix.
V2057 preserved that suffix and closed twelve ranks but caused two
Wide Grid71 timing losses. V2058 excludes call-containing continuations
and removes both absolute losses. GIV call-preservation penalties
of one/two copy-cost units (V2055) caused24/40 absolute losses;
neither is adopted.

## Qualification

V2059/V2060 H1024 each PASS,16 changed exclusively O2. Compared
with V2054: nofold -28 resident words/-902860 model ticks/0 stack;
legacy -28/-902500/0. Zero absolute regressions. G456 exact assembly,
six changed lowering cases (pointer words and nested VLA argument)
replayed with existing V169/V588 oracles and qualified V1095 SIMH.
V2063 passes24 control/candidate profiles, each mode -8 words,
-188155 ticks,0 stack. V373 reproduces eight expected control
failures and eight corrected passes. V202/V203 transaction objects
remain exact in both H modes; retain previous physical observations
by identity, not a fresh observer run.

O1 and Os satisfy all256 comparisons; Os38 ties. O2 has120 violations,
20 ties and116 wins. Positive gap3282621354 ticks nofold and3284161102
legacy. Four largest test families (Pair Access, DI, Volatile Pair,
Mixed Pair Words) accounted for79.7 percent of the V2054 gap. Their
register-pressure and dynamic instruction costs remain a priority.
Independent KCC comparison, broader physical observations and
consolidated clean release qualification remain open. V2058 is a
private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-TERMINAL-LOCAL-CHECKS-20261212-V2064.json
SHA256 79ffecc17b5b2dc9a812e13211ccee2ff8401881bb435b21b6ceee89462ce1d3.
