# KS10 cache integration with the private V130R1 CPU

## Reproduction and scope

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

## Actual CPU verification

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

## Limitations and next work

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
