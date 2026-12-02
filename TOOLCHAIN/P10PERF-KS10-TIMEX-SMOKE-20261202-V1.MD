# KS10 timer interrupt smoke test and cancelled capture repair

## Original sequence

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

## Repair

p10perf-ks10-rtl-prepare-v11.py extends v10 with adapter
p10perf-ks10-cpu-memory-v5.sv. Admission is qualified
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

## Actual timer and interrupt path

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

## Reproduction

    python3 p10perf-ks10-rtl-prepare-v11.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-ks10-timex-v1.py \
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
