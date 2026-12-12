# PDP-6 GCC Phase H initial optimization-quality baseline (V587)

User policy 2026-12-09: O1 faster than O0 and comparable KCC; O2
fastest; Os smallest. Strict improvement for nontrivial cases.
Equality is allowed for explicitly justified trivial cases.

Measure elapsed Type166 AAP model time over identical workload
and observation boundaries. Do not equate step counts with time.
Compare GCC variants of the same source, CPU profile and ABI;
compare KCC where equivalent ABI, supported source, workload,
runtime assumptions and boundaries can be established. Missing
or incompatible KCC cases are explicit gaps, not passes.
For Os, compare resident 36-bit words (TEXT+DATA+BSS) among GCC
levels. Track dynamic stack/heap separately; never hide a RAM
regression. Report KCC size too when comparable. RAM remains the
primary optimization objective. The user explicitly requires
these mode-specific optimization goals in Phase H, not in G.
Do not declare a tie trivial solely because the measurements
are equal. Keep a reason for each admitted equality.
No arbitrary percentage tolerance or artificial workload changes.

## Initial retained screen

V586 binds the natural corpus to installed GCC V570. 924 image
cells, 256 matched source/ABI/CPU groups, 176 complete four-level
groups. The following are comparisons on the 176 complete groups.
AAP step counts are an initial diagnostic only, not a speed verdict.

| Comparison | Better | Equal (review) | Worse |
| --- | ---: | ---: | ---: |
| O1 vs O0, AAP steps | 176 | 0 | 0 |
| O2 vs all other GCC levels, AAP steps | 100 | 4 | 72 |
| Os vs all other GCC levels, resident words | 73 | 29 | 74 |

For the Os/O2 pair across all 256 groups, 131 smaller, 33 equal,
92 larger. These are exact resident-image comparisons; O2/O1/Os
step ordering still requires actual simulated elapsed times.
The other 80 groups lack at least one optimization level.
No KCC comparison or trivial-case disposition yet; no H acceptance.

Reuse the retained linked images and existing AAP timing observer
for missing elapsed-time measurements. Recompile only missing
or changed variants and the equivalent KCC cases not already
qualified. Classify real violations by source/RTL/assembler
cause; repair actual bugs, not benchmark-specific workarounds.
Keep G correctness and unsupported-instruction checks as
regression requirements. Do not start a new broad GCC/KCC sweep
merely to repeat existing results.

Manifest: PDP6-GCC-PHASE-H-BASELINE-20261209-V587.json
SHA256 88af72d57db1c12a07c1f5a855c68ed342cdfc3ca3230afef56284fe36927a49.
