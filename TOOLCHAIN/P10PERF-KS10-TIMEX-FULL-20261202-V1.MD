# KS10 original one-second TIMEX and ITRCLK

Private preparation v11 and testkit timex-v2 execute
the original TIMEX (030701--030713) and complete
ITRCLK (030731--030762), extracted from the original
listing. The bootstrap supplies executive mappings,
SET RUN group count and width, TB, SAV41, a stack,
and a halt return sentinel. This is not the complete
original diagnostic monitor or CALC printing path.

The ten-millisecond smoke run executes 7932 iterations
and stores the original one-billion reciprocal 126071.
It used a synthetic message-address halfword; the full
one-second run uses the original table word at 031155.

With original WRINT literal 1000<<12, the full run
passes actual APR/PI interrupt handling, WRU with no
external acknowledgement, PI50 vector fetch, original
integer arithmetic, HRLM result store and POPJ return.
1850 completed loops, saved PC 035435, 821617 fetched
groups, and exactly 821617 computed iterations.
Guest reciprocal 1217 ns, table word 002301031162.
DEC MOVEI reference 1220 ns; finite-loop v10 1206 ns.
Observed first-group-to-vector interval 999006150 ns.
2000 timer flags (1000 polling, 1000 measurement);
spacing 6660 or 6661 T clocks, mean 999024.387 ns.
The nominal FPGA 4.1 MHz timer is about 0.1 percent
fast relative to a millisecond. No oscillator adjustment
or benchmark-fitted offset has been applied.

The final source-hash and tick-count assertions were
audited against the successful saved run after adding
them; the CPU was not rebuilt for these host-only checks.
Evidence HOME/tmp/p10perf-ks10-timex-1000ms-v1.DjqHSYIm
(summary-audited-v2.json, events-v1.txt, build-v1.txt).
Short smoke evidence HOME/tmp/p10perf-ks10-timex-full-v2.H23emAuA.
Testkit commit 3e2fd899; ownership 636 scripts, zero issues.

At user direction, freeze further KS10 calibration and
switch to KA10 then KI10 production p10perf integration.
The uniform v10 123-case finite-loop table remains valid;
v11 has seven matching finite-loop observations and the
timer test. Historical UUO/peripheral timing, full v11
regression, DMA, fault handling and all-case timer
measurements remain open. No production KS10 speed
comparison is enabled by this experiment.
