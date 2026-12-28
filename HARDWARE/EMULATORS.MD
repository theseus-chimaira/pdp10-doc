# PDP-10 emulator installation and qualification

2026-12-12. All seven maintained software emulator repositories have
one primary branch, clean checkout and identical local/GitHub heads.
The selected sources are:

| Repository | Branch | Commit |
| --- | --- | --- |
| sims | master | 65e27fd |
| pdp6 (AAP) | master | 20bb6a1 |
| klh10 | master | 0525d33 |
| kx10 | master | b675f2f |
| pdp10-js | main | 779305f |
| pcjs | master | 8a410a6 |
| ts10 | master | cc145ca |

SIMH master contains the DCS completion/readiness and CTY PIA-zero
fixes. The superseded checkpoint branch is deleted locally and
remotely; the detached DCS change was byte-identical to master and
is no longer pending. PDP10-JS integrates the consolidated build
script and completed TODO cleanup; PCjs fast-forwards to the new
build script. Other primary branches already contain their latest
committed source. No unrelated upstream merge or emulator redesign.

## Installed artifacts

All seven build/install scripts and six native batch/performance
adapter outputs succeeded. Adapter source is daimos-tools 6689ef7.
Install the staged/tested binaries atomically under PDP10_PREFIX/bin:
39 executable artifacts verified (23 replaced, 16 byte-exact retained).
The five SIMH PDP-family binaries are exact to the earlier same-day
qualified installation. Native AAP rebuild is exact. The AAP batch
rebuild has identical .text and .rodata after normalizing the one
versioned assertion source path; retain the exact installed binary
SHA256 842fd51234c2d5ef7bd606ef90f2b7acb74fa149e7be489e1c5562d3160a1e9c
for historical GCC evidence. Its model identifiers are unchanged.
DAIMOS-owned dta2dtr remains unchanged.

PDP10-JS and PCjs installed snapshots use new versioned directories
and atomic share-directory links. All files match staged contents.
KLH10 KL/KS/KS-ITS interactive binaries, KS/KS-ITS batch and KL/KS
performance observers, TS10 interactive/KS batch, KX10 and associated
utilities are included. Prior binary and snapshot paths are retained.

## Acceptance

Existing cross-emulator p10run suite: 88 named checks pass, including
actual console, long BLT, arithmetic/flags, shifts, floating point,
ADJBP, counted execution, expected wrong-result/low-core/limit and
protocol controls. Existing KI10 shift oracle: 92163 actual XCT cases
pass. KLH10 direct ISA: local KL/KS, section positive/negative, 92
extended ISA assertions and physical word checks pass. KL/KS observer
regressions pass. CTY V352 and DCS V40 original controls and fixed
results pass. Five SIMH launch/register/exit checks and AAP launch/quit
pass. TS10 interactive quit passes; KX10 build/argument smoke only.
This does not qualify every CPU/OS or physical machine timing.

Evidence: pdp10-testkit manifest PDP10-EMULATOR-CONSOLIDATION-20261212-V2.json.
Previous binaries, snapshot link targets and detached DCS patch are
preserved at HOME/tmp/emulator-consolidation-20261212-v2.5WM8G3MZ/backup.
The fpdpga-v1 FPGA hardware reference, DAIMOS and compiler sources are
outside the consolidation scope.

## KA10 SIMH arithmetic shift correction (2026-12-14)

ASH left with count >=64 previously invoked undefined host shifts.
The installed KA10 returned 162737261500 octal for input 123456765432
shifted 69 decimal; the decoded instruction is 240040000105.
ASHC of the all-ones pair by 64 decimal incorrectly set overflow.
DEC KA10 Maintenance Manual DEC-10-HMAA-D section 4.4.1.2 describes
the repeated SCT3 shift pulse; DEC-10-HMBB-D ARF glossary identifies
AR0 XOR AR1 as the arithmetic-left-shift overflow condition.
The local schematic-derived fpdpga-v1 revision
1b5abfed2956bfe3989ffb25651e95f6d2350983, ka10/ka10.v ARF
1533-1555, confirms SCT3 gates this comparison on every ASH/ASHC
left iteration. Thus -1 shifted 36 places must set overflow
(the first inserted zero is discarded); the 71-bit pair analogue
is 71 places. This is source-derived, not physical hardware testing.

Reuse the bounded PDP6 ASH/ASHC arithmetic path for KA10 in
sims/PDP10/kx10_cpu.c; later CPUs are unchanged. Final private KA10
binary SHA256 ae74c6ec9a70e85f776cf1fe58e797b94692d50d8d1eb91f3f2c49fb54197fd2.
Independent iterative oracle: all 512 count encodings, eight
single-word and seven pair patterns (including noncanonical low
sign), clear and preset sticky overflow: 8192 ASH and 7168 ASHC
executions per backend, 46080 total PASS across PDP6 SIMH, PDP6 AAP
and private KA10 SIMH. Public DAS/runner objects byte-identical.
Prior 438 shift/rotate value cases PASS on the private final build.
New fixed regression pdp10-testkit/tests/semantic/p10-ash-boundaries.s
13 cases PASS on each of the same three backends, using p10run
--mode deposit --exec-mode step --expect fail_id=0.
Original installed KA10 negative controls fail as expected.
Production source byte-identical to tested candidate. No installed
binary change; no new verification framework or commit/push.
PCjs KA10 disagrees at -1 ASH +36 (overflow not set); its source
checks only discarded original magnitude bits. PCjs and later
SIMH CPU paths not changed. No claim for interrupt restart or
physical hardware measurement. Evidence HOME/tmp/
ka10-ash-qualification.CLWPZb, pdp10-asm-ka-shift.X8xdB7,
pdp10-asm-shifts.xBVpaL.


## PCjs and all SIMH arithmetic shift paths (2026-12-14)

PCjs KA10 previously omitted overflow on negative ASH counts >35
and negative ASHC counts >70 when the original magnitude was all
ones. Original installed negative controls fail at -1 ASH +36
and the all-ones pair ASHC +71. The two bounded condition changes
in pcjs/machines/dec/pdp10/modules/v2/cpuops.js match the
schematic-derived shift-loop evidence recorded above.
Private snapshot passes 8192 ASH and 7168 ASHC operations, 438
shift/rotate result cases, and the 13-case fixed regression.
Public DAS/runner objects match. Source SHA256:
0fce804455b2395b49ac37a7146869e90a3cd8c6ae90c72790070ae735161892.

Installed KI10, KL10 and KS10 SIMH each fail left ASH of 1 by
64 decimal and ASHC of the all-ones pair by 64; right-shift
fixtures pass. DECsystem-10/DECSYSTEM-20 Processor Reference
Manual, June 1982, AA-H391A-TK, pp. 2-11 and 2-41, specifies
arithmetic overflow and Trap 1 (KA10 lacks trapping). Consolidate
the already qualified bounded ASH/ASHC code across all SIMH
CPU models, preserve TRP1 (zero on early CPUs) and early APR
interrupt checks. Remove redundant unsafe host-shift paths.
The exact final candidate is in sims/PDP10/kx10_cpu.c.
Private KI10, KL10, KS10 builds and register sanity checks PASS;
all 15360 arithmetic operations per model, 438 prior shift/rotate
cases per model and 13 fixed boundary cases per model PASS.
Public DAS/runner objects match. The existing p10run harness
also verifies saved Trap 1 via JSP in three cases per later
model, preserved as tests/semantic/p10-ash-trap.s in pdp10-testkit.
Executive mode, paging disabled; interrupt/trap dispatch and
restart are not qualified by this fixture.
PDP6/KA10 CPU translation unit generated host assembly compares
byte-identically before/after consolidation with original
build flags; no fresh early full link required for this comparison.

Evidence HOME/tmp/pcjs-ash.DYKkoy and
simh-arithmetic-shifts.te6NrA. Private binaries SHA256:
KI10 6e59ca03165dde22f9f383c7f2508463478cb1df5715c954865d9c3b776df58b
KL10 85e16fefc703c169ce3b098d60b2c4e70e176605840114072059744a18bd36ed
KS10 ddff76beaff21a8f4210ab000ae1ee4df1701f2493ccf9620df3963ca28a8e60.
No new verification framework, installed binary/snapshot replacement,
commit or push. No physical hardware test. Other emulator cores
are outside this correction.

## TS10 build and source consolidation (2026-12-15)

TS10 source commit `323ce95ea21db2afb4b45d3f6a19d07bfc5d5a1e` owns its build and installation in
the root Makefile. From the repository root, use make build (or make
all), then make install with PDP10_PREFIX; DESTDIR staging is supported.
Builds are unprivileged, and installation defaults to direct execution;
explicit SUDO=sudo or SUDO=doas is available for a protected prefix.
The previous installation-only atomic binary replacement is retained.
An empty prefix and missing build products are refused. The existing
component build directories, host compiler flags and KS batch adapter
interface are preserved. No new CPU, instruction or device behavior.

Retired 13 paths, including both alternate new/ directories, the old
KL10 I/O implementation, duplicate VAX command stubs, redundant tape
declarations, orphan device Makefile, superseded root configurations
and build.sh. The earlier install-priv script had already been removed.
The exact originals remain in TS10 Git `cc145ca68fc6bd2822c7cf5880c45d4eaac6badb`.
The current configuration examples are under src/cfg; the KS10 example
no longer attaches a private absolute disk-image path. Unlinked unique
device work and the VAX register-count generator remain, as do the
PDP-11 and VAX production-build inputs. Tracked files 225 -> 213.

Private clean builds of old and new ts10/dump10 have byte-identical
.text, .rodata and .data. Direct and DESTDIR installation pass, with
exact built binary bytes; all/build/install/clean entry-point checks
and empty-prefix/missing-build refusal pass. Existing TS10 byte-swap
and configuration-file quit (no configured devices) pass. The separate
KS10 batch adapter builds. Using the current private p10run and the
original pure-assembly fixtures, KS10 SIMH/TS10 smoke images compare
exactly; CTY mailbox and wrong-word/STEP_LIMIT/LOW_CORE controls pass.
The full existing backend runner cannot initialize because the installed
compiler prefix lacks canonical GCC freestanding libp10c.a. The shared
install checker already fails on a differing daimos-testkit helper;
its TS10 entry now checks the root Makefile instead of build.sh.

A configured KS10 quit additionally exposed repeated socket Accept
errors; the same configuration and unchanged old build reproduce the
failure. This is not a new successful configured-system shutdown test.
No socket runtime fix or claim of full KS10/KL10/PDP11/VAX OS
qualification is made here. No live prefix installation. Evidence:
HOME/tmp/ts10-consolidation.cyZrxGFF.

## PDP-6 shared production sources

Initial consolidated AAP source: `6152fcba26d6011ad5caa031532a7b0608873491`.
The original emu and tools retain the canonical utility functions,
argument parser, PDP-6 common declarations, character generator and
panel element table. FE6, newemu and the standalone panel reference
these directly instead of maintaining seven redundant files. The
build dependencies follow the shared files. The CPU observer inputs
(emu/apr.c, mem.c, threading.c, headers and tools/pdp6common.c) are
byte-identical to the preceding source; existing GCC timing model
identities are unaffected. Distinct frontend disassembly and thread
cancellation code remain separate pending coordinated reconciliation.

On Alpine x86-64, all four original emulator and five tool executables
match the pre-change builds after stripping debug data and build ID.
The existing DTBOOT REL, listing and RIM artifacts match exactly.
Headless launch/quit, direct instruction reference, Type 166 memory
service and DECtape motion probes pass; read-only tape images remain
unchanged. The original SDL panel still reports the existing unused
DRAWGRID warning. This is not a new four-host build qualification.
The alternative FE6 (missing ZEROCORE/SERVE1), standalone panel (C
BOOL declaration under the default compiler dialect) and NEWEMU
(missing TTYTELNET.C) builds already fail before the consolidation.
Their affected preprocessed translation units match exactly and the
three changed NEWEMU units pass syntax checks. No alternative
frontend link or hardware operation is claimed. No installed binaries
changed. Evidence HOME/tmp/pdp6-source-consolidation.mUy4RgYR.

### Native deployment and SDL panel (2026-12-16)

The original consolidated source 6152fcb was installed and tested on
Charybdis and Basilisk. Android exposed a duplicate C99 typedef and
assembler diagnostics. Commits f389632, c628544 and 86235db correct
the declarations, fatal-error annotation, EOF handling, character
table indices and obsolete SDL1 grid code, and respect the SDL-provided
GNU feature macro. DTBOOT REL and listing output remain byte-identical
to the preceding build. No CPU execution rule changed; the batch
adapter source-bound model hash changes with its header/thread inputs.

The corrected source 86235db was built without compiler or linker
warnings and installed on Basilisk and Android. The native headless,
serial and network executables, batch adapter, as6, ld6, ptdump and
dtr2dta were published after staged tests. Both hosts pass the direct
instruction reference, memory service and DECtape motion probes,
DTBOOT assembly/link and five actual batch guest readback cases before
and after installation. The existing SIMS pdp6 and DAIMOS dta2dtr
remain unchanged. Prior binaries were backed up.

Basilisk additionally installs pdp6-aap-panel and its configuration
and artwork under /usr/local/share/pdp6-aap. The staged and installed
SDL panel start and quit successfully under Xvfb; physical display and
interactive switch operation are not qualified. The default headless
build remains independent of SDL.

The initial Kerberos build exposed the different OpenBSD pthread
naming API, 64-bit word-format mismatches and linker diagnostics.
Commit 5efbfda corrects these, bounds assembler input records and
disassembly output, and selects compatible debug information.
The DTBOOT REL and listing match the earlier build byte-for-byte;
1,048,576 disassembly comparisons agree. The new AS6 input-boundary
regression (pdp10-testkit af0b8a85) passes all four cases on each host.

### Four-host deployment completed (2026-12-16)

Source 5efbfda1e79000ca7f51f6ebd4a87ddfefa1f35b is published and
installed on Charybdis, Basilisk, Kerberos and Android. All native
builds complete without compiler or linker warnings. Kerberos uses
GCC 15.2, GNU make and DWARF 2 with the native OpenBSD pthread API.
All four hosts pass the instruction reference, Type 166 memory service,
DECtape motion, headless launch/quit, DTBOOT assembly/link and five
batch readback cases before and after installation. Basilisk retains
the tested SDL panel. Kerberos additionally installs dta2dtr where
no existing DAIMOS implementation was installed; existing SIMS pdp6
and DAIMOS dta2dtr binaries on the other hosts remain unchanged.
The production PDP-6/AAP consolidation and deployment are closed.
Alternative frontends and physical panel operation are outside
this qualification. Historical timing model IDs are not rewritten.
Final evidence: HOME/tmp/pdp6-portable.ijzh3oab on the coordinator.
Evidence: HOME/tmp/pdp6-deploy.QXAlrALw on the coordinator;
HOME/tmp/pdp6-corrected.55pOdTIF on Basilisk and
the Termux TMPDIR/pdp6-corrected.y7djYR5E on Android.


## TS10 host portability

Current source: TS10 Git `899467fba2a7652516fb8c567f17302383e460bb`.
Clean GNU C99 builds of ts10 and dump10 with -O3 -Wall -Wextra
-Werror pass without compiler or linker diagnostics on Alpine
x86-64 (GCC 15.2), Debian x86-64 (GCC 16.2), OpenBSD octeon MIPS64
(GCC 15.2), and Android/Termux AArch64 (Clang 21.1.8).
The same 213 input files were checked on all four hosts before the
final installation-document update. No warning class was disabled.
OpenBSD uses egcc, GNU make, gmv and DWARF 2 for its native linker.
Termux uses its gcc/Clang driver. See TS10 Install for build commands.

Portability and correctness fixes include typed instruction and
device callbacks, defined arithmetic and error returns, bounded
diagnostic strings, socket and descriptor ownership, explicit
little-endian SIMH tape record markers and independent odd-byte
padding. OpenBSD Ethernet TAP compiles; actual TAP I/O is untested.
This does not establish full big-endian execution of every CPU model.

Private install and bare quit pass on all four hosts; odd/even record
and tape-mark dump output is byte-identical across hosts. Byte-swap
include-order and debug stream shutdown tests pass on Alpine.
The rebuilt KS10 batch adapter emits no build diagnostics. Ten runs
of existing assembly-only backend regressions pass (SIMH/TS10 smoke
and exact DXR comparison, CTY mailbox, wrong-word, step-limit,
low-core, both carry-flag and both ADJBP checks). Earlier direct VAX
EDIV register/condition-code/trap checks passed 13 cases on Alpine.

The full backend suite is still blocked by the missing canonical GCC
freestanding archive. Configured KS10 socket shutdown was a known
preexisting failure and was not requalified here. Full guest-OS and
CPU/device acceptance, including remaining big-endian VAX/PDP-11
memory paths, is not claimed. The qualified ts10 and dump10 were
installed on all four hosts on 2026-12-15: HOME/cross on Charybdis,
Kerberos and Termux, /usr/local on Basilisk (its configured
PDP10_PREFIX). Installed files match the qualified build artifacts,
and bare quit checks passed. The consolidation above is historical;
this section records host build and installation acceptance.
Evidence HOME/tmp/ts10-port.V8hNjdry.

## TS10 installation refresh (2026-12-16)

The same TS10 source commit 899467f was rebuilt natively with
-Werror and installed on Charybdis (HOME/cross), Basilisk
(/usr/local) and Android (HOME/cross). Both installed executables
match the fresh staged artifacts. Bare quit and the existing
testkit debug-stream shutdown regression pass on each host.
The existing 46-byte SIMH tape fixture yields byte-identical
dump10 output to the prior qualified reference on all three.
Kerberos was not modified. No TS10 source or build changes.
Evidence HOME/tmp/emulator-update.9vnph3iB on Charybdis.

## SIMS build and branch consolidation (2026-12-16)

Canonical GitHub master is bbfa0e9 (build consolidation 11e4515).
The 16 commits unique to the former Kerberos/Codeberg branch e83ba6c
all have patch-equivalent commits in master. The ancestry merge
preserves the consolidated source tree exactly. Kerberos' checkout
was fast-forwarded; its untracked files were preserved. All active
DAIMOS-project checkout remotes now point exclusively to GitHub.

Native dynamic builds of all eleven default targets on Charybdis,
Basilisk and Android completed with no compiler or linker warnings
and all installed register checks passed. The source export matches
the merged tree except for substituted Git archive metadata in
sim_rev.h. Kerberos' earlier dynamic installation also passes eleven
register checks and matches its build artifacts. The earlier dynamic
link emitted SCP and system libX11 warnings; do not describe that
installation as warning-free. Five static Kerberos PDP-family builds
and register checks passed in a separate prefix, without those
warnings; this tested source precedes the final static library-search
path adjustment in makefile. Neither the static test binaries nor
newly rebuilt dynamic binaries were published on Kerberos.

Acceptance scope: the SIMS consolidation is closed. Further IBM
7090 guest diagnostic qualification and elimination of the known
Kerberos linker warnings are explicitly excluded from the backlog.
Recorded diagnostic limitations and build warnings are historical
evidence, not pending work. Register sanity does not establish a
full CPU or guest-OS qualification.
Evidence: HOME/tmp/emulator-update.9vnph3iB on Charybdis and
HOME/tmp/sims-build.PTbOQrpy on Kerberos.

## KX10 and KLH10 build entry points (2026-12-16)

The repository root Makefiles replace build.sh and install-priv.sh.
Use `make -j2 build` (or `make all`), then `make install` with the
selected PDP10_PREFIX; `make clean` removes the private .build tree.
GNU make is required. Existing configure scripts, compiler flags,
model selection and emulator sources are unchanged. Configure runs
in .build; do not run it in the source root, where it would overwrite
the maintained Makefile. Installation accepts DESTDIR and optional
explicit SUDO=sudo or SUDO=doas, without elevating the build. This
replaces the former automatic privilege selection with the TS10
installation convention. OpenBSD installation uses GNU mv.

On Charybdis, the fresh KX10 binary is byte-identical to the former
script build; both emit the same 810 pre-existing warning diagnostics.
All 15 KLH10 executables (KL, KS, KS-ITS and twelve utilities) build
without warnings and match after excluding debug information, build
ID and the three CPU binaries' existing build-time strings. Direct
and DESTDIR installs match their build artifacts; reinstall preserves
old hard-linked executables. Empty prefix, missing build and clean
checks pass. The KX10 argument smoke output and exit status agree.
The existing testkit entry-point checker was updated for both Makefiles;
its focused checks pass. The full checker still stops on the existing
unrelated daimos-testkit privilege-helper mismatch. No live install,
other-host build, CPU change or guest qualification was performed.
Evidence: HOME/tmp/kx-kl-build.CqHEDoUC on Charybdis.

Deployment (2026-12-17): KX10 4686cdd and KLH10 686431e published
and installed natively on Charybdis, Basilisk and Android. All 16
installed files on each host match their staged artifacts. KX10
argument usage and KLH10 KL/KS/KS-ITS startup and quit pass. The
existing entry-point checks pass (pdp10-testkit a6e46c4a); the wider
helper-copy test remains blocked by the unrelated daimos-testkit
mismatch. KX10 emits 810/805/845 legacy warnings respectively;
KLH10 emits 0/0/19 warnings. Android KX10 was rebuilt and verified
without an unnecessary libandroid-shmem dependency; KLH10 retains
that library. The clean Git checkouts on the four hosts were updated.
Kerberos rollout is deferred by operator request; its initial KX10
link failed at the existing console.c errno reference on OpenBSD.
No Kerberos binaries were changed, and KLH10 was not built there.
No new CPU or guest-OS qualification is implied.
Evidence: HOME/tmp/kx-kl-deploy.BYyxFN5M on Charybdis; remote
work paths and prior-file backups are recorded there.

## KX10 OpenBSD errno portability (2026-12-28)

KX10 master da090ef94f741fb5991b9207c852c165013c62e3 fixes the
Kerberos linker failure in console.c: include standard <errno.h>
and remove the obsolete external global errno declaration. The
OpenBSD/MIPS64 object now references __errno rather than errno.
Clean native compilation and installation succeeded on Kerberos,
Charybdis, Phoinix and DevSpace2 (Termux). All four installed
executables match their local .build/kx10 and return the expected
usage status 1 for an invalid option. Existing legacy source
warnings remain; no new CPU or guest-OS qualification is implied.
Basilisk was unreachable; Alekto and Medousa were offline.
