## 2026-12-14: Canonical simulator source names

The static-build path probe, its make target and shell variables, the
atomic installation temporary filename, the card tokenizer and the
optional Type 551 partial-write diagnostic use unversioned source names.
The diagnostic build switch is `PDP6_DTC_PARTIAL_WRITE`; normal builds
omit it. The existing diagnostic log marker is retained for historical
pinned test consumers until their coordinated migration. Hardware model,
media-format and upstream compiler-toolset identities are unchanged.
Private dynamic PDP-6 and KA10 builds, register checks, launch/exit and
both PDP-6 PC regressions pass. Current testkit targets are
`test-simh-pdp6-go-pc` and `test-daimos-simh-console-pc`. The opt-in diagnostic translation unit
compiles with warnings fatal. The static make path probe returns the
same values before and after the rename; no complete static link or
physical partial-write guest regression was run. Installed binaries
are unchanged. Evidence: HOME/tmp/simh-naming.Gs8D6o.

## 2026-12-12: CONSOLIDATED INSTALLED SIMH

The installed PDP-6, KA10, KI10, KL10 and KS10 binaries under
`$PDP10_PREFIX/bin` now identify commit `65e27fdb5b8e1d0d3bc6bd795e0361f6f41b3ef8`.
This includes the Type 166 arithmetic/shift corrections through 7211d5a,
DCS receive/transmit completion latches and disconnected-line readiness,
and the CTY PIA-zero interrupt clear. The local master fast-forward
includes all fetched branches; no unique uncommitted source was found.
All five register sanity checks and launch/exit smoke tests pass. The
existing testkit CTY V352 and DCS TX V40 tests pass with their original
control and new candidate. The earlier V40 private-model installation
status below is historical. No claim of full OS or physical hardware
qualification follows from these emulator tests.

## 2026-12-07 V40: DCS TRANSMIT READINESS CONSUMED BY DRIVER

The v79 DCSB CONI readiness bit is now consumed by the PDP-6
DAIMOS driver before DATAO. The paired model reports a valid
disconnected/unconfigured line as ready, preserving the existing
output-to-void behavior; connected lines require actual TMXR
capacity and transmit timing. The old driver recorded 1154 stalls
and truncated HELP DAS despite passing substring probes. Matched
private KCC/GCC guest runs reproduce all 1858 expected characters
with zero stalls/drops. Native disconnected/invalid/timeout and
PI-state tests pass. See KERNEL/DCS-TX-READY.MD.
This is a simulator contract, not physical Type 630 qualification.
The private model has not been installed.

## 2026-12-04 V49: TYPE 166 IDIV MINIMUM DIVIDEND

SIMH PDP-6 now matches the tested AAP IDIV minimum-dividend setup,
including the existing AAP MIN/-1 overflow policy. The latter is not
physically verified. All four IDIV destination forms pass the dedicated
75-case test on both backends. KA10 controls are unchanged. Corrected
PDP-6 SIMH is installed; no full compiler sweep. See
PDP6-IDIV.MD for evidence and rollback information.

## 2026-11-03 V1070: DCS TRANSMIT READINESS AND GO/PC HISTORY

THE SIMH `PDP6-DCS-TRANSMIT-READY-V79-20261021` CHANGE HAS BEEN
INTEGRATED INTO `SIMS/MASTER`. DCSB CONI NOW ADVERTISES BIT 6 AS
TRANSMIT QUEUE READINESS AFTER CHECKING TMXR QUEUE CAPACITY AND
TRANSMIT TIMING. THE SCANNER LINE NUMBER REMAINS IN BITS 0..5.
THE SIMH PDP-6 BUILD PASSED WITH WARNINGS FATAL; THE BUILT EMULATOR
PASSED THE GO/PC AND INTERACTIVE CONSOLE/BREAKPOINT/STEP REGRESSIONS.
A LIVE CONNECTED DCS TRANSMIT-QUEUE SATURATION TEST WAS NOT RUN.

THE OLDER V155 SIMH HISTOGRAM BRANCH HAD ALREADY BEEN SUPERSEDED:
CURRENT CPU REGISTERS HAVE THE REAL KX10_PC FIRST, WITH OPCOUNT
AFTER IT. ITS ORIGINAL HISTORY IS NOW REACHABLE FROM `MASTER`, BUT
ITS OBSOLETE VARIABLE NAME WAS NOT RESTORED. BOTH STANDALONE
DEVELOPMENT BRANCH LABELS WERE RETIRED.

# PDP-6 SIMH HARDWARE INTEGRATION NOTES

## HISTORICAL GO/RUN PROGRAM-COUNTER REGRESSION (V155)

The independent October 21 SIMH interactive-console PC regression
was restored to testkit main in v1048. It verifies that reading a
second console command cannot overwrite the guest PC, then checks
the breakpoint/step PC sequence on a minimal PDP-6 program. The
restored `test-daimos-simh-console-pc-v1048` and the existing v155
GO-PC test both pass with the installed emulator. This is standalone
simulator validation, not a new DAIMOS boot or 32K test. The original
historical v115 branch still has a dirty worktree with untracked DTFS
diagnostics; that local worktree has not been deleted.

The CPU `PC` register must be first in the SIMH register table for
`GO ADDRESS` and `RUN ADDRESS` to select the intended address.  Placing
the instruction-histogram `OPCOUNT` entries before `PC` caused these
commands to write a histogram entry instead.  The historical v155
minimal HALT-at-001000 test isolated this simulator-command failure
from guest-code failures. The later Type-551 regression also records
restoring `PC` ordering. During the 2026-11-03 v1024 consolidation,
`daimos-testkit` restored `test-simh-pdp6-go-pc-v155` and executed it
against the installed PDP-6 SIMH: PASS (HALT at 001000, `PC` reads
001000). This is a standalone simulator command regression, not a
new DAIMOS system boot, emulator rebuild, or 32K acceptance test.

DATE: 2026-09-18
STATUS: CURRENT VERIFIED HARDWARE CONTRACT AND DEFERRED ITEMS

THE DEVICE-0420 WCNSLS/COLOR-SCOPE USERSPACE CONTRACT IS DOCUMENTED IN
`HARDWARE/WCNSLS.MD`.  WCNSLS IS A PRIVILEGED RAW WORD-I/O DEVICE, NOT A TTY;
APPLICATIONS OWN COLOR-SCOPE REFRESH AND SIMH NEEDS NO RETAINED FRAME SERVICE.

## 1. PHIL PETIT PCLK

THE SIMH TREE CONTAINS AN IMPLEMENTATION OF THE STANFORD A.I. LAB PHIL PETIT
CALENDAR CLOCK IN `PDP10/KA10_PCLK.C`.  THE SOURCE ITSELF RECORDS THAT THE
ORIGINAL DEVICE WAS INSTALLED ON THE PDP-6 I/O BUS AT SAIL IN 1967.

THE IMPLEMENTATION WAS PREVIOUSLY WIRED ONLY INTO THE KA/WAITS CONFIGURATION
AND ITS CALENDAR DATE WAS FIXED TO 1974-07-26.  PDP-6 DAIMOS REQUIRES PCLK AS
STANDARD HARDWARE.

THE PDP-6 SIMULATOR CONTRACT IS NOW:

- COMPILE/LINK THE EXISTING PCLK SOURCE INTO PDP-6;
- EXPOSE DEVICE 0730;
- ENABLE IT BY DEFAULT FOR PDP-6;
- DEFAULT TO `REALTIME`, WHICH REPORTS HOST UTC DATE/TIME;
- HAVE DAIMOS GENERATED SIMH CONFIGURATIONS EXPLICITLY `SET PCLK ENABLED` AND
  SELECT `SIMH_PCLK_MODE` (`REALTIME` BY DEFAULT), RATHER THAN RELYING ON THE
  SIMULATOR DEFAULT;
- RETAIN `HISTORICAL` FOR THE OLD WAITS RE-ENACTMENT;
- PRESERVE THE HISTORICAL PETIT REGISTER ENCODING;
- DO NOT ENABLE THE COMMENTED PCLK INTERRUPT PATH FOR DAIMOS.

THE TWO-DIGIT YEAR IS DIGIT-ENCODED.  FOR EXAMPLE, YEAR 74 USES NIBBLES 7 AND
4.  DAIMOS DEFINES THE 2026..2125 CENTURY INTERPRETATION; SIMH DOES NOT.

## 2. PDP-6 LINE PRINTER

`KX10_LP.C` WAS ALREADY PART OF THE PDP-6 SOURCE LIST, BUT `NUM_DEVS_LP` WAS
DEFINED ONLY WHEN NEITHER PDP6 NOR KS WAS SELECTED.  THE RESULT WAS AN
IMPLEMENTED/COMPILED LINE-PRINTER SOURCE THAT WAS NOT EXPOSED AS A PDP-6
DEVICE.

PDP-6 SHALL DEFINE ONE LPT DEVICE.  THE EXISTING IMPLEMENTATION PROVIDES THE
NEEDED PDP-6-STYLE DEVICE AT I/O DEVICE 0124 AND DOES NOT REQUIRE A SEPARATE
DAIMOS-SPECIFIC SIMULATOR IMPLEMENTATION.

DAIMOS NOW HAS A POLLED MRES DRIVER FOR THIS DEVICE.  THE GENERATED SIMH
CONFIGURATION ENABLES LPT AND ATTACHES IT TO `media/lpt.out`; THE I/O STREAM IS
EXPOSED AS `/DEV/LPT0` AND ITS STATE UNDER `/MONITOR/DEVICES/LPT0`.  RAW
WRITECHAR SENDS ONE SEVEN-BIT CHARACTER.  WORD OUTPUT accepts one complete
S6REC TEXT record and exploits the LP10 DATAO format by packing up to five
seven-bit characters per hardware transfer, reducing waits by up to 5x.  The
MRES is installed only when LPT probes successfully; systems without a printer
pay only the fixed patched service stub.  Physical-output validation produces
the expected S6REC text plus CR/LF in the SIMH printer file.

## 3. TYPE 516 MTC SELECT STATUS BIT

THE SIMULATOR PREVIOUSLY NAMED MTC/MTS CONO BIT 0000002 `ENB_JNU`, DERIVED AN
`IRQ_JNU` STATUS MASK FROM IT, AND CARRIED A DISABLED SPECULATIVE INTERRUPT
BRANCH.

HISTORICAL PDP-6 TS SOFTWARE RESOLVES THE AMBIGUITY: BIT 0000002 IS `SEL`, THE
OPERATION THAT SELECTS THE UNIT NAMED IN THE COMMAND BUFFER SO ITS STATUS CAN
BE OBSERVED.  SOFTWARE ISSUES THE SELECT AND THEN TESTS THE SAME STATUS BIT; IT
IS NOT AN INTERRUPT-ENABLE OPERATION.

THE SIMULATOR THEREFORE SHALL:

- MODEL BIT 0000002 AS SELECT-UNIT STATUS CONTROL;
- NOT COPY IT INTO THE INTERRUPT-ENABLE STATUS MASK;
- NOT ENABLE A JNU INTERRUPT PATH;
- RESET THE SELECTED UNIT TO UNIT 0, NOT TO A VALUE COMPOSED FROM TAPE-STATUS
  FLAG CONSTANTS.

THIS IS A CORRECTNESS FIX, NOT AN OPTIONAL DAIMOS QUIRK.

## 4. MULTI-WINDOW VIDEO EVENT HANDLING

DAIMOS `MAKE BOOT` ENABLES THE PDP-6 DISPLAY AND SPACEWAR CONSOLE DEVICES AT
THE SAME TIME, SO SIMH MAY HAVE MORE THAN ONE SDL VIDEO WINDOW ACTIVE.  THE
SIMH VIDEO THREAD MUST CORRECTLY REPROCESS A COALESCED `EVENT_REDRAW` THAT
BELONGS TO A DIFFERENT WINDOW.  THE PREVIOUS EVENT LOOP LEFT THAT SECOND
REDRAW AS USER EVENT CODE 1 AND THEN FELL THROUGH TO:

    VID_THREAD(): UNEXPECTED USER EVENT CODE: 1

IN DIRECT GUI BOOTS THIS ALSO INTERFERED WITH THE CTY INTERACTIVE PATH AFTER
LOGIN.  THE FIX IS IN SIMH `SIM_VIDEO.C`: WHEN REDRAW COALESCING DEQUEUES A
REDRAW FOR ANOTHER WINDOW, LOOP BACK AND PROCESS IT AS A FRESH REDRAW INSTEAD
OF TREATING IT AS AN UNKNOWN EVENT.

THE ACCEPTANCE CONTRACT IS A GUI-ENABLED FULL BOOT WITH DPY PROBING, LIVE
USERSPACE, AND NO UNEXPECTED VIDEO USER-EVENT DIAGNOSTIC. WHEN `DPY_LOGIN=1`,
TTY0 KEEPS CTY KEYBOARD INPUT BUT ROUTES LOGIN/DSH OUTPUT TO THE TYPE 340, SO
CTY MUST NOT BE USED AS THE OUTPUT ORACLE FOR THAT SESSION. DCS0 AND GE0 LOGIN
ACCEPTANCE REMAINS REQUIRED IN PARALLEL.

## 5. TYPE 340 REFRESH AND INTERRUPT POLICY

THE TYPE 340 ON THE PDP-6 USES THE TYPE 344 CPU-FED INTERFACE, NOT THE TYPE
347 MEMORY/SUBROUTINE OPTION.  THE DISPLAY THEREFORE CANNOT LOOP OVER A
DISPLAY LIST BY ITSELF: EACH 36-BIT WORD IS SUPPLIED BY THE CPU AND COMPLETION
OF THAT WORD IS REPORTED THROUGH DONE.

THE PDP-6 SIMULATOR NOW TIMES TYPE-340 DATA COMPLETION FROM THE DISPLAY
INSTRUCTIONS ACTUALLY EXECUTED IN EACH 36-BIT DATAO WORD INSTEAD OF USING THE
FORMER FIXED APPROXIMATELY 100-US DELAY PER PDP WORD.  FOR THE MODES USED BY
DAIMOS PICTURE PROGRAMS THE MODEL USES THE DOCUMENTED TYPE-340 VALUES:

- 3 US INFORMATION TRANSFER;
- 1.5 US PER VECTOR/INCREMENT POINT;
- FOUR INCREMENTAL SUBSTEPS THEREFORE TAKE 9 US INCLUDING TRANSFER;
- POINT MODE RETAINS ITS DOCUMENTED RANDOM-POSITION COST.

THE TYPE-340 CORE EXPOSES THE INSTRUCTION TIME IN HALF-MICROSECOND UNITS SO
THE 1.5-US POINT COST CAN BE ACCUMULATED EXACTLY ACROSS BOTH 18-BIT HALVES OF
ONE PDP-10 DATA WORD.  TYPE-344 DONE IS SCHEDULED ONCE, AFTER BOTH HALVES HAVE
EXECUTED.  THE GENERIC TYPE-340 RFD CALLBACK NO LONGER ARMS A SECOND,
DUPLICATE COMPLETION DELAY FOR THIS INTERFACE.

DISPLAY AGING/POLLING REMAINS ON A COARSER SERVICE CADENCE.  MODES WHOSE
TIMING HAS NOT YET BEEN MODELED ARE LEFT CONSERVATIVE RATHER THAN ASSIGNED
SPECULATIVE FAST TIMINGS.

DAIMOS RETAINS THE FIVE-WORD GENERATED BOOT BANNER IN THE OPTIONAL DPY MRES
AND REPLAYS IT AT 30 HZ.  THE START OF EACH FRAME REINITIALIZES THE TYPE 340
STATE AND PRESERVES THE DATA PIA, SO THE GENERATED LIST ALWAYS BEGINS FROM THE
SAME MODE/BEAM STATE.  THE FIRST WORD IS STARTED BY THE CLOCK WRAPPER; THE
REMAINING WORDS ARE CHAINED FROM DONE INTERRUPTS WITHOUT POLLING.

INTERRUPT POLICY IS:

- APR LINE CLOCK AND SOFTWARE SCHEDULER KICKS REMAIN ON PI6;
- TYPE-340 DATA/DONE USES PI7, THE LOWEST PDP-6 PRIORITY;
- DPY IS A PI7 PRE-HANDLER AND THEN REJOINS THE ORDINARY PI7 HANDLER SPAN, SO
  SLV AND OTHER PI7 USERS KEEP THEIR NORMAL TABLE DISPATCH;
- DPY DOES NOT CONSUME A NINTH ENTRY IN THE EIGHT-WORD RESIDENT PI HANDLER
  TABLE;
- WHEN DPY IS ABSENT, KINIT DOES NOT INSTALL THE DPY MRES, DOES NOT REPLACE
  THE CLOCK HANDLER, AND DOES NOT PATCH THE PI7 SPAN-LOAD WORD.  THE NO-DPY
  RUNTIME PATH IS THEREFORE IDENTICAL TO THE ORDINARY CLK/PI7 PATH WITH ZERO
  PERIODIC DISPLAY WORK.

THE 20-HZ EXPERIMENT WAS REJECTED: HEADLESS FRAMEBUFFER DUMPS WERE
PHASE-SENSITIVE AND COULD BE COMPLETELY DARK.  AT 30 HZ, INDEPENDENT KINIT
BREAKPOINT DUMPS CONSISTENTLY RETAINED THE SAME 147 LIT PIXELS AND THE SAME
BANNER BOUNDING BOX, WHILE HALVING THE REFRESH RATE RELATIVE TO 60 HZ.

THE GUI BOOT ACCEPTANCE MUST STILL REACH `DPY OK` AND THE DCS0/GE0 LOGIN
PATHS WITHOUT THE OLD MULTI-WINDOW VIDEO EVENT DIAGNOSTIC. WITH
`DPY_LOGIN=1`, TTY0 LOGIN/DSH OUTPUT IS EXPECTED ON THE TYPE 340, NOT CTY.

THE FIVE-WORD BANNER IS THE CURRENT BRINGUP/ACCEPTANCE IMPLEMENTATION, NOT THE
FINAL INTERACTIVE TERMINAL MODEL. THE TARGET DPY DESIGN USES RETAINED,
ASYNCHRONOUSLY REFRESHED TYPE-342 TEXT WITH 84-BY-46 STREAM-TERMINAL
SEMANTICS, NORMAL TEXT AT HARDWARE SCALE 2, SMALL/LARGE TEXT AT SCALES 1/4,
ALL EIGHT INTENSITIES, AND
SEPARATE ON-DEMAND GRAPHICS STORAGE. AN ABSENT OR BOOT-DISABLED DPY MUST
LEAVE ZERO DPY RESIDENT WORDS AFTER KINIT. SEE `HARDWARE/TYPE340.MD`.

## 6. PDP-6 APR FAULT DELIVERY

SIMH'S PDP-6 CPU MODEL DOES IMPLEMENT THE APR CONDITIONS NEEDED BY DAIMOS;
NO SIMULATOR EXTENSION IS REQUIRED FOR FAULT DELIVERY.  PDP-6 `CONI APR`
REPORTS NON-EXISTENT MEMORY (`0010000`), ILLEGAL/PROTECTED ADDRESS (`0020000`),
USER MODE (`0040000`), AND PUSHDOWN-LIST OVERFLOW (`0200000`).  THE
CORRESPONDING `CONO APR` CLEAR OPERATIONS ARE `0010000`, `0020000`, AND
`0400000` FOR NXM, PROTECTION, AND PDL OVERFLOW RESPECTIVELY.

DAIMOS QUALIFIES THESE CONDITIONS IN THE RESIDENT PI6 CLK/APR SERVICE BEFORE
THE ORDINARY 60-HZ CLOCK OR SOFTWARE-SCHEDULER-KICK PATHS.  USER-MODE APR
FAULTS ARE CLEARED, DISMISSED THROUGH THE NORMAL PDP-6 PI RETURN, AND THEN
TERMINATE THE OFFENDING PROCESS FROM AN EXECUTIVE TRAMPOLINE.  EXECUTIVE-MODE
APR FAULTS ARE FAIL-STOP KERNEL FAULTS.  OPTIONAL ARITHMETIC-OVERFLOW AND
PC-CHANGE APR INTERRUPTS REMAIN DISABLED.

DAIMOS-TESTKIT VALIDATES SIMH WITH A REAL USER RELOCATION/PROTECTION FAULT,
AN INJECTED NXM CONDITION, AND A REAL PDP-6 PUSH THAT OVERFLOWS THE PUSHDOWN
POINTER.  THE TESTS SPECIFICALLY GUARD AGAINST THE OLD FAILURE MODE WHERE THE
APR CONDITION REMAINED ASSERTED AND PI6 REENTERED INDEFINITELY.

## 7. DEFERRED HARDWARE WORK

THE FOLLOWING DISCOVERED PARTIAL IMPLEMENTATIONS ARE INTENTIONALLY DEFERRED:

- SLAVE AUXILIARY-PROCESSOR REVERSE INTERRUPT/COMMAND COMPLETION;
- PCLK INTERRUPT DELIVERY.

NEITHER IS NEEDED FOR EARLY USERSPACE OR DSH.  THEY SHOULD NOT DISPLACE CURRENT
PCLK, KCC-USERSPACE, OR DSH WORK.

## 7. TYPE-551 DECtape SELECTED-UNIT ISOLATION (2026-10-19, V34)

THE TYPE-551 CONTROLLER SELECTS ONE TRANSPORT AT A TIME FOR THE SHARED
TYPE-136 DATA CHANNEL.  OTHER TRANSPORTS MAY CONTINUE THEIR PHYSICAL MOTION,
INCLUDING CROSSING BLOCK MARKS OR ENTERING AN END ZONE.  ONLY THE SELECTED
TRANSPORT MAY UPDATE THE CONTROLLER'S SHARED STATUS (`DTSB`), TRANSFER DATA
THROUGH TYPE-136, OR ASSERT THE CONTROLLER PI REQUEST.

THE PREVIOUS `PDP6_DTC.C` MODEL EXECUTED THE EVENT SERVICE ROUTINE FOR EACH
MOVING DRIVE AGAINST THE SAME GLOBAL `DTSB`.  AN UNSELECTED DRIVE REACHING
END-OF-TAPE COULD SET `EOT`, AFTER WHICH THE SHARED ERROR/STOP HANDLING ALSO
STOPPED THE SELECTED DRIVE.  A DAIMOS READ THEN REMAINED ACTIVE AFTER ONLY
119 OF 128 WORDS, WITH NINE WORDS LEFT IN ITS TYPE-136 IOWD.

THE SIMH V34 CORRECTION (COMMIT `8361359`) TRACKS THE SELECTED UNIT ON TYPE-551
`CONO` AND RESETS IT ON GLOBAL DESELECT/RESET.  INACTIVE DRIVES RETAIN THE
MECHANICAL STATE MACHINE BUT OPERATE ON DISCARDED LOCAL STATUS, WITH DCT DATA
AND INTERRUPT OPERATIONS BLOCKED.  TYPE-551 `DTSA` NOW RETAINS THE UNIT-SELECT
BITS.  THE SIMULATOR EXPOSES READ-ONLY `DTC DTSB`, `DTC SELUNIT`, `DTC CMD`,
`DTC DSTATE`, AND `DCT STATUS` REGISTERS FOR REPRODUCIBLE DIAGNOSIS.

THE SAME COMMIT RESTORES SIMH'S REQUIRED FIRST-REGISTER `CPU PC` ORDERING;
HAVING `OPCOUNT` FIRST MADE `GO 020` START AT THE WRONG ADDRESS IN REBUILT
SIMULATORS.  THIS WAS AN INDEPENDENT BOOTSTRAP REGRESSION.

VERIFIED CONFIGURATIONS (256K; DIAGNOSTIC `DSH_IMAGE_LIMIT=037000`):

- AAP-LIKE SIMH WITH DTC/TSFS ROOT: INIT, ROOT LOGIN, DSH, EXTERNAL ECHO,
  AND EXTERNAL PWD ALL PASS; 2/2 COMMAND PROBES.
- FULL-DEVICE SIMH WITH A **FRESHLY GENERATED** DSK/D6FS ROOT: THE SAME
  STARTUP AND COMMAND PROBES PASS; 2/2 COMMAND PROBES.
- REUSED DISK MEDIA CAN STILL PRODUCE `?RT`; THIS IS A SEPARATE PERSISTENCE
  INVESTIGATION, NOT FIXED OR RULED OUT BY THE TYPE-551 CHANGE.
- AAP ITSELF WAS NOT MODIFIED OR RETESTED AS PART OF THIS SIMH FIX.  ITS
  EARLIER POST-DSH ECHO TIMEOUT IS NOT CLAIMED RESOLVED.

THE REPRODUCIBLE TESTKIT ENTRIES ARE
`tests/validation/daimos-simh-dtc-selected-v34.sh` AND
`tests/validation/daimos-simh-dtc-snapshot-v26.py` IN `daimos-testkit`.
SEE `archived historical report (V34)` FOR TRACE VALUES.

## 8. TYPE 166 ROUNDED FLOATING ADD/SUBTRACT (2026-10-21)

THE ORIGINAL DEC DRAWINGS `D-166-0-FDAS` (FLOATING ADD/SUBTRACT) AND
`FD-D-166-0-EMNF` (NORMALIZE RETURN) SHOW THAT THE PDP-6 PROCESSES
FLOATING FRACTIONS THROUGH PHYSICAL 36-BIT AR AND MQ REGISTERS, NOT A
MATHEMATICALLY EXACT EXTENDED-PRECISION INTERMEDIATE RESULT.

IN PARTICULAR, NORMALIZE RETURN MAY ROUND AT NRT5, SET NRF3 AT NRT5A,
AND REPEAT NRT0/NRT2 SHIFTS BEFORE NRT4 INSERTS THE FINAL EXPONENT.
MQ0 IS DISCARDED, NOT SHIFTED INTO MQ1, ON THE RIGHT-SHIFT PATH; MQ1
FLOWS INTO AR35 DURING A LEFT SHIFT. THESE ARE HARDWARE-DEFINED
BEHAVIORS AND MUST NOT BE APPROXIMATED WITH GENERAL PDP-10 FLOATING
POINT ROUNDING.

FOR THE EXACT OPERATION `-134217728.0F + 1.0F`, THE TYPE 166 PRODUCES
`0544000000003` (OCTAL), WHEREAS THE MATHEMATICAL ORACLE PRODUCES
`0544000000001`. INDEPENDENT RECONSTRUCTION OF THE DEC FDAS/EMNF
OPERATIONS AND THE AAP EMULATOR TRACE AGREE AT THE FAT ENTRY AND ALL
ELEVEN NRT CHECKPOINTS. AN EARLIER SIMH IMPLEMENTATION RETURNED THE
MATHEMATICAL VALUE. SIMH COMMIT `828459C` CORRECTS THE PDP6-ONLY
ROUNDED FADR/FSBR PATH WITHOUT CHANGING KA/KI/KL/KS CODE PATHS.

THE `PDP10-TESTKIT` INCLUDES A SEPARATE TYPE 166 HARDWARE CASE-9
REGRESSION, PASSING IN SIMH AND AAP WITH BOTH KCC OPTIMIZATION MODES.
NEGATIVE-HALFWAY, NATIVE-FLOAT/D-FORMAT, FLOAT LITERALS/FOLDING,
KPCODE2 FOUR-PHASE, AND INVENTORY TESTS ALSO PASS. THE ORIGINAL
24-CASE MATHEMATICAL REGRESSION RETAINS ITS ASSERTIONS AND IS MANUAL,
NOT A HARDWARE ACCEPTANCE ORACLE. FULL HARDWARE CHARACTERIZATION OF
THE OTHER 23 CASES IS STILL OPEN. LATER PDP-10 PROCESSORS MUST BE
VERIFIED INDEPENDENTLY.

## PDP-6 UUO relocation inhibit (2026-12-16)

The Type 166 EX ILL OP latch inhibits relocation for the UUO save
and vector fetch, without clearing the original USER flag before
the linkage instruction. SIMH previously relocated 040/041 for
001-037 in user mode with nonzero RLR. The PDP6-only page_lookup
now honors ill_op, and CPU reset clears both illegal-operation and
UUO synchronization latches. The write-only experiment was insufficient
because the vector fetch also needs relocation inhibition.

The corrected source build passes register sanity and 576/576 UUO
reference cases against AAP (93 failures before the fix), with a
preserved relocated-cell guard, plus 552/552 ordinary reference cases.
This is scoped qualification of the fixed JSR vector, not arbitrary
trap/PI semantics or full DAIMOS boot. Candidate not installed.
See TOOLCHAIN/P10PERF-PDP6-INSTRUCTION-REFERENCE.MD for evidence.

## Direct protection and NXM completion (2026-12-16)

The PDP6-specific memory implementation now preserves the faulting
PC after a protected operand read and completes NXM reads with zero
and NXM writes without a memory store, matching the Type 166 AAP
pulse path with memory disable off. Protected MOVEM retains the
already incremented PC. A transient read-protection abort is consumed
at instruction end and cleared for new instructions/reset. The
candidate passes 24 direct MOVE/MOVEM fault cases, 552 ordinary and
3456 UUO semantic replays plus register sanity. Instruction fetch,
indirection and compound fault cases still require targeted coverage.
The source candidate is not installed or fully system-qualified.

## Protected indirect address abort (2026-12-16)

A protected indirect pointer read previously returned to the old PC
without sampling the pending APR PI request. With the protected-read
PC inhibit this retried indefinitely. The PDP6 indirect failure path
now checks PI at the aborted EA boundary, using the existing interrupt
entry, as for a failed instruction fetch. Six isolated protected
indirect cases timed out before the correction; the corrected build
passes all 56 APR fault references plus 552 ordinary and 3456 UUO
replays and register sanity. The qualification includes core fetch,
single-indirect MOVE and AOS faults with memory disable off and PI6
fixed JSR, not arbitrary nested address chains or disabled PI.
Candidate not installed. See the P10PERF PDP6 instruction reference.

## Software PI posting while held (2026-12-16)

Type 166 suppresses requests for already held channels in PIR. SIMH
previously retained these bits on CONO PI (24/105 mismatches against
AAP). The PDP6-only CONO posting masks PIH. Candidate register sanity,
165 PI reference replays and 4064 earlier ordinary/UUO/fault replays
pass. The PI fixtures cover all channels, selected competition and
hold masks, disabled PI and JEN hold release with seeded state.
External requests, complete nested interrupt histories and full
system behavior remain open. Candidate not installed.

## Paper tape reader completion and EOF (2026-12-16)

PDP6 PTR previously set ready and requested PI before reading any
input. At EOF this produced a false completion and repeatedly
executed BLKI, corrupting the block pointer. The PDP6 service now
requires busy, attached input and a complete item before setting
ready; EOF does not generate an interrupt. CONO cancels any old
scheduled reader service before applying new bits. Other processor
models retain their prior path. Corrected candidate register sanity
and all 4565 current reference cases pass, including 42 BLKI PI
cases and previous byte DATAI/transfer cases. No installation.
Partial binary input resume and arbitrary transport phases are
not qualified by these tests.

## Binary reader continuation (2026-12-17)

The previous EOF fix prevented a false completion but discarded
partial input held in local variables. PDP6 PTR now retains the
shift register in CHL/CHR and accepted-character count in u6
until the input item is complete. A new CONO/reset or a DATAI
starting a fresh item clears the count. Detach cancels service;
a successful attach while busy schedules continuation without
resetting the partial item. Other processor paths are unchanged.
The old candidate failed the split-word transfer; the corrected
candidate passes 252 resumed binary PI BLKI cases and all 6753
prior semantic regressions, as well as register sanity. No install.
Partial-word cancellation, early DATAI and arbitrary physical
transport/error behavior are not qualified by these tests.

## Nonexistent-memory restart disable (2026-12-17)

PDP6 now exposes NXMSTOP, previously available only for KA/KI.
A new NXM access with restart disabled terminates the current
SIMH instruction path with Invalid access, without supplying a
fabricated zero read result or accepting PI. Read PC stays at
its instruction; failed MOVEM has the Type 166 advanced PC.
This models the architectural stop snapshot, not the live memory
request or the manual memory-continue pulse. All 28 fixed
PI-inactive NXM snapshots agree with AAP and register sanity
passes. Prior reference regressions all pass. The 56 normal
PI-inactive fault cases still differ in PIR; that separate
request-latch issue remains unresolved. No installation.

## PI request storage independent of PI enable (2026-12-17)

The preceding 56 PI-inactive APR PIR differences are resolved.
PDP6 APR requests are generated independently of PI enable;
PIR samples enabled external requests outside PI cycles and
excludes held levels. Global PI enable gates acceptance only.
A latched request persists after device signal withdrawal or
channel masking; successful even-vector data I/O acknowledges
it without a lasting hold. All 84 APR no-PI cases and 126 new
withdrawal/masking cases match AAP, as do the prior interrupt
regressions. Register sanity passes. This is architectural
boundary qualification, not arbitrary transport-phase timing.
No install or full system regression.

## Active-PI NXMSTOP qualification (2026-12-17)

80 additional stop snapshots match AAP with PI enabled, including
an existing higher-priority hold and lower pending software request,
and failures at the second/third indirect read. No new emulator
change was necessary. The saved PI state, PC, data and guard words
agree. These are architectural snapshots, not manual memory
continuation or arbitrary asynchronous arrival qualification.

## Consolidated candidate (2026-12-17)

Source b617d10 consolidates the preceding PDP6-specific UUO,
protection, NXM, PI and reader changes. Private Alpine build,
register sanity, all existing reference replay and focused
backend probes pass. The prior 96KW full DAIMOS media boot
privately and pass nine runtime probes including ROOT LOGIN
and orderly HALT; D6FS reports CLEAN (179196 blocks, 808 FCBs).
No manual memory-continue or physical timing qualification,
no live deployment. Evidence HOME/tmp/pdp6-consolidation.ciWVYVFF.
