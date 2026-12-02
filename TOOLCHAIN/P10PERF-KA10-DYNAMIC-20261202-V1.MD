# p10perf KA10 dynamic nominal timing (2026-12-02)

## Usage

p10perf-v5.py reads the new optional PCjs timing profile. Install
the analyzer, p10run-js-v1 runner and p10perf-ka10-v1.cjs together
through daimos-tools. The original AAP profile versions and all
five historical reference datasets remain supported.

    P10PERF_KA_V1=1 p10run --machine ka10 --emulator pcjs \
        --mode deposit --workdir "$TMPDIR/ka-perf-v1" \
        --expect got=44 probe.s
    p10perf report "$TMPDIR/ka-perf-v1/guest.report.txt"
    p10perf report --json "$TMPDIR/ka-perf-v1/guest.report.txt"
    p10perf compare --same-workload baseline.report.txt candidate.report.txt

The report distinguishes nominal total and priced subtotal. The
comparison requires matching source-derived model identifiers,
complete timing coverage and independently established workload
equivalence. Incomplete runs and cross-model comparisons are
rejected. The terminal HALT is excluded. No guest semantics or
emulator timing constants are changed.

## Historical configuration and model

DEC-10-HGAA-D (May 1968), chapter 2 and Appendix C, pp. C4/C5:
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/KA10/DEC-10-HGAA-D_PDP-10_System_Reference_Manual_196805.pdf

The model uses unrestricted operation, code in a single MA10
1 us core module, KM10 fast accumulators. It uses chapter 2
whole-instruction nominal times, with documented fast-memory
operand corrections. Multiplication uses the zero-multiplier
baseline plus 130 ns per adjacent-bit transition (including
the sign bit and implicit zero below the least significant bit).
The shift group uses the published base and 150 ns per shift,
for canonical nonzero signed counts with magnitude <=255.

The original C4 and C5 rendered pages were inspected (PDF pages
130 and 131, one-based). The address-chain stage calculation
uses 170 ns setup, 550 ns core or 210 ns fast read access,
170 ns post-read delay, 280 ns per fast-register index,
90 ns indirect test and 20 ns final exit. Core requests wait
until the previous 1000 ns single-module cycle completes.
The direct unindexed core-fetch baseline is 1000 ns. Only the
difference from this baseline is added to chapter 2 instruction
costs. The assumed same-module wait is 20 ns for consecutive
unindexed core indirect reads, and vanishes if sufficient index
calculation time intervenes. Fast-memory reads do not occupy
the core module. The model assumes the published whole-instruction
costs already account for their ordinary operand and following
core-fetch waits; it is not a general bus simulator.

Supported: move/halfword, Boolean, logical test, add/subtract,
multiply, supported shifts, arithmetic test and jump, selected
control and core-stack instructions. Stack memory class and
multiply operands are observed from actual CPU accesses, not
inferred from a static instruction listing. Indexed and indirect
address chains use actual PCjs getOpcode steps. No extra guest
memory accesses are made to observe operands.

Unknown instruction costs are never filled with averages.
Division, byte instructions, floating point, BLT, other complex
control paths, relocated-user execution, code fetched from fast
memory, atypical shift counts and non-core stack cases remain
unpriced. XCT, UUO paths and actual interrupt dispatch invalidate
the profile. No physical timing accuracy is claimed. The 1968
model is intentionally not combined with the 1982 corrections
or other memory configurations.

Three fixed 512-entry Float64Array counters consume 12288 bytes
of host memory plus small fixed state. No per-instruction log
or guest RAM is required. No hooks are installed when profiling
is disabled. Host execution overhead has not been benchmarked.

## Verification

Registered testkit test tools/test-p10perf-ka10-v1.py passes
with a private candidate and installed tools. It checks actual
guest values and exact nominal model costs:

| Fixture | Nominal ns |
| --- | ---: |
| 11-instruction arithmetic loop | 24870 |
| Fast-memory arithmetic | 23940 |
| Indexed access | 6320 |
| Core-indirect access | 5680 |
| Mixed core/fast-memory indirect chain | 9300 |
| Stack and subroutine calls | 23950 |

Zero and all-ones multipliers are checked against the transition
formula. Repeated profiles are identical; disabled profiling
produces the same guest image/results without timing records.
Unpriced IDIVI yields a partial subtotal and is refused for
comparison. Tampered counts are rejected. The reference CLI
test and script ownership audit pass; 14 archived PDP-6 successful
reports produce identical JSON under v4 and v5.

Evidence:
HOME/tmp/p10perf-ka10-v1.YlrfoGs7 (private candidate)
HOME/tmp/p10run-backend-regression-v1.yoxi0046 (installed tests)
HOME/tmp/p10perf-reference-v1.G7oWLg0P/ka10-c4-v1.jpg
HOME/tmp/p10perf-reference-v1.G7oWLg0P/ka10-c5-v1.jpg

Previous installed analyzer and runner retained at:
HOME/tmp/p10perf-ka10-install-v1.3rGpy0iF

Installed hashes:
p10perf
9e32f77b0130d888aabd1632956931348fb83161f1b19c88c8a3324a8cea233b
p10perf-ka10-v1.cjs
f8be060e04fac7e9b21825887d323f6ffa601d17bbec8d75eee5016a4c137b38
p10run-js-v1
d49c9a9979cd841a81fa842f4c3a2a0f5085bfe560d6cdf802db795d060afb15

Concurrent CTY edits in the runner were already installed before
this work and are preserved in the candidate and installed runner.
Only the new profiling hunks were staged for the local commit.
No broad emulator regression or real KA10 hardware timing test
was run.

Next: validate additional instruction classes against the original
manual, including division exceptions, byte and BLT iterations;
expand to configurable memory topology and full instruction
boundary scheduling. Then implement the independent KI10 model
using its overlapped fetch and operand timing diagrams.
