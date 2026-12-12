# PDP-6 GCC Phase H: isolated HI store timing V690

2026-12-09. Close the V688 logical-store measurement gap. Compare actual
production V677 and V688 Os emitters, not a handwritten approximation.
V680 strict printer extraction on both cc1 binaries: 720 length checks
each, zero deviations/rejections. Base and PDP6 selected sequences
byte-identical for each ABI. V689 reuses V681 register/memory/stack
oracle and V169 independent link replay, on 60 paired contexts:
register AC1/AC4, memory pointer slot indexed by AC16, and constant
logical pointer; native S=18/S=16 and logical S=1 positions including
word crossings, complementary dirty data/source patterns, ABI71/72.
Constant symbolic target resolved to the existing oracle DATA address.

Each sequence is run 1, 33 and 65 times. The three linked images for
one variant have identical maps and differ in exactly one immediate
repeat-count word. All 360 images pass AAP and SIMH (720 guest runs),
plus 360 AAP V3 profiler replays. Counts and timings are sums of complete
IT0 intervals, excluding terminal HALT. Difference of full-run times
divided by 32 measures store plus common outer repeat control. It
removes fixed setup and validation overhead; it is not a pure
instruction-local timing or a physically calibrated wall time.
The 1->33 and 33->65 slopes differ by 0.625 ticks per store on both
versions in all cases. Paired time deltas agree exactly. Use the latter
slope below; decimals are model arithmetic, not physical precision.

| Pointer/path | Pairs | V677 ticks | V688 ticks | Change percent | Inline words | Stack peak |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Register native | 16 | 91455.5-92895.5 | 36650.5-38150.5 | -59.93 to -58.93 | 75->20 | 3->1 |
| Register logical | 20 | 645924.5-669924.5 | 880049.5-904049.5 | +34.95 to +36.25 | 75->20 | 3->3 |
| Slot native | 8 | 104720.5-106160.5 | unchanged | 0 | 75->23 | 3->3 |
| Slot logical | 10 | 655069.5-679069.5 | 900719.5-924719.5 | +36.17 to +37.50 | 75->23 | 3->3 |
| Constant logical | 6 | 629704.5-653704.5 | 875349.5-899349.5 | +37.58 to +39.01 | 67->15 | 3->3 |

Inline lengths include the whole emitter, including untaken branches;
resident deltas in this linked harness are -54 words for register and
-51 for slot/constant forms (literal pool included). Body 62->10 inline
words. Each logical iteration retains exactly 16 DPB and 15 IBP.
Executed intervals per store plus repeat control are register-native
12->5, register-logical 73->107, slot-native 12->12, slot-logical
73->109, constant-logical 69->105. The 16 CAMN, TRZ and ROT and extra
JRSTs dominate logical slowdown; memory timing also changes. Native
register dispatch avoids two PUSH, one POP and scratch setup.

For an additive mix of these register-only accesses, native saving
about 54745 ticks and logical extra cost about 234125 ticks imply
break-even at about 19 percent logical stores. This is illustrative,
not a workload frequency estimate or general policy threshold. For
slot/constant logical paths no native dispatch saving offsets the cost.
Os deliberately trades logical-path execution time for resident RAM;
O2 keeps unrolled stores. Keep V688 installed, no compiler change.
Phase H natural workload results remain those in V688. These repeated
same-address measurements do not establish all alias contexts or
application workloads; no non-PDP6 CPU measurement here.

Manifest PDP6-GCC-PHASE-H-HI-STORE-TIMING-20261209-V690.json
SHA256 7087c6f3891b2e11291be4ab1c57a9176da288f7704ba732fc6186e4451eac1f.
