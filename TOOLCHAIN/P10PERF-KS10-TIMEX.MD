# P10PERF KS10 TIMEX

Historical research and qualification from 2026-12-02. Model fingerprints, measurements and limits are retained. The current backend is described in P10PERF-KS10-RTL-BATCH.MD; no physical calibration or new qualification is claimed here.

## Current regression entry points

Use the abort-admission preparation, not the production MOS/refresh
model. Both independent timer regressions were rebuilt and rerun with
system Verilator on 2026-12-15. The short interrupt test stops after the
original ITRCLK prologue; the full test executes the original listing
and checks the actual guest reciprocal and table store.

    python3 p10perf-ks10-rtl-prepare-abort-admission.py UPSTREAM PREPARED
    mkdir INTERRUPT_EVIDENCE ITRCLK_EVIDENCE
    python3 ../pdp10-testkit/tools/test-p10perf-ks10-timex-interrupt.py \
        --rtl PREPARED --extraction dskfa-fixtures.json \
        --milliseconds 4 --evidence INTERRUPT_EVIDENCE
    python3 ../pdp10-testkit/tools/test-p10perf-ks10-timex-itrclk.py \
        --rtl PREPARED --extraction dskfa-fixtures.json \
        --listing dskfa.seq --evidence ITRCLK_EVIDENCE

Both complete summary objects match the earlier qualified results.
The 1000-ms run verifies all final listing, timer-tick and arithmetic
assertions in a fresh execution. Evidence:
HOME/tmp/ks10-final-consolidation.eNYTKZ. Generated basenames are
unversioned; serialized schema identities are unchanged. No further
calibration or promotion of the experimental model is implied.

<a id="timex-smoke"></a>

## KS10 timer interrupt smoke test and cancelled capture repair

### Original sequence

DSKFAA0 TIMEX listing lines 808--815 clears APR timer,
writes the interval with WRINT, polls the APR timer flag,
enables the timer interrupt and PI channel one, and jumps
to CODE. The original literal at 031037 is decimal 1000
shifted left 12, representing one second. The new smoke
fixture uses four milliseconds, preserving the remaining
TIMEX control instructions. EPT+42 contains original
JSR ITRCLK, from listing lines 739--740 and literal
031026. The original ITRCLK prologue (853--860) executes;
the fixture then halts at 030740 instead of executing the
full original diagnostic handler and returning to the
printing/calculation path. The fixture initializes the
required executive mappings and PI state, not the entire
original monitor environment.

The first timer tick in the v10 core exposed a rejected
transaction, at tick 6667, u0117, PC 030707:
VMA and bus 140000030707, page flags 1110, start=1,
abort=1, pending=0, ready=0, raw_request=1, refresh_error=0.
DISP_PF supports timer/PI cancellation of an interruptible
memory operation. A registered VMA capture may therefore
coincide with an abort. Such a capture is not a new
transaction to be admitted to the memory wrapper.

### Repair

p10perf-ks10-rtl-prepare-abort-admission.py extends v10 with adapter
p10perf-ks10-cpu-memory-abort-admission.sv. Admission is qualified
by NOT reset and NOT abort_mem (abort or NXM). The
wrapper retains its legality checks and cancellation
of outstanding transfers. This does not bypass page
protection, translate a fault into a cache hit, or
ignore a rejected active transaction. The new 26-check
early-write regression covers coincident read/write
capture and cancellation, reset and NXM, as well as
the original permission and capture checks.

Seven v11 finite-loop observations (both hidden baselines
and cases 5,8,9,40,52) are exactly equal to their v10
observation records, including timing and refresh counts.

The complete uniform v10 write-strobe audit also passes:
all 125 saved traces contain 29235 synchronized writes
and zero premature write acknowledgements.

### Actual timer and interrupt path

The first revised timer run progressed to the internal
PI sequence, where the original testbench rejected WRU
as unsupported I/O. Microcode PI10 issues WRU even for
an internal APR interrupt (u2436/2437). An idle system
with no external interrupting device leaves WRU
unacknowledged, which the existing NXD/IO latch handles.
The fixture permits exactly the level-one WRU address,
with or without the read flag, and requires no response.
No external interrupt vector is fabricated.

PI50 u3677 reads the instruction at physical EPT+42
into AR, rather than loading IR. The test verifies
the actual vector data 264000030730 on the executing
microinstruction, then verifies handler halt and saved PC.
An earlier assertion incorrectly expected an ordinary
IR load for this interrupt instruction; it was corrected
to observe the actual PI50 memory-read path.

The shortened timer smoke test passes:
- Eight timer ticks observed (four during polling, four
  during the timed loop).
- First group at T clock 27012, vector fetch at 53413.
- Observed first-group to vector interval 3960150 ns.
- 2984 fetched groups, six closing AOJAs, CC=6.
- Saved PC 035604. Original ITRCLK formula gives
  6*444+(035604-035104)=2984 iterations (octal PCs).
- Five clocks with unacknowledged level-one WRU.
- Original ITRCLK prologue executes and the fixture halts.

This is an event/count regression with the real FPGA
timer, APR and PI microcode, not full ROM replay for the
timer run. The upstream timer divider remains unchanged;
the measured interval includes its quantization, setup
and interrupt latency. No claim of historical timer
calibration is justified by a four-millisecond test.

### Reproduction

    python3 p10perf-ks10-rtl-prepare-abort-admission.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-ks10-timex-interrupt.py \
        --rtl NEW_RTL --extraction dskfa-fixtures-v3.json \
        --milliseconds 4 --evidence NEW_EVIDENCE

Local evidence:
HOME/tmp/p10perf-ks10-timex-smoke-v2.MZWktQr8 (v10 rejection)
HOME/tmp/p10perf-ks10-timex-abort-v1.YgFsJ3gY (WRU rejection)
HOME/tmp/p10perf-ks10-timex-wru-v2.Ve24ftwb (incorrect IR assertion)
HOME/tmp/p10perf-ks10-timex-pi50-v1.SIyRREeV (passing smoke)
HOME/tmp/p10perf-dskfa-timer-abort-v1.Vig1X4Fr (seven v11 loops)
HOME/tmp/p10perf-ks10-timer-abort-v1.gfRQcMOu/rtl

Testkit audit: 635 scripts, zero issues.
The uniform comparison table remains the v10 dataset.
The private v11 core has not undergone the full uniform
regression. Next verify the original 1000 ms interval
and actual ITRCLK arithmetic, then investigate historical
UUO and external I/O latency. No production emulator
or installed timing model has changed. KS10 remains
active, KA10, KI10, KL10 remain deferred.

<a id="timex-full"></a>

## KS10 original one-second TIMEX and ITRCLK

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
originally audited against the saved run and now also pass
in the fresh canonical regression described above.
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
