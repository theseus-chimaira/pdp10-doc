# Full sweep progress and restart planning (2026-12-01, v1)

Testkit f7937638 reports initialization, matrix selection, restart scan,
runtime preparation, execution and final accounting. ASCII progress
bars show counts, percentages and elapsed time. Terminal output
updates in place; redirected logs contain complete newline-delimited
records. The parallel scheduler emits an elapsed-time heartbeat even
if no worker has finished recently. Progress is time-based (two
seconds) instead of the previous fixed completed-cell interval.
Individual failures remain visible.

A fresh or empty checkpoint directory no longer performs a status
path lookup for every selected cell. Existing checkpoints are streamed
and compiler archive digests are computed once per scan, with a new
cache for final accounting. Checkpoint identity and runtime library
policy are still checked. Final failure and summary reports consume
the same census rather than scanning twice. Reset avoids a redundant
restart plan. No persistent index, new dependency or checkpoint
format change. Do not modify the installed toolchain during a sweep.

## Verification

On the Alpine development host, the full selection contains 138201
cells, including 92699 GCC and 45502 KCC cells. A fresh --list-only
plan decreased from 5.22 s to 1.02 s. On the existing checkpoint
directory, planning decreased from 65.94 s to 15.80 s; output counts
were identical (60121 green, 1379 failed, 76701 missing, 78080 to run).
These are observed timings, not cross-host performance guarantees.

The existing runner accounting regression now includes fresh-scan
I/O avoidance, redirected progress, digest reuse/invalidation and
single-census failure reporting checks. It and the compiler stdlib
isolation regression pass. A real 44-cell GCC semantic selection ran
with -j20: 44 PASS; restart skipped all 44 without launching workers.
Raw p10run ownership, script ownership and test inventory audits pass.
The full existing sweep was only planned, not executed or reset.

Evidence: HOME/tmp/restart-baseline-v1.eeRK6un2.

## Overall all-emulator progress

Testkit 8b114345 computes the aggregate selection before launching any
backend, using the same matrix selection function as the child runner.
The overall total is 251110 cells across seven backends, including
138201 SIMH cells. The parent retains counts rather than cell lists
and validates each child's selected count. During execution, overall
processed cells include previously completed stages, intentionally
skipped checkpoints in the current stage and newly processed cells.
The local execution bar counts only new attempts. A processed cell
need not be a passing cell. Aborted stages are conservatively not
credited in the final aggregate; their checkpoints remain intact.
Unexpected setup exceptions return 2 rather than the completed-test
failure status 1. Terminal output uses two progress rows; redirected
logs use plain lines. No change to checkpoint identity, matrix,
optimization profiles, compiler behavior or backend coverage.

The full dry run verified the unchanged total and all seven stage
counts. A real ten-cell GCC O2 smoke sweep passed on all backends;
restart executed zero cells and reached 100 percent again.
The accounting regression checks aggregate offsets, skipped cells,
and incomplete backend handling. Exact failure selection, stdlib
isolation and all ownership/inventory audits passed.
Evidence: HOME/tmp/p10-overall-counter-v1.LeLOGrkO.
Full matrix execution was not performed. GCC O3 remains excluded.

## Terminal redraw correction

Testkit 1db6143d explicitly returns to column zero before each progress
row, independent of ONLCR output translation, and queries the
progress stream's own terminal dimensions. On a detected resize the
old frame is left in scrollback rather than erased using stale row
positions. If terminal geometry is unavailable, complete lines are
written without cursor-up operations. Redirected output remains
plain text. The matrix and checkpoint accounting are unchanged.

A real PTY regression reproduced the original missing carriage
return with LF-only output. The corrected renderer passed the
PTY regression on Alpine and Debian, including redirected stdout,
a width override, a diagnostic between redraws, and terminal resize.
The runner accounting suite passed, and the ten-cell all-backend
GCC O2 smoke sweep passed. Evidence:
HOME/tmp/p10-progress-terminal-v1.OhyvCngU.
