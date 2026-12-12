# PDP-6 GCC Phase H complete GCC baseline (V591)

2026-12-09. Installed V570 unchanged. Phase G remains closed in its
finite V54 scope. H optimization-quality acceptance is open.

## Measurement

V588 measured 425 unique retained DXR/map pairs covering all 924
existing cells. Exact image/map identity, prior stop/step count and
zero guest results verified. No recompilation of these cells. V589
compiled only the 100 missing optimization cells with the identical
source, non-optimization options, startup and runtime archive choices;
100 independent link replays, 100 AAP and 100 SIMH passes. The complete
256 source/CPU/ABI groups now have O0/O1/O2/Os (1024 cells).
V591 rechecks the measurement artifacts and merges the complete matrix.

Use the installed AAP batch V3 profiler, model ID
33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.
Complete outer IT0 intervals exclude terminal HALT; includes modeled
memory-bank interaction, noninterleaved private Type161C modules.
Ticks are logical model time, not physical hardware calibration.
All 1024 cells have observed stack high-water at instruction boundaries;
reserved BSS includes the startup stack. Record memory requests and
opcode counts/time separately. Do not equate step counts with time.
20 pairwise rank reversals between instruction steps and elapsed time.

| Rule | Strictly better | Equal, needs classification | Worse |
| --- | ---: | ---: | ---: |
| O1 vs O0, time | 256 | 0 | 0 |
| O2 vs other GCC levels, time | 140 | 12 | 104 |
| Os vs other GCC levels, resident words | 119 | 41 | 96 |

O1/KCC remains unmeasured. Equal results are not automatically
trivial; explicit dispositions required. No correctness failures.
Os exceeds the best other level by 1763 resident words summed across
96 cases, spanning 29 test families; repeated ABI/CPU cases are not
independent program savings. Maximum per-image excess 72 words,
packed-sf-param-v197. O2 deficits span 27 test families, maximum
relative deficit about 6.99 percent (packed-param-array-v189).
The earlier 92 Os/O2 excess cases are all TEXT differences.

## First Os policy investigation

Exploratory V590: for three largest Os-vs-O2 deficits in the retained
corpus (packed-sf-param-v197, packed-mixed-stride-v193 and
packed-mixed-byte-v194), PDP6 ABI71, compile/link all 16 combinations
of re-enabling the four flags suppressed by the target's Os
OPTIMIZATION_OPTIONS policy: expensive-optimizations, force-mem,
reorder-blocks, branch-count-reg. 48 exact link replays, baseline
identity checked. No combination reduces any of the three sizes
below current Os. Some increase TEXT. This rules out simply restoring
these flags as the repair for these cases; it does not prove which
lowering or generic size-mode decision is responsible. No candidate
guest qualification, no production patch. Initial exploratory script
had a Path/string hash-call error; corrected before actual runs.
Retained experiment script and report: HOME/tmp/
gcc-phase-h-os-policy-v590.pK8b8T (report SHA256
5da049c14a91b286f3cabbccb0d19d3b3a3b6613ff96f61fb54930fd9b861fed).

Next: establish equivalent KCC workload/ABI/boundary comparisons;
classify ties; inspect actual lowering, RTL and final instruction
differences of the worst Os and O2 cases, prioritizing shared causes.
Do not globally change flags on evidence from only three cases.
G correctness remains mandatory. No production changes or commits.

Manifests: PDP6-GCC-PHASE-H-TIMING-20261209-V588.json,
PDP6-GCC-PHASE-H-MISSING-20261209-V589.json,
PDP6-GCC-PHASE-H-MATRIX-20261209-V591.json
SHA256 ba7131e8d1d379fba4055af13f87ef119bd4c276c4b62e279d1a96dadd0313f9.
