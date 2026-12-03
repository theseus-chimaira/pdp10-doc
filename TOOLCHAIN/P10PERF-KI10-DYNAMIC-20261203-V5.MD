# p10perf KI10 nominal timing v5 (2026-12-03)

## Scope

This version changes successor instruction-fetch timing only.
The v4 instruction execution intervals, priced instruction domain,
address corrections, model activation and report schema are unchanged.
The model remains a nominal estimate for the conflict-free ME10/MF10
1 us core configuration of DEC AA-H391A-TK (June 1982), D-5--D-9.
It is not a calibrated memory-bus or cycle-exact simulation.

## Residual instruction fetch

D-5 states that even the latest ordinary fetch (BLT is the example)
overlaps the preceding instruction by at least 87 ns. The nominal
890 ns fetch therefore has a maximum residual of 803 ns on priced
ordinary paths. The initial fetch and unsupported-instruction allowance
remain unchanged; the terminal HALT fetch is not charged.

D-9 identifies the late fetch triggers. For the supported arithmetic
test/control paths without a final memory result, AOBJP/AOBJN, JSP,
PUSHJ and POPJ, the fetch begins at the end of execution, leaving
the common 87 ns completion stage to overlap, hence a residual of
803 ns. PUSHJ's stack write is part of its execution stage. Logical
tests other than never-skip forms and JRA trigger 110 ns earlier,
giving a nominal residual of 693 ns. No exact JRST trigger is inferred.

For supported ordinary final core stores, D-5 disallows overlapping
the next fetch data-bus access with the operand write. To avoid
assuming that fetch setup was completed, retain a nominal interval.
The maximum possible overlap in the conservative D-9 derivation is
175 ns of fetch setup plus the 60 ns post-acknowledgement stage,
170 ns for an ordinary result (280 ns with a second accumulator
result), and the common 87 ns completion stage. Thus the residual
intervals are 398..803 ns and 288..803 ns respectively. This uses the
longer flowchart completion path rather than assuming the D-5 typical
147 ns after write access. These are bounds within this nominal
flowchart model, not measured physical bounds. Fast-result storage
and unspecified multi-stage paths retain the broader allowance unless
an independently supported trigger applies.

For LDB and ILDB, D-8 group 1 starts the next fetch during the second
operand-address phase, 43 ns after the read-request setup. Even a
fast-memory data read leaves at least 235-43+28+610+87 = 917 ns
before completion (D-8/D-9). The entire nominal 890 ns successor
fetch fits. ILDB's pointer write occurs in the earlier phase.
The existing observed pointer/data read and address checks remain
required. IBP and deposit paths with a final core write use the
ordinary core-store interval. The execution ranges for LDB/ILDB,
DPB/IDPB are unchanged; the position-dependent D-9 stages have not
yet been reconciled with the published D-6 range endpoints.

## Validation

All 80 registered base-family runtime fixtures ran with GCC O0/O2
and KCC noopt/opt. All 320 cells passed with complete timing profiles.
Every opcode bucket, execution interval total, and instruction count
matches the v4 sweep. No additional guest reads, tracing or profiler
counter allocations are introduced.

| Metric | v4 | v5 |
| --- | ---: | ---: |
| Passed semantic cells | 320 | 320 |
| Priced/executed instructions | 624894/624894 | 624894/624894 |
| Aggregate execution interval width (ns) | 44720600 | 44720600 |
| Aggregate fetch interval width (ns) | 235276840 | 73356526 |
| Aggregate combined interval width (ns) | 279997440 | 118077126 |
| Conclusive GCC improvements | 74/80 | 77/80 |
| Conclusive KCC improvements | 41/80 | 74/80 |
| Inconclusive pairs | 45 | 9 |
| Conclusive regressions | 0 | 0 |

Comparison classifications use the minimum and maximum nominal
elapsed times of equivalent workloads within each model identity,
not elapsed-time comparisons between v4 and v5. Aggregate interval
width is a discrimination metric, not a physical timing error estimate.

The new testkit suite `tools/test-p10perf-ki10-v5.py` exercises ten
actual guest programs: comparison/conditional jump, logical skip,
JRST conservative allowance, core store, core and fast LDB, core
ILDB, core DPB, and PUSHJ/POPJ. It checks guest result words, executed
instruction counts, complete profiles and exact expected aggregate
fetch interval endpoints. All five KI10 timing suites and the
92,163-case shift-count oracle pass against the staged v5 runner.

The remaining inconclusive pairs are:

- GCC: runtime-reduce-c9-sign, runtime-reduce-dimode-divmod-arbitrary,
  runtime-reduce-local-char9-b1.
- KCC: runtime-movdi-unused-half, runtime-partial-arg-push,
  runtime-reduce-dimode-compare-basic,
  runtime-reduce-dimode-compare-boundary,
  runtime-reduce-dimode-divmod-arbitrary,
  runtime-reduce-dimode-mul-basic.

## Installation and limitations

The installed runner selects `p10perf-ki10-v5.cjs` with the existing
`P10PERF_KI_V1=1` switch. Source commit: 0fa523e. The installed CPU
snapshot is unchanged from v4. The shared runner retains its earlier
uncommitted CTY/timer work; only KI10 model selection is changed by
this commit. The KA10 and KI10 model hashes include the shared runner,
so regenerate comparison baselines when using this installation.

Model identity:

    ca3d9be7710f3f0005b5b576b2ede0935a1d4f42e7718b95a572f53e2adebcd0

Installed SHA256:

    p10perf-ki10-v5.cjs  8cc80ddcbcdec71e5f38b091fe70428abbb6d1aa10212e1c6ff283d62595c48c
    p10run-js-v1         200a46217f6661c452983def0dc83fc03d83636a14dfe7aa808883268ce6c647

Evidence directories under HOME/tmp:

    p10perf-ki10-timing-v4.3enoODk9    v4 baseline
    p10perf-ki10-fetch-v5.U80TChN9     v5 sweep and regression logs
    p10perf-ki10-install-v5.okDiM6Vb   previous installed runner backup

The earlier ASHC -256 cross-backend discrepancy remains open.
A scan of the bundled DBKA diagnostic instruction words did not
locate a direct, unindexed ASHC test of that boundary. This does not
exclude indexed or indirect diagnostic cases. DBKAJ supplies direct
evidence for ROT/ROTC, not ASHC. No new CPU changes were made.

KI10 is ready for the sampled compiler workloads. The nine unresolved
comparisons remain explicitly inconclusive; timing refinements should
be driven by relevant additional workloads rather than unsupported
point estimates. The next production CPU timing priority is KS10.
Optional guest stack profiling remains deferred until all five CPU
timing milestones are complete.
