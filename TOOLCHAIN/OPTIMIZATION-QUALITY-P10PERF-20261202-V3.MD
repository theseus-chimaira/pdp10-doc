# Combined compiler optimization quality audit, version 3 (2026-12-02)

## Scope

The versioned testkit tool
tools/audit-optimization-quality-v3.py integrates the installed
p10perf reader with the existing object-size audit helpers.
The previous v2 SIMH auditor remains available unchanged.
V3 originally examined explicitly selected archived PDP-6 semantic
run directories. The current reader also admits KA10 and separate-unit
C semantic cells; see the archive reuse section below. It does not
recompile, execute guests, change the compiler matrix, or start a
full regression sweep.

The installed p10perf now reads schemas V1, V2 and V3.
Set P10PERF_AAP_V3=1 for new compiler measurements.
V3 includes the V2 memory request counters and an optional
stack measurement. Earlier profile formats remain readable.

## Running a focused optimization comparison

From the pdp10-testkit checkout, with PDP10_PREFIX set:

    export TMPDIR=${TMPDIR:-$HOME/tmp}
    mkdir -p "$TMPDIR"
    D=$(mktemp -d "$TMPDIR/optimization-regression-v3.XXXXXXXX")
    P10PERF_AAP_V3=1 P10_AAP_INTERLEAVE_V1=0 ./run-tests.sh \
        --emulator aap --compiler kcc --family base --cpu pdp6 \
        --opt opt,noopt --kind semantic \
        --source tests/semantic/regression/pdp10-wide-arithmetic-operators-v1.c \
        --out-dir "$D/run-v3" -j1
    python3 tools/audit-optimization-quality-v3.py \
        --run-dir "$D/run-v3-aap-v1" --require-stack \
        --out-dir "$D/audit-v3"

Use an explicit source list for a larger selected run.
For GCC, choose registered native/base profiles and the desired
optimization levels; e.g. the above arithmetic source is
registered for native GCC, with --opt o0,o1,o2,os.
Interleaved and non-interleaved runs must be compared separately.
The auditor accepts repeated --run-dir arguments without mixing
cells across runs. Its output directory must be new.

## Measurements and acceptance

- Object words = primary archived DOBJ text + data + BSS.
- Linked resident words = DXR initialized image + reserved BSS.
  Neither container overhead nor relocation bitmap counts as RAM.
  Reserved stack is already in BSS; do not add peak stack to it.
- Peak AC17 stack words: observed high-water at instruction
  boundaries (including XCT dispatch), not all transient internal
  pulse states, memory touches, heap usage or total physical RAM.
- Complete outer instruction intervals, logical scheduler ticks,
  per-opcode costs, and six memory request classes.
- Nominal memory-service demand is diagnostic, not elapsed time.

Successful semantic checkpoints, fresh archived objects/images
and valid HALT profiles are required for measured comparisons.
Matching runtime-library digest, named oracle with matching
observed values, schema and model identity are checked. Historical
archives lack compiler/source hashes; per-run pairing is not
cryptographic proof of identical compiler/source provenance.

KCC compares noopt to opt. GCC compares O0/O1, O1/Os, O1/O2,
Os/O2, and O0/Os where those pairs exist. For O1 to Os, object and
linked resident words and peak stack words must not increase; logical
ticks are diagnostic because Os prioritizes RAM. Missing stack evidence
in that comparison is unverified unless --size-only is requested.
For Os/O2, size is compared from O2 to Os (object words, linked resident
words and diagnostic text words), while execution ticks and measured stack
retain the Os to O2 comparison. In particular, Os must be no larger
than O0, O1 or O2 for each comparable workload. The required size
directions are O0 to O1, O0 to Os, O1 to Os, and O2 to Os.
O1-to-O2 object and resident size are diagnostic only because O2 may
trade size for speed; the O1-to-O2 correctness, timing and independent
peak-stack rules are unchanged. The source-only reporting tool uses
these same size gates. O0-to-O2 and O1-to-O2 size comparisons are
supplementary diagnostics, not required size gates. Required object size, linked size,
stack and logical ticks must not increase in their respective
comparison directions. Equality is allowed for general workloads. --strict-size requires object shrinkage for the
principal noopt/opt and O0/Os comparisons. The explicit option
--max-regression-pct allows a positive timing tolerance only;
it does not relax memory gates. Use --require-stack to make
missing or unverified stack evidence a blocking outcome.
Older V1/V2 reports can otherwise be audited without stack data.

When a test deliberately selects different C source by optimization
profile, a resource comparison is not equivalent-work evidence.
pdp10-testkit/OPTIMIZATION_PROFILE_SEMANTIC_ONLY.tsv explicitly names
the source, compiler and reason for each such exception. The V3 auditor
still requires semantic correctness for both profiles; it excludes
only the resource comparison. This is separate from cross-compiler
exceptions and must not be used to suppress a genuine optimization
regression. The initial entry is GCC's 20010119-1.c, in which
__OPTIMIZE__ selects a different function body.

The output includes cells.tsv, comparisons.tsv, opcodes.tsv,
acceptance-failures.tsv, acceptance-unverified.tsv, summary.txt.
Exit 0 = all required comparisons passed; 1 = at least one
regression/correctness failure; 2 = incomplete/invalid evidence.
An empty or incompatible archive cannot pass by omission.

## Stack implementation

The batch adapter recognizes the standard testkit startup:
MOVEI 17,base-1 followed by HRLI 17,-capacity. It observes
completion of these two instructions and requires the expected
initial AC17 value. Each subsequent observed instruction boundary
must have a right-half top address within the reservation and a
left-half count consistent with its depth. The peak is maintained
in constant-sized host profiler state. Unknown startup and invalid
pointer states produce an unavailable stack record, not zero.
The auditor independently validates the linked startup and that
the entire declared reservation lies within DXR BSS.

The profile adds P10PERF_STACK_V3 capacity peak, or
P10PERF_STACK_V3 unavailable. No guest instrumentation, no target
RAM overhead, and no new simulated pulses. The optional profiler
state grows by six integer fields. V1/V2 output schemas remain
unchanged when V3 is not requested. Source model IDs change with
the rebuilt adapter; old and new binaries must not be mixed.
No change to the native APR or memory implementation.

## Validation

Controlled stack fixture: one PUSHJ and two PUSH operations
give exactly 3 peak words in a 16-word reservation. Repeated
runs agree; V2 and V3 have identical logical timing and memory
counts. Unknown startup and invalid left-half count are rejected
for stack measurement. Malformed stack records are rejected.

The new host auditor test verifies equality versus strict size,
stack/size/timing regressions, explicit timing tolerance,
missing profiles, model/schema/library/oracle mismatch,
incorrect linked stack reservation, duplicate cells and
failed checkpoints without assembly. CLI exit codes are tested.
The previous v2 auditor test remains green. All three previous
p10perf suites and all 82 installed backend compatibility
checks pass. Script ownership audit has zero issues.

Actual selected compiler fixture:
tests/semantic/regression/pdp10-wide-arithmetic-operators-v1.c.
All six cells pass semantic execution (KCC base, GCC native).

| Compiler/mode | Object words | Linked words | Peak AC17 words | Logical ticks |
| --- | ---: | ---: | ---: | ---: |
| KCC noopt | 1318 | 1843 | 21 | 30007014 |
| KCC opt | 1118 | 1643 | 21 | 28651801 |
| GCC O0 | 799 | 1487 | 39 | 30066317 |
| GCC O1 | 432 | 1120 | 31 | 19085670 |
| GCC O2 | 428 | 1116 | 31 | 18874290 |
| GCC Os | 429 | 1117 | 31 | 18828630 |

KCC passes all five required comparisons. GCC produces
one modeled timing regression (Os to O2, +0.242503 percent)
and no required memory or correctness regression. It
correctly exits 1 with no unverified required measurements.
Do not infer physical performance at this precision:
the independent 3--5 percent calibration target remains open.
The first attempted GCC base selection had zero registered
cells; it was not treated as a successful benchmark. The
registered native profiles were used instead.

Evidence: HOME/tmp/optimization-audit-v3.ZmsB8sfZ
- kcc-combined-v3, gcc-combined-v3: complete audit tables
- report-v3: earlier V2 archive tests in both memory modes
- installed-test-*.log and installed-backends-v3.log
- installed stack tests: HOME/tmp/p10run-backend-regression-v1.fadxhmq0
- installed backend compatibility: HOME/tmp/p10run-backend-regression-v1.lcvzwti3

Installed SHA256:
p10perf:
70013a3ea7db6bcf0598159e545ea447c3760a83ce693fb6749021cc5833acf5
pdp6-aap-batch-v1:
9fdceeba26e5cf3bd563a3dba1773428e24e7a0c3940969c41a45c21229f9b09

The combined analyzer is ready for explicitly selected compiler
optimization regressions. A complete optimization sweep was
not launched. Exact whole-system physical RAM usage and timing
remain outside the measurement scope.

## Regular matrix archive reuse (2026-12-17)

The existing auditor reads ordinary PDP-6/KA10 compiler matrix
checkpoints and their archived object, image, report and command
artifacts. No additional compiler matrix or guest runner is used.
The main optimization varies while each ordered companion compiler/
optimization profile remains fixed in the comparison family. All
declared primary and companion DOBJ section extents contribute to
object words; their sum is reported separately from the linked
resident image. Source/profile declarations must match the archived
command, and fixed companion object digests must match across each
optimization comparison. This avoids silently comparing different
provider code. Library digest and named successful HALT oracle are
required, including actual SIMH expected-word readbacks. Historical
archives still lack full source/compiler provenance hashes.

The current uncompressed canonical DXR header uses TEXT,,STACK;
the earlier TX2 metadata and two-word format remain readable. The
auditor verifies metadata and image extents before using resident
words. Resident words remain initialized image plus reserved BSS
of the bare-machine test; the DXR stack policy field is not added
again to that measurement.

Use --size-only for ordinary archives without clock or stack
instrumentation. This explicitly selects correctness and memory
gates, not a passing timing audit. The default retains timing gates.
The installed p10perf reader accepts ordinary KA10 RTL MA10 and
161C reports with distinct model identities and IT0 schemas.
It validates completed intervals, HALT, totals and MA10 grant
aggregates; unsupported PI/UUO/fetch-fault records are rejected.
IT0 ticks are experimental simulated clock counts, not calibrated
physical elapsed time. The grant-to-grant totals are not substituted
for IT0 timing. Comparisons never mix the two memory models.

Example from pdp10-testkit (RUN is the existing matrix output directory):

    python3 tools/audit-optimization-quality-v3.py \
        --run-dir "$RUN" --run-dir "$RUN-aap-v1" \
        --run-dir "$RUN-pcjs-v1" --run-dir "$RUN-pdp6-rtl-v1" \
        --run-dir "$RUN-ka10-rtl-ma10-v1" \
        --run-dir "$RUN-ka10-rtl-161c-v1" \
        --size-only --out-dir "$AUDIT"

Omit --size-only for archives with verified timing, e.g. select
the two KA10 RTL run directories. At the time of this archive
measurement, the per-compiler policy still applied the nonincrease
comparison from Os to O2 to all metrics. The December 20 correction
reverses this pair for size metrics only; the historic counts below
are retained as originally measured, not current gate verdicts.
No cross-compiler optimization comparison is inferred from shared
semantic tests. Existing cross-compiler source policy manifests
are unchanged. Standalone assembly has no caller optimization and
is outside this C optimization audit.

The already completed 391-cell archive in
HOME/tmp/matrix-units.LfZkIGXW was reused without compilation or
guest execution: 384 C semantic cells and seven excluded standalone
assembly cells. All 384 C cells have verified oracles, archived
object extents and linked resident extents. All 318 semantic
optimization pairs pass correctness. Object words pass 241/318,
linked resident words pass 241/318, with 77 rule violations in each
metric (154 metric failures, zero unverified required metrics).
These are repeated observations across the backends, not 154
independent compiler bugs. They occur in the existing GCC O1/O2
and Os/O2 comparisons. The size-only audit exits 1 as required.

The 108 KA10 RTL C cells give 90 optimization pairs: 90/90
correctness, 68/90 each object/resident size, and 70/90 experimental
IT0 timing comparisons pass. 64 required metric failures include
44 size failures already represented in the six-backend size
audit; no required metric is unverified. AAP/PDP-6 RTL and other
unprofiled archive cells have no verified clock/stack measurement.
No new physical performance or compiler correctness conclusion
is drawn from these optimization policy violations.

Existing auditor v2/v3 and p10perf reference host tests pass.
Additional controls check multiple companion object sizes,
missing/changed companions, canonical and invalid DXR metadata,
wrong RTL totals/dispatches, wrong model and special control
records. The installed Charybdis reader and integrated auditor
produce byte-identical result tables to the isolated candidate.
No compiler, emulator CPU, matrix registration or special
registry changes; no commit/push/remote rollout. Evidence
HOME/tmp/matrix-optimization.LJubQmLB: installed-size,
installed-timing, installed-controls.log, reference.log, v2.log,
previous-p10perf. Optimize the reported cases using the existing
policy and individual generated code, rather than weakening the
acceptance rule to make an audit green.


## December 20 cross-profile size policy correction

The V3 auditor now reports baseline O2 and candidate Os for object
and resident word counts and diagnostic text size, correcting the
direction of the size objective. Timing remains Os to O2; measured
stack, correctness, provenance matching and tolerances are unchanged.
The size-only mode applies the same corrected direction. The V3
self-test covers equality, either direction of a size change,
a timing regression, stack regression and a failed semantic checkpoint.
The existing V2 self-test also passes.

Re-auditing the 216-cell PDP-6 AAP base/native O2/Os varargs and
component corpus from the qualified va_copy proof produces 108
correct semantic pairs, with full stack evidence and no unverified
required metrics. Both object and resident size have 31 improvements,
52 equalities and 25 violations; the old direction reported 31
violations. Timing remains 33 violations and measured stack 10
violations. There are 93 required metric violations instead of 105.
This is a correction to the interpretation of unchanged measurements,
not an additional compiler improvement.

Evidence: pdp10-testkit/workdir/optimization-report/pointer-pre-fix/
va-copy-proof-corrected-policy-audit.
