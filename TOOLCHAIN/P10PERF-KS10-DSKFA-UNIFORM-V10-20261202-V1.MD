# KS10 DSKFA uniform refresh-enabled finite-loop regression

## Verified scope

All 125 runs (123 printed cases plus two hidden baselines)
pass the same v8 fixture against private CPU preparation
v10. This uses the corrected v3 operand extraction, original
TIMEX AC0, arithmetic-overflow instruction at 421, original
UUO vectors, 512-word short footprint, cache enabled,
nominal 150 ns T clocks, integrated MOS refresh and ordinary
I/O timing candidate. Both loop traversals, closing AOJA,
nested instructions, complete microsequencer replay and
external RH11 transactions are checked. The CPU and fixture
do not change between cases. There are no failed cases.

P10PERF-KS10-DSKFA-RESULTS-20261202-V3.TSV supersedes
the mixed-revision V2 comparison for nominal finite-loop
timings. The new report utility p10perf-dskfa-report-v1.py
recomputes raw ns from clock and group counts and CALC
from the extraction, validates schema and full coverage,
and includes hashes of the extraction, reference and
summary. It rejects a checkpoint unless explicitly given
--checkpoint. The testkit verifies a real checkpoint and
a synthetic full report, rejecting eleven corrupt inputs.
The report checker is not a second execution of the CPU;
full trace replay is performed by the original fixture.

## Result summary

123 measured; 99 within 1.5 percent, 103 within 2 percent,
118 within 5 percent. Five cases exceed 5 percent:

| Case | Operation | v10 ns | DEC ns | Error percent |
| ---: | --- | ---: | ---: | ---: |
| 35 | MUUO | 14208 | 15340 | -7.379 |
| 36 | LUUO | 2850 | 4070 | -29.975 |
| 61 | DATAO PAG AC block | 3910 | 3650 | +7.123 |
| 62 | WRIO | 10206 | 14250 | -28.379 |
| 63 | RDIO | 10806 | 15460 | -30.103 |

DMOVEM is 3535 ns against 3500 ns (+1.000 percent).
The six-bit byte and shift residuals remain; SETZM and
SETOM are each 2004 ns versus 1970 ns (+1.726 percent).
CONO PAG and DATAO PAG load UBR are now 107359 and
108053 ns versus 109130 and 109940 ns respectively.
DFMP reference text and comparison-column discrepancy
is preserved. The reference does not identify physical
cache/memory configuration.

Measured intervals contain 25445 refresh completions,
43842 control enables during refresh, 4358 cache hits
during refresh and 5250 active refresh clocks overlapping
an external request. The latter is not a count of CPU
stall clocks. ADDM still observes 157 arithmetic traps.

## Reproduction

    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v8.py \
        --rtl V10_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json \
        --cases "$(seq -s, 1 123)" --evidence NEW_EVIDENCE
    python3 ../daimos-tools/p10perf-dskfa-report-v1.py \
        dskfa-fixtures-v3.json \
        ../daimos-tools/p10perf-reference-v1/ks10-v1.tsv \
        NEW_EVIDENCE/summary-v1.json

Evidence:
HOME/tmp/p10perf-dskfa-uniform-v10.K0nLKtDx
Private CPU:
HOME/tmp/p10perf-ks10-refresh-cpu-v1.vFZNWvXO/rtl

The uniform result is not calibration of physical KS10
hardware, and not execution of the original one-second
timer-driven diagnostic. Selected cache-inhibited long
loops passed separately (see LONG-LAYOUT document).
Historical peripheral latency, UUO discrepancies,
protection/interrupt behavior, precise late-write and
refresh arbitration, DMA and original timer calibration
remain open. Production p10perf and emulators are unchanged.
KS10 remains active, KA10, KI10, KL10 deferred in order.
