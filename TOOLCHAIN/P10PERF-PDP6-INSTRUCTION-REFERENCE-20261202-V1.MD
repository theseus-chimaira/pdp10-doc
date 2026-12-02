# p10perf: complete PDP-6 instruction reference probes (2026-12-02)

## Reference configurations

DEC F-61, February 1964, printed p. 12, table 2:
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/brochures/F-61_PDP-6_Brochure_196402.pdf

The fast figures assume instructions and operands initially in fast
memory. The slow figures assume instructions and operands in the
same core module and allow an index reference. These are class
summaries, not exact instruction/operand fixtures. They explicitly
do not establish complete program execution times.

The July 1965 F-61 revision, printed p. 13, instead specifies
non-overlapped 1.75 us core memory (163C/164E), 400 ns fast-memory
accumulators, executive mode and arithmetic averages over random
operands. Its figures cannot directly validate the current 161C
core memory configuration.
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-61_PDP-6_Brochure_Jul65.pdf

## Complete instruction tests

The registered testkit test aap-instruction-reference-v1 includes
the native APR source and observes the existing pulse trace hook
at the two IT0 boundaries. It executes directly from the actual
162 fast memory, or from the 161C core module with fast
accumulators. No batch loader policy is weakened. It checks the
guest result and exact current logical timing baseline. These
are logical ticks, nominally comparable to ns, NOT a validated
physical timing measurement.

| Instruction | 162 fast ticks | 161C core ticks | F-61 fast ns |
| --- | ---: | ---: | ---: |
| MOVE | 1981 | 8471 | 1900 |
| MOVEI | 1601 | 3971 | 1500 |
| ADD | 2651 | 8661 | 2700 |
| SUB | 2871 | 8881 | 2900 |
| IMUL | 9892 | 15902 | 14500 |
| IDIV | 16386 | 22396 | 23400 |
| AND | 2461 | 8471 | 2700 |
| ASH 18 | 3630 | 6000 | 4700 |
| FAD | 4302 | 10312 | 5800 |
| FSB | 5706 | 11716 | 6000 |
| FMP | 9262 | 15272 | 12400 |
| FDV | 14367 | 20377 | 18400 |

The 24 fixed probes use known exact operands. The additional 32
full positive 35-bit magnitude MUL pairs have an independent
two-word product oracle and average 14334.50 fast-memory ticks.
The 32 sampled signed IDIV pairs have an independent quotient
and remainder oracle and average 19665.0625 ticks. These
deterministic distributions are not specified by the DEC table.
All 88 probes pass. The registration/ownership audit passes.

The fast MOVE, ADD, SUB and sampled MUL values are within
5 percent of the corresponding published class values. MOVEI
differs by 6.7 percent; sampled IDIV by -16.0 percent; ASH 18
by -22.8 percent. These comparisons are diagnostic, not exact
error estimates. Do not tune individual constants just to
force agreement with class averages.

## Host throughput

Compared the installed carry-aware batch backend against the
previous binary retained at:
HOME/tmp/aap-carry-calibration-v1.ODpPv4Ea/aap-installed-before-carry-v1

Same archived request and executable image, profiling disabled,
five executions each in alternating order. 65541 guest
instructions (ADDI, SUBI, ADDI, SOJG loop including long carry
chains), identical HALT and result records. Median child CPU
time (user + system):

- Previous: 0.157757 s
- Carry-aware: 0.158667 s
- Change: +0.577 percent

Median wall time 0.159232 s versus 0.160090 s.
This short host benchmark does not establish a general overhead
bound or statistical significance. It indicates that the helper
does not impose a large cost on this workload.

Evidence: HOME/tmp/aap-instruction-reference-v1.3KapRj7M
Direct tests: final-reference-v1.log
Host timing: host-benchmark-v1.txt
Host workload: HOME/tmp/p10run-backend-regression-v1.k2_dvcs8

No production emulator changes or new installations in this
stage. Next investigate complete shift and divide pulse paths,
including the difference between the quoted class averages and
the actual tested operands. Keep 161C memory timings separate
from the 163C/164E reference. Address acknowledgement, exact
read/write restart occupancy, relocation and interleaving remain
open. The 3--5 percent workload accuracy target is not established.
