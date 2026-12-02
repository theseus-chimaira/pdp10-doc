# p10perf: PDP-6 arithmetic timing calibration, version 1 (2026-12-02)

## Scope

Target physical timing accuracy is 3--5 percent on representative
deterministic compiler workloads, not a guarantee of absolute
accuracy on every instruction or machine configuration. Retain
the native APR pulse scheduler. No peripheral timing or full
semantic sweep is in scope. Correct only discrepancies supported
by the original drawings and verified with tests.

## Primary source audit

DEC F-67, Arithmetic Processor 166, Instruction Manual, Volume 2,
September 1965:
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-67_166instrManVol2_Sep65.pdf

The following original sheets were rendered and visually inspected.
PDF page numbers below are one-based.

| Figure / sheet | PDF page | Explicit delay settings checked |
| --- | ---: | --- |
| 6-16 SC control | 92 | SCT0 200, SCT1 75; SAT chain 150/200/50/100 |
| 6-24 MS | 108 | MST1 200, MST2 150, MST5 100 |
| 6-25 DS-1 | 110 | DST1 150, DST3/4/5A/6/8/10 100, DST10A/B 200 |
| 6-26 DS-2 | 112 | DST14B/16/19A/20 100, DST19 to DST19B 50 |
| 6-22 FADM | 104 | FAT chain 50/100/150, FDT0B 100 |
| 6-23 FP | 106 | Four explicit 100 ns delay modules |
| 6-27 NR | 114 | NRT0.5 100, NRT0.1 200, NRT1 100, NRT2 150, NRT3.1 100, FDT1 150, FMT0B 100 |
| 6-9 AR-2 | 78 | AR carry completion detector, explicit 100 ns delays |

The explicit delay values in the shift, multiply, divide and
floating-point code largely agree with these drawings. This is
not a complete audit of gate propagation, branch setup, memory
overlap, instruction initiation or return timing. The 1-tick
settling delays in the emulator remain provisional.

One verified omission: in DS-2 (BS-D-166-0-DS-2), DST19 precedes
DST19B through a 50 ns delay module. The emulator combines the
two pulses, setting DSF8 and starting AR negation in dst19().
Schedule that combined pulse 50 ticks after DST17A when DSF7
is set; retain the zero-delay DST19A branch. No new pulse type,
data field, or arithmetic change is required. Native APR change
is one executable line plus its explanatory comment.

## Verification

New registered manual test:
pdp10-testkit/tools/test-p10perf-arithmetic-v1.py.

All eight signed IDIV cases pass their independent quotient and
remainder assertions. The four negative-dividend cases increase
by exactly 50 ticks; positive-dividend cases are unchanged.
All seven floating-point probes pass exact word assertions,
including exponent alignment and cancellation to zero. Negative
FDV shares the corrected divide path and adds 50 ticks; the
other floating-point costs remain unchanged.

| Workload | Previous opcode ticks | Corrected ticks |
| --- | ---: | ---: |
| IDIV 17 / 3 | 19870 | 19870 |
| IDIV -17 / 3 | 20470 | 20520 |
| IDIV 17 / -3 | 26470 | 26470 |
| IDIV -17 / -3 | 26670 | 26720 |
| IDIV 18 / 3 | 20220 | 20220 |
| IDIV -18 / 3 | 20820 | 20870 |
| IDIV 1 / 3 | 19820 | 19820 |
| IDIV -1 / 3 | 20420 | 20470 |
| FDV 3 / 2 | 20101 | 20101 |
| FDV -3 / 2 | 20701 | 20751 |

All 15 new probes, both previous profiler suites and all 82
installed backend compatibility checks pass. The KCC base PDP-6
wide-arithmetic pair passes unchanged at 29911709 noopt and
28599486 opt ticks. This workload does not show a net change
from the corrected divide path.

Evidence: HOME/tmp/aap-cpu-calibration-v1.oqoX4IXk
with rendered original sheets, candidate and old/new probe logs.
Candidate arithmetic: HOME/tmp/p10run-backend-regression-v1.6gh7kwbr
Installed arithmetic: HOME/tmp/p10run-backend-regression-v1.e6qhncuj
Installed compatibility: HOME/tmp/p10run-backend-regression-v1.w5suyblq
Installed adapter SHA256:
40de0eeb471d17a21aca7975a6f8e8fe0d3f98dbc6794a4dd13dd8e1e48382e4

## Remaining accuracy limitation

AR-2 contains asynchronous carry-completion detection, whereas
ar_pm1_t1 and ar_ast2 use fixed 100 and 50 tick delays,
respectively. The source explicitly describes the approximation.
The delay of 100 ns following carry completion when complement
continuation is active is a separate documented delay module.
Do not confuse carry propagation with that explicit delay or
apply a single scale factor to the whole CPU.

Next examine Type 166 volume 1 section 6.2C and the AR bit-slice
drawings for the carry propagation/completion mechanism. Derive
and test a bounded, operand-dependent cost before changing the
fixed carry delays. Also finish the memory write-restart tail,
ACK, relocation, and interleaving calibration. Absolute physical
timing and the 3--5 percent workload target remain unverified.
