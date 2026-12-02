# KA10/KI10 installed nominal timing models, December 2026

## Production entry points

The shared p10perf analyzer remains v10. The installed
p10run-js-v1 runner selects p10perf-ka10-v3.cjs and
p10perf-ki10-v2.cjs. Existing opt-in environment variables
and report schemas remain unchanged (KA10 protocol V2,
KI10 protocol V1). Source-derived model hashes change;
generate new comparison baselines. Do not compare profiles
from different model hashes.

    export TMPDIR=${TMPDIR:-$HOME/tmp}
    P10PERF_KA_V1=1 p10run --machine ka10 --emulator pcjs \
        --mode deposit --workdir "$TMPDIR/ka10-perf-v3" probe.s
    p10perf report "$TMPDIR/ka10-perf-v3/guest.report.txt"

    P10PERF_KI_V1=1 p10run --machine ki10 --emulator pdp10-js \
        --mode deposit --workdir "$TMPDIR/ki10-perf-v2" probe.s
    p10perf report "$TMPDIR/ki10-perf-v2/guest.report.txt"

Use unique workdirs for repeated runs. JSON reports and
same-workload comparisons remain available. Neither model
is a physical hardware calibration.

## KA10 v3

DEC-10-HGAA-D (May 1968), pp. 2-56 and 2-61:
JFFO 2190 ns plus 200 ns times the leading zero count
modulo 18; JRA 2920 ns for a core restore source.
The observer checks actual source accesses, accumulator
result and control transfer. Ordinary address-chain
timing is added separately. Indexed JRA in the regression
takes 3200 ns; zero and one-bit JFFO together take 7780 ns.
Fast-memory JRA restore source is not priced. UFA and DFN
are unimplemented in the installed PCjs CPU, not simply
missing timing constants. Existing floating subset and
other unsupported KA10 paths remain as documented.

## KI10 v2

Reference: DEC AA-H391A-TK (June 1982), D-5--D-9.
D-6 and D-7 published nominal execution ranges are used
without replacing them by fitted point estimates. D-5
assumes conflict-free ME10/MF10 1 us core and excludes
the separately overlapped 890 ns instruction fetch.
The existing fetch model retains a 0..890 ns residual
allowance for newly priced special paths. Reported ranges
are nominal estimates, not physical hardware bounds.

The optional headless observer callback records actual
non-EA virtual reads; the instruction fetch precedes
the decode callback and is excluded from operand
accounting. The existing EA observation keeps the
outer address separate from a byte pointer's inner
address. No extra guest reads, per-instruction log,
or persistent opcode counter arrays are introduced.
Disabled profiling still installs no hooks.

Supported new paths include:

- IBP, LDB, DPB, ILDB and IDPB with ordinary valid local
  pointers in core, and data in core for byte transfers.
  The observed pointer read and data address must agree.
  Indexed/indirect inner pointers, fast-memory pointers,
  overlapping pointer/data addresses and noncanonical
  byte fields remain unpriced.
- BLT: 1350 ns startup and 1590 ns/word core-to-core,
  1210 ns/word AC-to-core or 1420 ns/word core-to-AC.
  Count is derived from the initial pointer and final
  destination and checked against observed read count.
  No AC-to-AC, class crossing, wraparound or pointer-AC
  aliasing is priced. Three core-to-core transfers take
  6120 ns, two AC-to-core transfers 3770 ns.
- Positive nonoverflowing double-word integer DIV forms:
  the original per-mode intervals, e.g. DIVI 7290..7700 ns.
- Single-precision floating ranges for positive normalized
  operands, restricted exponent ranges and ordinary
  core-memory or immediate forms. FADL, FSBL and FMPL
  are eligible; FDVL remains unpriced. Cancellation,
  negative/unnormalized and exception paths are not
  generally modeled. The checks are eligibility guards,
  not a second implementation of guest arithmetic.
- DFAD, DFSB, DFMP, DFDV for positive normalized operands,
  ordinary consecutive core words, and restricted exponent
  ranges. DFDV 14880..15240 ns. Exceptional division and
  negative floating operand timing remain open.
- Core DMOVE/DMOVEM, positive-input DMOVN/DMOVNM, FIX,
  FIXR, positive FLTR, canonical FSC and the restricted
  DFN/UFA E=A+1 configurations stated in D-5.
- JRA 1590 ns from a core restore source; indexed JRA
  adds 60+120 ns per D-5, for 1770 ns in the test.

Final-index corrections for newly priced multi-stage
paths other than JRA remain unpriced. Outer indirect
address cycles retain their existing accounting.
Unsupported conditions are not assigned zero cost:
the report retains incomplete coverage and refuses
a complete elapsed-time comparison.

## Installation and verification

All seven installed suites passed: KA10 v1, KA10 v2,
KA10 floating, KA10 control, KI10 v1, KI10 v2, reference v1.
The twelve new KI10 fixtures verify actual guest output
and opcode intervals, including a fast-pointer unpriced
control. During development the first new read observer
incorrectly counted the instruction fetch; excluding it
before decode fixed the accounting. The unsupported-byte
fixture's expected octal value was also corrected from
101 to 102; no emulator workaround was made.

Tool commits:
    daimos-tools 256de29 (KA10), d0de4d6 (KI10)
    pdp10-js 694cbb2
    pdp10-testkit 7b12484d (KA10), 9e962985 (KI10)

Ownership audit: 638 scripts, zero issues.
The installed runtime snapshot pdp10-js-v2.KahpH92f
retains the previous installed CPU sources exactly and
adds only the committed node.js observer change.
Unrelated worktree fpp10.js and pdp10.js changes were
not installed. Existing concurrent CTY runner changes
were retained in the installed runner and excluded
from these commits.

Evidence:
HOME/tmp/p10run-backend-regression-v1.nkiuqqik
HOME/tmp/p10run-backend-regression-v1.oag4xgfj
Private candidate:
HOME/tmp/p10perf-ki10-v2.sP1qKT21
Previous installation:
HOME/tmp/p10perf-ki10-install-v2.4ecT78r2
HOME/tmp/p10perf-ka10-install-v3.5MJuwVwl

Installed KI10 module SHA256:
42d8246646677e3ef6ee5b5a0d634c6c84c315ea65871a1f26d7b49b4828cb94
Installed runner SHA256:
f7b1ba065d931483ba6841ee5fc7f487b91f8a1ebb58024d7dd03cbcb5c801f8

The installed models support useful nominal profiles;
unsupported operands, paging, interrupts, I/O, memory
contention and exact fetch scheduling remain limitations.
KS10 full calibration is deferred at user direction.
KL10 remains the next processor expansion after this
KA10/KI10 production milestone.
