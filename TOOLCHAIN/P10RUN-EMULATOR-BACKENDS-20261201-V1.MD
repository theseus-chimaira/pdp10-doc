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

    ./run-misc-tests.sh run-id p10run-backends-v1 --manual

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
freestanding build; see PDP10-COMMON-FREESTANDING-LIBC-20261201-V3.MD.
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
