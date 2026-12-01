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
