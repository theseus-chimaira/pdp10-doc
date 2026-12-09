# PDP-6 DCS receive priority versus Type-136 data channel (V91)

## Reproduction and diagnosis

Historical DSH V54/V59 background SOURCE with interactive WAIT failed
at the selected-root fail-stop PC004366 (V42 GCC). The unchanged V42
KCC kernel also reproduces with private V90, PC004544. V90 on the V42
GCC kernel passes one plain run, so a single clean run is not proof.
Old V54/GCC and V90/KCC traced failures persist on the private V40
DCS-TX-corrected SIMH (SHA256 74e47b7d6c5400647187c0cc9e28bf3d61f10d84281b1f84e88548d6922ea1fe).
V90/KCC additionally reproduces on the installed SIMH, SHA256
17c73389d9d30ae64baa996fc8c86810f99e7b1cbe72710030e6d5a26a2ac5a3.

The V54/GCC trace shows the final physical DSK read address000242,
DSK CONI001105004020 (DRL000020), transfer error event -1, DSK return
-5 and selected-root comparison0601 leading to the expected HALT.
DCT data service at tick1395964476, then PI2 DCS receiver entry and
proc_wakeup_event scanning the process table. Next DCT service only
at1395964965 (489 units instead of100); PI5 samples DRL at1395965029.
Instruction history shows PI2 JSR000044, DCS DATAI304, wakeup scan,
return, then PI3 BLKI200 and controller failure. Not the earlier
V38 global-PI mm_free exclusion: this is an ordinary higher-priority
terminal interrupt blocking the Type-136 PI3 data channel. KCC traces
show the same DRL and DCS receive/wakeup interruption class.

## Correction

PDP-6 DCS receiver moves PI2 -> PI4, matching ordinary CTY/GE
terminal service. Type-136 PI3 data and PI5 controller status retain
existing vectors and registration. The DCS native level in dcs.h is
used for KINIT probe and registration; dcs_io.s arms scanner with
CONO0300,014. Same-level chain already supports CTY and DCS patchable
tails before GE. Check CONI low four bits equal stopped+assigned PI4
before DATAI, so an idle unarmed DCS scanner cannot manufacture a byte
on CTY/GE service. KA10 retains its existing PI2, CONO012 and guard;
no change to its qualified RM10/DCS policy. No DCT/DSK retry, timeout,
PI mask, root fail-stop, shell, or process-wakeup semantic change.

DCS object TEXT73->75, DATA0/BSS2 unchanged. DCS MRES image0111->0113
(octal); KCORE and DSK MRES byte-identical to matched V42 in each
compiler. KINIT differs as expected for registration and relocated
module contents. No additional permanent KCORE words or tables.

## Qualification

Fresh 96K full disk-root GCC v260 r4 and KCC builds; original V54
and V90 shell DXR/bundle pairs unchanged. Corrected GCC and KCC pass
original four-probe reproducer plus five harness probes (V90), 9/9
per kernel, CLEAN. Separate eight-repeat reproducer runs V54 and V90
on each corrected kernel:23/23 each (18 fixture +5 harness), CLEAN.
All32 actual background launch/WAIT pairs return0 and THIRD.
Actual DCS/Type-136 debug traces parsed by
`daimos-dcs-dct-priority-20261208-v91.py`:

| Shell/kernel | RX intervals | Idle status checks | DCT nested in RX | DRL |
|---|---:|---:|---:|---:|
| V54/GCC | 886 | 20 | 6 | 0 |
| V54/KCC | 886 | 15 | 16 | 0 |
| V90/GCC | 886 | 44 | 92 | 0 |
| V90/KCC | 886 | 33 | 82 | 0 |

A stopped+armed status, DATAI and disarm bound each receive interval.
A real DCT DATAI/DATAO inside the interval is the positive preemption
witness. No unarmed DATAI observed. 196 overlapping RX intervals.
No reliance on a merely changed timing or one non-reproduction.

All original120 conformance probes pass on V54 and V90 on both
corrected kernels, and V90 additional16 READ probes pass each.
The attempted combined suite appended background repeats after the
conformance's deliberate four stopped-job exhaustion test: all16
launch/WAIT assertions then failed JOB TABLE FULL / status1. This
is expected for that test order, not a HALT or a new job leak. No
claim of whole combined suite pass. Separate repeats above use fresh
job state. All four combined runs reached ordinary orderly HALT.
Initial fresh repack omitted explicit retained DAS build path; fixed
packaging with same already qualified DAS files, no guest change.

Sequential CTY/DCS0/GE0 independent login, three rounds of actual
external TRUE and unique ECHO output per TTY, no crossed output,
orderly HALT and CLEAN on corrected GCC. Concurrent three-terminal
input burst is not qualified: both old and corrected GCC kernels
with V90 time out waiting for the first CTY result after three logins,
with incomplete GE command echo. The bounded comparison is
`daimos-pi4-multitty-20261208-v91b.sh`, evidence
HOME/tmp/pi4-multitty-v91.RLpIxq and .Tk36zV. An earlier control
script was edited while running and is invalid evidence. This does
not establish the cause of the independent concurrent-input failure. Full multitty,
physical Type630, tape/DTFS/TSFS, pressure and other device priority
latency paths remain open. No installation or commit.

Testkit: probes/daimos-dsh-bg-source-repeat-20261208-v91.txt,
`tests/validation/daimos-dcs-dct-history-20261208-v91.sh`,
`daimos-dcs-dct-priority-20261208-v91.py`,
`daimos-pi4-multitty-20261208-v91.sh` (sequential mode).
Evidence HOME/tmp/dsh-bg-source-v91.ACcZcz (fixed-gcc/fixed-kcc,
all build/control/run logs), edcore-dsh-live-v4-gcc-off.yT9nKf
(old V54/GCC), kcc-off.DS9qLF and .jPWAVw (old V90/KCC),
gcc-off.LQy0wD/kcc-off.6lpMS1 (fixed original),
gcc-off.wtgRFj/kcc-off.tcspBE (fixed V54 repeats),
gcc-off.stpfa5/kcc-off.BCFnoY (fixed V90 repeats),
pi4-multitty-v91.C7W28J (sequential). Trace parser and wrapper
use actual SIMH debug logs, not a mocked interrupt model.

## Follow-up V158-V161 (2026-12-08)

The later two-job workload independently exposes DRM236 PI2 completion
blocking Type136 PI3. V160 moves the PDP6 DMA completion to guarded
shared PI4, with GE tail registration. See DSK270.MD for actual
DRL timing, native guard tests and qualification limits. DCS V91
correction remains unchanged.
