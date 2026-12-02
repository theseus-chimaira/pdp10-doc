# KS10 split MOS write port and initial cache-enabled DSKFA

## Split write port

The private preparation tool p10perf-ks10-rtl-prepare-v5.py
extends v4, using the versioned transfer, memory and CPU
memory v3 modules and p10perf-ks10-mos-port-v2.sv.
Write requests can reserve the memory controller before data
is ready. The backing store sees the write only after the
command has been granted and the microcode reaches its write
data phase. ACK and cache fill are qualified by data readiness.
The CPU still waits for the backing-store ACK at consumption;
the original split command/data signal timing is not completely
reproduced. The minimum nominal command occupancy is six
T clocks, seven for a corrected read; write recovery after
data is an explicit parameter, currently six ticks, not
a measured historical constant. ECC remains disabled in
the integrated CPU. Cancellation suppresses the response
and preserves the remaining minimum occupancy.

The standalone port-v2 test passes 64 checks, including late
write data after eight clocks, backing ACK delay, early data,
aborts and recovery. All four prior paged CPU fixtures pass
unchanged. MOVE total clocks are 2639 cache-off / 2633 cache-on;
ADDM 2628 / 2622. Both save six clocks. The actual selected
DSKFA write traces do not yet demonstrate a grant before
the write data becomes ready; that separation is verified
in the standalone port, not proven on these guest paths.

## Original finite loops with real paging

test-p10perf-dskfa-rtl-paged-v1.py runs the v5 core at the
nominal 150 ns T clock, with actual WREBR 20000 enabling
KI-style executive paging. The original operands and code
are loaded at their original addresses; EPT word 600 maps
page zero, word 616 maps virtual page 035 to physical 035,
and word 617 maps page 036 to physical 036. The setup
initializes AC3 and the loop counter then jumps to CODE.
Both hidden timing baselines and selected original SETRUN
bodies execute twice; the measured interval is between the
two closing AOJA instruction loads. The fetched instruction
stream, loop counter, and complete microsequencer trace
are validated. No complete DSKFA timer or original executive
initialization is claimed.

The short layout uses 444 repeated instruction words and
the closing AOJA at 036000. All timings below use this
layout. Cache-off runs are controlled comparisons using the
same footprint, not the original 2000-word inhibited layout.

| Case | Operation | Cache on ns | Reference ns | Cache off control ns |
| ---: | --- | ---: | ---: | ---: |
| 1 | Clock period | 150 | 151 | -- |
| 2 | Index overhead | 300 | 303 | -- |
| 3 | Indirect overhead | 900 | 910 | -- |
| 4 | Indexed indirect overhead | 900 | 910 | -- |
| 5 | MOVEI | 1206 | 1220 | 1806 |
| 6 | MOVSI | 1505 | 1520 | -- |
| 7 | MOVE AC | 1506 | 1520 | 2106 |
| 8 | MOVE memory | 1506 | 1520 | 3006 |
| 9 | MOVEM | 2257 | 2280 | 3606 |

The values are integer nanoseconds after original CALC
corrections, with no fitted offsets. All nine differ by
less than 1.2 percent from the reference. The nominal 150 ns
simulation T clock versus the measured 151 ns clock explains
much, but not necessarily all, of the differences. No general
hardware calibration is implied. Case 8 records 888 cache
hits per measured loop (instruction and operand), while
case 5 records 444; the cache-off controls have zero hits.
Case 9 records 443 hits, and external write completions.
Counts of grants and ACKs within the interval need not be
identical because the endpoints may intersect an outstanding
transaction.

## Verification and reproduction

Port-v2 64 checks; four full paged CPU runs; 19 finite-loop
runs (including repeated baselines and six cache-off runs)
pass. The two hidden baselines agree between the two runs.
Ownership audit: 616 scripts, zero issues.

Local evidence:
HOME/tmp/p10perf-ks10-split-write-v1.oYrX5RJs/rtl
HOME/tmp/p10perf-ks10-split-write-evidence-v1
HOME/tmp/p10perf-dskfa-paged-v1.lq8fLMIu/summary-v1.json
HOME/tmp/p10perf-dskfa-paged-v2.YLRVucWK/summary-v1.json

Example:
    python3 p10perf-ks10-rtl-prepare-v5.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v1.py \
        --rtl NEW_RTL --extraction dskfa-fixtures-v2.json

Remaining: expand original diagnostic cases with correct
operand/AC setup and control flow, reproduce the longer
cache-inhibited layout and original timer, verify refresh,
write recovery, page faults and interrupts, and calibrate
all 123 printed cases. Nine of 123 have been compared in
this private nominal model; no installed p10perf calibrated
comparison mode is enabled. KA10, KI10, KL10 remain deferred
in that order.
