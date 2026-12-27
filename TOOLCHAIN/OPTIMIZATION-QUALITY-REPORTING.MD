# Optimization Policy triage reporting

Use the testkit's `tools/report-optimization-quality.py` to triage
existing PDP-6/KA10 C semantic matrix archives. It delegates evidence
validation and acceptance decisions to the combined optimization audit;
it does not change compiler Policy or rerun guests.

    python3 tools/report-optimization-quality.py --run-dir "$RUN" \
        --out-dir "$REPORT" --near-pct 5

Repeat `--run-dir` for separate archives. Alternatively, supply existing
combined auditor output directories with repeated `--audit-dir`.
The output directory must not already exist. Existing auditor options
`--size-only`, `--strict-size`, `--require-stack` and
`--max-regression-pct` apply when analyzing run directories directly.

Comparisons vary only the main optimization mode for the same source,
compiler, CPU, family and run. Companion profiles, runtime library,
successful oracle, timing schema and clock model must match as required
by the existing auditor. KCC compares noopt to opt. GCC has four
size gates: O0 to O1, O0 to Os, O1 to Os, and O2 to Os.
Os must therefore be no larger than every other profile, with equality
allowed for ordinary workloads. O1-to-O2 object and resident size are
diagnostic only: O2 may trade code size for execution speed. O1-to-O2
timing remains a gate for matching measured timing evidence. The O2/Os
timing direction is instead Os to O2; O1-to-Os timing is diagnostic.
Peak stack retains its existing independent gates. The auditor does not compare unlike ABIs or unrelated
tests, or reinterpret unverified timings as zero. Saved command and
companion records are decoded strictly; arbitrary non-UTF-8 compiler
diagnostics elsewhere in a cell log do not invalidate runtime evidence.

The report contains separate TSV tables for Policy failures, failed
checkpoints, unverified comparisons and equal/near results, plus the
original complete auditor output. Object and resident sizes are 36-bit
target words; speed is measured matching logical guest ticks, not host
wall-clock time. Peak stack is separately reported. Near-equality is
absolute percent change from the baseline (default 5 percent); it is
diagnostic and may overlap a Policy failure. Exactly equal values have
their own classification. A primary assembly diff is generated once per
flagged pair when the archived text differs; identical text and missing
assembly are explicitly distinguished. Diffs are literal, not a proof of
machine-code equivalence. The exit status is 1 for reported failures,
2 for incomplete required evidence, 0 otherwise.

## Source-only sweep triage

    python3 tools/report-source-optimization.py --run-dir "$RUN" \
        --out-dir "$REPORT" --jobs 4

This is an offline assembly measurement for PDP-6 and KA10. It does
not recompile C or run guests. DOBJ text, data and BSS, including fixed
companions, are summed in 36-bit words. Its size comparisons use the
same four GCC gates and KCC gate as the runtime auditor. O0-to-O2
and O1-to-O2 size comparisons are supplementary, not additional gates.
The full comparisons table retains these diagnostics; size-regressions.tsv
(qualified by CPU) contains only size-gated regressions.
Profile-conditioned sources in OPTIMIZATION_PROFILE_SEMANTIC_ONLY.tsv
are excluded from equivalent-work resource comparisons. A separate
source-only result cannot establish correctness, linked resident RAM,
peak stack or guest timing, so object-word increases are triage
candidates, not accepted runtime Policy failures.

## Qualification (2026-12-19)

On the mobile DevSpace checkout, 80 selected regression sources yielded
804 passing PDP-6 AAP semantic cells in native/base GCC and KCC modes.
All 722 optimization pairs passed matched correctness checks, with
complete timing and stack measurements. Policy reported 613 metric
failures in 236 distinct pairs over 74 sources:

| Metric | GCC | KCC | Total |
| --- | ---: | ---: | ---: |
| Object words | 180 | 0 | 180 |
| Resident words | 181 | 0 | 181 |
| Logical ticks | 126 | 0 | 126 |
| Peak stack words | 122 | 4 | 126 |

The report has 1135 equal/near metric rows, 446 different and four
identical primary assembly pairs, and zero unverified required metrics.
The first 24-cell smoke run independently passed all Policy gates.
The registered reporter host test and original combined auditor test
passed. This is a selected PDP-6 run, not the interrupted full or soft
sweep on Trust and not a complete compiler qualification. No compiler
or assembler code changed.
