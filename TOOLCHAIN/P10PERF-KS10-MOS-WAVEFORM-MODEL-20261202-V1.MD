# KS10 waveform-based memory port and refresh scheduler

## Evidence and scope

The uploaded DEC EK-0KS10-TM-002 figures 5-27, 5-28 and
5-31 and M8618 MMC9/MMCA/MMCB drawings support the
boundaries documented in
P10PERF-KS10-MOS-WAVEFORMS-20261202-V1.MD.
The v8 private preparation extends v7 and replaces
mos-port-v2 with p10perf-ks10-mos-port-v3.sv. The
existing write-strobe and ordinary-I/O timing changes
remain in place. Refresh is independently implemented
but not attached to the full CPU yet.

## Port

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

## Refresh scheduler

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

## Full CPU experiments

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
