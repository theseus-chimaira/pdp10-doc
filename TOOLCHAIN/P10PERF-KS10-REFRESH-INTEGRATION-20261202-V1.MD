# KS10 periodic MOS refresh and array arbitration

## Historical source and model boundary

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

## Implementation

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

## Verification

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

## Reproduction and remaining work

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
