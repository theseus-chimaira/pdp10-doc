# PDP-6 GCC ILDB direct pointer and carry qualification v293-v294

The sixth new natural-image form from v291 is the exact linked word
134017000000 (octal), ILDB AC0,Y0,index17, with 216 occurrences.
The unsigned logical halfword bitstream emitter uses this instruction
to advance its saved local S=1 pointer at 0(SP). The original
v212a nonincrementing byte-price extension does not cover it.

v293 checks 3441 isolated cases, all widths 1..36 and initial P
0..36, direct inner address, both fast and core pointer/data, dirty
upper index halves and selected aliases. Rollover is initially
restricted to an even initial Y (no ripple past its low bit).
The independent C oracle computes the updated pointer and extracted
result and checks all 16 ACs plus affected core words, including
pointer/data aliases and final AC0 overwrite of an aliased pointer.
The IT0 pulse hook records all fast and core requests, not only
the data access. For every case the exact sequence is:

1. Instruction fetch (core).
2. Read AC17 (fast).
3. Read/write pointer word (fast or core).
4. Read the updated pointer's target word (fast or core).
5. Write result AC0 (fast).

17205 ordered requests pass. 1305 rollover cases; overlapping alias
counts: pointer/data 667, pointer/result 457, pointer/index 105,
data/result 315, data/index 457. Timing agrees with the prior 400
byte components rederived from the historical calibration, using
outer indexed, direct inner, actual fast/core and rollover class.
Seven negative controls reject missing/extra/reordered/modified
requests or missing/duplicate/one-tick corrupted samples.

v294 extends only the rollover address carry domain, preserving the
v293 source and evidence. Generate the oracle by one checked
replacement of the no-carry assertion. For the nonwrapping local
address increment, the existing independent increment model yields
extra = max(0,20*n-15), where n is the trailing-one count of the
old address. Add this to the ILDB interval including its overlap
floor: the pointer increment completes before subsequent access.
An initial pilot was rejected by the fixture because the data
address overlapped the instruction fetch at 01000. Re-run with
03000 for the nine-bit carry class. The corrected 84-case pilot
and the 3976-case matrix confirm the independent formula.

All carry lengths 0..13 within the installed bank, 284 observations
per length, widths 1..36 and rollover endpoints; 56 S=1 cases.
19880 ordered requests pass. Three negative controls reject ignored
carry timing and missing/duplicate requests. Both matrices repeat
bit-identically. Combined 7417 test intervals, 37085 requests
(including instruction fetch and fast AC cycles), ten negative
controls. These are sample counts, not necessarily distinct contexts.

All six new normalized natural-image forms now have bounded price
joins. The ILDB scope is one executive-mode noninterleaved 16K-word
bank, direct inner local pointers, valid P/S fields, no address wrap.
No claim for arbitrary inner index/indirect paths, arbitrary
pointer histories, interrupts, other hardware, or timing of the
complete bitstream sequence. Retain the v288 dual-model guest
evidence; no new guest runs or GCC source changes. Static/dynamic
witnesses, ordered access in remaining contexts and current
runtime/FP/hook evidence still need reconciliation.

Two manual audits registered. Existing 36 script ownership issues
remain. No installation or commit; v287 private candidate,
v261 last integrated. G2/G5-G7 remain open.

Private work HOME/tmp/gcc-pdp6-ildb-v293.5R4LW34A.
Manifests:
PDP6-GCC-ILDB-DIRECT-20261207-V293.json
SHA256 29b6ab326fb4712dba093ec21e8232aae3d83aa0086be2ef3eb3cb6c9f53a871.
PDP6-GCC-ILDB-CARRY-20261207-V294.json
SHA256 5d0f93bc48f1ccc4708bc57745211a5d7998b6acf1993aff1774084aaecdf94f.
source_complete=false, deployment_ready=false.
