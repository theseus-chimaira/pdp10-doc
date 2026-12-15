## 2026-12-14 - Native scheduler policy and state comparison correction

Ported 26 original assertion sites from the legacy MM host model to
`make test-daimos-scheduler-policy`: original runqueue integrity checks,
cyclic selection, RT precedence and sleeping-owner retention, deferred
quantum accounting, 63/64 tick sleep age and nice/share ordering over
1200 selections per CPU. Native PDP-6 and KA10 both pass. Nice inputs
are fixture fields, not syscall authorization tests.

The original native replay failed the runnable RT preference assertion.
Two actual proc_pdp6.s comparisons used LH-aligned state constants after
shifting the scheduler word right by 33 bits. Compare the extracted
SLEEP and RUN codes (3 and 2) instead of octal 300000 and 200000. Full
PDP-6 and KA10 scheduler object disassembly before/after differs only
in these two immediate compare words, at octal TEXT offsets 106 and 132.
No code size, data, ABI or layout growth. Full KCORE build, guest RT
preemption/revocation and matched historical runqueue interleave replay
remain open; native qualification is not release acceptance.

The resident-tie fixture and VM_NONE fixture (18 cases) pass with their
two existing negative controls each. VM_NONE now links actual shared
ret.s. Checked swap release, real swap-in transaction and slot-0 mode
selection pass. Independent BACKSTORE retry passes its 64-tick and
wraparound, RT deferral and three original negative controls after
repairing the extraction boundary and shared restore leaf. Permanent
refusal preserves the disk owner across six forced failures and one
successful repair; current service and swap-in each perform a DISK mode
check (14 decimal total). This is not a bound on physical permanent
failure retries. All five canonical scheduler-related Make targets and
the permanent-refusal target pass. No physical I/O or guest replay.

## V20261211.31 - Shared seven-register return tail

Scheduler selection, finalization and WAIT, VM startup and two EXEC
frames use kret_restore7_v20261211_31. Its input is the seven saved
AC10..16 words at the top of the original caller frame. EXEC loader
and lowmem EXEC first remove their thirteen or two local words.
BLT restores the registers, AC0 scratch and AC1..7 preserved; the
original return address and stack depth are retained. The alternate
EXEC frame and APR-changing BRK commit remain separate. No extra
stack storage, one added tail JRST. Fixed KCORE -16 (9606/9622),
MRES/KINIT/DATA/BSS unchanged. Native frame test on both CPUs and
scheduler, finalizer, WAIT and startup regressions pass; minimal
32K guest passes. Full live EXEC/RT pressure, nested PI acceptance,
timing and stack watermark remain open.

## V20261211.29 - Incoming-link runqueue removal and shared wake commit

Remove a runnable slot through the incoming RH link address, either
the canonical slot-valued head or the predecessor's scheduler word.
The predecessor LH is unchanged. CHLD and event wakes share the
existing wait-state commit and tail enqueue; STOP remains stopped,
SLEEP becomes RUN, and RT/idle kick and PI register preservation are
unchanged. Direct bitfield operations shorten parent eligibility,
adoption, WAIT and TTY session scans. Native v20 on both CPUs tests
head/middle/last/missing removal, duplicate enqueue, event wake/STOP,
register preservation, INIT adoption, zombie WAIT and orphan cleanup.
Scheduler/timer, reaper and TTY retry native regressions and minimal
32K guest pass. proc_pdp6 TEXT 2626 -> 2591; fixed KCORE -35 words
(9643/9659), DATA/BSS/MRES/KINIT unchanged. Full guest scheduler/RT
pressure, nested PI acceptance, timing and stack watermark remain open.

## V20261210.25 - Compact process hierarchy and parent notification

Native LDB/DPB replace shift/mask sequences for live/zombie scope,
child pgrp and NEWSESSION publication and event UID admission. The
packed layout, session/group rules and credential checks are unchanged.
CHLD notification compares the masked scheduler word once, preserving
STOP and unrelated wait semantics. Native event/WAIT regression on
both CPUs covers hierarchy, zombie scope, wrong session and parent
wakeup. Across V25 fixed KCORE -37 (9752/9768); MRES/KINIT and resident
data unchanged. Minimal 32K guest passes. Full live hierarchy pressure,
timing and stack watermark not requalified.

## V20261210.14 - Shared non-sleeping process finalization

EXIT/TERM and unpublished RUN rollback share the stack-reservation
refusal check, TTY-before-VM release, u-area-before-runq removal and
first retry-clock epoch reset. The idle retry scan reads the checked
stable u-area marker once, without interpreting live runq links as
SIDL rollback flags. PREVM retains the VM/TTY retry owner; committed
post-VM cleanup retries only the u-area. EXIT status, scoped lifetime,
sleeping FILE/HUP work, parent adoption and zombie publication remain
separate from unpublished RUN rollback. No persistent state added.

Native v869/v892/v894/v1081/v1085/v1098/v1102/v1107/v1937 pass,
including their exercised negative controls. Historical tests have
been aligned with current armed-marker and retry-clock contracts.
The candidate saves 16 fixed decimal words on both CPUs: PDP-6
10580, KA10 GCC/KCC 10596. MRES unchanged; minimal 32K D6FS/TTY guest
passes with 193 words beyond the unchanged boot stack reservation.
KINIT unchanged. Shared calls can increase transient stack use by one
word; no new timing/watermark or full live process lifecycle acceptance.

## V20261210.13 - Shared dispatch classification and retry

RT selection, ordinary candidate selection/locality and final dispatch
use one local classification leaf. VM_NONE requires a valid held
executive continuation, ordinary resident work is local, and VM=0 is
local only for fatal-close with an actual stable u-area. The shared
classifier refuses to fetch FDCTL through a missing u-area. Ready-once
still does not admit physical VM=0. Normal candidates still require a
backing record for disk service; global pressure and per-owner retry
expiry are shared with RT. Priority, cyclic rank and resident tie
preference are unchanged. No new persistent state.

Retain the intrusive run queue provisionally. It uses one global head
and existing descriptor RH links, avoiding full-table scans at ordinary
dispatch. The shared classification calls add transient stack/branches;
execution-time effects have not been benchmarked.

Native v1256/v1257 locality, v120 VM_NONE (18 cases), v879 fatal-close,
v884 reaper, v1493 checked release, v1507 independent retry/RT/wrap,
and v1316/v1317 swap-in/rollback pass with their negative controls.
Fixed KCORE saves 48 decimal words on both CPUs, PDP-6 span 10596,
KA10 GCC/KCC 10612. MRES sizes unchanged; actual minimal 32K D6FS/TTY
guest passes with 177 words beyond the unchanged boot stack reserve.
No KINIT changes. Full live exchange, physical trace and timing remain
separate qualifications. Isolated candidate, not release acceptance.

## V130/V131: native caught events without process growth

See [PROC-EVENTMASK-20261208-V131.MD](PROC-EVENTMASK-20261208-V131.MD)
for the owner-only event-mask ABI, interruptible waits, mandatory teardown
and focused GCC/KCC qualification. No process descriptor or u-area growth.

## v1256: resident locality within equal normal-scheduler priorities

A frozen 256K PDP-6 F07 guest exposed avoidable disk-swap churn:
PID 3 (requester) and PID 4 (filesystem provider owner) were runnable
and resident, while the scheduler requested a disk swap-in for PID 5
(spinner).  All three had the same biased nice 024 and zero recent CPU,
so cyclic slot rank alone selected the nonresident job.  A live provider
owner could therefore wait unnecessarily behind a new disk transaction.

The v1256 selector ranks eligible resident work before ordinary disk-backed
work **only when nice plus recent CPU is equal**.  Strictly better primary
priority still wins even if swapped, equal-residency candidates retain the
same cyclic order, and a fatal-close private executive continuation with
VM zero is exempt from the disk penalty.  v1257 also verifies that the
stable u-area exists before reading its fatal-close control word, so an
invalid disk descriptor cannot redirect the check to unrelated low memory.
The implementation adds twelve instructions to KCORE but no data words or
queues.  Native PDP-6 tests verify all four scheduling rules and reject
both the rank-only and missing-u-area-guard variants.  The full
18-child F07/OOM RUN/WAIT acceptance remains open; this note does not close
that separate test.

## v1086: slot-0 PI6-masked teardown safety

The periodic idle retry services only explicitly marked PREVM,
post-VM or unpublished SIDL owners. Its tick backoff is evaluated
before inhibiting PI6, and swap-in remains after PI6 re-enable.
v1086 also marks immediate EXIT as PREVM+FINALIZE under global PI
disable before the permanent idle-stack handoff. This prevents the
old second HUP during PI6 masking; the HUP and all possibly sleeping
FILE-provider work stay on the live process-private stack. Fatal self
delivery now enters that private retry path too. The source-linked
PDP-6 P0-C contract, direct MEMFS-XIP/foreign lease native test and
256K full guest tests PASS. No new scheduler timer, queue or RAM word
was needed; the exit handoff costs seven extra KCORE instructions.

# DAIMOS PROCESS SCHEDULER

STATUS: NORMAL SCHEDULER AND MINIMAL SINGLE-OWNER REAL-TIME MODE IMPLEMENTED

## PURPOSE

DAIMOS USES ONE SMALL PREEMPTIVE PROCESS SCHEDULER.  NORMAL RUNNABLE PROCESSES
ARE SELECTED FROM THE EXISTING RUN QUEUE USING NICE PLUS RECENT-CPU PENALTY.
AT EQUAL PRIMARY SCORE, RESIDENT WORK PRECEDES ORDINARY DISK-BACKED WORK;
CYCLIC SLOT ORDER BREAKS THE REMAINING TIES.  THE APR 60 HZ LINE CLOCK IS THE
MONOTONIC SCHEDULER CLOCK.  PCLK IS WALL CLOCK ONLY.

THE REAL-TIME EXTENSION SUPPORTS TIMING-SENSITIVE ORDINARY USERSPACE,
INCLUDING HISTORICAL PDP-6 MUSIC SOFTWARE, WITHOUT ADDING A SECOND SCHEDULER
OR A POSIX REAL-TIME CLASS.

## NORMAL SCHEDULING

USER CODE IS PREEMPTIBLE.  THE LINE-CLOCK PI PATH COUNTS TICKS AND PERFORMS A
NORMAL SELECTION WHEN THE USER QUANTUM EXPIRES.  ORDINARY EXECUTIVE CODE IS NOT
TIMESLICE-PREEMPTED; A PROCESS SWITCHES FROM EXECUTIVE CONTEXT WHEN IT BLOCKS OR
OTHERWISE ENTERS A SCHEDULER TRANSITION.

THE CURRENT SELECTOR AGES RECENT CPU USE AND CHOOSES THE RUNNABLE PROCESS WITH
THE LOWEST EFFECTIVE NORMAL-SCHEDULER SCORE.  AT THE SAME SCORE, THE RESIDENT
LOCALITY RULE DESCRIBED ABOVE AVOIDS AN UNNECESSARY SWAP-IN TRANSACTION.

THE PDP-6 SWAP-IN COMPLETION PATH SETS A ONE-SHOT HINT (OCTAL 01000)
IN THE EXISTING SCHEDULER CURSOR.  AFTER REAL-TIME OWNER SELECTION,
THE NORMAL SELECTOR FIRST VERIFIES THAT THIS RECENTLY RESTORED SLOT
IS STILL IN RANGE, RUNNABLE, NON-TRANSITIONING AND RESIDENT.  IT THEN
DISPATCHES THE PROCESS ONCE AND CLEARS THE HINT.  LATER SELECTIONS
FOLLOW THE ORDINARY NICE/RECENT-CPU/RESIDENCY/CYCLIC POLICY.  THIS PREVENTS
AN OVERCOMMITTED WORKLOAD FROM IMMEDIATELY REQUESTING THE NEXT SWAP-IN
BEFORE A RESTORED PROCESS GETS CPU TIME.  THE HINT USES AN EXISTING
WORD, NOT A NEW PER-PROCESS ALLOCATION.

NORMAL USERS MAY INCREASE THEIR NICE VALUE (LOWER THEIR CPU PRIORITY), BUT MAY
NOT DECREASE NICE BELOW THEIR CURRENT VALUE.  UID 0 MAY SET THE FULL SUPPORTED
NICE RANGE.  THIS PREVENTS AN ORDINARY USER FROM SELF-PROMOTING ABOVE OTHER
USERS' NORMAL WORK.

PROCESS-DESCRIPTOR EXHAUSTION HAS ONE SMALL ADMINISTRATIVE RESERVE.  THE
HIGHEST TWO RUNTIME PROCESS SLOTS ARE AVAILABLE ONLY TO UID 0; ORDINARY RUN
ALLOCATION STOPS BEFORE THAT TAIL.  ROOT/INIT MAY USE THE COMPLETE TABLE.  NO
PER-UID COUNTERS OR GENERAL PROCESS-QUOTA SYSTEM IS KEPT RESIDENT.  ON THE
MINIMUM 24-SLOT TABLE THIS LEAVES 21 ORDINARY USER SLOTS, PID 1, AND TWO
ROOT-RESERVED SLOTS.

## MINIMAL REAL-TIME MODE

AT MOST ONE PROCESS MAY OWN REAL-TIME MODE.  THE IMPLEMENTATION REUSES THE
EXISTING PROCESS TABLE, RUN QUEUE, SAVE/RESTORE PATH, AND LINE-CLOCK PI HANDLER.
THE ONLY PERMANENT RT STATE IS ONE OWNER WORD; THERE IS NO RT QUEUE AND NO
PER-PROCESS RT ALLOCATION.

WHEN THE RT OWNER IS RUNNABLE:

- IT IS SELECTED AHEAD OF ALL NORMAL NICE/RECENT-CPU CANDIDATES;
- ORDINARY QUANTUM EXPIRY DOES NOT PREEMPT THAT USER PROCESS;
- HARDWARE INTERRUPTS REMAIN ENABLED;
- DEVICE PI HANDLERS AND CLOCK ACCOUNTING CONTINUE TO RUN;
- RETURN FROM AN INTERRUPT NORMALLY RESUMES THE RT OWNER UNLESS THE OWNER HAS
  CEASED TO BE RUNNABLE OR RT OWNERSHIP HAS BEEN REVOKED.

REAL-TIME MODE DOES NOT TURN BLOCKING I/O INTO BUSY-WAITING.  WHEN THE OWNER
BLOCKS OR SLEEPS, OWNERSHIP IS RETAINED BUT RT PREFERENCE IS SUSPENDED AND
NORMAL PROCESSES MAY RUN.  WHEN THE OWNER BECOMES RUNNABLE, THE WAKEUP PATH
RAISES THE EXISTING SOFTWARE PI6 RESCHEDULE SO RT PREFERENCE RETURNS WITHOUT
WAITING FOR AN ORDINARY QUANTUM BOUNDARY.

IF A RUNNABLE RT OWNER IS SWAPPED OUT, THE NORMAL SELECTOR REQUESTS ITS SWAP-IN
AHEAD OF NORMAL RUNNABLE CANDIDATES.  NO SECOND SWAP POLICY EXISTS FOR RT.

## USER ABI

THE INTERFACE USES THE EXTENDED SYSTEM-CALL SELECTOR `SYS_EXT_RTCTL`, OCTAL
043.  LIBC EXPORTS `DSYS_RTCTL(COMMAND)`.

COMMANDS ARE:

- 0 (`SYS_RTCTL_DISABLE`): RELEASE RT OWNERSHIP; THE CALL FAILS IF THE CALLER
  IS NOT THE OWNER;
- 1 (`SYS_RTCTL_ENABLE`): CLAIM RT OWNERSHIP; RE-ENABLING BY THE CURRENT OWNER
  IS IDEMPOTENT, AND A CLAIM BY A SECOND PROCESS FAILS;
- 2 (`SYS_RTCTL_YIELD`): RELEASE OWNERSHIP AND ENTER THE NORMAL RESCHEDULER
  IMMEDIATELY.

CLAIMING REAL-TIME OWNERSHIP WITH `SYS_RTCTL_ENABLE` REQUIRES UID 0.  DISABLE
AND YIELD REMAIN OWNER OPERATIONS SO THE CURRENT RT OWNER CAN RELINQUISH THE
MODE WITHOUT A SECOND PRIVILEGE CHECK.

EXIT AND FATAL PROCESS TEARDOWN CLEAR OWNERSHIP AUTOMATICALLY.


## EXECUTABLE RT ADMISSION

DXR FLAG `RT_REQUIRED` (0400000, THE FORMER REDUNDANT IMPURE BIT) MEANS THE
PROGRAM REQUIRES REAL-TIME SERVICE TO FUNCTION.  RUN AND EXEC RESERVE THE
SINGLE OWNER SLOT AT HEADER VALIDATION TIME, BEFORE VM CREATION OR
DECOMPRESSION.  IF ANOTHER SLOT OWNS OR RESERVES RT, THE LAUNCH FAILS AND THE
NEW IMAGE DOES NOT EXECUTE.

RT_REQUIRED ADMISSION ALSO REQUIRES UID 0.  THE FLAG IS THEREFORE A REQUEST
FOR A PRIVILEGED SCHEDULING MODE, NOT A WAY FOR AN ORDINARY EXECUTABLE TO
ESCALATE ITSELF INTO NON-PREEMPTIBLE USER EXECUTION.

A PROCESS THAT ONLY OPTIONALLY USES REAL-TIME SERVICE REMAINS AN ORDINARY DXR
IMAGE AND MAY CALL `DSYS_RTCTL(SYS_RTCTL_ENABLE)` LATER; THAT CALL MAY FAIL IF
THE SLOT IS BUSY.  THUS MANDATORY ADMISSION IS IMAGE METADATA, NOT A SHELL OR
FILESYSTEM CONVENTION.

## OPERATOR SAFETY ESCAPE

A CPU-BOUND RT OWNER CAN INTENTIONALLY STARVE EVERY NORMAL PROCESS, SO A NORMAL
USER PROCESS CANNOT BE RELIED UPON TO REVOKE IT.  THE CTY INTERRUPT PATH
THEREFORE RESERVES `CTRL-\\` (OCTAL 034) AS AN ADMINISTRATIVE ESCAPE ONLY WHILE
RT OWNERSHIP EXISTS.

WHEN THAT CHARACTER ARRIVES WHILE RT MODE IS OWNED, CTY CONSUMES THE CHARACTER
AND CLEARS THE OWNER WORD IN INTERRUPT CONTEXT.  HARDWARE INTERRUPTS HAVE NEVER
BEEN MASKED, SO THE NEXT LINE-CLOCK scheduler opportunity returns to ordinary
selection.  WHEN NO RT OWNER EXISTS, CTY HANDLES THE CHARACTER NORMALLY.

THIS IS DELIBERATELY SMALLER THAN A WATCHDOG/BUDGET FACILITY AND DOES NOT ADD A
SECOND TIMER OR SCHEDULER MECHANISM.

## MUSIC LAYERING

THE KERNEL FACILITY IS GENERIC.  HISTORICAL MUSIC SOFTWARE RUNS AS USERSPACE.
SIMULATOR OR PHYSICAL DEVICE SUPPORT OWNS THE TIMING-SENSITIVE MEMORY-INDICATOR
OR AUDIO-CONVERSION BEHAVIOR.  THERE IS NO `/DEV/MUSIC`, KERNEL MIXER,
MUSIC-SPECIFIC SYSTEM CALL, DEADLINE SCHEDULER, MULTIPLE RT PRIORITIES, MEMORY
LOCKING, OR PRIORITY INHERITANCE.  ADMISSION IS ONLY THE SINGLE DXR
RT_REQUIRED SLOT GATE DESCRIBED BELOW; THERE IS NO DEADLINE/BUDGET FRAMEWORK.

## SIZE

SAME-TOOLCHAIN `MAKE PERMANENT-SIZE` MEASUREMENTS ON 2026-09-24 ARE:

- CONSOLIDATED-V3 BASELINE: KCORE 9,921 WORDS, CTY MRES 56 WORDS, MULTI-ROOT
  FREE 266 PERMANENT ADDRESSES;
- WITH RT MODE: KCORE 9,980 WORDS, CTY MRES 62 WORDS, MULTI-ROOT FREE 201.

THE RT-SCHEDULER-ONLY STEP THEREFORE COST 65 PERMANENT WORD ADDRESSES: 59 KCORE
WORDS AND 6 CTY MRES WORDS.  D6FS AND DTFS/TSFS MRES SIZES WERE UNCHANGED.
THE CURRENT TREE ALSO INCLUDES ATOMIC RT_REQUIRED EXEC ADMISSION AND THE PI
CONTEXT FIX.  THE CURRENT 2026-09-26 FULL-TREE MEASUREMENT IS KCORE 9987 WITH
72 FREE MULTI-ROOT PERMANENT ADDRESSES.  THE EARLIER RT-ONLY CHECKPOINT
REPORTED 201 FREE ADDRESSES; THAT HISTORICAL NUMBER MUST NOT BE USED AS THE
SOURCE OF THE CURRENT MEASUREMENT.

## REGRESSIONS

THE EARLIER DEDICATED REAL PDP-6 SIMH RT REGRESSION VERIFIED:

- A RUNNABLE RT OWNER SURVIVES ORDINARY QUANTA WITHOUT TIMESLICE PREEMPTION;
- BLOCKING THE OWNER ALLOWS NORMAL WORK TO RUN;
- A SECOND PROCESS CANNOT CLAIM OWNERSHIP WHILE THE OWNER IS BLOCKED;
- WAKEUP RESTORES RT PREFERENCE IMMEDIATELY;
- YIELD, DISABLE, AND EXIT RETURN TO NORMAL SCHEDULING.

EARLIER RT-YIELD REGRESSION OBSERVATION (2026-10-12):

THE 2026-10-12 RERUN DOES NOT PASS THE RT-YIELD ASSERTION: AFTER RELINQUISHING
RT OWNERSHIP, THE OWNER CAN RETURN FROM YIELD BEFORE A NORMAL PEER PRODUCES A
NEW OUTPUT MARKER.  THE EXISTING TEST'S PEER START MARKERS ARE EMITTED BEFORE
THE YIELD POINT, SO THIS REQUIRES AN INDEPENDENT SCHEDULER/PI6 DIAGNOSIS.
DO NOT TREAT RT YIELD AS CURRENTLY ACCEPTED.

FOLLOW-UP WITH CORRECTED REGRESSION (2026-10-12):

THE RT-YIELD ACCEPTANCE TEST WAS CORRECTED ON 2026-10-12.  ITS OLD ASSERTION
REQUIRED AN ENTIRE NORMAL PEER WORKLOAD TO FINISH BEFORE THE OWNER RETURNED,
OR EXPECTED THE PEER STARTUP MARKERS B/C TO BE EMITTED TWICE (THEY WERE
ALREADY WRITTEN WHILE THE RT OWNER WAS BLOCKED).  THE CONTRACT GUARANTEES
CPU PROGRESS FOR ELIGIBLE NORMAL PEERS, NOT THEIR FULL COMPLETION.  A CONTROL
ON THE UNMODIFIED PDP-6 SCHEDULER RECORDED NORMAL PEER WORK BETWEEN THE
OWNER'S W AND Y MARKERS.  THE REAL SIMH TEST NOW EMITS BOUNDED P MARKERS
DURING PEER CPU WORK AND REQUIRES AT LEAST ONE P AFTER W AND BEFORE Y.
THE REPAIRED REGRESSION PASSES WITHOUT ANY RESIDENT SCHEDULER CHANGE.

THE 2026-10-12 TIMER-FRONTIER FIX PRESERVES AC6/AC7 AROUND THE
`PROC_RUNQ_ADD` CALL IN `PROC_TIMER_SERVICE`.  THE HELPER CLOBBERS THOSE
REGISTERS, WHICH HOLD THE ACTIVE DEADLINE FRONTIER; WITHOUT PRESERVATION,
WAKING ONE PROCESS CORRUPTS THE DEADLINE TESTS FOR LATER SLOTS.  THE DIRECT
PDP-6 TEST NOW PASSES DUE/FUTURE DEADLINES, STOPPED TIMERS, WRAPAROUND, AND
RUN-QUEUE CHAINING WITHOUT CHANGING THE PROCESS OR U-AREA LAYOUT.

A SECOND REAL PDP-6 SIMH REGRESSION USES SIMH `EXPECT`/`SEND` TO INJECT CTY
`CTRL-\\` WHILE THE OWNER IS CPU-BOUND AND VERIFIES THAT A NORMAL PEER RUNS
BEFORE THE FORMER OWNER FINISHES.  HOST MM/SCHEDULER SELECTION COVERAGE ALSO
PASSES.

THE 2026-10-05 PDP-6 CONTEXT-SWITCH SHRINK SHARES THE REGISTER-COPY CORE
BETWEEN USER AND SLEEPING-EXECUTIVE SAVE/RESTORE.  BOTH U-AREA CONTEXT IMAGES
STORE AC0..AC17 WITH THE SAME RELATIVE LAYOUT; THE KERNEL IMAGE SIMPLY USES
`CTX_K_AC0` AS ITS BASE.  THE SAVED REGISTER SET, PI6 RETURN STATE, FILE-TABLE
RESTORATION, AND U-AREA ABI ARE UNCHANGED.  THE CHANGE REMOVES 25 WORDS FROM
`PROC_PDP6` AND 26 WORDS FROM LINKED KCORE.  SLEEP, EVENT, MULTIPROCESS,
REALTIME, RT-REVOKE, JOB-CONTROL, AND EXEC-REPLACEMENT REGRESSIONS PASS.

THE PREVIOUS `DAIMOS-SCHEDULER-MULTIPROC` CONTEXT-CORRUPTION DEFECT IS CLOSED.
THE PI-SAFE `PROC_WAKEUP_EVENT` PATH CALLED `PROC_RUNQ_ADD`, WHICH USES AC0,
AC5 AND AC6 AS SCRATCH, WITHOUT PRESERVING THEM.  STORAGE COMPLETION COULD
THEREFORE CORRUPT AN INTERRUPTED USER CONTEXT.  THE WAKEUP BOUNDARY NOW SAVES
AND RESTORES THOSE ACS.  THE TARGET REGRESSION PASSES; NICE/ROUND-ROBIN POLICY
ORDERING IS CHECKED DETERMINISTICALLY BY MM-V1 RATHER THAN BY HOST-TIMED
COMPLETION ORDER.

THE FINAL 32K/MULTITTY ACCEPTANCE REMAINS A SEPARATE PRE-USERLAND RELEASE GATE.
