# KS10 early write-command reservation

## Correction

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

## Tests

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

## Reproduction and limitations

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
