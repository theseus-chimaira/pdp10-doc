# KI10 dynamic nominal timing

The active model is `p10perf-ki10.cjs` in daimos-tools, selected by
`P10PERF_KI_V1=1`. Its nominal configuration is conflict-free ME10/MF10
1 us core. See [P10PERF.MD](P10PERF.MD) for model organization and
comparison requirements. These are historical qualification records,
not current installation instructions or calibrated physical timings.

## Initial nominal timing model

Historical record: 2026-12-02; original checkpoint V1.

### Usage

    P10PERF_KI_V1=1 p10run --machine ki10 --emulator pdp10-js \
        --mode deposit --workdir "$TMPDIR/ki-perf-v1" probe.s
    p10perf report "$TMPDIR/ki-perf-v1/guest.report.txt"
    p10perf report --json "$TMPDIR/ki-perf-v1/guest.report.txt"
    p10perf compare --same-workload old.report.txt new.report.txt

Install p10perf-v6.py, the batch runner, p10perf-ki10-v1.cjs
and a pdp10-js runtime with the opt-in instruction observer.
Earlier PDP-6 and KA10 profiles and historical references remain
supported. No guest code or CPU execution semantics are changed.

### Model

DEC AA-H391A-TK (June 1982), D-5--D-9, nominal calculated
timings. D-6 and D-7 were visually checked against rendered
original tables; D-8 and D-9 against rendered flowcharts.
The model assumes ME10/MF10 1 us core with no memory conflicts,
executive execution without paging, and instruction fetch from core.
It is not a physical timing calibration or a bus simulator.

Instruction costs exclude the nominal 890 ns instruction fetch.
The model adds the initial fetch, then the residual allowance
from each preceding instruction; the terminal HALT and its fetch
are excluded. For selected read-only group 1 and immediate group 2
paths the D-8 fetch trigger and rounded D-6/D-7 execution figures
give a nominal residual. Other paths retain an allowance of
0..890 ns. The model interval is an estimate under these declared
assumptions, not a guaranteed bound on hardware time.

Actual indexed address cycles, indirect address words, effective
address and operand are observed by optional wrappers in the
headless runtime. D-5 supplies 60 ns per index, 1020 ns per
unindexed indirect cycle and 1080 ns per indexed indirect cycle;
final-index corrections depend on the operand fetch path. D-9
supplies the 610 ns core and 235 ns fast read access figures.
D-5 supplies fast operand storage corrections. The current model
does not schedule inter-module or bus contention.

Published ranges remain ranges for multiply, supported shifts and
integer division. JFFO uses the observed leading-zero count
modulo 18 (D-9, 110 ns increment). The zero-divisor case uses the
published no-divide range; nonzero double-length DIV and the
signed IDIV overflow edge remain unpriced. Floating point,
byte operations, BLT, unusual shifts and unsupported control
paths are not priced. I/O, XCT, UUOs, interrupts and paging
invalidate the profile.

Four fixed 512-entry Float64Array counters use 16384 bytes
of host memory plus small fixed state. No trace files or extra
guest reads are required. No hooks are installed when disabled.
The profiler's execution overhead is not measured.

### Reports and comparisons

Reports expose execution min/max, residual fetch min/max, and
a nominal combined interval only for complete timing coverage.
Unpriced operations remain counted, not assigned zero cost.
Compare requires matching source-derived model identifiers,
complete profiles and independently checked equivalent workloads.
It reports an independent interval for percentage change and
returns 0 if all modeled changes satisfy the threshold, 1 if
all exceed it, 2 if inconclusive or invalid. Comparing two
identical non-degenerate ranges can therefore be inconclusive.

### Verification

The registered tools/test-p10perf-ki10-core.py suite passed
against the private candidate and installed executable.
The three-instruction direct fixture has 2020 ns execution,
2206 ns nominal residual/initial fetch and 4226 ns combined.
Indexed MOVE and indirect ADD have execution costs of 1320
and 2340 ns. Fast-memory MOVE and ADD have 885 and 945 ns.
The mixed core/fast indirect chain, JFFO, stack, multiply
ranges, divide by zero, incomplete coverage, repeatability,
disabled profiling and malformed report rejection all pass.
The initial stack fixture incorrectly expected TRNE to skip
on nonzero masked bits; corrected the test expectation, not
the emulator. Existing KA10 and reference suites pass;
14 archived successful PDP-6 profiles are identical under
v5 and v6. Test ownership audit reports zero issues.

The installed pdp10-js snapshot e9g8scgh retains the exact
previous installed CPU files from f2ark9pk and adds only
the committed headless observer. The inherited core snapshot
includes earlier unrelated arithmetic changes; do not identify
the whole snapshot with the observer commit. Uncommitted
worktree core changes were not installed by this task.

Sources:
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/TOPS10_softwareNotebooks/vol05/AA-H391A-TK_DECsystem-10_DECSYSTEM-20_Processor_Reference_Jun1982.pdf

Evidence: HOME/tmp/p10perf-reference-v1.G7oWLg0P/ki10-d6-small-v1.jpg,
ki10-d7-small-v1.jpg, ki10-d8-small-v1.jpg, ki10-d9-small-v1.jpg.
Private candidate HOME/tmp/p10perf-ki10-v1.hpL8Rope.
Previous installed tools retained at
HOME/tmp/p10perf-ki10-install-v1.JuaMJrQh.

Next: validate exact operand-dependent arithmetic and special
instruction stages, complete overlap scheduling, configurable
memory modules and paging, and real hardware calibration.

## Byte pointer timing coverage

Historical record: 2026-12-03; original checkpoint V3.

### Scope and assumptions

The installed runner selects `p10perf-ki10-v3.cjs`. Activation remains
`P10PERF_KI_V1=1`, and the analyzer schema is unchanged. The model
uses the calculated nominal instruction timings in DEC AA-H391A-TK
(June 1982), D-5--D-9, for conflict-free ME10/MF10 1 us core.
It retains execution intervals and separate residual instruction-fetch
allowances. These are nominal estimates, not hardware measurements.

### Timing coverage additions

The initial 320-cell compiler sweep exposed 20,388 unpriced instructions,
of which 19,900 were byte instructions. The new byte observer checks
the actual pointer read, P/S fields, increment and rollover, second
effective-address input and result, and observed data read. For indexed
inner pointers it observes the index accumulator at address calculation.
IBP does not interpret the pointer's I/X fields. Ordinary local indexed
byte operands and fast-memory pointers/data are supported; indirect
inner pointers, unsupported byte fields, pointer/data aliasing, and
restarted byte instructions remain unpriced. No extra guest memory
access or per-instruction log is introduced.

Use the D-5 indexing correction (60 ns per indexed operand address
calculation), D-9 fast read correction (235 instead of 610 ns), and
D-5 fast storage correction (-80 ns) for ordinary byte memory-result
phases. Apply corrections to the D-6 ranges, without substituting a
fitted operand-dependent cost. Ordinary indexed BLT adds the final
60 ns index correction once to its startup; the existing transfer
count and memory-class restrictions remain. The broad fetch allowance
is retained for these paths.

For signed DIV and DIVI register-result forms, exact host BigInt
arithmetic checks the 71-bit dividend (the low word's sign is redundant),
divisor, representable nonexceptional quotient and observed quotient
and remainder. Only eligible successful cases receive the D-7 ranges,
including the documented index and fast operand corrections. Other
division paths retain their existing restrictions. This check is not
a replacement for guest execution or an alternative CPU implementation.

Canonical zero-count shifts/rotates follow the zero-iteration left
path in D-9 and receive the D-7 nominal minimum of 1140 ns before
ordinary indexing corrections. Nonzero shift ranges are unchanged.

### Verification

All 80 registered base-family runtime fixtures executed on KI10 with
GCC O0/O2 and KCC noopt/opt. All 320 cells passed both before and after
the change; instruction counts agree.

| Metric | v2 | v3 |
| --- | ---: | ---: |
| Semantic cells passed | 320 | 320 |
| Executed instructions | 624894 | 624894 |
| Priced instructions | 604506 | 624894 |
| Complete timing profiles | 123 | 320 |

Unpriced v2 executions: IBP 9995, DPB 5884, LDB 3693, BLT 288,
ILDB 176, DIV 162, IDPB 152, LSH 34, DIVI 4. The intermediate
byte/BLT candidate left only the 200 DIV/DIVI/LSH executions.
All 320 final v3 profiles have the same model identity. No opcode
execution counts changed. Within that model, interval comparison
establishes improvement for 68/80 GCC pairs and 37/80 KCC pairs;
12 and 43 pairs respectively remain inconclusive, and none establishes
a regression. This is timing-only evidence, not a resident-size audit.

The three KI10 testkit suites passed against the staged runner. The
new v3 suite also passed against the installed runner. Seven new
fixtures check fast pointers, indexed pointers, fast data, indexed
BLT, signed DIV, indexed DIVI, and all six canonical zero shifts.
Older negative controls now use a canonical large shift and pointer/data
alias, both still outside the timing model. Ownership audit: 641 scripts,
zero issues.

### Open semantic issue and next work

The installed pdp10-js LSH implementation incorrectly handles positive
noncanonical EA 0400. `MOVEI 1,1; LSH 1,400` produces zero, whereas
DEC AA-H391A-TK p. 2-40 specifies the sign and low eight count bits,
so this positive count should be zero and AC1 should remain one.
Reproducer: HOME/tmp/p10run-backend-regression-v1.z8gn9sdp/
ki10-perf-unpriced/guest.report.txt. This is an existing emulator
semantic defect, not a timing-model correction. Audit/fix the shift
group before extending noncanonical counts. No emulator source changes
were installed in this task.

The largest remaining timing uncertainty is nonzero shift execution
and residual fetch overlap, followed by operand-dependent multiply.
Use the D-8/D-9 flowcharts and actual workloads to narrow intervals
without guessing midpoint costs. Complete coverage of the sampled
runtime group does not imply exhaustive ISA or adequate discrimination
for all optimization comparisons. Optional stack profiling remains
deferred until all five processor timing milestones are complete.

Evidence directories under HOME/tmp:

    p10perf-ki10-runtime-v3.EhKuFWIc       v2 baseline
    p10perf-ki10-byte-v3.mX68rGWY          intermediate byte/BLT sweep
    p10perf-ki10-final-v3.CkNXpKyj         final v3 sweep and tests
    p10perf-ki10-install-v3.pkHycqo8       previous installation backup

Final KI10 model identity:

    7ed8078a346e78ce8607dc524daf250b7ecb1c43ac08fba2b9573599b834244a

Installed SHA256:

    p10perf-ki10-v3.cjs  1c846c88be14547c1262b9687041e045f4565d2783924044e3f8d5c9f2005ac7
    p10run-js-v1         c5016f90aa7e4321281ad10137ec11f23c7a22d7016bbad546795b1c8f5b3265

The shared runner retains pre-existing CTY/timer worktree changes.
Only the KI10 model selection is changed by this task. Since the
runner participates in both processor model hashes, regenerate both
KI10 and KA10 comparison baselines when using this installation.

## Shift count semantics and timing

Historical record: 2026-12-03; original checkpoint V4.

### Shift/rotate semantics

DEC AA-H391A-TK (June 1982), p. 2-40, defines the shift count
using effective-address bit 18 and bits 28--35. The middle nine
bits do not participate. The installed pdp10-js LSH implementation
previously used the full effective address and incorrectly cleared
a nonzero accumulator for positive EA 0400. The shared decoder
now normalizes the sign and eight low bits for all six instructions.

The original KI10 DBKAJ diagnostic image bundled in pdp10-js
provides independent evidence for the signed-count boundary:
instruction addresses 034645, 034755, and 034765 check ROT 0400,
ROT 0400000 and ROTC 0400000. The latter two have the expected
results of right rotations by 256, not zero. The test data and
expected results are at 036650, 036656, 036671, 036702 and 036703.
The published DAKAJ source has corresponding tests 637, 650, 651.

Reference: https://www.pcjs.org/software/dec/pdp10/diag/ka10/dakaj/

The dedicated `tools/test-ki10-shift-count-v1.py` test executes
92,163 actual XCT cases, using an independent BigInt data oracle.
It covers every signed nine-bit count, three middle-bit patterns,
five operand pairs, all six shift/rotate instructions, direct and
indexed address formation, and accumulator-pair wraparound. It checks
result words and zero-count flag preservation, not every overflow flag.
The earlier ASHC word-arithmetic correction was committed separately
as a prerequisite for reproducibility. Other pre-existing ADD/SUB
and floating-point worktree changes are not part of these commits.
The test passes on a clean source snapshot with both shift commits,
on the full staged runtime, and on the installed runtime.

An independent replay of the pending shared ASHC test with a signed
nine-bit oracle passes on the corrected pdp10-js core. Installed
SIMH KA10/KI10 and PCjs KA10 instead leave the operand unchanged
for ASHC -256. The DBKAJ direct evidence is specifically ROT/ROTC;
the corrected ASHC semantics follow the general documented shift
count definition. Reconcile the cross-backend discrepancy with
additional hardware evidence. The existing uncommitted shared
test still assumes magnitude modulo 256, and was not changed in
this milestone. It is not a valid new-KI10 boundary oracle.

### Timing refinement

The model retains the v3 canonical-count eligibility domain
(-35..35 for single-word and -71..71 for combined shifts),
independent of the now broader correct execution semantics.
Zero count retains the 1140 ns nominal execution time.
For other ordinary shifts use the D-7 published endpoints and
D-8/D-9 shift-loop stages: 110 ns per left shift place or per
two right shift places, with odd right counts rounded up.
The table-derived count-conditioned interval anchors the minimum
at the first step and the maximum at the largest admitted count.
The explicit flowchart path estimate uses the zero path base,
110 ns left or 220 ns right nonzero setup, 110 ns per step,
and the 220 ns second-AC store for combined operations. Retain the
envelope of both nominal estimates because the rounded D-7 table
and the D-9 stages do not exactly agree. In particular some right
or combined endpoint upper estimates exceed the published table
endpoint. This is not a calibrated physical timing bound.

For example, direct LSH 18 decimal changes from 1140..5100 ns
to 3010..3230 ns; LSH -18 changes from 1190..3170 ns to
2070..2350 ns. Index and indirect adjustments remain separate.
Noncanonical and large-count timing paths remain unpriced.

D-8 includes shift/rotate in group 2 and register-result MUL,
IMUL, DIV and IDIV in the relevant group 1 or group 2 early fetch
paths. Model their residual fetch with the existing D-8 trigger
calculation. For successful register DIV the entire fetch fits
within even the minimum execution time. Multiply and divide
execution intervals remain unchanged. No general store/branch
fetch overlap or memory contention estimate was introduced.

### Verification

All 320 registered base-family runtime cells (80 fixtures, GCC
O0/O2 and KCC noopt/opt) pass on the corrected staged CPU and
v4 timing model. All instruction and opcode counts agree with v3.

| Metric | v3 | v4 |
| --- | ---: | ---: |
| Semantic cells passed | 320 | 320 |
| Executed and priced instructions | 624894 | 624894 |
| Complete timing profiles | 320 | 320 |
| Sum of execution interval widths (ns) | 187456820 | 44720600 |
| Sum of fetch interval widths (ns) | 283101880 | 235276840 |
| Sum of combined interval widths (ns) | 470558700 | 279997440 |
| GCC conclusive improvements | 68/80 | 74/80 |
| KCC conclusive improvements | 37/80 | 41/80 |
| Inconclusive comparisons | 55 | 45 |
| Conclusive regressions | 0 | 0 |

The aggregate interval width decreases by 40.5 percent. These
figures summarize model discrimination, not physical accuracy.
Each comparison uses matching workloads within one model identity;
v3/v4 elapsed times are not compared as optimization baselines.
All four p10perf KI10 suites and the new semantic count suite pass
against the installed runtime. Five additional v4 report fixtures
check single/combined shift timing, multiply/IDIV and DIV overlap,
and corrected noncanonical execution with explicitly unpriced timing.

### Installation and reproducibility

The installed CPU alias points at `pdp10-js-v1.h_mk7kky`, retaining
the previous snapshot `pdp10-js-v2.KahpH92f`. The installed snapshot
contains the existing uncommitted ADD/SUB and floating-point changes
already present in that previous snapshot; provenance is recorded in
`P10PERF-SHIFT-DECODER-v1.txt`. Source commits are 2c086fe (ASHC
prerequisite) and 6bc3226 (shift decode). The timing-model source
commit is 3bef0c3. The installed shared runner retains its earlier
uncommitted CTY/timer work. Only KI10 selection changed in this task.
Both KI10 and KA10 model identities include the shared runner,
so regenerate comparison baselines when using this installation.

Model identity:

    3d796121e33fc28c95e9acaeea3b6271afffa2beb0482ff2b1951a35d9ab2481

Installed SHA256:

    pdp10.js                 341801f06e298d73f8c0ea9ac9522c7f9c687524740629fba141f04e3924345c
    p10perf-ki10-v4.cjs        8649ade42ad1b816375bb6d38ca9759685c21e48b3299fb029eceac224a50982
    p10run-js-v1              54b4559247568e1b8d53af92e86ccd31f703c6102b65a419250142fac8807ea4

Evidence directories under HOME/tmp:

    ki10-shift-decode-v1.dZaUR4Gd       staged CPU and clean-source check
    ki10-ashc-oracle-v1.96RClYVz        independent shared-oracle replay
    p10run-backend-regression-v1.qoe810tn cross-backend discrepancy reports
    p10perf-ki10-final-v3.CkNXpKyj     v3 baseline
    p10perf-ki10-timing-v4.3enoODk9    v4 compiler sweep and installed tests
    p10perf-ki10-install-v4.ZMYVGm32   previous runner backup

### Remaining work

Residual fetch width (235.28 ms summed over the test cells) is
now the main source of uncertainty. Byte LDB/DPB ranges account
for another 26.90 ms of execution width, ahead of multiply.
Prioritize fetch overlap on store, control and stack paths and
position-dependent byte timing, using D-5--D-9 rather than arbitrary
midpoints. Continue CPU timing milestones before adding stack
profiling. The 45 inconclusive comparisons remain explicit.

## Residual instruction fetch

Historical record: 2026-12-03; original checkpoint V5.

### Scope

This version changes successor instruction-fetch timing only.
The v4 instruction execution intervals, priced instruction domain,
address corrections, model activation and report schema are unchanged.
The model remains a nominal estimate for the conflict-free ME10/MF10
1 us core configuration of DEC AA-H391A-TK (June 1982), D-5--D-9.
It is not a calibrated memory-bus or cycle-exact simulation.

### Residual instruction fetch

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

### Validation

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

The new testkit suite `tools/test-p10perf-ki10-fetch-overlap.py` exercises ten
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

### Installation and limitations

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
