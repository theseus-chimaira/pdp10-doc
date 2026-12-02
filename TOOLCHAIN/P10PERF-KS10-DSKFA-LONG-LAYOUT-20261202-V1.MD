# KS10 DSKFA original cache-inhibited long loop layout

## Original source and fixture

DSKFAA0 listing, START lines 731--734 selects CODSIZ
as CACHE+decimal 2000 if CSHFLG is nonzero, otherwise
CACHE+decimal 512. SETRUN lines 769--783 copies whole
instruction groups until T reaches CODSIZ, then appends
AOJA CC,CODE. CACHE is 035000, CODE is 035104. The
short closing AOJA is at 036000; long closing AOJA is
at 040720 for the tested single-word groups.

The registered test-p10perf-dskfa-rtl-paged-v9.py adds
--layout cache_inhibited, disables cache in that mode
and maps the additional executive pages 037 and 040
using EPT locations 617 and 620. The underlying core
remains private preparation v10. The short cache-off
control remains available with --cache-off-control;
that is intentionally a different experiment from the
original long footprint. Longer watchdog limits permit
longer finite loops; no clock or timing parameter changes.

## Verified results

All seven original long-layout finite-loop experiments
pass instruction-stream validation, AOJA count, complete
microsequencer replay, refresh checks and write-strobe audit.
Each uses 1932 groups per traversal rather than 444.

| Case | Short cache-off ns | Long cache-off ns |
| ---: | ---: | ---: |
| 5 MOVEI | 1878 | 1876 |
| 8 MOVE | 3006 | 3001 |
| 9 MOVEM | 3221 | 3215 |
| 40 ADDM | 5993 | 5986 |
| 52 DMOVEM | 4507 | 4500 |

The long hidden raw LSH and MOVEI baselines give
4201 and 1876 ns respectively. All selected printed
results differ by less than 0.2 percent from the
same-core short-footprint cache-disabled controls.
This is not a cache-disabled physical KS10 reference
comparison. The two finite-loop sizes have different
branch overhead and refresh phases.

The seven complete traces contain 15477 writes with
zero premature acknowledgements and 3177 refresh
completions across their measured intervals. There
are no cache hits. The ownership audit covers 632
scripts with zero issues.

Reproduce:
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v9.py \
        --rtl V10_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json \
        --layout cache_inhibited --cases 5,8,9,40,52

Evidence:
HOME/tmp/p10perf-dskfa-long-v10.trFDqDSe
Short controls:
HOME/tmp/p10perf-dskfa-refresh-v1.iXXRNxso

This stage verifies selected original long loops,
not all 123 long-layout cases or original timer-driven
execution. The production emulator and timing table
are unchanged. KS10 calibration remains open.
