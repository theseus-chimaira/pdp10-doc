# P10PERF KS10 CACHE AND MEMORY

Historical research and qualification from 2026-12-02. Model fingerprints, measurements and limits are retained. The current backend is described in P10PERF-KS10-RTL-BATCH.MD; no physical calibration or new qualification is claimed here.

<a id="cache-integration"></a>

## KS10 cache integration with the private V130R1 CPU

### Reproduction and scope

The private preparation tool in daimos-tools:

    python3 p10perf-ks10-rtl-prepare-v2.py UPSTREAM NEW_RTL

reuses the validated v1 NICOND preparation, adds the cache,
transfer and memory modules and connects the new
rtl-v1/p10perf-ks10-cpu-memory-v1.sv adapter to the copied CPU.
The original checkout, ROM image, installed p10perf analyzer
and guest emulator binaries are unchanged. The upstream commit
check and exclusive destination requirement remain in force.

VMA exports cycle_update (decoded memEN) and a registered
cycle_loaded pulse qualified by the datapath enable and absence
of a page failure. The adapter starts only on a real ordinary
memory request with this pulse. Invalid paged references are
suppressed by the existing bus decoder and follow the original
microcode page-refill path. Console I/O stays on its existing
interface. The cache and bus transaction retain virtual identity,
translated address and flags until completion.

The response is routed to the original DBM data selector.
The adapter stalls for initial metadata capture or a pending
unready memory wait, in addition to the upstream wait inputs.
Write data is issued on a write-wait microinstruction, not the
earlier write test. The next decoded memory cycle or a memory
wait retires the preceding completed transaction. Page failure,
NXM and microcode memory clear abort the adapter transaction.
The tested sweep hook uses the low eight DP address bits of a
committed cache-sweep operation.

The first integration experiment lost a MOVEM write: the
write-test transaction was still complete when microaddress
1404 started the write. A subsequent begin was rejected.
Retiring on a new decoded cycle (as well as MEM WAIT) fixes
that observed failure. No fitted timing constant was added.

### Actual CPU verification

Registered testkit test tools/test-p10perf-ks10-paged-v2.py
builds the prepared CPU with Verilator and runs two fixtures:
the previous paged MOVE/MOVEM program and a paged ADDM
read-modify-write program. Both enable real KI-style paging
via WREBR 20000, using EPT entry 600 = 520000,,520002.
Virtual 1000/1001 map to physical 2000/2001 octal. Both
fixtures verify the result 11 octal at location 200 and at
the respective translated destination.

Every fixture runs with cache disabled/enabled and immediate
or synthetic three-phase-clock delayed main-memory ACK.
All eight runs pass, including the complete microinstruction
replay checks. The testbench fails on a rejected transaction.
Bus completion assertions distinguish read, write test, read
with write test and actual write; a write must carry the
correct value and fill once. The read after a write is a
main-memory transfer when cache is off, and a verified
cache hit when on.

| Fixture | ACK | Cache off: phase clocks / bus waits | Cache on: phase clocks / bus waits |
| --- | --- | --- | --- |
| MOVE/MOVEM | immediate | 4750 / 0 | 4750 / 0 |
| ADDM | immediate | 4731 / 0 | 4731 / 0 |
| MOVE/MOVEM | delayed | 4763 / 108 | 4761 / 105 |
| ADDM | delayed | 4744 / 102 | 4742 / 99 |

All MOVE runs execute 1135 control enables; ADDM runs 1130.
The three bus-wait clocks removed in each delayed case are
an observed cache hit, not a physical KS10 speed measurement.
Wait clocks overlap the upstream speed stretch, so the total
phase-clock difference is two, not three. Counts include CPU
initialization, refill, console startup and halt.

Standalone cache (15124 vectors), prefetch latch (64 checks),
transfer (35 checks) and combined memory (95 checks)
regressions also pass. Testkit ownership audit: zero issues.

Local evidence:
HOME/tmp/p10perf-ks10-adapter-debug-v1 (failed initial adapter)
HOME/tmp/p10perf-ks10-cpu-memory-v3.h1BffBtV/rtl
HOME/tmp/p10perf-ks10-adapter-paged-evidence-v4 (eight passed runs)

### Limitations and next work

This is functional integration, not historical calibration.
Only these paged executive-mode fixtures are validated.
Normal cold page-table refill occurs in the tests; protection
faults, NXM, interrupts, DMA, previous/user context and full
cache-sweep timing still require dedicated integration tests.
The adapter has not been validated on the entire DSKFA
instruction set or the DSKEB cache diagnostic.

The upstream read stretch uses the external request signal.
A one-shot request can end before MEM WAIT, unlike the former
held request. Consequently it is not a suitable model for
the historic MOS memory cycle or cache-hit timing. Implement
the original memory scheduling, including response latency,
cycle availability, prefetch overlap and write timing, from
the DEC engineering documentation; do not infer them from
these synthetic ACK tests. Then reproduce DSKFA with paging
and cache enabled and compare all 123 original cases.

KS10 remains active, with KA10, KI10 and KL10 deferred in
that order. No calibrated comparison mode is enabled.

<a id="cache-prefetch"></a>

## KS10 cache directory and NICOND prefetch state

### Sources and scope

DEC EK-0KS10-TM-002 (September 1979), sections 5.4.4.2,
5.5.3, 5.6.1 and 5.6.4:
https://bitsavers.org/pdf/dec/pdp10/KS10/EK-OKS10-TM-002_tech_Sep79.pdf

The assembled original V117 listing confirms AREAD prefetch
and the NEXT INST dispatch. The FPGA source is the clean
KS10FPGA commit 38fed42bc5022ee71c938351676807a2800fe7d2.
The DEC text was retrieved; web PDF screenshot retrieval failed.

### Cache component

daimos-tools/rtl-v1/p10perf-ks10-cache-v1.sv implements the
512-word direct-mapped virtual cache. The low nine virtual
address bits select a slot, and virtual page and user/exec
space identify its contents. A hit requires a virtual non-AC
memory read, paging and console cache enable, no microcode
inhibit, no fault, a valid cacheable mapping with matching
address space and a matching valid directory entry.

Successful main-memory reads and writes replace the selected
slot, even if the cache cannot currently be used. Physical
transfers invalidate the resulting directory entry. Sweep
invalidates both 256-word banks at the selected offset.
Reset clears validity as a simulator initialization operation;
this does not model historical reset or sweep elapsed time.
The module models 512 data words and 512 11-bit logical
directory entries, a total of 24064 bits (3008 bytes).
Parity, error injection and bus timing are outside its scope.

The transfer-completion interface must be driven by actual
successful main-memory transfers, never held bus requests,
write tests, AC accesses, cache hits, I/O or aborted cycles.
Sweep and transfer-completion events are exclusive.
The component is not attached to the full CPU yet.

### NICOND memory-cycle defect

Upstream cpu.sv ties memory_cycle to zero. Consequently normal
NEXT INST dispatch cannot detect an already started prefetch.
The original V117 DROM MOVEI entry has READ=1, VMA=0; AREAD
starts the prefetch at the VMA already set to the next PC.
DEC section 5.4.4.2 describes the memory-cycle dispatch bit.

The independent rtl-v1/p10perf-ks10-memcycle-v1.sv latch
tracks start, wait and abort on an enabled clock. Start
takes precedence over wait when a microinstruction completes
one cycle and starts another. Abort and reset clear the latch.
A private prepared VMA module derives these events from the
existing cycle decoder. It exports pending state to NICOND.

Prepare a new private copy using:

    python3 p10perf-ks10-rtl-prepare-v1.py UPSTREAM NEW_RTL

The tool checks the upstream revision and relevant clean
source files, refuses existing destinations and modifies only
the copy. It does not install or modify any production emulator.
No new cache behavior is enabled by this preparation.

For MOVEI, the observed V130R1 IR-load-to-IR-load control path
previously included 0117,0363,0213,1515,0107. With the new state
it contains 0117,0363,0213,1515, then returns directly to 0117.
The observed interval decreases from 14 to 9 T clocks.
One extra read setup microinstruction and its artificial
memory read wait are eliminated. This is a real prefetch
state correction, not a fitted timing offset.

### Native T-clock DSKFA finite-loop results

The prior test-p10perf-dskfa-rtl-v1.py runs with --native-t-clock
on the private prepared CPU. Both original and corrected runs
use the 512-word footprint and cache disabled. All 11 selected
runs (cases 1--9 and two baselines) pass the fetched-stream,
AOJA counter and dynamic microtrace checks. The testbench
still acknowledges external memory immediately; the upstream
speed logic supplies an artificial read wait.

| DSKFA case | Operation | Before ns | After ns | Original hardware ns |
| ---: | --- | ---: | ---: | ---: |
| 1 | Clock period | 150 | 150 | 151 |
| 2 | Index overhead | 300 | 300 | 303 |
| 3 | Indirect overhead | 900 | 900 | 910 |
| 4 | Indexed indirect overhead | 900 | 900 | 910 |
| 5 | MOVEI | 2105 | 1355 | 1220 |
| 6 | MOVSI | 2255 | 1505 | 1520 |
| 7 | MOVE AC | 2405 | 1655 | 1520 |
| 8 | MOVE memory | 2855 | 2105 | 1520 |
| 9 | MOVEM | 2705 | 2705 | 2280 |

The 750 ns reduction in cases 5--8 is observed, not applied as
a universal correction. MOVEI is still about 11 percent slow;
MOVSI is about 1 percent fast. Cache data and directory must
be integrated with correctly decoded virtual references,
paging, memory completion, sweep and bus scheduling. The
current continuous FPGA bus request is not a historical
transaction-completion signal. The prefetch change has not
been validated against all paging, trap, interrupt and I/O
paths. Do not enable calibrated comparison on this basis.

### Tests and evidence

Registered tests:
- test-p10perf-ks10-cache-v1.py: 15124 vectors pass against
  independent reference directory and data model, including
  all 512 lines, every lookup flag combination, physical fills,
  virtual conflicts, space tags, sweeps and mixed accesses.
- test-p10perf-ks10-prefetch-v1.py: all 64 latch transition
  combinations pass; optional --evidence checks the actual
  DSKFA prefetch path and corrected measurements.
- Script ownership audit: zero issues.

Private corrected RTL and full-loop evidence:
HOME/tmp/p10perf-ks10-prefetch-v1.RHfU4hHn/evidence-v1
Reproducible preparation verified in:
HOME/tmp/p10perf-ks10-prepared-v1.63mmofXW/rtl

The installed p10perf-v10, KS10 profiler and emulator binaries
are unchanged. Next: attach the cache to a properly defined
memory-cycle interface and verify the paged hit/miss paths,
then reproduce the original diagnostic initialization and
measure all 123 cases. Keep KA10, KI10 and KL10 deferred in
the user-specified order.

<a id="memory-transactions"></a>

## KS10 cache and main-memory transaction interface

### Scope

The private RTL preparation and prefetch correction from
P10PERF-KS10-CACHE-AND-MEMORY.MD#cache-prefetch remain unchanged.
The cache is now composed with an explicit single-outstanding
transaction interface, independently tested. It is not yet
connected to the CPU's VMA/pager/backplane signals. No new
historical timing estimate is claimed.

### Transaction model

daimos-tools/rtl-v1/p10perf-ks10-transfer-v1.sv separates a
transaction start, external request and acknowledgement,
result availability and retirement. A completed read retains
its data until consumption; the external request stops after
completion even if ACK remains asserted. A cache hit satisfies
the read without generating a main-memory request. A miss
cannot turn into a hit when its own cache fill becomes visible.
Write data is supplied only when ready; stores reach main
memory, and successful read/write transfers fill the cache
once. A pure write test checks memory without filling.
Aborting or resetting the transaction clears the retained
state. Combined read/write operations must be decoded into
their actual separate transactions by the CPU adapter.

The composed interface p10perf-ks10-memory-v1.sv captures
virtual and translated physical addresses, user/executive
context, operation and page/cache eligibility on begin_cycle.
A subsequent external VMA or translation change cannot
redirect the pending fill. The caller must supply valid
translation metadata and keep write data stable from
write_ready until memory acknowledgement. ACK must correspond
to the currently asserted memory_request. The module does
not independently walk page tables, decode microinstructions,
or generate bus latency.

A begin while a transaction is outstanding is rejected unless
the old transaction is ready and consumed on the same edge.
Premature consumption and a sweep overlapping a pending
transaction are rejected without discarding that transaction.
A new invalid request, AC access, I/O, fault, or combined
read/write request is explicitly rejected. A valid standalone
sweep invalidates the selected paired cache slots.
The existing cache component's eligibility and physical
transfer invalidation behavior are retained.

### Verification

Registered pdp10-testkit tests:
- test-p10perf-ks10-transfer-v1.py: 35 checks, four fills,
  five main-memory completions, one hit. Delayed ACK,
  held ACK, same-address reads, aborts, write readiness,
  pure write tests and simultaneous retirement/start.
- test-p10perf-ks10-memory-v1.py: 95 checks, nine reads,
  two writes, five hits and eleven fills. Includes address
  metadata retention, user/executive conflicts, noncacheable
  mappings, physical invalidation, write-through, sweep and
  rejection of overlapping or prematurely retired requests.
- test-p10perf-ks10-paged-v1.py: actual V130R1 CPU with the
  existing NICOND prefetch correction. WREBR 20000 enables
  KI-style paging. EPT word 600 octal contains 520000,,520002,
  mapping executive virtual page zero to physical zero and
  virtual page one to physical two. The CPU reads 7 from
  virtual 1000 / physical 2000, adds 2, writes virtual
  1001 / physical 2001, reads it back and writes result 11
  octal at location 200. Both result locations are verified.
  The actual bus address trace confirms the translated
  accesses. The full trace passes the V130R1 ROM replay
  (1135 control enables, 4787 phase-1 clocks, 2552 sampled
  T clocks, 3652 speed-wait clocks, no bus-wait clocks).
  Cache disabled, immediate external acknowledgement;
  these counts are not calibrated timings.

The paged trace records VMA, translated bus address, mapping
flags, current microaddress, start/wait/abort signals,
prefetch pending state, ACK and outgoing data. At virtual
1001 the MOVEM sequence shows write tests at 0041 and 1404
and the actual write at 1516 (data 11 octal). At 1404 the
outgoing datapath value is zero, not the final write data.
A cache adapter must not treat a write test as a write or
commit this intermediate value. The existing prefetch
pending bit alone is not a complete bus transaction state:
in particular a pure write test is not a read or write start.

The final write-phase assertion was checked against the
captured successful execution trace. No broader paging,
interrupt, DMA, I/O or historical diagnostic validation was
performed. Script ownership audit reports zero issues.

Local paged-core evidence:
HOME/tmp/p10perf-ks10-paged-evidence-v1

### Remaining integration

Connect the transaction interface to decoded VMA start,
translation-valid, write-test, data-ready, wait and abort
events, including page-fail retry and cache sweep ordering.
Ensure response data remains available through the actual
DBM consumption phase. Verify main-memory reads, writes,
read-modify-write, paging faults and cache hits in the CPU
before implementing historical memory-cycle scheduling.
The upstream held-request bus and the new transaction
interface are not yet interchangeable. In particular, do
not drive the new interface directly from held ACK.

After functional integration, reconstruct the complete DSKFA
environment and calibrate all 123 cases. KS10 remains active;
KA10, KI10, then KL10 follow in that order. Installed p10perf
and production emulator binaries are unchanged.

<a id="early-write"></a>

## KS10 early write-command reservation

### Correction

The private preparation v9 extends v8 with
p10perf-ks10-cpu-memory-v4.sv. The old adapter registered
the validated transaction metadata on cycle_loaded, then
presented the write request only on the following edge.
That unnecessarily serialized metadata capture and
arbitration. The explicit grant-to-command phase in v8
made this delay visible in ordinary MOVEM and ADDM.

V9 presents an early write request on the capture edge,
only when the original BUS decoder asserts raw_request,
the wrapper accepts the transaction, no previous
transaction is pending, and the operation is a write
rather than a read or combined read/write. Reset,
abort, NXM, invalid translation, context mismatch,
AC references and conflicting sweeps suppress reservation.
No independent permission shortcut is introduced.
The raw address is used before capture; the captured
translated address and flags are used subsequently.
Grant is not command transmission, and the port cannot
complete or write data on that capture edge. Cache lookup
and pure local write-test behavior are unchanged.

The port's nominal three-clock post-data release remains
the v8 experimental extrapolation from TM-002 figure 5-27.
No latency constant was changed. The write strobe remains
qualified by the encoded TIME wait as in v7. This change
does not reconstruct all historical arbitration signals,
or resolve the late-data recovery formula.

### Tests

test-p10perf-ks10-early-write-v1.py passes 22 directed
checks including permission-qualified request capture,
retained translated address, acknowledgement only when
write data is ready, invalid mapping and context, local
write test, cold read, AC reference, combined read/write,
sweep, abort, NXM and reset. The first test incorrectly
expected a miss on the word it had just stored; it was
corrected to use an independent cold address. No RTL
workaround was introduced for that test error.

All four native-clock paged CPU fixtures pass with
cache disabled/enabled and real translated MOVE/MOVEM
and ADDM operations. The exact read/write sequence,
architectural memory results, cache fill and hit values
and full microsequencer replay are verified.

| Fixture | Cache off clocks / waits | Cache on clocks / waits |
| --- | --- | --- |
| MOVE/MOVEM | 2587 / 116 | 2581 / 110 |
| ADDM | 2576 / 112 | 2570 / 106 |

The counts include initialization and halt. The cache
still saves six clocks in each test. Control progress
during pending memory is verified.

All fourteen DSKFA finite-loop runs pass (twelve printed
cases plus both hidden baselines). The separate write
strobe audit verifies all 7146 write acknowledgements
coincide with CR/EX execution, with no premature writes.

| Case | v7 ns | v8 ns | v9 ns | DEC ns |
| ---: | ---: | ---: | ---: | ---: |
| 5 MOVEI | 1206 | 1206 | 1206 | 1220 |
| 8 MOVE | 1506 | 1506 | 1506 | 1520 |
| 9 MOVEM | 2257 | 2406 | 2256 | 2280 |
| 35 MUUO | 14101 | 14401 | 14101 | 15340 |
| 36 LUUO | 2837 | 2837 | 2837 | 4070 |
| 40 ADDM | 4108 | 4256 | 4106 | 4150 |
| 52 DMOVEM | 3907 | 3756 | 3456 | 3500 |
| 61 DATAO PAG AC block | 3910 | 3910 | 3910 | 3650 |
| 62 WRIO | 10206 | 10206 | 10206 | 14250 |
| 63 RDIO | 10806 | 10806 | 10806 | 15460 |

Cases 20 and 25 remain 4213 and 1806 ns. Hidden baselines
4204 and 1206 ns are unchanged from v8. DMOVEM is now
within 1.26 percent of the reference (formerly +11.63
percent with v7); MOVEM and ADDM recover their previous
accuracy. The targeted result is not proof of general
historical calibration. MUUO returns to the previous
timing, and LUUO, AC block and external I/O discrepancies
remain. The measured early-grant-before-adapter-wait
counter remains zero for ordinary stores: reservation
is earlier by one capture clock, but the adapter wait
field is already asserted. Do not equate that field
with actual write-data strobe.

### Reproduction and limitations

    python3 p10perf-ks10-rtl-prepare-v9.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v7.py \
        --rtl NEW_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json \
        --cases 5,8,9,20,25,35,36,40,52,61,62,63

Local evidence:
HOME/tmp/p10perf-ks10-early-write-v1.f493g6cw/rtl
HOME/tmp/p10perf-dskfa-early-write-v1.ztlKLw3e
HOME/tmp/p10perf-ks10-early-write-paged-v1.V4ijYfnV

Script ownership audit: 629 scripts, zero issues.
The v9 core remains private. The previous mixed-revision
123-case results table and installed production tools
are unchanged. Refresh is still standalone; the next
step is to integrate it with verified array arbitration
and test contention without a global CPU stall. Exact
late-write recovery, full protection/interrupt tests,
DMA, external I/O latency, uniform DSKFA execution,
long layout and original timer calibration remain open.
KS10 remains active, KA10, KI10, KL10 deferred in order.

<a id="write-strobe"></a>

## KS10 write data strobe synchronization

### Historical behavior

DEC EK-0KS10-TM-002 (September 1979), sections 5.2.2,
5.6.1 and 5.6.2 distinguish the command/address grant
from the actual transmission of write data. The grant
ends the write-delay enable. The second memory
microinstruction transmits the DP word with the
processor cycle clock and asserts the bus data-cycle
signal. Read data, by contrast, must be available
before the consuming processor cycle can execute.

Source:
https://www.filibeto.org/dec/hardware/EK-0KS10-TM-002.pdf

The 1978 preliminary field-service material confirms
that row and column selection can precede data arrival:
https://bitsavers.org/pdf/dec/pdp10/KS10/prelimKS10_fsRef.pdf
(MOS memory write cycle, printed pages MEM-5--MEM-6).

The original engineering drawings were located:
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/KS10/KS10_MaintSch_Apr78.pdf
(M8618 sheets 10--12, MMCA/MMCB/MMCC). Screenshot
retrieval failed; the extracted descriptions do not
give enough signal connectivity to derive the exact
write recovery. The numeric recovery constant remains
unverified. No benchmark-fitted offset was introduced.

### Correction

The private preparation tool
p10perf-ks10-rtl-prepare-v7.py extends v6 and changes
the MOS port write_ready condition from adapter_wait
to adapter_wait AND NOT ksWAIT. The latter is the
independent encoded microinstruction TIME stretch.
This prevents acknowledgement before the write
microinstruction reaches its execution clock.

Do not gate the port with clkenEX directly: that would
create a feedback dependency through the adapter's
memory-completion stall. The experimental port still
requires backing acknowledgement before retirement.
It is not a complete reconstruction of the independent
historical grant/transmitter/array recovery logic.

### Verification

The v7 paged DSKFA fixture passes twelve finite-loop
runs (ten printed cases and two hidden baselines).
All guest instruction-stream, AOJA, ROM replay and
RH11 transaction checks pass.

| Case | Corrected nominal ns |
| ---: | ---: |
| 5 | 1206 |
| 8 | 1506 |
| 9 | 2257 |
| 40 | 4108 |
| 52 | 3907 |
| 61 | 3910 |
| 62 | 10206 |
| 63 | 10806 |

These eight corrected results equal their previous
v5/v6 values. MUUO and LUUO raw times also equal
their previous values (18314 and 8856 ns). The
current selection does not rerun their correction
dependencies, so the v7 summary leaves their
corrected timings null. Do not treat those nulls as
failed executions or independently recalibrated UUOs.

The registered test-p10perf-ks10-write-strobe-v1.py
audits actual KSMOS write acknowledgement events
against the corresponding KSRTL clock. The previous
LUUO trace has 891 writes, of which 888 occur while
the execution clock is stretched. In the revised
trace all 891 coincide with CR and EX enabled and
no speed wait. The measured LUUO interval contains
444 write grants before the data wait. Across all
twelve new traces, 7140 writes occur at execution
clocks and none occur prematurely.

The correction therefore improves event fidelity
without explaining the remaining DMOVEM/UUO elapsed
timing discrepancy. No memory recovery parameter
was changed.

Reproduce:
    python3 p10perf-ks10-rtl-prepare-v7.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v7.py \
        --rtl NEW_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json \
        --cases 5,8,9,35,36,40,52,61,62,63

Local evidence:
HOME/tmp/p10perf-ks10-write-strobe-v1.0Q42pfHm/rtl
HOME/tmp/p10perf-dskfa-write-strobe-v1.OW2mRZBU
Previous LUUO trace:
HOME/tmp/p10perf-dskfa-uuo-v1.SbX5nMVO/cache-on-031763-v1.txt

Script ownership audit: 626 scripts, zero issues.
The existing 123-case coverage table and production
tools remain unchanged. The v7 core is a private
experimental candidate, not a fully calibrated KS10.

### Next priorities

Separate actual memory-port release from the next
bus arbitration decision, verify original write
recovery from the engineering drawings, and model
periodic refresh (TM-002 5.7.9: 100 T-clock count
between refresh requests, serviced when memory is
idle). The refresh occupancy and overrun path must
not be silently approximated by a fitted constant.
General protection fault, interrupt and DMA tests,
uniform DSKFA execution, original long layout and
timer measurements remain open. KS10 stays active;
KA10, KI10 and KL10 remain deferred in order.
