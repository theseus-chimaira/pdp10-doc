# p10perf: PDP-6 memory calibration, version 2 (2026-12-02)

## Source of the reference timings

DEC F-61 (February 1964), printed p. 4, describes Type 163 core
memory with 2000 ns cycle and 800 ns access and Type 162 fast
memory with a nominal 400 ns cycle. These are not Type 161C
timings. AAP's emu/mem.c explicitly describes its core logic
as based on the 161C.

The relevant detailed source is DEC F-67 (162, 161C), April
1966, printed pp. 1-4 and 1-5, table 1-1 (PDF pages 11 and 12):
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-67_162_161C_Apr66.pdf

The two pages were rendered and visually inspected. All figures
below are ns. The manual's reference configuration has a 10 ft
bus and no relocation. Additional cable length adds 3 ns per
foot; relocated core access adds 100 ns.

| Request | Time in memory | Type 166 call-to-return |
| --- | ---: | ---: |
| Fast read | 115 | 380 |
| Fast write | 155 | 420 |
| Fast read/write | 115 | 645 |
| Core read | 2485 | 2750 |
| Core write | 485 | 750 |
| Core read/write | 2485 | 3015 |

Read/write uses the read access followed by a later write restart
(265 ns in the processor, no response from memory). Its combined
service demand is the sum of those two calls. The complete 161C
cycle is 4700 ns; memory access and cycle time are distinct.
The manual explains that interleaving reduces waiting on busy
core banks. No independent read/write cycle time is specified for
fast memory in this detailed manual.

## Measured AAP limitation

The current APR source acknowledges both fast and core memory
with provisional 200-tick delays for mai_addr_ack and mai_rd_rs.
The memory model services requests synchronously and does not
simulate the complete core cycle or bank availability in time.
Consequently a core operand can cost the same logical ticks as
a fast-memory operand.

No latency constants or architectural behavior were changed in
this stage. Logical scheduler delays remain uncalibrated. Another
scheduler issue to investigate is rempulse removing a relative
delay queue node without adding its delta to the successor; its
only current caller cancels a memory error timer. The impact on
ordinary measured workloads has not been established.

## Version 2 instrumentation

Enable with P10PERF_AAP_V2=1. The adapter now counts mc_rq_1
pulses by fast/core selection and read/write/read-write mode.
This is request accounting, not measurement of memory completion
or physical cycles. Counters accumulate only over completed outer
IT0 intervals. The terminal instruction remains excluded.
The additional 12 64-bit counters and flag require negligible
storage relative to the existing 8 KiB opcode histogram.
The legacy P10PERF_AAP_V1=1 profile remains supported.
If both options are enabled, v2 takes precedence.

The analyzer p10perf.py (installed as bin/p10perf) retains both report formats:

    p10perf memory-reference
    p10perf report guest.report.txt
    p10perf report --json guest.report.txt
    p10perf compare --same-workload old.report.txt new.report.txt

The new nominal_memory_service_ns metric is the dot product of
the six request counts and the table's call-to-return costs.
It is an isolated-reference service demand, NOT elapsed time,
a timing estimate for the actual machine, or a correction to
the logical ticks. It does not account for core busy waiting,
overlap, relocation, bus length or actual memory population.
The comparison exit gate remains the logical tick criterion.
The source-based model identifier prevents comparing profiles
from different adapter builds.

## Controlled probes

All 14 guest instruction probes passed with their semantic
oracles. Current logical tick baselines:

| Instruction | Ticks |
| --- | ---: |
| MOVEI | 1401 |
| MOVE fast operand | 1701 |
| MOVE core operand | 1701 |
| MOVE indexed | 2251 |
| MOVE indirect | 2201 |
| ADD fast/core operand | 2251 |
| ADDM fast/core operand | 2001 |
| ASH 1 | 2075 |
| ASH 18 | 3350 |
| IMUL fast/core operand | 8252 |
| IDIV core operand | 12401 |

Operand values are fixed by the test. The tests validate memory
request counts, not hardware instruction durations. Replacing
one core read with a fast read reduces nominal demand by
2370 ns, while the actual logical ticks stay equal.

KCC base PDP-6 semantic pair
pdp10-wide-arithmetic-operators-v1.c passes in both modes:

| Metric | Noopt | Opt |
| --- | ---: | ---: |
| Complete outer intervals | 4362 | 4105 |
| Logical ticks | 10592212 | 10111353 |
| Fast read requests | 4949 | 4900 |
| Fast write requests | 3719 | 3539 |
| Fast read/write requests | 45 | 34 |
| Core read requests | 5450 | 5179 |
| Core write requests | 669 | 669 |
| Core read/write requests | 0 | 0 |
| Nominal memory service demand (ns) | 18960875 | 18114310 |

The logical cost drops 4.5397%; the reference service demand
drops approximately 4.47%. These independent metrics are not
a physical speedup measurement.

## Verification and installation

New registered manual test:
pdp10-testkit/tools/test-p10perf-calibration.py.
It checks all 14 guest executions, exact current timing counts,
memory-reference arithmetic and malformed profile rejection.
The existing v1 aggregate suite passes unchanged in semantics
with v2 reader and producer.

Evidence: HOME/tmp/p10perf-calibration-v2.GlPIOTUw
including F-67_162_161C_Apr66.pdf and rendered pages.
Installed calibration regression:
HOME/tmp/p10run-backend-regression-v1.6v9_c1j5
Installed legacy regression:
HOME/tmp/p10run-backend-regression-v1.p1lo_ons

Installed adapter SHA256:
bfcb33de404c8c83e122338046bc43f6251bee2846f63989208f4fb1d22c06bb
Installed analyzer SHA256:
3111eea69a1bd3834f6b06188bcb1f1621367e4955987731475bf032a66dc4a0

Prior installed executables are retained in the evidence directory.
No full semantic sweep and no DAIMOS source changes.

## Next calibration work

Measure memory call/return intervals directly at the APR pulse
boundaries; resolve the relative-delay cancellation issue with
a scheduler test. Then implement and validate a physical memory
timing model with separate ACK, read restart and core-bank
availability, taking account of 161C read/pause/write behavior.
Establish CPU delay units from the original pulse schematics.
Only after those checks can a total physical time be reported.

All 82 installed-backend compatibility checks passed with
profiling disabled. Evidence:
HOME/tmp/p10run-backend-regression-v1.lghglqko.

## First native APR timing change

The actual relative-delay queue cancellation bug is now corrected
in pdp6/emu/apr.c: rempulse adds the removed node's delta to its
successor before freeing the node. Inserting a new pulse had already
preserved the successor's absolute timestamp, so no queue redesign
is needed.

The APR now stores one uint64_t pulse_clock, advanced by stepone
only when dispatching the first pulse at each timestamp. All zero
delta pulses share that time. The clock starts at zero when Apr is
allocated and is not reset when a power-clear recreates the queue;
it is an elapsed scheduler counter, not a wall clock or a claim of
nanosecond calibration. The batch profiler reads the core clock
plus the pending pulse's delta at its pre-dispatch hook instead of
accumulating the same delays independently.

Production APR diff: five added lines (including one comment) in
emu/apr.c and emu/pdp6.h; one 64-bit field. The adapter removes its
duplicate clock field. No additional event types, polling, memory
latency constants, or peripheral timing changes.

The registered testkit test aap-pulse-cancel-v1 includes the actual
APR source, with unused sections discarded at link time. The
original queue failed the middle-event cancellation assertion.
The corrected implementation passes middle/head/same-time
cancellation, empty queue handling, dispatch timestamp and
simultaneous pulse tests. Both p10perf suites pass on the explicit
candidate, including all 14 prior instruction timing baselines.
The long BLT, PDP-6 carry and divide backend probes also pass on
that candidate. The normal headless emulator builds successfully;
only the batch adapter was installed in this stage.

Evidence: HOME/tmp/aap-timing-minimal-v1.IkUg33zG.
Candidate profiles:
HOME/tmp/p10run-backend-regression-v1.qng_f7i4
HOME/tmp/p10run-backend-regression-v1.i_5u826k
Candidate backend probes:
HOME/tmp/p10run-backend-regression-v1.ai2whnol
Installed adapter SHA256:
ee9cb42ff348e6e2f5dbc4e57dd0eb9d9fbae45c508aba4610c790dca70fd1ce

The original Type 162/161C memory manual chapters 2 and 3
(pp. 2-4, 3-3 and 3-4; PDF pages 21, 26 and 27) were also
reviewed. FMC T0/CMC T1 generate address acknowledgment
separately from read restart. Core read restoration and the
read-write pause must be represented before bank availability
is reliable. These are the next small changes to the existing
memory handshake, not a new scheduler. Physical calibration
of CPU and memory timing remains incomplete.

All 82 installed-backend compatibility checks passed after the
clock change. Evidence:
HOME/tmp/p10run-backend-regression-v1.iy9mejn8.

## Uncontended memory-service calibration

The next native APR change reuses mai_addr_ack, mai_rd_rs and
mc_wr_rs, without allocating state or adding pulse types. The
existing request dispatch (50 ticks) and final MC RS T1 (50)
consume 100 ticks of each ordinary memory call. Therefore the
read restart delays are 280 and 2650 for fast/core, and the
write acknowledgment delays are 320 and 650. The separate
read-write restart is 215 plus the existing 50. These choices
reproduce the reference call-to-return times in DEC F-67,
table 1-1, for an uncontended, unrelocated Type 166 call.

wakemem now returns the actual accepting Mem pointer rather
than void. This distinguishes the fast-memory response from
core fallback when fast memory is absent. The read
acknowledgment itself retains the previous 200-tick delay:
its exact circuit timing is not calibrated yet. This stage
does not model core occupancy or overlapping restoration,
interleaving, bus length, or relocation timing. The nominal
CPU pulse delay scale remains subject to calibration.
Accordingly p10perf continues to report logical ticks, not
elapsed physical nanoseconds. No peripheral timing changes.

The native core delta relative to the beginning of this
stage is 18 insertions and 13 deletions across apr.c, mem.c,
and pdp6.h. No added persistent storage, event types,
or polling. Including the preceding scheduler correction,
the delta relative to HEAD is +23/-13.

The testkit's registered aap-memory-latency-v1 test calls
the actual memory subroutines, checking 12 call-to-return
intervals and data results for fast memory, core memory and
core fallback at low addresses without fast memory. It
measures 380/420/380+265 and 2750/750/2750+265 ticks,
respectively. All pass. The 14 guest instruction probes
preserve their original semantic oracles and memory counts.
Their new costs also exactly satisfy the predicted increase
from the previously recorded service times and the reference
timings. Existing p10perf regression baselines were updated
for the new timing model, not relaxed.

| Instruction | Prior ticks | Current ticks |
| --- | ---: | ---: |
| MOVEI | 1401 | 3971 |
| MOVE fast operand | 1701 | 4351 |
| MOVE core operand | 1701 | 6721 |
| MOVE indexed | 2251 | 7351 |
| MOVE indirect | 2201 | 9671 |
| ADD fast operand | 2251 | 4981 |
| ADD core operand | 2251 | 7351 |
| ADDM fast operand | 2001 | 4726 |
| ADDM core operand | 2001 | 7096 |
| ASH 1 | 2075 | 4725 |
| ASH 18 | 3350 | 6000 |
| IMUL fast operand | 8252 | 10982 |
| IMUL core operand | 8252 | 13352 |
| IDIV core operand | 12401 | 17621 |

KCC base PDP-6 wide-arithmetic test passed in both modes.
Logical ticks 25096737 (noopt) versus 23924263 (opt), a
4.6718 percent reduction. Outer intervals are unchanged
from the earlier comparison (4362 versus 4105). The new
profile model identifier prevents accidental comparison
with pre-calibration results.

The candidate long BLT, carry and divide probes passed.
The installed adapter passed all 82 backend checks and both
p10perf regression suites. Standard headless emulator
compiled successfully, but only the batch executable was
installed. Registry audit passed. No full semantic sweep.

Evidence: HOME/tmp/aap-memory-latency-v1.PJw5dIfo
Candidate instruction probes: HOME/tmp/p10run-backend-regression-v1.9e2ncl2q
Installed compatibility: HOME/tmp/p10run-backend-regression-v1.pr1s29o4
Installed profiler: HOME/tmp/p10run-backend-regression-v1.h26anq32
Installed calibration: HOME/tmp/p10run-backend-regression-v1.7fk3k0sv
Installed adapter SHA256:
3e041ab0c4a3baf51adb09fea1caa20a2b83e3d2667568cf1d7b6fa13d35d189

Next: model the Type 161C 4700 ns busy interval separately
from processor service time, including the read-write pause.
Use the existing timestamp and memory-selection logic and
keep the implementation small. Validate same-bank and
independent-bank accesses before claiming physical timing.

## Core-module availability

The single-processor memory model now accounts for the Type
161C 4700 ns nominal cycle separately from call-to-return
latency. Each core module has one uint64_t ready timestamp.
memwait() delays the existing MC RQ 1 pulse until the addressed
module is available. The processor advances through its ordinary
scheduled pulses; no host waiting, polling, or new pulse types
are introduced. wakemem() records availability at an accepted
request. The existing bus selection, including fast-memory
fallback, is used for both waiting and acceptance.

For a read-write pause the ready timestamp is extended at the
write restart to at least restart + (4700 - 2485) ticks. This
2215-tick tail is a conservative nominal cycle remainder, NOT
a calibrated measurement of CMC T5-to-T11. Figure 3-8 (printed
6-49, PDF page 81 of F-67) shows the separate read, pause, and
restore paths. Exact pause/restore and address-acknowledge
timing still require calibration. The full pulse scale is not
yet physically calibrated.

Occupancy is enabled only for modules attached to a single
processor; shared modules retain the preceding model because
separate APR clocks do not constitute a shared timebase.
No interleaving, DMA, peripheral timing, or multiprocessor
arbitration changes. The model still handles memory data with
the existing synchronous bus implementation; the wait is on
the new request before its dispatch, not a cycle-by-cycle
simulation of core restoration.

The batch adapter now attaches sixteen independent Type 161C
16K-word modules rather than one 256K-word allocation modeled
as a single module. This preserves the guest address space and
word storage size; the host needs fifteen additional module
descriptors and eight bytes of timing state per module. The
normal emulator's configured memory modules are unchanged.

The registered direct memory test now separates uncontended
calls from same-module waits, independent-module reads, and a
delayed read-write restart. It verifies 2750 ticks for an
uncontended core read and 4700 ticks between consecutive
same-module read completions, with no delay from an unrelated
busy module. A deliberately delayed write restart is followed
by a same-module read in 4865 ticks under the provisional tail
model. Both data and timing assertions pass. The 14 guest
instruction fixtures preserve all prior semantic results and
request counts, with updated exact scheduler cost baselines.

KCC base PDP-6 wide-arithmetic test:
| Model | Noopt ticks | Opt ticks | Reduction |
| --- | ---: | ---: | ---: |
| Original | 10592212 | 10111353 | 4.5397% |
| Service latency | 25096737 | 23924263 | 4.6718% |
| Module occupancy | 29911709 | 28599486 | 4.3870% |

Both builds pass; completed outer instruction counts remain
4362 and 4105. Costs are logical ticks, not physical elapsed
time. The installed adapter passed all 82 backend checks and
both profiler suites. The normal headless executable compiled;
only the batch adapter was installed. No full semantic sweep.

Evidence: HOME/tmp/aap-core-bank-v1.2ZfTObbb
Candidate probes: HOME/tmp/p10run-backend-regression-v1.3wkip8cb
Installed backend checks: HOME/tmp/p10run-backend-regression-v1.cr8p5mf0
Installed profiler: HOME/tmp/p10run-backend-regression-v1.bpsptqpf
Installed calibration: HOME/tmp/p10run-backend-regression-v1.3n4tpyos
Installed adapter SHA256:
f4464712e03f17628dd52694f7312894d5ed24120daa9c2e61ed10e1adf005f4

Combined native AAP changes relative to the prior repository
HEAD: +84/-33 lines in three files, including scheduler clock,
queue correction, access service times, and bank availability.
Next: validate the write-restart tail and ACK paths against the
schematics, then calibrate CPU instruction pulse durations.

## Address acknowledgement and write-restart refinement

DEC F-67 (162,161C), April 1966, figure 2-8 (printed p. 6-17,
PDF page 65), figure 3-5 (p. 6-43, PDF page 78) and figure
3-8 (p. 6-49, PDF page 81) were inspected. Type 162 FMC T0
sends ACK, FMC T1 sends the read restart, and the write-only
processor restart follows ACK by a nominal 70 ns plus bus
delay. Type 161C CMC T1 sends ACK for both read and write.
The APR previously folded all the write response overhead
into ACK, and used a provisional 200 tick ACK for reads.

Separate the 70 tick processor write-restart delay using
the existing mc_wr_rs pulse. Retain the table 1-1 service
totals and existing 50 tick request and return pulses.
The resulting ACK delays after MC RQ 1 are 250 ticks (162)
and 580 ticks (161C), for either read or write. The
read-restart delays remain 280 and 2650 ticks. Thus the
nominal fast read ACK/restart gap is 30 ticks; the core
gap is 2070 ticks. These ACK delays are a decomposition of
the existing calibrated service totals, not independently
measured bus propagation times. The 10-ft bus and remaining
interface delay are still lumped into the service estimate.
The common processor ACK handler also uses the 70 tick
delay on its non-existent-memory write response path.

Figure 3-5 confirms both write-only and read-pause-write
operations wait at CMC T5 until a write restart is received.
The core module now extends its ready deadline for either
form, not only read-write. Figure 3-8 shows 1900 ns of
explicit delay modules from CMC T6 through T11
(200+200+1000+400+100), plus propagation. Retain the
provisional conservative 2215 tick tail (4700-2485) rather
than equate the delay-module sum to restart-to-availability
time. Exact propagation and restoration are still open.

Native diff: +18/-13 lines in apr.c and mem.c, no new
pulse types, storage fields or host waiting. The direct
memory regression now observes ACK and both restart pulses,
asserts their separation and all prior service timings,
and delays the pending write-only restart to exercise the
new deadline extension. Delayed write-only and read-write
cases both pass. All 364 instruction-reference probes
(including the expanded arithmetic samples), three profiler
suites, 82 installed backend compatibility checks, and
headless build pass. The KCC base PDP-6 wide-arithmetic
pair retains its previous 30007014 / 28651801 tick
comparison (-4.5163 percent). The batch backend is installed;
no full semantic sweep.

Evidence: HOME/tmp/aap-memory-final-v1.gyZ5FqNN
Installed backend checks: HOME/tmp/p10run-backend-regression-v1.hbc50w7s
Candidate profiler: HOME/tmp/p10run-backend-regression-v1.shbpfw9k
Candidate calibration: HOME/tmp/p10run-backend-regression-v1.psp2rdeo
Candidate arithmetic: HOME/tmp/p10run-backend-regression-v1.s1kgxd2q
Installed adapter SHA256:
f642bc35517d5a8055a5a44bee7234976b902af006de8df78432ea1cd7a84582

## Paired Type 161C interleaving and relocation timing

DEC F-67 (162,161C), April 1966, printed p. 3-1 (PDF
page 24, one-based) and figure 3-2 (PDF page 75) specify
the interleave switch: substitute MA21 for MA35 in CMA,
and MA35 for MA21 in module selection. Thus two adjacent
16K modules alternate on consecutive logical addresses.
Table 1-1's introduction (printed p. 1-5, PDF page 12)
specifies 100 ns extra for relocated core accesses and
no relocation of fast-memory addresses.
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-67_162_161C_Apr66.pdf

Membus has one byte of configuration, one bit for each
adjacent pair (eight pairs total). interleavemem(bus, mask)
must be called before loading/running the processor; a
selected pair requires two distinct 16K modules. Invalid
masks or incomplete pairs are rejected without changing
the configuration. Reattaching a module clears the
associated pair bit. The core-address helper swaps bits
14 and 0 in the host's numeric address (DEC MA21/35)
when its pair is enabled. Both module selection and
the local word offset use the transformed address.
The CPU memory bus, bank-wait lookup and direct
getmemref loader/examiner all use that same mapping.
Fast-memory addressing takes precedence and is unchanged.

The native API supports independently configured pairs.
For compiler measurements, the batch adapter exposes
all pairs or no pairs:

    export P10_AAP_INTERLEAVE_V1=1
    export P10PERF_AAP_V2=1

Unset P10_AAP_INTERLEAVE_V1 or use 0 for the existing
non-interleaved configuration; 1 enables all eight
pairs. Other values fail instead of silently choosing a
configuration. The build hashes a separate configuration
tag for the interleaved profile model ID. p10perf compare
rejects profiles from different memory configurations;
compare opt/noopt within each configuration separately.
The normal interactive emulator has no new configuration
command; the core API and batch option provide the required
compiler-test configurations.

After successful relocation, the existing MC RQ 1 pulse
uses a 150 tick initial delay rather than 50. Bank wait
is evaluated at the delayed request time, so relocation
can overlap an outstanding core cycle without extending
it. The existing relocation-inhibit flag governs the
extra delay. The second read-write call does not relocate
again. No additional event types, polling or storage
allocation. Native delta +59/-18 in three files; the
bus adds one configuration byte (host structure padding
may increase its allocated size). Guest RAM is unchanged.

The direct memory regression checks every logical address
of a 32K interleaved pair against its expected physical
bank and offset, invalid/missing pair masks, fast AC
mapping, ordinary and relocated reads/writes/read-write
requests, same-module waiting, alternating-module
accesses, and relocation followed by interleaving.
Uncontended relocated core service is 2850/850/3115 ticks
(read/write/read-write total), and a relocated same-bank
read pair remains 4700 ticks apart. Fast memory stays at
380/420/645. No new memory timing approximation is introduced.

All 364 instruction-reference probes and all three
profiler suites pass with their existing non-interleaved
baselines. The extended aggregate profiler regression
also runs the same loop twice with interleaving enabled,
checks identical image and opcode counts, checks the
interleaved BLT result, verifies invalid configuration
rejection, and requires cross-model comparisons to fail.
The small loop costs 40700 ticks without interleaving
and 39749 with it (2.34 percent less). All 82 installed
backend checks and the standard headless build pass.
Only the batch executable was installed.

KCC base PDP-6 wide-arithmetic test, same compiler and
source, both modes pass in both configurations:

| Configuration | Noopt ticks | Opt ticks | Reduction |
| --- | ---: | ---: | ---: |
| Non-interleaved | 30007014 | 28651801 | 4.5163% |
| Interleaved | 27292083 | 26489221 | 2.9417% |

Instruction intervals (4362/4105) and memory request
counts are identical between configurations. The changed
relative optimization benefit is due to the modeled
bank-wait differences. These are logical timing costs,
not independently verified physical elapsed times.

Evidence: HOME/tmp/aap-interleave-relocation-v1.yo6jdNTB
Candidate reference: reference-v1.log
Candidate profiler: HOME/tmp/p10run-backend-regression-v1._u9dk1ly
Installed profiler: HOME/tmp/p10run-backend-regression-v1.gbmlfaua
Installed compatibility: HOME/tmp/p10run-backend-regression-v1.lposev2s
Installed adapter SHA256:
06d1ee29067a56bd5a3c9b002fc3d88108c4b1ad394e46cb8c76eff37fcf8ab6

Scope remains deterministic single-processor compiler
tests. Shared-module arbitration, DMA and peripheral
timing are not calibrated. Exact core restoration and
the independent 3--5 percent workload accuracy target
remain open. No full semantic sweep.
