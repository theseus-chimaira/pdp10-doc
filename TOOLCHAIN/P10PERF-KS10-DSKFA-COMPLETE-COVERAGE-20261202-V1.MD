# KS10 DSKFA complete finite-loop coverage

## Scope

All 123 printed DSKFAA0 reference cases now have validated
finite-loop observations, using the private V130R1 CPU
prepared by p10perf-ks10-rtl-prepare-v5.py. No CPU timing
constant was changed in this stage. The nominal T clock
is 150 ns. These are not measurements of the original
one-second timer-driven diagnostic and are not calibrated.
The aggregate combines several fixture revisions.

P10PERF-KS10-DSKFA-RESULTS-20261202-V2.TSV supersedes
the incomplete V1 table for coverage reporting. The older
114 measured rows are unchanged. The nine formerly pending
rows now contain observations with separate provenance.

## Internal I/O, UUO and pager cases

| Case | Operation | Nominal ns | Reference ns |
| ---: | --- | ---: | ---: |
| 35 | MUUO | 14101 | 15340 |
| 36 | LUUO | 2837 | 4070 |
| 57 | CONO PI | 7206 | 7280 |
| 58 | CONI PI | 2856 | 2880 |
| 59 | CONO PAG | 107303 | 109130 |
| 60 | DATAO PAG load UBR | 107903 | 109940 |
| 61 | DATAO PAG load AC block | 3910 | 3650 |
| 62 | WRIO | 9456 | 14250 |
| 63 | RDIO | 9756 | 15460 |

All cases pass the original generated instruction stream,
AOJA counter and dynamic microsequencer checks. Cases 57
and 58 were saved after validation in the v4 run, which
subsequently rejected case 59 because it incorrectly
required a cache hit on every cache-enabled test.

The v5 fixture reproduces original DSKFA START lines
735--737, placing MONUUO (035053) in vectors 430 and
431. It explicitly validates each MUUO return instruction
JRSTF @425, and each LUUO JSP LOCUUO / JRSTF @0 sequence.
The original CALC corrections are applied to the measured
raw times, not fitted offsets. Case 35 raw 18314 ns minus
4213 ns gives 14101 ns; case 36 raw 8856 ns minus
4213 and 1806 ns gives 2837 ns. The architectural paths
execute, but the discrepancies require investigation.

The v6 fixture records actual cache-sweep microinstructions.
Cases 59 and 60 each record 114108 sweep events in 444
iterations and cover all 256 paired cache offsets. They
have zero cache hits. The other cases retain the original
cache-hit assertion. All five v6 runs pass, including the
two hidden baselines.

## External I/O experiment

The v7 fixture builds the upstream UBA, RH11 and required
EDGETRIG module alongside the private CPU, using original
KS10FPGA RTL from commit
38fed42bc5022ee71c938351676807a2800fe7d2.
It routes only UBA1 RHCS1 address 776700 to the peripheral.
The remaining peripheral slots are inactive; an idle
Massbus endpoint supplies ready/present status and immediate
register acknowledgement. No drive media, DMA, or actual
drive register timing is modeled. The UBA/RH11 runs on
the nominal native T clock, not a separately calibrated
historical bus clock. Unsupported external accesses and
unexpected DMA are rejected.

Both WRIO and RDIO tests pass. Each records 888 acknowledged
RH11 device transactions across two traversals, with 444
in the measured interval. The write data is zero on every
WRIO. All device addresses and directions match the original
operand. The added final assertions were verified against
the saved successful traces; the full core was not rebuilt
after adding those postprocessing assertions.

These observations characterize the upstream UBA/RH11 and
idle endpoint in this test configuration, not historical
Unibus or physical drive latency. The large deviations do
not justify assigning a fitted bus-delay constant.

## Accuracy summary

123 measured; 99 within 1.5 percent, 101 within 2 percent,
117 within 5 percent. Six exceed 5 percent:

| Case | Operation | Error percent |
| ---: | --- | ---: |
| 35 | MUUO | -8.077 |
| 36 | LUUO | -30.295 |
| 52 | DMOVEM | +11.629 |
| 61 | DATAO PAG load AC block | +7.123 |
| 62 | WRIO | -33.642 |
| 63 | RDIO | -36.895 |

Remaining smaller deviations include six-bit byte operations
and the pager sweep cases. The earlier DFMP reference
discrepancy is preserved.

## Evidence and remaining work

Local HOME/tmp evidence:
I: p10perf-dskfa-internal-io-v1.LGM8p7ev
J: p10perf-dskfa-uuo-v1.SbX5nMVO
K: p10perf-dskfa-pager-v1.sp3Vs6AZ
L: p10perf-dskfa-rh11-v1.TpdhZqPL

Registered testkit paged-v5, v6 and v7. Script ownership
audit: 624 scripts, zero issues. The original source
extraction remains v3; installed production emulators
and p10perf are unchanged.

Priorities: investigate actual write-command, data-strobe
and recovery timing (DMOVEM, UUO), differences between V117
and V130 microcode, AC-block change timing, historical
Unibus and Massbus register access latency. Then execute
one uniform fixture revision across all 123 cases, verify
the original 2000-word cache-inhibited layout and actual
timer/interrupt measurement. Refresh, protection faults,
interrupt and DMA integration remain open.

Functional coverage is complete for these finite-loop
fixtures, not for the entire KS10. KS10 calibration is
not finished; KA10, KI10, KL10 remain deferred in order.
