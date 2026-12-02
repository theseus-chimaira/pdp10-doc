# p10perf KI10 dynamic nominal timing (2026-12-02)

## Usage

    P10PERF_KI_V1=1 p10run --machine ki10 --emulator pdp10-js \
        --mode deposit --workdir "$TMPDIR/ki-perf-v1" probe.s
    p10perf report "$TMPDIR/ki-perf-v1/guest.report.txt"
    p10perf report --json "$TMPDIR/ki-perf-v1/guest.report.txt"
    p10perf compare --same-workload old.report.txt new.report.txt

Install p10perf-v6.py, the batch runner, p10perf-ki10-v1.cjs
and a pdp10-js runtime with the opt-in instruction observer.
Earlier PDP-6 and KA10 profiles and historical references remain
supported. No guest code or CPU execution semantics are changed.

## Model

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

## Reports and comparisons

Reports expose execution min/max, residual fetch min/max, and
a nominal combined interval only for complete timing coverage.
Unpriced operations remain counted, not assigned zero cost.
Compare requires matching source-derived model identifiers,
complete profiles and independently checked equivalent workloads.
It reports an independent interval for percentage change and
returns 0 if all modeled changes satisfy the threshold, 1 if
all exceed it, 2 if inconclusive or invalid. Comparing two
identical non-degenerate ranges can therefore be inconclusive.

## Verification

The registered tools/test-p10perf-ki10-v1.py suite passed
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
