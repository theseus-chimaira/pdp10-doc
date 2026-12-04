# Cross-repository toolchain consolidation v50

## DAS corpus correction

The historical DAS failure was a stale compiler-output profile,
not an assembler relocation defect. Current KCC default KL10-class
branch output has entry 19, 21 image words, BSS zero, relocation
positions 9, 14 and 20. Exact JRST targets 15, 6 and 0 are checked.
The current native71 GCC O0 corpus has image sizes 26, 17, 29
(basic, data, branch); the checkers validate exact relocated
instruction words and referenced literal/data words as well as
header lengths and relocation masks. Older accepted profiles remain.
A corrupted JRST target with unchanged bitmap is rejected by both
checkers. All six small programs return expected values (6, 0124,
012 octal): KCC on KL10 SIMH and GCC on PDP6 AAP. The KCC default
ADJSP is not a PDP6/KI10 instruction; the preliminary probes on
those wrong targets fail, as expected. The complete DAS DXR/native
self-test with both compiler corpora passes using the installed
host tools and retained exact host source snapshot. No assembler
code change was necessary. Testkit f9270262.

## Backend corrections and validation

The earlier validated alternate-backend work is consolidated in
pdp10-js 922cffd, pcjs 147ba10, ts10 cc0a3cb, daimos-tools 3b1e9aa,
sims 264563e and testkit 2451c0f6. The new non-PDP6 shift correction
reconciles signed nine-bit counts. Full focused backend suite 82/82;
six additional boundary configurations, 36 cases each; 92163 direct
KI10 decoder checks; all four SIMH register sanity checks pass.
The installed four SIMH binaries and PCjs snapshot pass the same
six boundary configurations. PDP6, GCC and KCC installations
remain unchanged. TS10 batch binary and KLH10 counted-step adapters
match previously qualified installed artifacts; no new native
emulator or full compiler sweep. V7 source review testkit 461321b9
passes the offline retained 928-cell AAP audit: 4493020 intervals,
zero unpriced. Conservative exhaustive gate remains open.

Evidence: HOME/tmp/consolidate-v50.ttlB3t3c (DAS full/corpus logs,
backend-final-v50.log, shift-targeted-v50.log, shift-later-v50.log,
production-shift-v50.log, audit-v50.json). Backend run
HOME/tmp/p10run-backend-regression-v1.e7yqp40l, boundary runs
HOME/tmp/p10run-backend-regression-v1.tft7ik9p and
HOME/tmp/p10run-backend-regression-v1.d_hk2beh; installed boundary
HOME/tmp/p10run-backend-regression-v1.bp7ham5c. Production backup
in production-backup-v50 (four binaries and prior PCjs link).
The new SIMH builds identify their prior commit plus uncommitted
changes because they were built before the exact source commit.

## Repository scope

All fifteen repositories in HOME/git were inventoried. The requested
push publishes the validated committed branch histories, without
force or history rewriting. The unrelated native DAIMOS/KCC/assembler
and daimos-testkit development changes and associated documentation
are preserved in their worktrees, not silently included or discarded.
No claim that those active native tasks are consolidated or complete.
The current PDP6 GCC integration remains the validated v48/v49
installation, with the original 8810-cell retained/replayed result.
