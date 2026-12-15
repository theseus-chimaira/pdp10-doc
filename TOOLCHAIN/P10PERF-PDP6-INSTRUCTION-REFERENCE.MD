# P10PERF PDP-6 instruction reference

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

The registered testkit test aap-instruction-reference includes
the native APR source and observes the existing direct APR pulse callback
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

## Extended memory configurations and shift coverage

The reference test now covers 17 fixed instruction cases in four
configurations, plus the 64 existing sampled arithmetic cases:
132 probes in total. The original two configurations and exact
baselines are preserved. Added core instructions with fast-memory
operands and accumulators, and core-only execution without Type 162.
The fixed IDIV case now checks the remainder as well as quotient.
Each probe releases its APR, memory modules and channels; power-up
has a bounded settling loop. Temporary directories use their own
versioned prefix.

| Instruction | All fast | Core code/data, fast AC | Core code, fast data/AC | All 161C |
| --- | ---: | ---: | ---: | ---: |
| MOVE | 1981 | 8471 | 4351 | 10350 |
| MOVEI | 1601 | 3971 | 3971 | 5650 |
| ADD | 2651 | 8661 | 5021 | 15050 |
| SUB | 2871 | 8881 | 5241 | 15050 |
| IMUL | 9892 | 15902 | 12262 | 20932 |
| IDIV | 16386 | 22396 | 18756 | 31706 |
| AND | 2461 | 8471 | 4831 | 15050 |
| ASH/ROT/LSH 18 | 3630 | 6000 | 6000 | 10450 |
| ASHC/ROTC/LSHC 18 | 4530 | 6900 | 6900 | 19850 |
| FAD | 4302 | 10312 | 6672 | 15342 |
| FSB | 5706 | 11716 | 8076 | 16746 |
| FMP | 9262 | 15272 | 11632 | 20302 |
| FDV | 14367 | 20377 | 16737 | 25407 |

The six left-shift/rotate forms use identical positive input
and an 18-bit count. Both words are checked for paired forms.
The double-word fast-memory forms are within 3.6 percent of
the F-61 1964 shift class value, while the single-word forms
are 22.8 percent below it. Their unweighted six-form mean is
4080 ticks, 13.2 percent below the class figure. The reference
does not specify its instruction weighting, operands or exact
pulse boundaries. No arbitrary shift delay was added.

A second host benchmark compared the saved pre-carry binary
with the currently installed carry-aware binary. Two loops of
20000 iterations each perform ADDI, SUBI and SOJG, one cycling
between zero and one and the other repeatedly crossing a
30-bit carry boundary. Same request/image; five alternating
runs per binary, profiling off, identical output. Wall-time
medians in seconds:

| Loop | Previous | Carry-aware |
| --- | ---: | ---: |
| Short carry | 0.148433 | 0.147552 |
| Long carry | 0.148230 | 0.149319 |

The differences are below one percent in this measurement
and are not statistically established overhead bounds.
No new physical timing accuracy claim follows from them.
Evidence: HOME/tmp/aap-instruction-reference-v1.COJI8ykm,
final-expanded-v1.log and host-bench-v1.json.
All 132 reference probes and script ownership audit pass.
No production emulator changes or full sweep in this stage.

## Expanded arithmetic operand distributions

The reference suite now runs 364 probes. The preceding
132 retain their exact timing baselines. Added:

- 32 positive double-word dividends, each tested with
  positive and negative divisors using DIV, for 64 probes.
  Construct the dividend from a known nontrivial quotient,
  divisor and remainder, then split it at bit 35. Both
  result words are independently checked.
- 26 pairs of exact FAD/FSB operands with exponent
  alignment distances 1--26 bits; 26 exact FMP products
  and corresponding FDV quotients with short normalized
  fractions, for 104 probes.
- 32 FMP and 32 FDV cases using positive full-precision
  27-bit normalized fractions, with an independent
  54-bit integer multiplication/division oracle for the
  unrounded positive result, for 64 probes.

All run with instruction and data in Type 162 fast memory.
All semantic and exact aggregate cost assertions pass.

| Sample | Count | Total ticks | Mean ticks |
| --- | ---: | ---: | ---: |
| DIV, positive divisor | 32 | 651342 | 20354.44 |
| DIV, negative divisor | 32 | 720377 | 22511.78 |
| FAD, exponent alignment | 26 | 141427 | 5439.50 |
| FSB, exponent alignment | 26 | 172731 | 6643.50 |
| FMP, exact short fractions | 26 | 259262 | 9971.62 |
| FDV, exact quotient | 26 | 415497 | 15980.65 |
| FMP, full precision | 32 | 474834 | 14838.56 |
| FDV, full precision | 32 | 643794 | 20118.56 |

The full DIV sample is more informative than the original
uniform single-word IDIV sample, which often has a very
small quotient. The floating-point results demonstrate
large operand-dependent variation around DEC's published
class figures. They do not prove that the historical
means correspond to any particular distribution. No new
arithmetic delay was introduced merely to fit those figures.
The 3--5 percent physical workload accuracy target remains
unverified. Further calibration needs exact reference
workloads or circuit-level validation of omitted propagation.

Evidence: HOME/tmp/aap-memory-final-v1.gyZ5FqNN,
final-reference-v1.log. Registry/ownership audit passes.

## Current direct reference qualification

2026-12-15: all 364 existing instruction reference probes pass with
AAP source 8b6bf4e42ebad98779c8d6a22f5821f54c87a447. The C fixture
is unchanged; before/after output is byte-identical, including all
aggregate ticks. The canonical registry entry also passes through
run-id. Pulse cancellation, carry, memory latency/relocation,
DECtape and APR layout regressions pass on the same source revision.
Evidence HOME/tmp/aap-batch-consolidation.3HMJQP.

## Current instruction batch qualification

2026-12-15: the 34 historical Batch50/Batch100 groups are now canonical
instruction-named roots. The original host build lacked an explicit C
dialect, and the old console milestone producer was deliberately removed
by AAP commit ac603e8. The repair uses explicit C99 and the testkit's
existing direct APR pulse callback, not restored production diagnostics.
The test-only aap-batch-probe.c executes the real current APR through
the existing native fixed-origin DXR batch loader. Preserve the original
Moby core/Type 162 fast memory configuration and observe IT0/ET0A from
the actual pulse clock. HALT is accepted only after the actual executive
HALT instruction and its completion pulse; malformed loader replies and
execution limits fail. The existing milestone parser is unchanged.

All 2900 cases (ten groups of 50, 24 groups of 100) pass. For each case,
the original and consolidated guest generators yield identical input
words and expected results, and both checkers pass on the same actual
execution record with identical complete tick totals. The common oracle
retains exact PC sequences, opcode order, XCT nesting, BLT/byte
continuation, pointer updates, doubleword and memory readbacks. No
instruction result or timing record is synthesized. The original
production console trace is not restored and the production P10PERF
aggregate profiling interface is unchanged.

The direct instrumentation regression passes 20 cases / 60 executions
(trace output disabled once and enabled twice per case). Canonical
BLT overlap run-id passes 100/100. Static coverage family labels remain
identical (177); both DAIMOS-testkit coverage consumers work with the
canonical aap-kernel-coverage.py path. These are fixture and static
source results, not full instruction-path coverage, new physical timing
calibration or qualification of all other historical console tests.
Evidence HOME/tmp/aap-direct-batch.7LyB6q (all.log, failures.json,
instrumentation.log, dispatch.log, coverage-before.txt, coverage-after.txt).
