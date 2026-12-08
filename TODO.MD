## Verification policy (2026-12-04)

Physical PDP-6/PDP-10 hardware is unavailable. Physical-hardware
verification, testing, timing measurement and calibration are not
project acceptance steps for any processor. Use documentation,
emulator/device models, independent software oracles and focused
regressions. Historical references to physical hardware tests are
superseded as requirements; they remain evidence limitations, not
open tasks. Real guest/device-model execution and injected error
coverage remain required where specified, not physical equipment.

## v1974 K17 functional closure

K17 basic native 64K KA10 ONESEG 0.9 scope CLOSED.
All four usable root/terminal profiles, direct Type270
and both RM10-backed swap workloads, representative
critical RM10 loss, active DCS/PI2 hardware overlap and
actual swapped-reader wake, native process/preemption/
protection/fault cleanup and matched PDP6 regressions
PASS. See KERNEL/KA10-V1974.MD. Full KA10 architecture
and hardware qualification remain separate. RAW/mode3 OFF;
K10-K16 optional, subject to net RAM benefit.

## Scope of current documentation work

Historical P0-A/P0-B/P1-C/P1-D, K01-K09 and scoped K17
implementation checklists are superseded by their documented closures.
Remaining alternate-root/profile tests, storage and clock follow-ups,
optional mode3, full KA10, TSFS and RAM work are owned by DAIMOS
TODO.MD, kcore-todo.md and DSHTODO.MD, not duplicate dated tasks here.
Refer to KERNEL/KCORE-K01-K04-CLOSURE-V1803.MD,
KERNEL/KA10-V1974.MD, DAIMOS KCORE.MD and PROJECT-STATE.MD for evidence.

## 2026-10-27 DAIMOS v512 documentation synchronization

V521 GRANULARITY AUDIT (2026-10-27): The general DAIMOS MM allocator
already supports exact word counts and one-word alignment. The PDP-6 APR
process VM still requires 02000-octal (1024 decimal) word mapping
alignment. The P0 objective is to find and remove avoidable rounding in
software-managed allocations, never to claim unsupported 512-word APR
process mappings. Source-audit evidence is recorded in DAIMOS
`design/mm-granularity-audit-20261027-v521.md`; update implementation
claims in `KERNEL/MEMORY-MANAGEMENT.MD` only after native tests pass.

DECISION 5 (REPLACED 2026-11-09 v1375): opt-in compression of **disk
swap records** is cancelled. Existing raw process swapping remains
unchanged. The replacement is **swapless-only** PURE executable-text
dropping and, independently, opt-in compression of **mutable process
memory in RAM**, with explicit admission and no net RAM penalty. Both
are currently unimplemented and require native scheduler/VM/rollback
acceptance before final KCORE optimization. The PDP-6 APR cannot map
text and data independently: reconstruct one complete physical
process extent before running. See `KERNEL/SWAPLESS-MEMORY.MD`.

DECISION 4 (2026-10-27): production privileged, strictly non-writing
MEMFS XIP EXEC/RUN and native lifecycle validation are required before
the final KCORE optimization and the DAIMOS 0.9 release. Current isolated
pin/admission/VM tests are not production process launch acceptance.

DECISION 3 (2026-10-27): finish remaining BSTORE shared backing,
BCACHE and LOGSTORE migration before the final KCORE optimization and
DAIMOS 0.9 release. Document tested implementation changes in
KERNEL/BSTORE.MD and related filesystem/device documents; distinguish
accepted AUXST1/BACKSTORE support from genuinely unfinished work.

DECISION 2 (revised 2026-11-09): The target is one TSFS format and resident
read engine for optional non-root single-member RW and multi-member RO tape
volumes. A TSFS root is ALWAYS RO. The minimal `ROOT=tape TAPE_AUX=none
TAPE_TMPFS=0` profile has no swap, BACKSTORE, LOGSTORE or temporary RAM
filesystem at link time, even if unconfigured devices are detected. An
explicit build-time `TAPE_AUX=drum|disk` configuration permits auxiliary
backing; detecting hardware alone never activates it. Neither
the old TSFS/DTFS media formats nor foreign OS personalities need to remain
readable. Use D6codec for immutable compressed file payloads, with RW payloads
normally stored uncompressed. Tape-mechanical latency and permanent RAM/code
consumption are both acceptance criteria, with the 32K-word tape root's memory
budget a hard constraint. The sharded-metadata proposal is historical input,
not an independently mandated format. Keep the implementation in removable
filesystem MRES and host image tools; preserve generic KCORE/VFS interfaces
where possible. See `KERNEL/DECTAPE.MD` for open format/durability decisions.
This remains scheduled after the final KCORE optimization. This is a
schedule decision only, not evidence that the unified format is implemented.

P0 UPDATE (2026-10-27): memory allocation granularity reduction to
512 decimal words is a pre-final-KCORE prerequisite, not post-release
research. Document the exact octal/decimal unit conventions and the
PDP-6 APR 1024-word hardware process-map alignment separately from
software MM allocation granularity. Update MEMORY-MANAGEMENT.MD with
measured, tested behavior after implementation; do not claim native
512-word PDP-6 protected process mappings without hardware evidence.

DAIMOS/TODO.MD now owns the consolidated pre-final-KCORE functional freeze
inventory. This document tracks only design/current-state documentation,
not a second implementation queue. Keep clock/DATE/SETTIME, explicit
MKSWAP/AUXSTORE, mixed-device/BLOCKSET inventories, swapped MonitorFS
process metadata and scheduler acceptance synchronized when implemented.
Keep the accepted D6 codec, restricted MEMFS XIP and swapless PURE
contracts distinct from the remaining unified TSFS, BSTORE and release
qualification work. Accepted v508-v511
32K AUXST1 results supersede earlier provisional failures; avoid a new raw
AUXSTORE D6FS superblock requirement. Post-0.9 overlays and runtime module
movement remain deferred. Update subject documents only after tested changes.


DATE: 2026-09-30

THIS FILE TRACKS OPEN DOCUMENTATION WORK ONLY.  IMPLEMENTATION PRIORITY IS
DEFINED BY DAIMOS/PROJECT-STATE.MD AND DAIMOS/TODO.MD.  COMPLETED DOCUMENTATION
WORK BELONGS IN THE SUBJECT DOCUMENT OR GIT HISTORY, NOT IN THIS TODO LIST.

## 1. CURRENT CONSISTENCY RULES

- KEEP THE 32K-WORD PDP-6 MINIMUM TARGET EXPLICIT WHERE MACHINE ASSUMPTIONS
  MATTER.
- RECORD KCC/DAS AS THE NORMAL DAIMOS COMPILER/ASSEMBLER PATH.  GCC IS A
  COMPARISON AND PORTING TOOL, NOT THE DAIMOS ACCEPTANCE COMPILER.
- KEEP INIT -> LOGIN -> CONFIGURED SHELL AS THE NORMAL MULTIUSER BOOT MODEL.
- KEEP /MONITOR/PROCESSES, /MONITOR/DOMAINS, /MONITOR/DEVICES, THE PROCESS-ONLY
  /PROC ALIAS, AND THE I/O-ONLY /DEV VIEW IN LOCKSTEP WITH THE IMPLEMENTATION.
  DO NOT REINTRODUCE /DOMAIN OR /DEVICE ROOT TREES.
- MIGRATE NEW AUXILIARY STORAGE TO THE BSTORE/AUXSTORE DESIGN IN
  KERNEL/BSTORE.MD: ONE BACKSTORE BITMAP FOR PROCESS SWAP + MEMFS, ONE GENERIC
  CLEAN TWO-BLOCK BCACHE L1 FOR D6FS + DTFS/TSFS, OPTIONAL DIRECT-MAPPED
  CACHESTORE L2 FOR SLOW MEDIA, AND A FIXED LOGSTORE REGION.  KEEP BLOCKSET
  PHYSICAL MAPPING AND DEVICE SCHEDULING SEPARATE.  RETAIN OLD D6FS-OWNED
  SWAP/LOGSTORE RESERVATIONS ONLY AS MIGRATION COMPATIBILITY.
- KEEP THE APR 60 HZ LINE CLOCK AS MONOTONIC TIME AND THE PHIL PETIT PCLK AT
  DEVICE 0730 AS THE STANDARD WALL-CLOCK SOURCE.  SERIAL RTC/RTCD IS NOT A
  CURRENT DAIMOS PATH.
- KEEP RECOVERY/SINGLE-USER IMPLEMENTATION POST-0.9 AND BASED ON NORMAL
  MAINTENANCE TOOLS/BOOTABLE RECOVERY MEDIA, NOT AN INITFS ROOT.

## 2. BOOT/TESTKIT STATUS DOCUMENTATION

KEEP THE FOLLOWING ACCEPTANCE AND STORAGE STATUS ACCURATE AS TESTS CHANGE:

- BOOT-SOURCE/ROOT-CLASS MATRIX, AUTO ROOT PRIORITY, AND LOGIN/LOGOUT/RESPAWN
  TESTS ARE LANDED; DO NOT CONFUSE TEST EXISTENCE WITH A FRESH GREEN RUN.
- THE 2026-09-30 SERIAL RUN TIMED OUT IN AUTO-ROOT ALL-MEDIA AFTER EXPLICIT
  ROOT CASES; RETAIN THIS AS A DATED TEST RESULT, NOT CURRENT DSH STATUS.
- INIT OWNS SWAP/LOGSTORE AUTO/OFF AND OPTIONAL FSTAB MOUNT POLICY; KINIT
  RETAINS DEVICE DISCOVERY AND RESIDENT SERVICE PREPARATION.
- DEMAND-BACKED MEMFS IS IMPLEMENTED; KEEP ITS BACKSTORE/RECLAIM DESCRIPTION
  CONSISTENT WITH CURRENT SOURCE WHILE BSTORE MIGRATION PROCEEDS.

UPDATE BOOT, SELF-HOSTING, MEMORY, AND STATUS DOCUMENTATION WHEN THE
CORRESPONDING IMPLEMENTATION OR TEST RESULTS CHANGE.

## 3. STORAGE AND FILESYSTEM DOCUMENTATION

- KEEP KERNEL/D6FS.MD, KERNEL/BLOCKSET.MD, KERNEL/LOGSTORE.MD, KERNEL/DSK270.MD,
  AND KERNEL/DRM236.MD ALIGNED WITH THE IMPLEMENTED D6FS-OWNED RESERVATION,
  GENERIC BACKING, BLOCKSET, BADMAP, AND DEVICE-SCHEDULING CONTRACTS.
- KEEP KERNEL/BSTORE.MD AS THE TARGET DESIGN/IMPLEMENTATION PLAN UNTIL THE
  MIGRATION IS COMPLETE.  UPDATE D6FS/DTFS/MEMORY/STATUS CURRENT-STATE TEXT IN
  THE SAME CHANGE AS EACH IMPLEMENTATION STAGE; DO NOT CLAIM THE TARGET STATE
  HAS LANDED BEFORE ITS TEST AND PERMANENT-SIZE GATES PASS.
- DOCUMENT A CRASH-SAFE ONLINE BAD-MEDIA REMAP/PUBLICATION PROTOCOL ONLY WHEN
  IT IS IMPLEMENTED.  UNTIL THEN, NEW MEDIA DEFECTS REMAIN MAINTENANCE EVENTS
  AFTER ERROR REPORTING.
- KEEP CURRENT SOURCE STATUS DISTINCT FROM THE UNIFIED TSFS TARGET IN
  `KERNEL/DECTAPE.MD`: THE CURRENT RESIDENT TSFS STILL USES D6LZ36 AND THE
  CURRENT DTFS/TSFS FORMATS ARE DIFFERENT. NEW DESIGN AND MEDIA MUST USE THE
  GROUPED D6CODEC, WITH NO SECOND TAPE-SPECIFIC DECODER OR FOREIGN PERSONALITY.
- PROTOTYPE PACKED ONE-BLOCK METADATA PAGES, SIMPLE RW EXTENTS, SPARSE
  REPLICATION FOR RO MEDIA, AND OFFLINE LOCALITY OPTIMIZATION. PROVE REAL
  PARALLEL TRANSPORT MOTION BEFORE ADDING RESIDENT PREPOSITIONING COMPLEXITY;
  SERIALIZE TYPE-136 TRANSFERS AND REUSE THE SHARED BLOCK WORKSPACE.
- CLOSE THE RW CRASH-DURABILITY, MTIME, PERMISSION-CLASS AND PERMANENT-RAM
  LIMIT DECISIONS BEFORE LOCKING THE FORMAT. NEW SOURCE AND TEST NAMES SHOULD
  BE UNVERSIONED; UPDATE ABI REFERENCES TOGETHER WHEN THE CODE CUTOVER LANDS.
- MAKE TSFS ROOT UNCONDITIONALLY RO. SUPPORT EXPLICIT BUILD-TIME
  `TAPE_AUX=none|drum|disk` AND `TAPE_TMPFS=0|1` SELECTION. THE 32K-64K
  `ROOT=tape TAPE_AUX=none TAPE_TMPFS=0` PROFILE EXCLUDES SWAP, BACKSTORE,
  LOGSTORE, AUXSTORE AND MEMFS/TMPFS MODULES AND ASSOCIATED STATE/INIT FROM
  THE LINK. DO NOT AUTO-ENABLE SERVICES FROM DISCOVERED DISK/DRUM DEVICES;
  IF CONFIGURED BACKING IS MISSING, FAIL EXPLICITLY. A SECONDARY SINGLE-TAPE
  RW TSFS MOUNT MUST NOT IMPLICITLY ACTIVATE ANY AUXILIARY SERVICE.
- KEEP TRUE DSK270 MULTI-SECTOR STREAMING, TSFS PARITY/STRIPING, AND TRACE-
  DRIVEN PLACEMENT CLEARLY MARKED DEFERRED UNTIL MEASUREMENTS JUSTIFY THEM.
- KEEP BOOT/RESCUE.MD ON CURRENT DAS/DXR, MKDSK, MKD6FS, AND DEVICE-SPECIFIC
  STAGE1 ARTIFACTS; DO NOT RESTORE REMOVED PYTHON IMAGE-BUILDER WORKFLOWS.

## 4. MEMORY, MODULE, AND OVERLAY DOCUMENTATION

- KEEP KERNEL/MEMORY-MANAGEMENT.MD EXPLICIT THAT CURRENT COMPACTION DIRECTLY
  SLIDES PROCESS EXTENTS AND DOES NOT YET INTEGRATE RUNTIME MODULE MOVEMENT.
- GENERAL USERSPACE OVERLAY/SHARED-TEXT ACCEPTANCE REMAINS SEPARATE FROM
  THE MEASURED DAS AND DSH OVERLAY IMPLEMENTATIONS.
- KEEP LOADABLE/UNLOADABLE/RELOCATABLE RUNTIME MODULE INTEGRATION AFTER THE
  OVERLAY DECISION.  DO NOT DOCUMENT THE EXISTING RELOCATION REFERENCE CODE AS
  AN ACTIVE RESIDENT MODULE LIFECYCLE.
- KEEP A LATER MACHINE-SPECIFIC HARDWARE-PAGER BACKEND SEPARATE FROM THE PDP-6
  CONTIGUOUS-EXTENT VM BACKEND.

## 5. USERSPACE AND TOOLCHAIN DOCUMENTATION


- KEEP KERNEL/TTY.MD ALIGNED WITH THE IMPLEMENTED CANONICAL/ECHO/SIGNAL MODE;
  DO NOT EXPAND IT INTO FULL TERMIOS WITHOUT A REAL PORT REQUIREMENT.
- KEEP CLOCK/D6FS/VFS STAT/TOUCH/DATE/MAKE DOCUMENTATION ALIGNED WITH THE
  TIME36/MTIME CONTRACT.
- KEEP GCC PORTING/CLEANUP DOCUMENTS AS TOOLCHAIN REFERENCE ONLY.  KCC/DAS
  CORRECTNESS DEFECTS DISCOVERED DURING DAIMOS WORK TAKE PRIORITY.
- KEEP DAIMOS HOST/NATIVE TOOL DOCUMENTATION ALIGNED WITH DOBJ1/DARC1/DXR, P10FOLD,
  P10SUPER, MKTSFS/TSFSCHECK, AND CURRENT MEDIA-BUILDER BEHAVIOR.

## 6. TEST/DOCUMENTATION MAINTENANCE

- ADD OR UPDATE DURABLE DESIGN DOCUMENTATION WHEN AN IMPLEMENTED ABI OR FORMAT
  CHANGES.  DO NOT ADD TRANSIENT HANDOFF DOCUMENTS TO PDP10-DOC.
- REMOVE ORPHANED DOCUMENTS WHOSE REFERENCED SOURCE, TOOL, AND BUILD TARGET NO
  LONGER EXIST; GIT HISTORY IS THE ARCHIVE FOR SUPERSEDED WORKFLOWS.
