# P10PERF PDP-6 aggregate performance profiling

## Scope and usage

The standalone host analyzer belongs to daimos-tools
(p10perf.py, installed as bin/p10perf). The opt-in producer
is pdp6-aap-batch. The testkit owns the regression
tools/test-p10perf-aggregate.py, registered as manual p10perf-aggregate in
SPECIAL_TESTS.tsv. No broad correctness sweep is scheduled.

Example:

    P10PERF_AAP_V1=1 p10run --machine pdp6 --emulator aap \
        --mode deposit --workdir "$TMPDIR/perf-probe" \
        --expect got=25 probe.s
    p10perf report "$TMPDIR/perf-probe/guest.report.txt"
    p10perf report --json baseline.report.txt
    p10perf compare --same-workload baseline.report.txt candidate.report.txt
    p10perf reference

Use the actual report name returned by p10run if a different
--name is selected. Compare requires independently established
workload equivalence; the flag does not prove program semantics.
Both p10run reports must record a successful AAP PDP-6 HALT,
and both must carry the same model identifier. The default timing
gate permits equal or lower cost; --max-regression-pct sets an
explicit nonnegative tolerance. Exit status 1 denotes regression,
2 an invalid comparison. Counts are diagnostic, logical ticks are
the current cost criterion. Size and stack gates are not implemented
by this first version.

## Historical timing reference

DEC F-61, PDP-6 System Description (February 1964), printed p. 12,
table 2, PDF page 11:
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/brochures/F-61_PDP-6_Brochure_196402.pdf

The 23 class rows have been transcribed into the reference command
as machine-readable TSV, after inspecting the rendered original.
Fast means instruction and operands in fast memory; slow assumes
instruction and data in the same core module and allows an index
reference. Neither is an absolute bound. The source explicitly
warns against summing these values to predict program runtime.
BLT retains its variable n coefficient and shift cost refers to
18 bits. No one-number opcode weight has been inferred.

Source copy and rendered page:
HOME/tmp/p10perf-v1.mIqOX5O8/F-61-196402.pdf
HOME/tmp/p10perf-v1.mIqOX5O8/timing-table-v1.jpg

## Aggregate logical timing

The existing batch pulse observer accumulates the relative delays
of actually dispatched pulses when profiling is enabled. The
first IT0 starts a measured interval; the first ET0A identifies
the outer opcode. The next IT0 closes the interval. Nested XCT,
BLT continuations and byte continuations are charged to the outer
instruction. The terminal instruction is excluded, since its
next IT0 is absent. Initial power-clear time is not included.
No scheduler or CPU timing constants are changed.

The fixed 512-entry histogram stores a 64-bit count and cost per
opcode, with a small additional accumulator state, allocated only
on request (about 8 KiB host memory). Disabled profiling adds no
dynamic allocation or trace output. The batch protocol on stdout
is unchanged; summary records go to the backend diagnostics.

P10PERF_V1 carries the source-based model SHA256 and totals;
P10PERF_OP_V1 carries an octal opcode, count and accumulated
logical delay; P10PERF_END_V1 terminates the profile. The source
identifier includes generated core, adapter, loader header, memory
implementation and other build source inputs; it is not a physical
calibration or binary attestation. This version uses the batch
adapter's fixed core/fast-memory configuration.

Unsuccessful execution, missing instruction identification and
observed PI/UUO paths invalidate the profile. The reader rejects
incomplete, duplicate, inconsistent and unsuccessful profiles.
It distinguishes outer intervals from p10run dispatches, which
also count nested XCT and terminal HALT.

The old detailed trace utilities remain available for validation.
The aggregate path does not generate per-instruction trace files.

## Verification

A three-iteration arithmetic loop ran twice with exactly eight
complete intervals and 17355 logical ticks. Profiling disabled
produced the identical executable image and final result without
profile records. Nested XCT and a three-word BLT were verified as
one outer interval each; a step-limit run and malformed reports
were rejected. The CLI comparison tests cover equality, a
regression, an explicit tolerance, model mismatch and missing
workload attestation. Registry ownership audit passes.

Both KCC base PDP-6 modes passed the existing semantic regression
pdp10-wide-arithmetic-operators-v1.c:

| Metric | noopt | opt |
| --- | ---: | ---: |
| Complete outer intervals | 4362 | 4105 |
| Logical pulse-delay ticks | 10592212 | 10111353 |

The optimized workload reduced modeled ticks by 4.5397%.
These are not microseconds and not a general KCC speed verdict.

Evidence: HOME/tmp/p10perf-v1.mIqOX5O8
Candidate regression: HOME/tmp/p10run-backend-regression-v1.ol2uc284
Installed regression: HOME/tmp/p10run-backend-regression-v1.h736ipuu

Installed adapter SHA256:
c3989fff42a8f39aa2e1e16f6a89eac8c853970e436cca28ed04153738c22da4
Installed analyzer SHA256:
1fbf8d5fe5c7bbb6c02e3591d7cc6ac7d622bccc93f206dd215bf14942b29809

The previous installed AAP adapter is retained in the evidence
directory. No DAIMOS kernel code is changed.

## Next stages

Validate scheduler timing against controlled instruction sequences
and historical memory-cycle/pulse documentation. Establish physical
units, overlap, memory topology and operand-dependent timing before
publishing estimated physical execution times. Add verified
per-PC/function attribution, resident linked extent and stack
high-water measurement; integrate paired optimization comparisons
without scheduling a full semantic sweep. Extend to later CPUs only
after the PDP-6 measurements are trustworthy.

Installed backend compatibility check: all 82 existing checks passed
with profiling disabled. Evidence:
HOME/tmp/p10run-backend-regression-v1.kxawbiej.

2026-12-15: canonical aggregate, calibration, arithmetic and stack
regressions passed on the freshly built current AAP batch core and
current analyzer. Earlier revision labels and evidence below refer to
historical measurements, not required installation filenames. Evidence:
HOME/tmp/p10perf-common-consolidation.WmZTw4.
