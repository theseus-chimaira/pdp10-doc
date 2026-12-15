# P10PERF Type 166 carry timing calibration

## Physical reference

- DEC F-67, Arithmetic Processor 166, Instruction Manual, Volume 1,
  September 1965, printed pp. 6-8--6-9 and 6-16 (PDF pages 122,
  123, 130, one-based). The AR partial addition forms the XOR;
  parallel carry-initiate gates generate the carries, and serial
  ripple gates propagate them through partial-sum ones. The
  completion detector ORs the initiating pulses and all carry
  outputs; overlapping pulses keep it asserted until completion.
  Both halfword increment inputs can be active simultaneously.
  https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-67_166instrManVol1_Sep65.pdf
- Volume 2, figure 6-9 (AR-2), PDF page 78: carry-completion
  pulse amplifier and separate 100 ns delay when complement
  continuation is active.
  https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-67_166instrManVol2_Sep65.pdf
- DEC F-67, PDP-6 Circuits, May 1966, sections 3.13, 4.8 and
  4.10. Type 6205 carry output pulse width is 25 ns; Type 6603
  control amplifier generates a 40 ns pulse after about 25 ns.
  Type 6615 includes the carry-completion detection inverter.
  https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-67_circuitInstr_May66.pdf
- Bell et al., The Evolution of the DECsystem 10, CACM 21(1),
  January 1978, p. 59: approximately 20 ns per carry stage,
  typical carry time about 100 ns versus 720 ns for 36 stages.
  https://archive.computerhistory.org/resources/text/DEC/pdp-10/dec.pdp-10.the_evolution_of_the_DECsystem_10.1978.102630382.pdf

## Implementation

Replace the fixed 100 tick increment and 50 tick general-add
carry-completion delays in apr.c with a nominal duration computed
from the actual partial sum and initiating carry mask. The helper
propagates all active carry pulses in parallel using word operations,
updates a local partial sum on each wave, and stops when the wave
is empty. It accounts for interacting simultaneous halfword
increments and a carry out of the sign bit. Architectural results
and carry flags still come from the original ar_cry_in().

The initial control pulse is modeled as 40 ticks; each ripple stage
takes 20 ticks and its output lasts 25 ticks. Increment starts
with the initiating inputs at time zero; full addition starts with
the generated carry outputs at time 20. The nominal completion
time is the maximum of the initiating pulse end and the last
carry pulse end, plus 25 ticks for the completion amplifier.
The resulting range is 65--770 ticks. The separate explicit
100 tick complement-continuation delay is unchanged.

This is a nominal pulse-duration approximation, not measured
transistor-level timing. Propagation and pulse-width figures
are drawn from the sources, but the complete interface delay,
wiring/loading, detector threshold and register settling are not
independently calibrated. The 3--5 percent workload accuracy
target remains unverified. In particular, long signed divide
carry sequences merit further comparison with historical timings.
No new event types, allocations or persistent memory are required.
The production change is confined to apr.c (+34/-14).

## Verification

New registered native regression
misc/compat/test-aap-carry-timing.sh includes the actual APR
core and compares its word-parallel timing calculation with an
independent per-bit arrival-time oracle. All 365647 comparisons
pass (111 boundary/halfword cases, all 65536 pairs of 8-bit
operands, and 300000 deterministic 36-bit add/increment cases),
plus four explicit endpoint checks.

The arithmetic profiler test now includes two identical ADD
instruction layouts with different carry lengths; all 17 guest
cases pass exact word assertions and timing baselines. ADD 0+1
has 5925 ticks, ADD (2^30-1)+1 has 6510 ticks; both previously
had 5910 ticks. The 585 tick difference agrees with the nominal
model's 650 versus 65 tick carry interval. Signed integer
division, FP normalization and negative FDV retain their
semantic results. This is validation of the implemented model,
not independent measurement of physical elapsed time.

| Instruction/workload | Prior ticks | Current ticks |
| --- | ---: | ---: |
| ADD short chain | 5910 | 5925 |
| ADD long chain | 5910 | 6510 |
| IDIV 17 / 3 | 19870 | 23325 |
| IDIV -17 / 3 | 20520 | 23875 |
| IDIV 17 / -3 | 26470 | 48300 |
| IDIV -17 / -3 | 26720 | 48520 |
| FDV 3 / 2 | 20101 | 21306 |
| FDV -3 / 2 | 20751 | 23566 |

Existing profiler baselines updated to account for the new model;
the memory probe suite retains its exact memory-request counts
and prior service/occupancy accounting. The KCC base PDP-6
wide-arithmetic pair passes with 30007014 noopt versus 28651801
opt ticks (4.5163 percent reduction). Completed instruction and
memory request counts are unchanged. All 82 installed backend
checks, all three profiler suites, and the normal headless
emulator build pass. Only the batch executable was installed.
No full semantic sweep or peripheral changes.

Evidence: HOME/tmp/aap-carry-calibration-v1.ODpPv4Ea
Native bit-oracle regression: registered test above.
Candidate combined probes: HOME/tmp/p10run-backend-regression-v1.nsrn792s
Installed arithmetic: HOME/tmp/p10run-backend-regression-v1.awz7f72b
Installed aggregate: HOME/tmp/p10run-backend-regression-v1.764k1g_n
Installed memory: HOME/tmp/p10run-backend-regression-v1.7glarjsp
Installed backend compatibility: HOME/tmp/p10run-backend-regression-v1.u6drwc3h
Installed adapter SHA256:
62bc0e19e238b10033eefb5c586de5f9d8af5786aad7b99bf7a41603ede92f17

Next: calibrate complete instruction timings in a comparable
memory configuration using the original DEC timing tables.
Check remaining memory ACK, read-write pause and relocation
timing, and investigate interleaving without replacing the
existing scheduler. Host throughput impact of the carry helper
has not yet been benchmarked.

2026-12-15: the canonical direct carry regression passes with the
current AAP sources. Its C fixture is byte-identical to the previous
registered fixture; the shared private build uses explicit C99.
