# p10run emulator backends

## Current source and installation names

The runner uses the following backend commands in PDP10_PREFIX/bin:

    pdp6-aap-batch
    p10run-js
    kn10-ks-batch
    kn10-ks-its-batch
    kn10-kl-perf
    ts10-ks-batch
    p10perf-ks10-rtl-batch
    p10perf-pdp6-rtl-batch
    p10perf-ka10-rtl-batch

The opt-in KS10 observer is kn10-ks-perf. The JS adapter source
is p10run-js.cjs; the native protocol header is p10run-batch.h.
Build entry points in daimos-tools:

    make install-aap-batch
    sh build-kn10-ks-batch.sh
    sh build-kn10-kl-perf.sh
    sh build-kn10-ks-perf.sh
    sh batch/build-ts10-ks.sh

The PCjs local correction is batch/pcjs-ka10-ash.patch.
Batch output files are NAME-batch.txt and NAME-backend.stderr.
The wire request/stop/readback record names P10RUN_BATCH_V1,
P10RUN_STOP_V1 and P10RUN_WORD_V1 are unchanged. Keep real protocol
and timing-schema versions. Historical timing samples retain their
original model IDs; source/header changes can change model hashes
even without changing the execution rules.

Deploy the renamed runner and required adapters together; the runner
does not fall back to the former development-suffixed binaries.
The optional RTL adapter uses the canonical KS10 MOS/refresh model
described in P10PERF-KS10-RTL-BATCH.MD. The timing source inventory
uses functional names; see P10PERF.MD. Earlier coverage and timing
domains remain available as distinct regression/reference variants.

## PDP-6 and KA10 Verilator compiler matrix (2026-12-17)

The regular EMULATOR_MATRIX.tsv registers pdp6-rtl,
ka10-rtl-ma10 and ka10-rtl-161c. Each backend uses the existing
p10run batch protocol, compiler cell selection and isolated checkpoint
domain. Named KA10 aliases select the corresponding installed memory
model explicitly, even if P10PERF_KA_RTL_BUILD selects another model.
The legacy ka10-rtl selector remains available for directed tests.
The PDP-6 system connects the original fpdpga APR, Type 162 fast
memory and Type 161C core. Its first headless batch implementation
accepts bounded executive scalar execution and rejects unqualified
control states, traps, external I/O, XCT, BLT and execution outside
the linked image. Ordinary BLT was subsequently admitted as described
below. No physical PDP-6 timing qualification is claimed.

Build with daimos-tools/build-p10perf-ka10-rtl.py --cpu pdp6
--memory 161c, or --cpu ka10 --memory ma10/161c, specifying
--rtl, --destination and --jobs. Install the native adapters with
the normal host tools; use make install-pdp6-rtl-model
PDP6_RTL_BUILD=PATH and make install-ka10-rtl-model
KA10_RTL_BUILD=PATH for model installation. Model sources, Verilator
version and executable contribute to the runtime reference identity.
The existing 16K limits and unqualified-state checks are retained.

The regular compiler matrix and the existing SPECIAL_TESTS.tsv policy
serve different purposes. The hardware-reference group contains
p10perf-pdp6-rtl-batch and p10perf-ka10-rtl-batch, enabled as a named
suite. The latter requires both KA10 memory models and the MA10 PCjs
projection. Special tests retain precise interrupt, protection,
register and timing assertions and negative controls; they do not
replace the ordinary compiler sweep.

Charybdis HOME/cross has the tested p10run, both adapters and all
three native models installed. The PDP-6 registered smoke compares
identical DXR images on SIMH, AAP and RTL; wrong-word, step-limit
and out-of-image rejection controls pass. Eight KCC pilot cells
(2 PDP-6, 3 MA10, 3 161C) pass both isolated and installed prefixes.
List-only selection restricted to PDP-6/KA10: 146420 cells across
six backends (50982 RTL). This is not a full matrix qualification.
The complete combined KA10 reference gate still needs a fresh run
with the current corrected SIMH and PCjs installations.
The initial adapter power wiring and MB sampling errors were fixed
before qualification; the original PDP-6 APR was not changed.
No remote rollout or commit/push. Evidence HOME/tmp/pdp6-rtl.XvwQbh61,
including previous-install, selection.log, installed-pdp6-gate.log
and installed-*.log. The pending full reference work remains limited
to PDP-6 and KA10.

## Regular standalone architectural and runtime cells

The regular matrix admits semantic-assembly entries once per native
CPU and compatible backend, with compiler=asm, opt=none. No C compiler
or C startup is introduced. Explicit semantic-expect and
semantic-step-limit assembly comments retain the original independent
readback and instruction-budget policy; successful HALT is mandatory.
The existing p10run, checkpoint and exact failure replay are reused.
The first ASH/ASHC boundary/flag fixture passes all seven PDP-6/KA10
CPU/backend combinations. Its four previously duplicated software
cases no longer execute in the arithmetic-shifts special script;
the other CPU and trap cases remain unchanged and were not rerun.

The original PDP-6 negative rounded-FP runtime C source is admitted
in native KCC opt/noopt on SIMH, AAP and RTL (6/6 PASS). The redundant
shell wrapper is removed from the special and raw-caller registries;
Git revision and SHA256 are preserved in retired-campaign-scripts.tsv.
The original C assertion is unchanged. The combined selection with the
three ABI roots passes 181/181 cells (168 ABI, 6 runtime, 7 assembly)
on the current installed toolchain. Accounting and exact failure
selection pass, including missing/malformed assembly policy and
non-HALT rejection. Inventory still reports the three pre-existing
unowned KL10 sources, and the raw caller audit reports a pre-existing
ADJBP script digest mismatch. Optimization policy mismatches remain
unaddressed; no assertion or historic evidence was discarded.
No other CPUs, compilers or installed emulator binaries were changed.
Evidence HOME/tmp/matrix-linkage.9PzkoDql, final-matrix.log,
final-accounting.log, exact-selection.log, final-inventory.log,
raw-audit.log, ash-matrix-final.log and fp-runtime.log.

## Type 166 ordinary BLT admission and multiunit matrix

Five PDP-6 RTL pilot cells from the runtime-helper and aggregate-stack
matrix hit the deliberate BLT rejection, while the other five
backends passed. The observer now accepts ordinary BLT and renews
its bounded progress watchdog only at the APR BLT T5A iteration
pulse; no more than 16384 iterations are admitted per instruction.
Interrupts, protection/NXM, unqualified control states and XCT still
fail closed. The original fpdpga APR was not changed. The 16K core
and Type 162 fast memory wiring is unchanged.

The registered PDP-6 reference test reuses blt_fixture and
blt_mixed_fixture from the KA10 architectural test library; the
overlapping fill spans octal 002000..004000 and checks first,
middle, last and the untouched guard. All nine executions across
SIMH, AAP and RTL pass with identical DXR input per guest, including
the pre-existing smoke and failure controls. Installed candidate
on Charybdis, prior model saved. No interrupted BLT or physical
timing qualification is claimed.

Fresh combined matrix 391/391 PASS on the installed toolchain:
112 SIMH, 57 AAP, 55 PCjs, 57 PDP-6 RTL, 55 each MA10 and 161C.
The six-backend list-only selection is 146811 cells (51149 RTL).
Existing checkpoint/replay accounting and the PDP-6 reference
gate pass. No complete compiler sweep or remote deployment.
Evidence HOME/tmp/matrix-units.LfZkIGXW: blt-build.log,
blt-gate.log, final-gate.log, final.log, selection.log, restart.log,
previous-pdp6-model. The earlier raw ADJBP digest discrepancy is
unchanged; inventory still flags the three unowned KL10 sources.

## Basilisk scoped reference deployment (2026-12-17)

Native SIMH PDP-6/KA10, p10run and the three Verilator models
were rebuilt on Basilisk and installed under /usr/local with the
current PCjs, p10perf and batch adapters. Existing AAP and compiler
installations were retained. SIMH internal register checks passed.
The matching-base sims, pcjs, daimos-tools and pdp10-testkit source
deltas were transferred and verified bytewise. The FPGA source
snapshot used for native RTL builds matches Charybdis; the different
existing Basilisk fpdpga checkout was not modified.

The installed 55-cell strict pilot (runtime-helper, negative rounded
FP, ASH/ASHC) passes across six backends. Registered PDP-6 RTL gate,
runner accounting, optimization auditor and p10perf reference test
pass. Full registered KA10 gate passes on MA10 (including PCjs)
and 161C, with 1041 individual successful execution/control records.
These include the newly admitted PI data vectors and ordinary block
I/O, protected and indirect accesses, fetch faults, and BLT restart.
Reference results are modeled, not physically calibrated timing.

List-only on Basilisk selects 146811 PDP-6/KA10 cells, 51149 RTL.
A first full strict compiler baseline is useful now, but has not
been launched; it is not a complete hardware qualification. Retain
the directed reference policy and investigate unsupported RTL
domains separately from semantic discrepancies. Freeze the toolchain
and use a new checkpoint root for the first full sweep.

Evidence: Charybdis HOME/tmp/basilisk-reference.YZRmB2TZ
(archived logs); Basilisk HOME/tmp/reference-install.xnQlHmCv
(native builds, snapshots and previous installation backups).
No commit/push or other host deployment.

## Backend process lifetime (2026-12-18)

Wall timeout covers the adapter and its simulator descendants in a
dedicated POSIX process group. p10run establishes the group on both
sides of fork, kills it on timeout, and reaps its direct child. The
deadline uses CLOCK_MONOTONIC, not accumulated polling sleeps. SIGINT,
SIGTERM and SIGHUP received while waiting also clean up the group before
the runner exits; the outer matrix's SIGTERM grace period remains valid.
An uncatchable SIGKILL of the runner itself cannot perform this cleanup.
The batch wall-timeout status remains 124/WALL_TIMEOUT.

The registered p10run-backends regression now includes an adapter with
a deliberately sleeping subprocess. The old runner fails its pipe-EOF
control; the repaired runner passes timeout and external-SIGTERM cases
on Charybdis and Basilisk. The installed repair on both hosts also
passes a real PDP-6 RTL wall-timeout control. Charybdis passes the full
15-case PDP-6 SIMH/AAP/RTL reference gate with the candidate.

The runner was atomically replaced on Charybdis (HOME/cross) and
Basilisk (/usr/local) while the operator-approved existing compiler
sweeps continued. Their results span two runner implementations; replay
pre-repair timing/timeout results before comparable qualification. No
compiler, emulator model, guest semantics or step budget was changed.

## RTL compiler-matrix wall budget (2026-12-18)

The regular semantic matrix gives PDP-6 and KA10 RTL 180 seconds of
simulator wall time and 190 seconds for the enclosing cell. The extra
ten seconds cover assembly/linking, launch and cleanup. AAP retains
600/602 seconds, and software-emulator defaults and the special KCC
wrap-test allowance are unchanged. Explicit P10_SWEEP_TIMEOUT and
P10_SWEEP_CELL_TIMEOUT overrides remain supported; set both together.
Guest instruction and compile budgets are unchanged. The KA10 adapter
no longer has an independent 60-second subprocess limit: the p10run
process-group deadline is the authoritative wall-time limit.

Runner accounting passed with the new policy on Charybdis; the focused
wall-budget control passed on Basilisk. Both KA10 memory models passed
the smoke and wall-timeout controls on Charybdis. The adapter source
and executables were deployed to both hosts; the changed adapter digest
does not identify a changed RTL model. Both active sweeps were stopped
and resumed from their existing checkpoint roots with explicit 180/190
second limits. Charybdis preserved 4822 MA10 PASS cells, scheduled 1034
failures and four interrupted cells for replay, and queued 161C next.
Basilisk preserved 154 PDP-6 retry PASS cells, scheduled 62 timeouts
and eight interrupted cells for replay, and retained the remaining
exact-cell retry stages and compile limits. Prior completed stages
remain intact. The new
active runner arguments and outer limits were observed on both hosts;
no orphan simulator processes remained. No full sweep qualification.

## JavaScript build and installation consolidation

On 2026-12-16 the PCjs and PDP10-JS build scripts were consolidated
with identical installation helpers, explicit PDP10_PREFIX, TMPDIR
(default HOME/tmp), source provenance and unversioned launcher names.
Both launchers use the daimos-tools-owned p10run-js adapter. Syntax
checks run on the staged JavaScript files before publication. PCjs
retains its sparse KA10 and common v2 module subset.

Production installations on Basilisk (Devuan, /usr/local, Node
26.13.1) and Android (Termux, HOME/cross, Node 24.18.0) use PCjs
117322e with the existing uncommitted HRRES correction (marked
modified in SOURCE-COMMIT.txt), PDP10-JS 0607d04 and the canonical
adapter from daimos-tools. Both installed launchers halt and return
the expected readback word. The existing KI10 host/CTY/RP03 test
and all 92163 shift oracle XCT cases pass on each host. Successful
installation and test commands produced no stderr. The earlier
Android real-directory installation was preserved before migrating
to the snapshot symlink layout; existing files were not discarded.
This does not qualify full guest OS or all PCjs CPU operations.
Charybdis production installation (Alpine, HOME/cross, Node
26.13.1) subsequently passed the same installed batch, host and
92163-case shift tests with empty stderr. All three supported
JavaScript hosts use the same source export and canonical adapter.
Kerberos is excluded from JavaScript emulator deployment.

Evidence: HOME/tmp/js-host-install.8blnQAqU on Charybdis
(basilisk.log, android.log, android-migration.log).
Remote previous files are retained in the deployment work
directories printed in those logs.

### Root Makefile deployment (2026-12-16)

PCjs 2a48d86 and PDP10-JS 1f4878a replace build.sh and
install-priv.sh with root Makefiles. The default target and make check
validate the staged source; make install validates and publishes the
snapshot and launcher. Explicit PDP10_PREFIX, TMPDIR, source provenance,
installation-only privilege selection and atomic snapshot alias
replacement remain supported. No npm dependencies are introduced.

Both repositories are synchronized and installed from their clean
Git checkouts on Charybdis, Basilisk and Android. All three hosts pass
isolated check/install/reinstall tests and the production HALT/readback,
KI10 host/CTY/RP03 and 92163 actual XCT shift cases without stderr.
The existing p10run-js adapter is unchanged. Earlier source snapshots
and launcher backups remain available. Android's initial SSH connection
failure was resolved on retry; Kerberos remains excluded.
Evidence: HOME/tmp/js-make-deploy.0hIqpaG6 on Charybdis.

The remainder of this document records earlier qualification and
deployment with historical names and fingerprints.

---

# p10run emulator backends (2026-12-01, v1)

## Scope

Installed p10run-backend-v3_20261201 supports SIMH (default), AAP PDP-6,
PCjs KA10, pdp10-js KI10, KLH10 KS10 (standard and ITS variants), and
TS10 KS10. The alternative backends run bounded bare-metal programs
with deposit/step semantics and no OS or configured peripherals.
KL10 and KX10 are excluded from the compiler test matrix.

## Interface

    p10run --machine pdp6 --emulator aap --mode deposit ...
    p10run --machine ka10 --emulator pcjs --mode deposit ...
    p10run --machine ki10 --emulator pdp10-js --mode deposit ...
    p10run --machine ks10 --emulator klh10 --mode deposit ...
    p10run --machine ks10 --emulator klh10-its --mode deposit ...
    p10run --machine ks10 --emulator ts10 --mode deposit ...

P10RUN_EMULATOR selects the default; explicit options take precedence.
The alternate runners require positive wall timeouts and cycle limits.
SIMH-specific configuration commands are rejected. The compiler runner
uses its own explicit backend selection rather than ambient overrides.

The common versioned request P10RUN_BATCH_V1 contains an absolute
DXR2 image path, octal base and entry, decimal execution budget, and
octal readback addresses. The loaders reject relocatable and malformed
images. The native adapter ABI is p10run-batch-v1.h in daimos-tools.
P10RUN_STOP_V1 and P10RUN_WORD_V1 records describe termination and
readback; native diagnostics are captured separately on stderr.
Only a HALT with matching assertions is accepted. Budget/wall
exhaustion returns 124; backend/protocol errors return 125; guest
mismatches and other guest stops fail. The old SIMH interface remains.

SIMH step/time budget exhaustion is a failed run, even if a stale
initialized result word equals an expected value. The case-insensitive
Step expired and Time expired checks were restored in both identical
host P10RUN sources on 2026-12-15 after the earlier consolidation
dropped them. The existing source-linked EXTERN/expiry fixture passes
for both source copies, including successful completion, stale-zero
step/time expiry, wrong result and low-core controls. The existing
real PDP-6 SIMH GO/one-step pair also passes with the corrected
standalone source. No installed runner was replaced; this is a
focused regression, not a new complete backend acceptance.

Execution budget units are backend-specific. PCjs and TS10 also
charge indirect address resolution, AAP charges instruction and XCT
boundaries with a separate micro-pulse ceiling, and KLH10 uses
top-level apr_run stepping. KLH10 depends on the wall-time limit for
unbounded work inside an instruction. These are not timing comparisons.
Low-core guards differ in their treatment of AC execution; TS10 can
report the conventional low-core breakpoint address 020 for a lower
target. Do not treat this as architectural PC evidence.

## Source and deployment

Source trees reside under HOME/git. The following installed binaries
reside under PDP10_PREFIX/bin:

    p10run
    p10run-js-v1
    pcjs-ka10
    pdp10-js
    pdp6-aap-batch-v1
    kn10-ks-batch-v1
    kn10-ks-its-batch-v1
    ts10-ks-batch-v1

Node.js v26.13.1 is installed; no npm packages are needed for the
headless JavaScript cores. PCjs was checked out from
https://github.com/jeffpar/pcjs.git at
ffcc26112e04bff94fb44760b8cc4a9e307b2ae4, with sparse module directories
machines/dec/pdp10/modules/v2 and machines/modules/v2. Its root
package.json and MIT license are retained. The installed share/pcjs
points to pcjs-v2-20261201; v1 preserves upstream. The v2 local
correction changes the ASH saturation mask from INT_MASK to WORD_MASK
for negative right shifts of 35 or more positions. The browser
emulator was not otherwise ported or rewritten.
The local correction is preserved in daimos-tools at
batch-v1/pcjs-ka10-ash-v1.patch, applicable to the pinned upstream
revision with git apply. The upstream checkout is not a project-owned
remote; the patch is distributed through daimos-tools.

The installed share/pdp10-js points to pdp10-js-v1-20261201.
The local CPU and Node exports share executeCycle with the existing
interactive execution path. The bare-metal adapter clears BOOTS
preload memory. P10RUN_PCJS and P10RUN_PDP10_JS allow explicit source
tree overrides.
PCjs defaults to 262144 populated words. Set
`P10RUN_PCJS_MEMORY_WORDS=16384` for a 16K KA10 configuration
matching the RTL NXM witnesses. The decimal capacity must be a
multiple of 16384 between 16384 and 262144 inclusive. The runner
rejects images and readbacks outside populated core. Guest accesses
to absent memory remain CPU operations and set APR NXM; direct
batch readbacks are not guest accesses. This source change is
qualified locally; not yet installed.

Native builds use existing CPU cores, compiled in isolated source
copies with minimal execution-control hooks; the existing interactive
emulators remain unchanged. Source/build entry points in daimos-tools:

    make install-aap-batch-v1
    sh build-kn10-ks-batch-v1.sh
    sh batch-v1/build-ts10-ks-v1.sh

AAP source revision 8fa33a0f99b00afdcd7c4e96b5c01549fb308494;
KLH10 source revision 3ba8000cd99c61a7d3e44c6feacf1183b609c274;
TS10 source revision 161582d. Build dependencies include host C
compiler, make, Python 3, patch, and existing platform libraries.
The regular daimos-tools installation installs the JS adapter and
native protocol header, not all optional emulators. The installed
native binaries were individually smoke-tested before use.

## Matrix and verification

pdp10-testkit EMULATOR_MATRIX.tsv defines ten compatible CPU/backend
pairs separately from COMPILER_MATRIX.tsv. Alternative semantic
sweeps have their own -<emulator>-v1 checkpoint roots and ownership
markers. --emulator all runs all compatible roots, but does not
duplicate compiler-only, negative or diagnostic cells. The default
remains SIMH. Use a fresh output root or --reset after changing
emulator revisions.

    ./run-tests.sh --emulator all --compiler all --family base \
        --opt opt,o2 --kind semantic \
        --source tests/semantic/base/base_shift_defined_edges.c

Actual run: 20/20 PASS, GCC -O2 and KCC optimized on all ten pairs.
All seven failure ledgers contained only their header. Evidence:
HOME/tmp/p10run-all-matrix-verify-v1.fTPFz8.

Registered optional backend regression:

    ./run-misc-tests.sh run-id p10run-backends --manual

Direct invocation of its Python entry point passed all 36 checks.
This includes byte-identical linked images on SIMH and each
alternative, arithmetic/shift boundaries, zero memory, genuine HALT,
wrong assertion, low-core and step-budget controls, PCjs undefined
operation, KI10 wall timeout, malformed/missing/extra readback,
and incompatible CPU/backend. Evidence:
HOME/tmp/p10run-backend-regression-v1.xeuupqpo.
Additional direct AAP and TS10 indirect/XCT controls and KLH10
step/low-core controls passed during integration.

This is backend acceptance, not full emulator correctness or full
compiler matrix certification. No general discrepancy sweep has been
performed. The existing raw-p10run caller ownership audit reported
59 issues in unrelated existing misc scripts; that audit is not green.
No DAIMOS kernel changes were required.

## Ownership audit follow-up (2026-12-01)

The raw-p10run audit now reports 130 classified callers and zero issues
(testkit 49c22a1f). Shared runtime parity is restored by the canonical
freestanding build; see PDP10-COMMON-FREESTANDING-LIBC.MD.
The PCjs ASH correction is published in theseus-chimaira/pcjs master
(50b2c469a, including fix 7983cce); upstream is unchanged.

## Default all-backend compiler sweep

Testkit 314ae924 makes all registered backends the default for run-tests.sh.
Explicit --emulator simh or another backend restricts execution.
p10run itself still defaults to SIMH. The dispatcher traverses seven
backends sequentially, with the selected worker count per backend.
Only semantic cells repeat on alternate backends; codegen, negative
and diagnostic cells run once. KL10 and KX10 remain excluded.
Output and restart domains are unchanged. Exact failure-cell replay
requires an explicit single backend. Narrow existing SIMH-specific
regressions now select SIMH explicitly.

The full dry-run selection contains 251110 cells: SIMH 138201,
AAP 13808, PCjs 19771, PDP10-JS 19837, KLH10 19831, KLH10-ITS 19831,
TS10 19831. All 10 native GCC O2 smoke cells and all 10 native KCC
optimized smoke cells passed across the registered CPU/backend pairs.
GCC restart skipped all 10 completed cells in their separate domains.
Dispatch and exact-replay regressions and all ownership/inventory
audits passed. No full-matrix execution is claimed.

Evidence: HOME/tmp/p10-default-all-v1.iZTOI1fD.

## TS10 batch console (2026-12-02)

The completed 242361-cell compiler sweep exposed 48 TS10 setup
failures in four console/stdio sources. A debugger reproduced the
same host fault: WRAPR called p10_ConsoleOutput with a null console
pointer, because batch mode deliberately disables the socket and
host-timer initialization. The correction in daimos-tools
batch-v1/ts10-ks-v1.patch services the executive CTY output mailbox
synchronously in batch mode. It emits pending seven-bit characters
on the diagnostic stream, clears the mailbox, and raises the APR
console-completion flag. The native interactive path is unchanged;
no socket or timer is required and batch protocol stdout is separate.
This covers executive CTY output, not interactive input or KLINIK.

The testkit backend regression now checks empty requests, emitted
characters, mailbox acknowledgement and the APR completion flag.
The isolated corrected binary passed all five focused TS10 backend
checks and all 48 original setup-failure cells under the strict
policy. The original sweep evidence remains unchanged. Replay:
HOME/tmp/p10-sweep-triage-v1.V2XNwH/replay-v1-ts10-v1.
Backend regression: HOME/tmp/p10run-backend-regression-v1.gt6_3p41.

The verified binary was installed atomically under PDP10_PREFIX/bin
while no compiler sweep was active. All 37 checks in the complete
installed-backend regression passed, including the new CTY test.
Evidence: HOME/tmp/p10run-backend-regression-v1.yg89_8j4.

## AAP BLT pulse guard and KI10 double normalization (2026-12-02)

AAP's native pulse simulation is unchanged. The batch adapter's old
one-million-pulse per-instruction guard rejected legal long BLTs.
A diagnostic replay of GCC base O0 memcpy-1 stopped after 22726 BLT
continuations at PC 001531. The revised adapter counts BLT T6
continuations independently of the pulses between successive words,
with at most 2**18 transferred words per instruction. The usual
per-boundary pulse guard and guest instruction budget remain active.
This preserves the original PDP-6 micro-operation sequencing, including
forward overlapping transfers. DEC F-61 (July 1965), Type 166 table,
specifies block-transfer time as proportional to the block length:
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-61_PDP-6_Brochure_Jul65.pdf

The new backend regression transfers 57343 words with an overlapping
BLT and checks the first, middle and last words and an outside sentinel.
SIMH and the candidate AAP pass; the previous AAP adapter fails at its
pulse ceiling. The isolated candidate also passes the original GCC
base O1 memcpy-1 cell in 69.17 seconds. The other six affected original
cells have not been retested with the candidate.
Evidence: HOME/tmp/p10-aap-blt-guard-v1.EoExLT.

PDP10-JS's existing split-word floating normalization loop could stall
when cancellation left a zero high fraction and fractional low part.
Carries now propagate on each shift, in the existing split-word
arithmetic. The KI10 double add/subtract positive-zero test discards
an isolated low remainder when the high two fraction registers are
zero, whereas negative cancellation proceeds through normalization.
Negative results with a zero low word use the correct high-word two's
complement (no extra borrow). DEC KI10 Central Processor Maintenance
Manual (October 1973), sections 8.6.1 and 8.6.3, describes this
asymmetric zero test and double normalization; the June 1982 Processor
Reference Manual describes double floating add/subtract
and the two's-complement result format (floating arithmetic pages
2-23 through 2-25):
https://www.bitsavers.org/pdf/dec/pdp10/1982_ProcRefMan.pdf

The new raw-word DFSB regression checks both directions of cancellation
across an exponent boundary and exact zero. Both SIMH KI10 and the
corrected PDP10-JS pass. All six original float-loose-edge-contract
cells (GCC O0/O1/O2/Os and KCC opt/noopt) pass against the candidate.
The focused backend smoke, HALT/step-limit and low-core controls also
pass for AAP and PDP10-JS. Evidence:
HOME/tmp/p10-js-dfas-v2.ZwJXWp and
HOME/tmp/p10run-backend-regression-v1.j6b3h1sa.
These were initially tested as isolated builds; installation and
installed regression evidence are recorded below. No broad
floating-point conformance claim is made.

## KLH10 counted stepping (2026-12-02)

The batch adapter originally restarted apr_run and suspended the
host clock for every instruction. KLH10's doc/cmdref.txt documents
N-instruction stepping, and src/klh10.c fe_aprcont sets mr_1step to
nsteps before apr_run. The adapter now uses that native counter and
the native PC breakpoint at 020, rather than restarting the CPU for
each instruction. The normal trap/interrupt and instruction paths
are unchanged. Counts are bounded by INT_MAX per native invocation;
HALT before the decrement, step exhaustion and low-core breakpoint
are accounted independently. The wall guard still bounds work inside
an instruction. A million-instruction loop took 6.031 s with the
previous adapter and 0.079 s with the candidate on the same host;
this is a loop benchmark, not a universal emulator speedup.

Both KS10 variants passed exact instruction count regressions at
HALT, step exhaustion, low core and one million instructions. Full
exact-cell replay of the prior timeout sets passed 120/120 KLH10 and
119/119 KLH10-ITS without changing their guest budget or assertions.
Evidence: HOME/tmp/p10-klh10-counted-step-v1.T21A6h.

The verified AAP and KLH10 binaries were installed atomically, and
the verified KI10 source was installed as a new versioned snapshot
(pdp10-js-v1.c0_2saa_) after stopping the superseded old KLH10 replay.
The original sweep and partial old replay records are preserved.
All 49 installed-backend regression checks passed:
HOME/tmp/p10run-backend-regression-v1.pg7f5xmw.

## KA10 and KI10 integer carry flags (2026-12-02)

DEC PDP-10 System Reference Manual (May 1968), section 2.5,
and the June 1982 Processor Reference Manual, ADD/SUB, distinguish
CRY0 (carry out of sign bit) from CRY1 (carry into sign bit):
https://bitsavers.org/pdf/dec/pdp10/KA10/DEC-10-HGAA-D_PDP-10_System_Reference_Manual_196805.pdf
https://www.bitsavers.org/pdf/dec/pdp10/1982_ProcRefMan.pdf

PDP10-JS reversed the two flags in ADD/SUB and omitted carries for
SUB zero and the sign-bit-only source. PCjs computed subtraction
flags from the inverse addition rather than from the complement
plus one. Both retain their existing Number-based unsigned word
arithmetic. Subtraction now calculates the two no-borrow conditions
at 36 and 35 bits, respectively, and sets overflow from unequal
carries. Previously set flags remain sticky.

The new testkit addsub_carry_flags regression compares ten explicit
result/carry pairs with SIMH for each of KA10 and KI10, including
positive and negative overflow operands, equality, zero, and MIN.
Both original JavaScript backends fail the new raw carry checks;
both corrected candidates and both SIMH controls pass with identical
images. The checks mask only CRY0 and CRY1, not the overflow flag.
Targeted original runtime failure replays passed 67/67 PCjs and
36/36 PDP10-JS. All 103 replay images are byte-identical to their
original failing images. No compiler or test assertion changed.
Evidence: HOME/tmp/p10-carry-flags-v1.Md90Pm and
HOME/tmp/p10run-backend-regression-v1.gjhelamu.
The new carry fixes are not yet installed globally; the concurrent
AAP sweep is still using the existing toolchain.

## Final timeout replay and TS10 arithmetic (2026-12-02)

All 337 original timeout cells now pass. The final AAP replay
passed 34/34 with the 600-second wall guard and unchanged 100-million
instruction budget. Five additional original AAP runtime failures
caused by the BLT guard also passed. Evidence:
HOME/tmp/p10-aap-blt-guard-v1.EoExLT/replay-v3-aap-v1 and
HOME/tmp/p10-aap-blt-guard-v1.EoExLT/replay-v4-aap-v1.

TS10 single-precision ADD omitted CRY1 on positive overflow;
SUB set CRY0 instead of CRY1 on positive-minus-negative overflow.
Correcting these flags recovered 32/36 original runtime cells.
The other four failed because ADJBP added rather than subtracted
the original byte phase in the new position. The KS10 microcode
ADJBP5 specifies 36-(R*S+A). The regression uses a noncanonical
8-bit local pointer (P=26) and offsets 0, +1, -1, +4.
All 36 original TS10 runtime cells passed after both corrections,
with all 36 executable images identical to the failing images.
Evidence: HOME/tmp/p10-ts10-carry-v1.0aaD6j/replay-v2-ts10-v1.

The PDP-6 subtraction carry distinction and corresponding GCC/SIMH
corrections are documented separately in
GCC-PDP6-SUBTRACTION-CARRY-20261202-V1.MD. The installed raw carry
regression now includes both PDP-6 and KS10.

The verified TS10 batch binary was installed atomically, along with
new PCjs and PDP10-JS snapshots containing their carry corrections.
TS10 SHA256:
0417d25fba6afc67de5ac1ed567f386083fb9dcb0d8c5573b90805a160f79df8
PCjs snapshot: pcjs-v1.7rg715yl.
PDP10-JS snapshot: pdp10-js-v1.vx6c5_9r.
All 59 installed-backend checks passed:
HOME/tmp/p10run-backend-regression-v1.vk8m_9z5.

## PCjs KA10 floating arithmetic and polled CTY (2026-12-02)

Implemented ordinary single-word FAD, FSB, FMP and FDV forms and
FSC in PCjs's existing Number-based arithmetic style. Split the
intermediate fractions before multiplication or alignment to keep
word arithmetic exact. Long floating modes remain separate and
unimplemented. The candidate passed 204/210 original floating
failure cells initially and the final six after implementing FSC.
Thirteen raw-word cases check rounding, cancellation, exponent
wrap, divide check and FSC against SIMH. A further 112 deterministic
floating result vectors matched SIMH.

The Type 626 console uses PCjs SerialPort and CPU timers, with
CONO, CONI, DATAI, DATAO, CONSZ and CONSO polling, Busy/Done
transitions and diagnostic loopback. The native batch adapter
attaches the existing serial component and advances its CPU timers
while stepping. Guest bytes go to stderr, separately from the
batch protocol. All 48 original console cells passed with identical
guest images and expected output bytes. PI delivery and additional
boot hardware are deliberately deferred. This is not a DAIMOS boot
qualification or a claim of complete Type 626 conformance.

Evidence: HOME/tmp/pcjs-ka10-float-v1.9NCjK2P6,
HOME/tmp/p10run-backend-regression-v1.fxb_gmv4 and
HOME/tmp/p10run-backend-regression-v1.mlqr0j2_.
Installed PCjs snapshot: pcjs-v1.u6v_pkk4.
All 62 installed-backend checks passed:
HOME/tmp/p10run-backend-regression-v1.740xanvr.

## PDP10-JS ASHC (2026-12-02)

The previous combined arithmetic shift mishandled shifts crossing
the 35-bit limb boundary and sign extension of the low word.
The revised ASHC keeps two 35-bit magnitude fields and the high
sign separately; shifts reduce each field before multiplication
to keep intermediate Number values exact. A nonzero shift copies
the high sign to the low word. A zero shift preserves both words.
The shift count is masked to the documented effective-address
fields. Arithmetic overflow is distinguished from carry flags.
References: DEC System Reference Manual (May 1968), section 2.5;
KI10 Central Processor Maintenance Manual, section 8.4;
Processor Reference Manual (June 1982), ASHC.

All 45 selected original runtime failure cells now pass with
byte-identical guest images. An independent integer oracle checks
68 shift pairs against SIMH and the candidate, including zero,
35/36 and 70/71 boundaries, opposite original redundant signs,
and masked nonzero counts. This is not exhaustive flag or
all-effective-address conformance testing.

Evidence: HOME/tmp/p10-js-ashc-v1.uOAEaLXd and
HOME/tmp/p10run-backend-regression-v1.c6qbsqt_.
Installed snapshot: pdp10-js-v1.zbv77gma.
All 70 installed-backend checks passed:
HOME/tmp/p10run-backend-regression-v1.sc4kehpc.

## PDP10-JS double multiply rounding carry (2026-12-02)

Replay of the 70 outstanding KI10 runtime cells on the installed
ASHC/carry/normalization build recovered 64 without further changes.
The final six cells all compared the constant-folded result of
(35.7 * 100.0) / 45.0 with the runtime result. The DFMP product
rounding in fromLowBaseMultiply could leave the low fraction
equal to 2**35, incorrectly setting its redundant sign bit
instead of incrementing the high fraction. The correction carries
into the high 27-bit fraction and, if necessary, normalizes a
carry out of that field by advancing the exponent. The existing
17-bit-limb multiplication is unchanged.

The exact-word regression checks the product 214676200000,,0
and quotient 207475252525,,125252525252 against SIMH KI10.
It fails on the previous emulator and passes on the candidate.
DEC Processor Reference Manual (June 1982), double precision
floating arithmetic, DFMP/DFDV, describes the rounding and
fraction representation. Reference:
https://www.bitsavers.org/pdf/dec/pdp10/1982_ProcRefMan.pdf

A combined replay of all original KI10 runtime and timeout cells
passed 157/157 using the default timeout. The prior 12 compiler
ICE cells had separately passed with the corrected GCC.
Evidence: HOME/tmp/p10-js-fp-replay-v1.oZ8kt3yP and
HOME/tmp/p10-js-dfmp-carry-v1.DWQ6OyqA.
Installed snapshot: pdp10-js-v1.f2ark9pk.
All 72 installed-backend checks passed:
HOME/tmp/p10run-backend-regression-v1.9x46j9i6.

## PCjs KA10 ASHC (2026-12-02)

Large combined right shifts omitted sign extension in the low word
and could set the redundant sign twice. Corrected the existing PCjs
instruction implementation, following the DEC System Reference Manual
(May 1968), p. 2-32. The 35-bit magnitude boundary and the effective
count's modulo-256 zero case are handled explicitly. Left-shift
overflow checks compare the magnitude fields rather than the
redundant sign in the low word. No code was transplanted from PDP10-JS.

The remaining 64 original PCjs runtime cells passed with identical
guest executable images. The shared ASHC integer oracle now checks
76 result pairs per architecture, including +/-256 effective counts,
on KA10 and KI10. Combined replay of all 389 original PCjs runtime
failures and three timeouts passed 392/392, using 120-second wall
timeouts for the combined replay. The 12 original compiler ICE
cells were separately recovered by the GCC correction.

Evidence: HOME/tmp/pcjs-ashc-v1.GiNLB6fc and
HOME/tmp/p10run-backend-regression-v1.aaf__fa4.
Installed snapshot: pcjs-v1.46xaaf28.

All 80 installed-backend regression checks passed:
HOME/tmp/p10run-backend-regression-v1.9pvvelho.

## Consolidation and signed shift boundaries (2026-12-04)

The previously validated pending alternate-backend changes are now
committed: PCjs 147ba10, PDP10-JS 922cffd, TS10 cc0a3cb, daimos-tools
3b1e9aa and testkit 2451c0f6. The current backend regression exposed
the stale shared ASHC oracle at -256 after the KI10 decoder fix.
DEC AA-H391A-TK p. 2-40 defines the sign and eight low count bits;
DBKAJ ROT/ROTC independently demonstrate the -256 rotation. The
SIMH non-PDP6 ASH/LSH/ASHC/LSHC decoder now retains that count
(264563e), and PCjs ASHC no longer maps it to zero. PDP6 behavior
is unchanged. General instruction documentation supports this
shift interpretation; direct hardware ASHC -256 evidence remains
unavailable. The shared oracle uses signed nine-bit counts.

82/82 focused backend checks pass. Six additional configurations
cover all six shift/rotate forms, three effective-address patterns
and two operand pairs (36 cases each) on SIMH KA/KI/KL/KS, PCjs KA
and PDP10-JS KI. All six pass again after installation. The direct
KI10 count oracle passes 92163 XCT cases. Four SIMH builds pass
RegisterSanityCheck. The four SIMH binaries and the PCjs snapshot
pcjs-v50-20261204 were published with previous versions backed up.
No GCC or KCC full sweep. See REPOSITORY-CONSOLIDATION-20261204-V50.MD
for consolidated validation and repository scope.

## Current backend regression

2026-12-15: the canonical test-p10run-backends.py reproduces all 88
original PASS records with current source backends in an isolated
prefix. AAP, KLH10 KS/ITS and TS10 rebuilt; PCjs and PDP10-JS use
current source trees. The existing reviewed-manual-roots entry is
migrated by name/path only; no additional manual roots approved.
Evidence HOME/tmp/p10perf-common-consolidation.WmZTw4.

## RTL runtime-budget exclusion

The compiler matrix marks the previously active GCC profiles of
`tests/todo/generic/20011008-3.c` as `rtl_too_long`.
This is a runtime-budget exclusion, not an ISA or compiler limitation.
The unchanged source previously passed 20 SIMH and 8 AAP cells.
Eight PDP-6 RTL cells exceeded 3600 seconds. With VLEN=1235 the
source performs 1,522,755 comparison calls; archived GCC assembly
suggests roughly 24-49 million executed instructions. Long successful
RTL runs on Basilisk yielded median rates of 668 instructions/s on
PDP-6 and 1701 on KA10 MA10, implying about 10-20 hours and 4-8 hours
respectively. These are estimates under concurrent load, not measured
completion times. Software emulator runs remain enabled; historical results and the
source are retained.
KCC profiles are unchanged. Reconsider if RTL throughput or test
budget changes substantially.

The GCC profiles of `tests/semantic/upstream/generic/961017-2.c`
are likewise marked `rtl_too_long` where previously active. Four KA10 MA10 cells
had exceeded 600 seconds at the 15:48 CET checkpoint on 2026-12-18.
For the 36-bit unsigned-long branch, subtraction by 0x4000 wraps to
zero after 4,194,304 iterations. At an assumed 4-8 instructions per
iteration and the measured median RTL rates above, the estimated
runtime is 7-14 hours on PDP-6 and 2.7-5.5 hours on KA10 MA10.
The instruction count is an estimate, not an assembly measurement.
This is a runtime-budget decision, not a confirmed compiler defect.
KCC profiles and the original source remain unchanged.

The runner skips `rtl_too_long` semantic cells only on RTL backends,
reports `rtl_too_long_skipped` separately from failures, and accounts
for exclusions in all-backend progress totals. Use
`--include-rtl-too-long` for explicit long qualification runs, including
exact cell replay. Genuine unsupported profiles remain unsupported.

Existing GCC software-emulator checkpoints on Basilisk record 40 PASS
cells per test (20 SIMH, 8 AAP, 12 PCjs). The three original PCjs
timeouts for 20011008-3.c passed in the focused retry and their verified
checkpoints were merged into the original PCjs checkpoint directory.
No test was rerun for this accounting update. The 112 selected
software-emulator cells per test are a scheduling count, not a PASS
count; unobserved backend/profile combinations are not test results.

## Distributed RTL division failures

The original Basilisk GCC sweep recorded 30 PDP-6, four KA10 MA10
and four KA10 161C run_fail cells. For all 38, corresponding software
emulator assembly and linked DXR SHA-256 hashes match exactly.
All 30 PDP-6 cells pass SIMH and AAP. Both KA10 profiles of
950426-2.c pass SIMH and PCjs but fail on both RTL memory models.
The two gnu-packed-bitfield.c KA10 profiles fail consistently on
SIMH, PCjs and both RTL models; they are not RTL-specific.

Direct four-instruction guest probes (two MOVE instructions, full
pair DIV, HALT) reproduce both RTL-specific arithmetic signatures
on the installed Charybdis models, independently of C compilation
and the guest runtime. The PDP-6 sign-extended minimum dividend
(-2^35) divided by 2 or 3 yields zero quotient and remainder rather
than the mathematical result; the adjacent negative value and
ordinary negative controls pass. This is full-pair DIV, not the
documented separate Type 166 IDIV minimum-dividend behavior.
In fpdpga/pdp6/apr.v the existing FIX_DS branch at DST5A checks
all 36 bits of AR instead of the carry/low magnitude bits; this is
the candidate fault location, not yet a qualified repair.

On the KA10 (both MA10 and 161C), (-2^31)/(-2000000000) returns
18 and -507222016 instead of 1 and -147483648. In the MA10
boundary probe (-2^28)/3 and larger negative powers through -2^34
fail, while the two adjacent values and -2^35/3 pass. The
div_low_zero_cond in fpdpga/ka10/ka10.v allows the floating-point
low-word zero predicate to affect integer DIV; this is the
candidate fault location. The positive and ordinary negative
controls pass.

Private probe logs: Charybdis HOME/tmp/rtl-divide-audit.rug1cjy3.
No RTL source or installed emulator has been changed. Original
timeout and setup_fail counts remain separate from arithmetic
failures; ongoing retries are not combined with archived counts.

## Runtime-generated instruction fetch

The original allocated-image correction for the native PDP-6,
KA10/161C and KA10/MA10 batch runners distinguished
the initialized DXR extent (endcode) from the complete allocated
guest extent, including BSS (endimage). The initial entry must remain
in initialized words; ordinary runtime instruction fetch, HALT and
the corresponding control-state records may refer to allocated BSS.
KA10 XCT targets use the same allocation bound. This admits GCC
nested-function stack trampolines, which generate MOVEI and JRST
instructions at runtime. At that stage, successful fetch beyond the
allocation remained rejected; KA10's independently observed
protection/NXM fault paths retained their existing handling.
The original 16K physical limit, instruction budgets, instruction
qualification and trap/control-state restrictions are unchanged.

The directed testkit regression tools/test-rtl-allocated-image.py
checks a generated BSS HALT, a generated BSS loop at the instruction
limit, and rejection of fetch immediately beyond the allocation.
All twelve SIMH/RTL controls pass on each installed host. On
Basilisk, all 36 originally rejected GCC DXRs now halt with the
expected readbacks and instruction counts identical to AAP.
The three RTL models were rebuilt on each host and installed
together with their matching adapters (daimos-tools 4caedcf,
pdp10-testkit 07beca9c). No full sweep qualification is claimed.

The separate 24 large-stack failures reproduce actual NXM in the
16K memory model, not an instruction-fetch defect. The eight sampled
wall-timeouts have successful byte-identical AAP/SIMH references;
bounded PDP-6 RTL execution on Basilisk advances normally at about
590 instructions/s. The multi-million-instruction software
reference counts explain why these runs can exceed the two-hour
wall deadline; this measurement alone does not qualify their full
RTL execution. No new matrix admission policy was introduced.

The configured 921113-1.c upstream fixture now uses GITTER_DIM=20
for both GCC and KCC instead of the original 128. Its automatic
array occupies 400 rather than 16384 target words; the existing
512-word startup stack is unchanged. The smaller frame retains
the original function calls and assertions; STACK_SIZE is not
defined to bypass execution. The original 128-square frame
remains available to standalone builds, but cannot fit in a
16K reference machine and is not qualified by the reduced test.
DevSpace2 strict replay with the installed models and current
compilers passed 18 KA10/MA10, 18 KA10/161C, 18 KA10/PCjs and
12 PDP-6/RTL cells (66 total). The 12 originally failing MA10 GCC
cells all pass with the configured frame. This is a bounded test
configuration correction, not a compiler or memory expansion
fix. Historical full-size failures and their measurements are
not overwritten; do not compare the two source configurations
as an optimization delta. Testkit commit edac92e2 contains the
configuration. On DevSpace2 the installed native model binaries
still predate the allocated-BSS-fetch change, so this evidence
does not qualify later RTL sources.


### Installed-core execution (2026-12-21)

The DXR allocation is a loader constraint, not an instruction
fetch restriction. In the revised adapters, initial entry must
still be in initialized words and load/readback must fit the
original 16384-word core. Ordinary qualified PDP-6 instruction
fetches and executive KA10 XCT targets may use any core word
from 020 through 037777 octal. The KA10 ordinary fetch observer
uses its existing lower-segment relocation and observed
protection/NXM signals; it does not invent an allocation fault.
A successful fetch requires installed physical core. The first
unexecuted PC reported at STEP_LIMIT need not be accessible.
Fast-memory instruction execution, unqualified upper-segment
fetch, vector fault and other unqualified control states remain
outside the reference domain.

The MA10 grant observer still requires the actual memory accept
and the matching physical address; timing accounting is unchanged.
The Python validator associates PI/UUO vector intervals with the
actual observed entry records rather than treating an ordinary
instruction at a PI vector address as an interrupt. Failed fetch
handling and the suppression of invalid grant totals are retained.

The rebuilt DevSpace2 candidates (daimos-tools d20be7f,
pdp10-testkit a92568f9, Verilator 5.054) pass all 32 controls in
the registered rtl-core-fetch hardware-reference test. The tests
exercise generated BSS and out-of-allocation code at both ends
of populated core, HALT at 037777, STEP_LIMIT including a next
PC of 040000, rejection of PDP-6 NXM fetch, and KA10 XCT at
037777. Five additional MA10 directed checks confirm the two
valid fetches plus NXM, protection and pending-PI fault delivery.
The 16K capacity, CPU/memory RTL and timing delays did not change.
On the rebuilt candidates, the same configured large-frame test
passes all 18 KA10/MA10, 18 KA10/161C and 12 PDP-6/161C cells
(48/48), with recorded candidate adapter/model identities.
The complete reference suites are separate qualification gates;
the candidates are not installed over models used by a running
sweep. Historical measurement identities remain distinct.

### Native RTL warning policy (2026-12-23)

The PDP-6/161C, KA10/MA10 and KA10/161C native model builds use
fatal Verilator diagnostics except for ASCRANGE. Ascending bit
ranges preserve DEC's most-significant-bit-first numbering;
they must not be reversed to satisfy a lint convention. No
blanket nonfatal-warning option is used.

The Basilisk Verilator 5.048 build initially emitted 456
diagnostics across these three models: 279 ASCRANGE, 70
PINMISSING, 35 WIDTHEXPAND, 65 WIDTHTRUNC, and 7 MULTIDRIVEN.
The latter four classes were addressed in fpdpga db8429f and
daimos-tools d59f230. Unused output ports are explicit; bus
values, carry widths, address indices and bit selections
have their intended widths. Simulation-only PDP-6 power-on
reset and normal clock updates now have a single owning process
for each affected register. Hardware clock logic, DEC bit
numbering, memory sizes and delay constants are retained.

All three models and the host-tool installation completed
without emitted warnings. Candidate regression results:
32/32 installed-core fetch controls, 15/15 PDP-6 batch
controls, 14/14 full-pair DIV/DIVI configurations, and both
KA10 batch reference suites passed. The KA10 runs used the
SIMH oracle and timing assertions; the optional PCjs comparison
was not run. The tested binaries and model identities were
installed and compared byte-for-byte on Basilisk. Build and
reference logs are local to that host; the completed original
full-sweep archive was not modified or rerun. These results do
not independently qualify synthesis, physical hardware, reset
during an executing instruction, or previously unqualified
instruction/control states.
