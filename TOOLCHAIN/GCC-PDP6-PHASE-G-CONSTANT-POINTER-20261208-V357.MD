# PDP-6 GCC Phase G symbolic constant pointer experiment v357

2026-12-08. Four v354 O2 stack-pointer-insert images grew by two
words each. For variable local byte-pointer word displacement from a
symbolic pointer constant, use the known encoded LH with existing
HRLI rather than retain a second literal pointer register. Restrict
to the nonextended symbolic local byte-pointer domain. Retain the
ordinary corrected wrap algorithm for other operands. This experiment
requires the existing right-half-only symbolic relocation invariant;
broader relocation-context qualification remains open.

| Optimization | Resident delta per ABI/architecture vs v354 |
|---|---:|
| O0 | 0 |
| O1 | -4 |
| O2 | -2 |
| Os | -4 |

All sixteen v60t profile pairs pass independent linking and both
PDP-6 models (64 model executions). Aggregate -40 resident words,
-160 AAP steps, no increase in this matrix. The four O2 regressions
relative to v348 are eliminated. Verify 224 source/assembly/object/
image/map/log artifact checks. Private backend relinked against
retained build objects; not a new clean compiler build. No source
merge or installation. Further affected-corpus, symbolic relocation,
runtime and cost checks are prerequisites to acceptance. No new
machine pattern or classification.

Manifest PDP6-GCC-PHASE-G-CONSTANT-POINTER-20261208-V357.json.
SHA256 39837b0706dc46bd27aaa4be11058aaeb7cbe07d217ed8e97a94a3d7c5983ed9.
Evidence HOME/tmp/gcc-phase-g-constant-pointer-v357.0EJBb5u0.
