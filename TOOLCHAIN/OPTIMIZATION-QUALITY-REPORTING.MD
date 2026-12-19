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
by the existing auditor. KCC compares noopt/opt; GCC compares O0/O1,
O1/O2, Os/O2 and O0/Os. It does not compare unlike ABIs or unrelated
tests, or reinterpret unverified timings as zero.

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
