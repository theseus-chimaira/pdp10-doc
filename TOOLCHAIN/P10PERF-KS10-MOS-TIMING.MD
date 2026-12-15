# P10PERF KS10 MOS TIMING

Historical research and qualification from 2026-12-02. Model fingerprints, measurements and limits are retained. The current backend is described in P10PERF-KS10-RTL-BATCH.MD; no physical calibration or new qualification is claimed here.

<a id="mos-waveforms"></a>

## KS10 MOS timing from original rendered waveforms

### Sources

The user supplied the complete scanned EK-0KS10-TM-002
technical manual (September 1979 revision, 259 PDF pages)
and KS10_MaintSch_Apr78 (249 PDF pages). Both were rendered
locally, including the original timing traces and engineering
drawings. The earlier inability to retrieve web screenshots
no longer blocks examination of these sources.

Relevant manual printed pages (one-based PDF page):
5-17 (104), 5-24 (111), 5-62 (149), 5-63 (150),
5-64 (151), 5-65 (152), 5-68 (155), 5-70 (157).
Relevant M8618-0 drawing sheets: MMC9 refresh logic sheet 9
(PDF 121), MMCA cycle logic sheet 10 (122), MMCB write logic
sheet 11 (123), MMCC clocks sheet 12 (124). The engineering
drawings are the April 1978 revision, not proof of every
later memory-controller ECO.

### Memory and bus boundaries

Figure 5-27 shows the earliest write-data cycle at the
150 ns T edge following the command/address at time zero.
The labeled nominal sequence has MEM BUSY deassert at
(600 ns) and a possible new command/address at (750 ns).
The parentheses and waveform discontinuities are important:
data can arrive later, as explicitly stated in section
5.7.4 and figure 5-10. Do not equate this example with
an unconditional fixed 750 ns command-to-command time.

Figure 5-28 shows the clean read MEM BUSY release and
DATA CYCLE assertion at 750 ns, with the possible next
command/address at 900 ns. The starred transitions are
delayed by one 150 ns clock for ECC correction. Data
starts transmission before the valid strobe; receipt
and CPU consumption are separate from array release.
The drawing shows DATA CYCLE held longer than the
initial valid-data boundary. Do not assume the whole
asserted pulse is new data or repeated completion.

Section 5.3.2 establishes that REQUEST can be asserted
at a T edge, GRANT is decided during the final bus
cycle, and the next master can transmit at the next
T edge. In idle conditions grant occurs in the request
cycle. Priority: console, UBA1, UBA3, CPU. Memory is a
slave and never requests bus mastership. An ordinary
grant provides at least two bus cycles; command/address
extends the reservation to at least three. MEM BUSY
holds the arbiter until the operation completes.
The next grant may therefore precede the next command.

Section 5.7.6 describes hardware read-pause-write:
a combined read/write command holds MEM BUSY after
the read response until the write completes, unless
uncorrectable data aborts the operation. This is not
the same as an ordinary virtual CPU read with a write
permission test, which need not issue a combined bus
operation. The present CPU adapter has not implemented
the general RPW path for UBA partial-word transfers.

### Engineering drawing observations

MMCB sheet 11 shows separate WR DATA, DATA HOLD, SET WE,
WE and WE CLR signals. WE is latched via E506, while
WE CLR is generated via E606 and the WE/CAS path.
MMCA sheet 10 uses the WE CLR path to clear CAS.
Consequently a write cannot be modeled by waiting for
data alone: row/column selection and the write path
converge before termination. The drawing also separates
MEM BUSY XMIT, MEM BUSY and NOT BUSY. A new constant
for arbitrary delayed writes must be derived by tracing
these clocked paths; do not infer it from DSKFA residuals.

The v7 private port currently uses a six-tick recovery
after write ACK plus an idle grant boundary. It has no
separate historical BUS GRANT event. The early-write
waveform is sufficient to reject six post-data ticks
as an exact historical recovery constant. It does not
by itself prove the correct late-data formula or the
mapping between the abstract adapter ACK and actual
T/R clock events.

### Refresh

Section 5.7.9 and figure 5-31 show:
- 100-count interval (nominal 15 us), 128 row addresses.
- Request at 0, REF ADD EN at 150 ns, RAS asserted
  approximately 325 ns, REF DONE at 600 ns, request
  and REF ADD EN cleared at 750 ns in idle example.
- RAS pulse approximately 300 ns.
- Refresh waits for memory to become inactive.
- If the interval counter reaches 31 while refresh
  remains pending, REF ERR is set. The hardware forces
  completion of a hung write without corrupting data.

MMC9 sheet 9 identifies E419/E420 as the interval counter,
with preset 99 (binary 01100011). Its terminal-count
MMC9 COUNT 200 L feeds the reload gate E305 and the
row-address decrement enable E417/E418. The refresh
request latch E807 is set by terminal count and held
until REF DONE. Thus reload and row advance are not
driven by refresh completion. The interval continues
through a deferred refresh. E502 decodes the high
counter bits for the pending-refresh error path.

MMCB sheet 11 E607/E408 implements REF ADD EN from
REFRESH REQ and NOT BUSY, with the hold path until
REF DONE. E805/E704 produces REF DONE from T5,
REF ADD EN and absence of DATA STROBE. Refresh is an
array-controller operation, not a periodic CPU stall.
The arbitration interaction if a new command arrives
during refresh needs separate verification; figure
5-31 alone does not establish a global bus lockout.

### Next implementation

Derive the normal and late-write cycle state transitions
from MMCA/MMCB/MMCC, then separately represent request,
grant, command, data strobe, array release and next
command. Verify the isolated controller against the
diagram boundaries, including delayed write data, ECC
and refresh overlap, before integrating a new private
CPU preparation version. Preserve the existing v7
measurements and do not claim new calibration until
the CPU and original diagnostic have been rerun.

This stage is source analysis only. No timing constants,
RTL, production emulator or reference measurements have
been changed. KS10 remains active, KA10, KI10 and KL10
remain deferred.

<a id="mos-waveform-model"></a>

## KS10 waveform-based memory port and refresh scheduler

### Evidence and scope

The uploaded DEC EK-0KS10-TM-002 figures 5-27, 5-28 and
5-31 and M8618 MMC9/MMCA/MMCB drawings support the
boundaries documented in
P10PERF-KS10-MOS-TIMING.MD#mos-waveforms.
The v8 private preparation extends v7 and replaces
mos-port-v2 with p10perf-ks10-mos-port-v3.sv. The
existing write-strobe and ordinary-I/O timing changes
remain in place. Refresh is independently implemented
but not attached to the full CPU yet.

### Port

One outstanding CPU transaction. Grant reserves the port;
command transmission follows one T edge later. The read
response and array release are at command+5 T clocks,
or command+6 for the corrected-read input. Backing-store
ACK can delay completion. Write data cannot be transmitted
until command+1; a completed write reserves three further
T clocks before release. A new request can be granted
on that release edge; its command follows at the next
edge. This reproduces the illustrated earliest-write
command-to-command interval of five T clocks (750 ns).
The busy output is logical reservation, not the physical
BUS MEM BUSY waveform.

The three-clock interval after late write data is a
provisional extrapolation of figure 5-27, not a fully
derived MMCB/MMCA gate-level timing result. The host
backing ACK is used as the model's data strobe. The
single outstanding CPU interface cannot grant a new
read on the same edge as its preceding read response;
the old transaction must retire first. This limits
back-to-back arbitration fidelity. Cancelled commands
before transmission release the reservation; cancelled
active transfers retain the remaining minimum nominal
array occupancy but do not model hardware hung-write
recovery. There is no DMA, RPW, or multi-master arbiter.

The 52-check standalone port regression verifies the
separate grant/command edges, earliest data, simultaneous
release/new grant after write, ECC read delay, delayed
backing ACK, cancellation and late write recovery.

### Refresh scheduler

p10perf-ks10-refresh-v1.sv is a T-clock abstraction of
MMC9/MMCB and TM-002 section 5.7.9/figure 5-31. The
interval counter reloads to 99 after terminal count
(100 ticks, nominal 15 us); the seven-bit row counter
decrements modulo 128. Reset row zero is a model choice.
The interval and row counters advance independently
of refresh completion. The request remains pending
until completion; with an idle array, phase starts
one T edge later, REF DONE is observed at request+4
and pending clears at request+5. A pending request
at the transition to count 31 sets a latched error.

The 309-check standalone regression verifies this
sequence, deferral, error, reset, independent counter
reload and row wrap. Forced hung-write completion,
sub-clock RAS waveform and physical RAM data restoration
are not implemented. The external array_idle input
represents permission to enter refresh. The exact
interaction with new commands and the bus arbiter is
not verified; the scheduler is deliberately not yet
attached to the CPU, and no global CPU refresh stall
has been inserted.

### Full CPU experiments

The private v8 core with refresh disabled passes
fourteen DSKFA finite-loop runs (twelve printed cases
and two hidden baselines). The v7 test fixture checks
instruction streams, monitor/UUO nested instructions,
AOJA counter, full microsequencer replay, and external
RH11 accesses. The separate write-strobe audit verifies
all 7146 write acknowledgements coincide with processor
execution, with zero premature writes.

| Case | Previous ns | v8 ns | Reference ns |
| ---: | ---: | ---: | ---: |
| 5 MOVEI | 1206 | 1206 | 1220 |
| 8 MOVE | 1506 | 1506 | 1520 |
| 9 MOVEM | 2257 | 2406 | 2280 |
| 35 MUUO | 14101 | 14401 | 15340 |
| 36 LUUO | 2837 | 2837 | 4070 |
| 40 ADDM | 4108 | 4256 | 4150 |
| 52 DMOVEM | 3907 | 3756 | 3500 |
| 61 DATAO PAG AC block | 3910 | 3910 | 3650 |
| 62 WRIO | 10206 | 10206 | 14250 |
| 63 RDIO | 10806 | 10806 | 15460 |

All values are corrected with original CALC formulae.
The selected cases 20 and 25 provide UUO correction
dependencies (4213 and 1806 ns). The hidden LSH baseline
changes from its previous value to 4204 ns; the MOVEI
baseline remains 1206 ns. Case 1 was not selected.

The new explicit command edge improves DMOVEM and
MUUO but makes MOVEM and ADDM slower. In the actual
MOVEM/ADDM/DMOVEM trace no write grant precedes the
adapter data-wait indication, unlike the 444 early
grants in the LUUO/MUUO measurement intervals. This
suggests ordinary write request reservation starts
too late; the precise cause must be verified against
VMA/microinstruction timing rather than remove the
command edge to match the benchmark. No fitted timing
constant was used. Keep v8 as a private candidate,
not a replacement for the existing measurement table.

Reproduce:
    python3 p10perf-ks10-rtl-prepare-v8.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v7.py \
        --rtl NEW_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json \
        --cases 5,8,9,20,25,35,36,40,52,61,62,63

Local evidence:
HOME/tmp/p10perf-ks10-waveform-v1.1OarAejk/rtl
HOME/tmp/p10perf-dskfa-waveform-v1.6rI5V0lg

Testkit ownership audit: 628 scripts, zero issues.
The production analyzer, emulator, prior reference
table and upstream FPGA tree are unchanged.

Next: trace ordinary write command issue relative to
the memory microinstruction; connect early reservation
without bypassing paging/protection or write-data timing.
Derive late-write release and refresh arbitration from
the original drawings, then run the uniform DSKFA suite.
KS10 remains active, KA10, KI10, KL10 deferred in order.

<a id="mos-scheduling"></a>

## KS10 local write tests and MOS memory scheduling

### Historical source

DEC EK-0KS10-TM-002 (September 1979), sections 4.10, 5.6,
5.6.1, 5.7.4--5.7.6 and figures 5-27/5-28:
https://archive.computerhistory.org/resources/access/text/2024/09/102748567-05-0001-acc.pdf

DEC EK-0KS10-TM-001 (October 1978), sections 5.2.6 and 5.6.1:
https://bitsavers.org/pdf/dec/pdp10/KS10/EK-0KS10-TM-001_KS10_Tech_Oct78.pdf

The CPU does not perform an external memory transfer for a
pure write test: that operation checks whether a write would
page fail. The real write is separate. A read with a write
test may use a valid cache entry once permission is checked.
The CPU starts memory independently of microcode. A subsequent
MEM WAIT stops the processor if the read response is still
pending. A write command obtains the bus before the write
data need be supplied; the CPU write delay ends at bus grant.
A single MOS controller has a nominal 900 ns cycle, no
interleaving, and a 150 ns additional ECC correction delay.
The 1978 text identifies the 900/1050 ns clearing/bus release
point. The 1979 timing diagram text extraction is approximate;
web PDF screenshots failed and a direct download was denied.
The exact sub-clock data-strobe alignment remains unverified.

### Corrected transfer semantics

The private preparation tool p10perf-ks10-rtl-prepare-v3.py
retains the earlier NICOND and cache integration patches and
uses the versioned transfer, memory and CPU memory v2 RTL
modules. V1 modules and preparation remain reproducible.
The original page-failure check suppresses unauthorized
references; the transaction interface receives already
validated mapping permission. A pure write test completes
locally, never issues a bus request or fills cache. A read
with write-test permission is now eligible for cache hits.
Actual stores are still separate write-through transactions.

The eight full-core paged-v3 MOVE/MOVEM and ADDM runs pass
with cache disabled/enabled and immediate or synthetic
three-phase-clock delayed ACK. Architectural values and
one-shot external transfers are checked, and every trace
passes the microsequencer replay. In the MOVE fixture the
pure permission test is absent from the external transaction
sequence. The RMW fixture retains the actual read-test and
write, and the final read uses cache when enabled.

| Delayed fixture | Prior bus-wait clocks | Revised |
| --- | ---: | ---: |
| MOVE cache off | 108 | 102 |
| MOVE cache on | 105 | 99 |
| ADDM cache off | 102 | 99 |
| ADDM cache on | 99 | 96 |

These counts include startup and halt and use the synthetic
ACK delay, not original MOS timing. The transfer-v2 unit test
passes 38 checks, four fills, four external completions and
two cache hits, including a validated read-test hit.

### Standalone event model

p10perf-ks10-mos-v1.py uses integer nominal T clocks, constant
state, and no per-instruction guest memory allocation.
An uncontended read reserves the single memory controller
until command+6 ticks (clean) or command+7 ticks (corrected).
The read wait is max(0, response-consume). A local read does
not reserve MOS memory. Write command grant and data arrival
are distinct: data cannot be transmitted before the clock
after the command. Controller availability is the greater
of command+6 and data+explicit recovery. The recovery
parameter is required and is not a calibrated historical
constant. The CPU write wait is measured to command grant,
not controller recovery. Requests must arrive in time order.
The model is deliberately conservative at whole-clock
resolution, with response and next command available at the
same modeled boundary for reads. It is not a complete
backplane arbiter or a physical gate-level timing model.

The registered test-p10perf-ks10-mos-v1.py passes 17278
schedules (13182 exhaustive write scheduling combinations
and 4096 mixed transactions), plus directed overlap, ECC,
local-read and invalid-input checks.

### Scope and next integration

The MOS scheduler is not attached to the CPU clock-control
logic yet. The earlier global FPGA memory wait and read
stretch are still present in the tested core. Correctly
gate execution only at consumption, distinguish command
grant from data delivery, and model early write reservation
and late write recovery before performing timing experiments.
Refresh (15 us periodic request), arbitration with DMA,
NXM, abort and sub-clock phase alignment remain unmodeled in
the standalone scheduler. Full DSKFA runtime/calibration
and protection-fault testing remain outstanding.

Registered tests: transfer-v2, paged-v3, mos-v1.
Ownership audit: 612 scripts, zero issues.
Private evidence:
HOME/tmp/p10perf-ks10-local-test-v1.lHtucUAm/rtl
HOME/tmp/p10perf-ks10-local-test-evidence-v1

No installed emulator or p10perf-v10 analyzer was changed.
KS10 remains the only active processor model. KA10, KI10
and KL10 follow in that order.

<a id="mos-integration"></a>

## KS10 nominal MOS port integration

The private preparation tool p10perf-ks10-rtl-prepare-v4.py
extends v3, retaining local write tests and the verified cache
adapter. It copies rtl-v1/p10perf-ks10-mos-port-v1.sv into
the private CPU tree. Upstream and installed tools are unchanged.

The experimental core requires a native 150 ns phase-1 clock
(CLKFRQ=6666667). The divider increment is widened to 33 bits.
The old FPGA mSHORT read-delay condition is removed from the
clock stretch. The global NXM memWAIT no longer gates execution;
the adapter's result-consumption stall and the original I/O wait
do. NXM monitoring remains on the actual backing-store request.

### Model

The port grants one outstanding memory request when idle.
A clean read responds six ticks after grant, and the optional
corrected input adds one tick. In the actual CPU integration
corrected is tied low; ECC data correction is not implemented.
The backing store is requested at the modeled response boundary.
A delayed backing ACK holds the port; a cancelled read reserves
the remainder of the modeled cycle without returning data.
The next grant is on a subsequent tick after response, not
a simultaneous release/grant boundary. Cache hits bypass the
port. The existing adapter metadata capture can itself stall
the CPU for a clock. These details are not sub-clock accurate.

The store path remains provisional: grant occurs only after
write data is available, response is one tick later and six
additional recovery ticks are reserved by default. This is
not the original split command/data write protocol and is
distinct from the earlier standalone event-level MOS model.
Do not interpret the provisional write recovery as a measured
hardware constant. Refresh, DMA, NXM recovery and historical
bus arbitration remain unvalidated. No calibrated comparison
mode is enabled.

### Tests

Registered testkit test-p10perf-ks10-mos-port-v1.py passes 39
directed checks, including six/seven-tick read response,
backing-store delay, cancellation and provisional write
recovery. Five grants, four responses. An initial testbench
assertion sampled a combinational signal before it settled;
the test now checks after the signal propagation interval.

test-p10perf-ks10-mos-paged-v1.py builds the prepared CPU
using native clock timing and checks real paged MOVE/MOVEM
and ADDM fixtures with cache enabled and disabled.
All four runs pass architectural, external transfer and
full microsequencer replay checks.

| Fixture | Cache off clocks / waits | Cache on clocks / waits |
| --- | --- | --- |
| MOVE/MOVEM | 2640 / 168 | 2634 / 162 |
| ADDM | 2629 / 164 | 2623 / 158 |

The first pair has 1135 control enables per run, the second
1130. The traces show seven and five control enables,
respectively, while a transaction is pending and unready,
with either cache setting. Thus memory/CPU overlap occurs.
Each verified cache read saves six clocks (900 nominal ns).
These observations include initialization and halt, not a
DSKFA instruction timing. The overlap assertion was also
checked against the saved traces after the full-core run.
Ownership audit: 614 scripts, zero issues.

Local evidence:
HOME/tmp/p10perf-ks10-mos-port-v1.16rKEzx5/rtl
HOME/tmp/p10perf-ks10-mos-paged-evidence-v1

### Next work

Connect a verified split-command write protocol, reproduce
historical refresh and exact read/port release boundaries,
then run DSKFA finite loops in a valid cache-enabled paging
environment. The precise historical cache hit timing, full
diagnostic initialization, fault and interrupt behavior,
and 123-case calibration remain open. KS10 remains active;
KA10, KI10, KL10 are deferred in that order.

<a id="refresh-integration"></a>

## KS10 periodic MOS refresh and array arbitration

### Historical source and model boundary

DEC EK-0KS10-TM-002, printed page 5-68, section 5.7.9,
and figure 5-31 (PDF pages 155 and 157), describe 128
refresh rows, a nominal 15 us interval (100 counts), and
a pending request serviced as soon as the memory is free.
The interval counter continues during deferred refresh.
A pending request at count 31 raises REF ERR. The
original controller forces completion of a hung write
without losing memory data.

The complete locally mounted 259-page manual and rendered
page 155 were inspected. The file-service page lookup
instead reported a 150-page copy; the local complete
manual resolves that retrieval discrepancy.

The new single-array arbitration policy gives a pending
refresh priority at the first available release boundary.
This is a conservative T-edge interpretation of the
documented idle-array rule; it does not establish exact
priority of coincident original hardware requests or the
original sub-clock MEM BUSY waveform. A grant on the
same edge as the refresh counter terminal count can
precede recognition of the pending refresh. That admitted
transaction finishes before refresh starts.

### Implementation

p10perf-ks10-rtl-prepare-v10.py extends private v9.
p10perf-ks10-mos-port-v4.sv adds inhibit_grant to the
v3 port. Inhibition affects only new grants, not an
admitted command, data transfer or recovery.
p10perf-ks10-mos-refresh-v1.sv combines that port with
the unchanged refresh-v1 scheduler. The array is
available on idle or release_cycle. A pending or active
refresh inhibits new grants. No global CPU clock gate,
cache invalidation or synthetic per-instruction penalty
is added.

The model retains the 100-count counter and four active
refresh clocks after the pending request is accepted.
An uncontented request clears five T edges after it
becomes pending. Refresh state, not CPU instruction
count, controls the array reservation.

REF ERR is latched, but the original hardware's automatic
hung-write completion is not implemented. The standalone
test explicitly aborts a hung transaction after observing
REF ERR and verifies that refresh can subsequently finish.
The CPU testbench stops on REF ERR, not on normal refresh.
The three-T-clock late-write recovery approximation,
single-array assumption and absence of DMA/RPW remain.

### Verification

The standalone refresh-arbitration test passes 226
checks: idle refresh, periodic counter, request overlap,
admitted read and late-write deferral, release-edge
priority, next transaction progress, and overdue refresh
error. No grant, command or data acknowledgement is
permitted during the active refresh interval.

All fourteen DSKFA finite-loop runs pass (five printed
cases plus both baselines, with cache on and off).
The v8 fixture records refresh events and asserts that
there is no MOS operation during active refresh and no
overdue refresh. Instruction streams, microsequencer
replay and memory writes remain valid. The cache-off
control uses the short loop footprint, not original
cache-inhibited long-layout DSKFA.

| Case | v9 cache-on ns | v10 cache-on ns | v10 cache-off ns | DEC ns |
| ---: | ---: | ---: | ---: | ---: |
| 5 MOVEI | 1206 | 1206 | 1878 | 1220 |
| 8 MOVE | 1506 | 1506 | 3006 | 1520 |
| 9 MOVEM | 2256 | 2313 | 3221 | 2280 |
| 40 ADDM | 4106 | 4142 | 5993 | 4150 |
| 52 DMOVEM | 3456 | 3535 | 4507 | 3500 |

All five cache-on results are within 1.5 percent of DEC.
No timing parameter was fitted to these measurements.
Cache-only MOVEI and MOVE have unchanged elapsed timing.
MOVEM, ADDM and DMOVEM incur actual array contention.

Across the measured cache-on loop intervals (including
the two baselines): 536 refresh completions, 699
microinstruction enables while refresh is active, 215
cache hits during refresh, and 451 active-refresh clocks
overlapping an external memory request. Cache-off:
732 refresh completions, 820 overlapped microinstruction
enables, zero cache hits and 1229 overlapping request
clocks. The latter counts are request overlap, not
necessarily CPU stall clocks. The write strobe audit
passes all fourteen full traces: 7146 synchronized writes,
zero premature acknowledgements.

All four native-clock paged CPU fixtures also pass:
translated memory reads, stores, ADDM, cache hits, and
microsequencer replay.

| Fixture | Cache off clocks / waits | Cache on clocks / waits |
| --- | --- | --- |
| MOVE/MOVEM | 2592 / 121 | 2586 / 115 |
| ADDM | 2586 / 122 | 2578 / 114 |

Counts include initialization and halt. Cache-on and
cache-off runs need not encounter refresh at the same
phase, so their difference is not an isolated cache
hit latency measurement.

### Reproduction and remaining work

    python3 p10perf-ks10-rtl-prepare-v10.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v8.py \
        --rtl NEW_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json \
        --cases 5,8,9,40,52 --cache-off-control

Local evidence:
HOME/tmp/p10perf-ks10-refresh-cpu-v1.vFZNWvXO/rtl
HOME/tmp/p10perf-dskfa-refresh-v1.iXXRNxso
HOME/tmp/p10perf-ks10-refresh-paged-v1.FIAmbvFR

Ownership audit: 631 scripts, zero issues.
Production tools and the previous 123-case comparison
table are unchanged. This is a private experimental
candidate, not a historically calibrated CPU. The next
step is the uniform DSKFA comparison, including the
remaining UUO and I/O discrepancies, the original
cache-inhibited long layout, protection/interrupt tests
and historical timer. Exact coincident-request arbitration,
late-write recovery, hung-write recovery and DMA remain
unverified. KS10 remains active, KA10, KI10, KL10 deferred.
