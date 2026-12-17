# KA10 dynamic nominal timing

The active model is `p10perf-ka10.cjs` in daimos-tools, selected by
`P10PERF_KA_V1=1`. The nominal historical configuration is unrestricted
KA10 with one MA10 1 us core module and KM10 fast accumulators.
See [P10PERF.MD](P10PERF.MD) for current model organization and
comparison requirements. The records below are historical qualification
records; their installation commands and model hashes are not current
installation instructions.

## MA10 reference configuration and integration policy

The GCC-KA10 qualification uses one non-interleaved MA10 core memory
module and enabled KM10 fast accumulators. DEC-10-HGAA-D (May 1968),
pp. C4/C5, Chart 1, specifies the following nominal times (including
the stated cable delay for access times):

| Memory | Cycle (ns) | Read access (ns) | Write access (ns) |
| --- | ---: | ---: | ---: |
| MA10 | 1000 | 550 | 200 |
| KM10 | independent | 210 | 210 |

The published tolerances are +/-5 percent. Keep access latency separate
from module occupation, and represent read/pause/write as a held cycle,
not two independent memory requests. Index and accumulator operations
use their distinct fast-register paths in C4/C5. Do not multiply total
instruction times by a memory-speed ratio or subtract a fixed amount per
access: module contention and overlap affect the result.

Complete the nominal P10PERF model first. Then integrate the AAP KA10
Verilog CPU in fpdpga (ka10/ka10.v) and qualify the memory interface
against MA10 timing. Its original tb/tb_ka10.v uses a Type 161C memory
controller, not MA10. Reuse the backing RAM and compatible interface
logic, but use an MA10-specific cycle implementation if the controller
cannot represent MA10 by parameterization. Keep the existing PDP-6
controller and qualification unchanged. The FPGA's 50 MHz delay
quantization is a separate timing domain; check handshake ordering and
record model identity before comparing nominal and RTL times. SIMH is
the independent functional reference; PCjs is the third emulator.
Only after P10PERF and the emulator references are qualified should the
KA10-specific GCC cost model and optimization work begin. Physical
hardware is not an acceptance requirement.

### Qualified MA10 scalar timing stages (2026-12-15)

The canonical p10perf-ka10.cjs now shares a memoryAccess helper between
instruction/indirect fetch and scalar operand fetch/store. It keeps
separate access completion and MA10 bank-ready times; KM10 accesses do
not occupy the core bank. The C4/C5 stages replace the whole-instruction
tables for the ordinary, immediate and memory-store MOVE/MOVS/MOVN/MOVM
forms and ordinary/immediate ADD/SUB (16 opcodes). They retain the actual
observed address-chain state. For a core MOVEM the CPU store path ends
at 2000 ns; the next core fetch incurs 470 ns of residual bank occupancy,
giving the published 2470 ns interval. Fast-register operand access
uses Chart 1; internal AC source and destination stages remain distinct.
No new guest RAM, per-instruction log, report format or Policy is needed.

All six existing KA10 suites and the additional 28-instruction scalar
guest fixture pass against the source backend (24 guest runs total).
The fixture checks every migrated opcode's exact aggregate cost and
the stored word results. A bounded replay against the preceding model
agrees on all 10880 combinations of migrated opcode, fast/core E and
one- to four-stage indexed/indirect address chains. The reference CLI
and PDP-6 AAP aggregate suites also pass. Evidence:
HOME/tmp/ka10-ma10-stage.Z3xX6W. This is source qualification, not an
installation or a new full compiler matrix. The source-derived KA10
model hash changes even though these tested costs are unchanged.

At this checkpoint read/pause forms still used the published
whole-instruction costs. No general cross-instruction scheduler,
new MA10 RTL controller or validated peak-stack observer was claimed.

### Qualified nominal MA10 read/pause stages (2026-12-15)

DEC-10-HIAA-D, MA10 Core Memory Maintenance Manual, sections 4.4-4.5
(pp. 4-6 through 4-8), describes the destructive read, held memory
connection and processor write restart. PSE SYNC and PROC RS enable
the write phase and completion at T7. Reference:
https://bitsavers.computerhistory.org/www.computer.museum.uq.edu.au/pdf/DEC-10-HIAA-D%20MA10%20Core%20Memory%20Maintenance%20Manual.pdf

The nominal readPause/writeRestart helpers keep the core bank held
until the CPU returns the modified word. C4 specifies 260 ns setup,
550 ns MA10 read access and 160 ns post-read delay. C5 specifies a
260 ns read/pause store path. KM10 has no destructive core restore.
For core MOVES, the execution stage ends at 2270 ns; the published
2760 ns interval and 170 ns next-fetch setup imply an effective bank
release at 2930 ns, or 660 ns after execution. This is an inferred
CPU-visible nominal release delay, not a measured MA10 internal pulse
delay. Keep it separate from the 50 MHz RTL implementation. The MA10
manual text was accessible, but retrieval of its rendered figures
failed; independent signal-level qualification remains open.

The shared scalar stages now cover 41 opcodes: the previous 16 plus
MOVES/MOVSS/MOVNS/MOVMS, ADDM/ADDB/SUBM/SUBB, EXCH and all AOS/SOS
conditions. The new guest fixture checks 25 opcodes with both core
and fast E, including AC result, E result and skip outcome (150 word
assertions). Its initial run reached the shared default 100-step
budget; the complete fixture passes with an explicit 600-step bound.
All six KA10 suites (25 guest runs), the reference CLI and PDP-6
aggregate regression pass. All 27880 bounded scalar/address replay
combinations agree with the pre-stage model. Evidence:
HOME/tmp/ka10-ma10-pause.y5NndM. Source qualification only; no installation.
Remaining read/pause families, complete memory-access observation,
cross-instruction timing, peak stack and MA10 RTL remain open.

### Halfword and Boolean timing stages (2026-12-15)

The shared scalar path now covers 169 opcodes: 41 previous paths,
64 halfword transfers (500-577 octal), and 64 Boolean operations
(400-477 octal). DEC-10-HGAA-D pp. 2-3--2-9, 2-17--2-23 and C4/C5
distinguish operand fetch, AC input, full-word store and read/pause.
Halfword preserve modes need the old destination half; Z/O/E modes
do not. Boolean constant, AC-only, E-only and two-operand groups
select different fetch/store paths. The chapter 2 whole-instruction
tables remain test expectations rather than the primary cost code.

ANDCA/ANDCB/ORCA/ORCB M/B (eight opcodes) retain a 270 ns nominal
interval residual: C5's 620 ns execution class plus the common stages
gives 3250 ns, while chapter 2 specifies 3520 ns for core E. The
residual is not assigned to a specific internal CPU pulse or bank
release. Both this residual and the earlier inferred 660 ns pause
release need independent RTL qualification. No physical timing claim.

The testkit core suite exercises every opcode with core and fast E
(immediate forms use two different literal values), including both
sign-extension outcomes. Four identical DXR guest images run on SIMH
and PCjs: 256 opcode cases and 512 result assertions per emulator.
The PCjs HRRES failure exposed an incorrect full-word source argument
to SETHL; the corrected CPU passes without changing the oracle.
The SIMH runner's report lacks termination=HALT, so the existing
console HALT marker is checked together with its successful result.

All six KA10 suites pass using the corrected PCjs source (29 PCjs
guest runs, plus four SIMH runs). The reference CLI and PDP-6 AAP
aggregate regression also pass. All 114920 bounded scalar/address
replay combinations match the previous nominal costs. Evidence:
HOME/tmp/ka10-ma10-logic.0oJ9Jh. Source qualification only; installed
PCjs and P10PERF have not been replaced. Remaining instruction
families, full access accounting, cross-instruction timing, peak
stack and the MA10 RTL controller are open.

### Arithmetic comparison, jump and bit-test timing stages (2026-12-16)

The shared scalar path covers another 114 opcodes (283 total):
AOBJP/AOBJN, CAI/CAM, JUMP/SKIP, AOJ/SOJ, and the 64 bit-test
forms at 600-677 octal. AOS/SOS already use the read/pause path.
DEC-10-HGAA-D pp. 2-41--2-52 and C4/C5 give the arithmetic
execution class as 450 ns and the bit-test class as 620 ns.
CAM and SKIP fetch E, but SKIP does not require the old AC.
Direct/swapped bit tests fetch the mask from E; right/left tests
use the immediate address. All these forms avoid memory stores.
The shared stage engine accounts for MA10 occupancy rather than
adding separate instruction-specific fast-memory discounts.
Taken and untaken conditions retain the published equal intervals.

The existing core regression now checks three signed comparison
outcomes, AOBJ carry from the right half, all eight arithmetic
conditions and the four bit-test conditions with zero/nonzero mask
intersection. Each bit-test modification mode is checked. Six
comparison and four bit-test DXRs cover core and fast operands:
556 opcode cases and 1112 result/branch assertions per emulator.
SIMH and PCjs execute identical guest images. The independent
Chapter 2 nominal interval expectations pass in PCjs. No additional
Policy or observer schema was introduced.

All six KA10 suites pass (39 PCjs runs and 14 SIMH runs, including
20 new guest runs). The bounded 77520-case replay of the 114 new
paths against the preceding model agrees, including one- through
four-stage indexed/indirect chains and boundary E addresses.
The reference CLI and PDP-6 aggregate regression also pass.
Evidence: HOME/tmp/ka10-ma10-tests.Hpaii1hf. Source qualification
only; no installation or physical timing claim. The next stages
are stack/subroutine control, followed by remaining variable-time
families, complete memory-access and peak-stack observation and
MA10 RTL qualification.

### Independent nominal MA10 memory-bus regression (2026-12-17)

The actual single-bank `ka10_ma10` controller is tested in isolation
with its existing `memory_16k` and `onchip_ram` backing store. The
fixture drives the processor-side bus without executing CPU RTL.
The contract is the declared 50 MHz nominal model, not an independent
measurement of historical hardware. All 16 cases pass: three reads,
five writes, seven read/modify/write cycles and an unselected bank
followed by a valid request. Each cycle pair queues the next request
before the bank becomes available, checking address retention, ACK,
read restart and data release on every edge, write-data capture and
actual backing RAM contents. The nominal ACK is consumed at tick 10
(200 ns), read restart at tick 28 (560 ns, quantized from 550 ns).
Normal bank grant is at tick 50 (1000 ns); delayed write restart at
edge R > 29 shifts the grant to R + 21. T6 write and backing RAM
commit are checked separately. Delays up to 200 ticks tested.

The exact same source passes on Alpine with Icarus and Verilator
5.054, and Basilisk with Verilator 5.048; all 16 result records
match byte-for-byte. Three private negative controls (one extra
read-data tick, early grant and wrong write capture) fail at the
expected assertions. No controller correction was required.

Registered manual test: `p10perf-ka10-ma10-bus`.
From pdp10-testkit run `sh misc/compat/test-ka10-ma10-bus.sh`;
optional MA10_TEST_SIMULATOR=iverilog selects Icarus. The current
MA10 source remains part of the uncommitted KA10 integration.
Evidence HOME/tmp/ka10-ma10-bus.vPYPIgz0 on Alpine and
HOME/tmp/ka10-ma10-bus.siIVqpKa on Basilisk; inventory entry
ma10_bus_signal_regression binds source and result hashes.

CPU-side pulse calibration, reset during held cycles, backing RAM
stall controls and broader timing coverage remain open. No new CPU
or nominal timing prices, installed artifacts or GCC changes.

## Initial nominal timing model

Historical record: 2026-12-02; original checkpoint V1.

### Usage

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

### Historical configuration and model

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

### Verification

Registered testkit test tools/test-p10perf-ka10-core.py passes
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

## Division byte and block transfer timing

Historical record: 2026-12-02; original checkpoint V2.

Extends the initial model documented in
P10PERF-KA10-DYNAMIC.MD#initial-nominal-timing-model. The historical configuration
remains unrestricted KA10 with one MA10 1 us core module and KM10
fast accumulators. No new guest RAM or per-instruction log is
required; the three fixed 512-entry counters are unchanged.

### Instruction timing additions

Source: DEC-10-HGAA-D (May 1968), chapter 2 and Appendix C:
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/KA10/DEC-10-HGAA-D_PDP-10_System_Reference_Manual_196805.pdf

Integer division (pp. 2-29--2-30): IDIV, IDIVI, IDIVM, IDIVB
have nominal times 16500, 15700, 17400, 17400 ns, respectively.
DIV, DIVI, DIVM, DIVB have 16200, 15400, 17100, 17100 ns.
Fast operand savings for the basic, memory and both forms are
300, 800 and 600 ns. Successful division is distinguished by
observed result stores, not the sticky no-divide flag. The
published failed-divide times are ranges (DIV 2.5--3 us; IDIV
3--3.5 us). They are not collapsed to arbitrary point estimates;
a failed divide remains unpriced.

Byte operations (pp. 2-15--2-17): IBP base 2870 ns. ILDB, LDB,
IDPB and DPB bases 4240, 4020, 5290, 4870 ns, respectively,
plus 150 ns times P+S, using the updated pointer for increment
forms. Word-boundary rollover adds 260 ns. Fast pointer savings
are 540 ns for IBP and 340 ns for the other byte operations.
Fast byte-data savings are 340 ns for loads, 540 ns for deposits.
The actual pointer before and after the operation is checked
against the documented increment rule. Noncanonical P/S, Y
overflow into X, and indexed/indirect byte pointers remain
unpriced. Outer instruction address timing is retained.

BLT (p. 2-10): 970 ns startup, then 2260 ns per fast-to-core
transfer or 2610 ns per core-to-fast or core-to-core transfer.
Only ordinary direct unindexed uninterrupted BLT sequences
are priced, with at least one core endpoint per transfer and
no overlapping pointer-register or fetched-instruction aliases.
Observe actual transfer reads/writes; no speculative access
or guest memory scan is used. Rewound-PC steps are grouped
into one architectural instruction. An inconsistent sequence
invalidates the profile.

### Protocol

P10PERF_KA_V1=1 remains the activation switch. The new
p10perf-ka10-v2.cjs backend emits P10PERF_KA_V2, P10PERF_KA_OP_V2
and P10PERF_KA_END_V2. The header includes source-derived model
hash, total instructions, priced instructions, nominal ns,
total extra backend steps, byte-phase steps, BLT-repeat steps.
Total extra steps minus byte and BLT steps equals indirect
decode steps. The terminal HALT remains excluded. The analyzer
validates record version, sums, and step reconciliation.

p10perf-v7.py retains support for older KA10 V1 and PDP-6 AAP
profiles, and the KI10 V1 interval model. Comparison requires identical schema and model hash,
complete priced coverage and independently asserted workload
equivalence. V1 and V2 profiles are not comparable as a speed
regression baseline. Unknown costs are not treated as zero.

### Verification

The full KA10 v1 regression suite (updated to use divide by
zero as the unpriced control), the new v2 suite, reference CLI
suite and testkit script ownership audit pass against the
private staged tool installation.

| Fixture | Nominal ns |
| --- | ---: |
| Mixed successful division (12 instructions) | 63980 |
| IDIVI | 15700 |
| DIVI | 15400 |
| IDPB first 7-bit core byte | 10690 |
| IDPB first 7-bit fast byte | 9810 |
| Three-word core-to-core BLT | 8800 |
| Two fast-to-core and two core-to-fast BLT transfers, two startups | 11680 |

Tests verify guest results, pointer rollover, sticky no-divide
followed by success, byte-phase counts, BLT grouping, unknown
cost rejection, old profile parsing and malformed aggregate
rejection. Nine archived successful KA10 V1 reports and fourteen
PDP-6 reports retain identical JSON under the new analyzer.
The ownership audit reports zero issues.

The nominal reference timings are not calibrated against real
hardware. Floating arithmetic, exotic byte pointers, failed-divide
point costs, other memory configurations, interrupt handling
and full instruction-boundary scheduling remain open.

The KA10 branch changes have been integrated into main together
with the KI10 analyzer and runner. See
P10PERF-PROCESSOR-INTEGRATION-20261202-V1.MD for installed
verification and the additional floating-point model.

## Indexed local byte pointers and block transfers

Historical record: 2026-12-03; original checkpoint V4.

### Scope and model identity

The installed `p10perf-ka10-v4.cjs` extends the nominal KA10 v3 model
documented in `P10PERF-KA10-KI10-INTEGRATION.MD`. The historical
configuration remains DEC-10-HGAA-D (May 1968), one MA10 1 us core module,
KM10 fast accumulators, and ordinary unrestricted KA10 operation. These
timings are estimates for compiler comparison, not calibrated wall time.

The activation switch is unchanged: `P10PERF_KA_V1=1`. The report retains
`P10PERF_KA_V2` aggregate records and the `p10perf-ka10-v2` analyzer schema.
The SHA256 model identity changes, so profiles from v3 and v4 must not be
compared as timing baselines. v4 uses the same fixed-size opcode counters,
does not allocate guest RAM, and does not produce an instruction trace.

### Dynamic timing changes

#### Indexed local byte pointers

GCC and KCC generate `DPB` and `LDB` with indexed byte pointers, notably
`POINT 9,0(17),8` for local stack arrays. The v3 model deliberately left
these unpriced. v4 now prices an ordinary local pointer with X=1..15 and
I=0, including the 280 ns inner indexing cost from DEC's C4/C5 address
timing. The existing base plus 150 ns times P+S, fast-memory adjustments,
and word-boundary rollover remain unchanged.

No additional guest memory read is performed. The PCjs second-stage
effective-address decode has already read the index accumulator; the model
observes its value in `regLA`, checks the resolved address against `regEA`,
and then prices the byte operation. Missing or inconsistent index values,
noncanonical P/S, pointer I/unused bits, rollover beyond the supported
address, and extra decode phases remain unpriced. The model also checks
the observed before/after byte pointer for increment instructions.

#### Indexed BLT destination

GCC emits stack-copy operations such as `BLT 0,0777777(17)`. v3 required
the instruction's outer EA to be completely unindexed. v4 permits ordinary
indexed, non-indirect destination addresses. Add the normal outer address
timing once at BLT startup (970 ns plus any index surcharge), then charge
the existing per-transfer costs. The PCjs repeated steps must retain the
same fetched instruction and final EA, and each actual read/write pair
must match the grouped transfer. Indirect, aliasing, interrupted or
otherwise inconsistent transfers are not silently assigned a cost.

### Verification

All five KA10 testkit suites pass against the installed v4 runner:
v1 core, v2 division/byte/BLT, floating, JFFO/JRA control, and new
`tools/test-p10perf-ka10-indexed.py`. The new regression executes
indexed and direct byte operations and an indexed three-word BLT in PCjs,
checks guest data, opcode timing and BLT step grouping, and rejects a
missing or incorrect index witness and an indirect pointer. Direct
byte-pointer and direct BLT timing regressions remain unchanged.

The new test is registered as manual in `SPECIAL_TESTS.tsv`. The testkit
v6 script ownership audit passes with zero issues (639 scripts).

Six compiler-generated semantic cells ran successfully on KA10 with the
same source-derived model identity; all 2,565 executed instructions were
priced. The cells were:

| Compiler/optimization | Registered semantic fixture | Priced / executed | Nominal ns |
| --- | --- | ---: | ---: |
| GCC base -O0 | runtime-reduce-dimode-bitwise-basic | 625/625 | 1,495,030 |
| GCC base -O2 | runtime-reduce-dimode-bitwise-basic | 308/308 | 698,180 |
| GCC base -O2 | runtime-reduce-dimode-mul-basic | 440/440 | 1,063,590 |
| KCC base opt | runtime-reduce-dimode-mul-basic | 758/758 | 1,953,900 |
| GCC base -O2 | runtime-stack-array-temp | 141/141 | 443,490 |
| KCC base opt | runtime-stack-array-temp | 293/293 | 931,700 |

Before v4, the five samples excluding GCC -O0 had 48 unpriced of 1,940
instructions: 40 DPB, 7 LDB and 1 BLT. Under v4 all 1,940 are priced.
The GCC -O0 versus -O2 same-workload comparison reports 1,495,030 to
698,180 nominal ns (-53.2999%). Both guest semantic runs passed. This
is a valid comparison under the declared nominal model, not proof of
historical hardware accuracy or a full RAM/stack acceptance decision.

Final model identity:

    b812e5c218d8a63c61c54f4d11de06fd8b3a272364ae903e63b51dc210d837b2

Installed SHA256 (`$PDP10_PREFIX/bin`):

    p10perf-ka10-v4.cjs  f26d84d8590985cff02c03d04bccd817e00276c1c1368e4a4578dff308b812b4
    p10run-js-v1         d0bcd5194187c09b4e0ddf137e65d63ff08ebcd6ca96e9d7f2fe69241ecb04ba

The installed runner also contains pre-existing CTY/timer worktree
changes. Only the KA10 model selection is part of this milestone's
runner change; the installed hash describes the actual tested snapshot,
not the KA10-only source commit in isolation. Unrelated KI10 and KS10
modules were not replaced.

Private reproducible run directory:

    $HOME/tmp/p10perf-ka10-coverage-v4-final-20261203

### Remaining KA10 work

The six successful compiler cells establish complete coverage only for
these workloads. Expand dynamic opcode sampling before generalizing the
coverage claim. Peak AC17 stack use, validated against actual reserved
stack bounds and linked BSS, is still unmeasured on KA10; do not report
it as zero. Likewise, add observed core/fast memory request accounting
with independently checked fetch and operand access semantics. Retain
unpriced unsupported byte pointers, exceptional floating/division paths,
PCjs-unimplemented UFA/DFN, and interrupt/paging cases until a real
workload and suitable reference justify adding them.

## Zero count shifts and rotations

Historical record: 2026-12-03; original checkpoint V5.

### Scope

The installed v5 model extends v4 with canonical zero-count shifts
and rotates. The activation variable, report schema and declared
DEC 1968 unrestricted single 1 us core/fast-AC configuration are
unchanged. The source-derived model identity changes, so regenerate
comparison baselines rather than comparing v4 and v5 elapsed times.

### Zero-count timing

The May 1968 PDP-10 System Reference Manual, DEC-10-HGAA-D,
pp. 2-25--2-26 and 2-31--2-32 gives direction-dependent base times
and 150 ns per shift. The December 1968 KA10 Central Processor
Maintenance Manual, DEC-10-HMAA-D, sections 4.4.1.1--2, p. 4-9,
explains that EA bit 18 selects the direction and that the shift
subroutine proceeds directly from SCT0 to SCT4 when no shift is
required. Thus canonical zero has the nonnegative setup path but
no shift-loop iterations. The nominal derived base times are:

| Instructions | Zero count (ns) |
| --- | ---: |
| ASH, ROT, LSH | 1620 |
| ASHC, ROTC, LSHC | 2000 |

Ordinary EA timing is added separately; indexed LSH with effective
count zero costs 1900 ns in the existing model. Noncanonical counts
outside the supported -255..255 range remain unpriced. These are
manual-derived estimates, not physical measurements.

References:

- https://bitsavers.org/pdf/dec/pdp10/KA10/DEC-10-HGAA-D_PDP-10_System_Reference_Manual_196805.pdf
- https://bitsavers.org/pdf/dec/pdp10/KA10/DEC-10-HMAA_D_KA10_Maint_Dec68.pdf

### Validation

The new testkit regression `tools/test-p10perf-ka10-zero-shift.py`
checks actual PCjs guest output, all six zero-count opcodes,
indexed zero, nonzero direction controls, and a noncanonical
unpriced control. In particular ASHC zero preserves the second
accumulator's original sign. All six KA10 regression suites passed
against the staged runner; the zero-count regression also passed
after installation. Script ownership audit: 640 scripts, zero issues.

All 80 registered runtime fixtures were executed with GCC base
O0/O2 and KCC base noopt/opt on PCjs. Each of the 320 cells passed
its semantic oracle in both sweeps.

| Metric | v4 | v5 |
| --- | ---: | ---: |
| Semantic cells passed | 320 | 320 |
| Executed instructions | 624894 | 624894 |
| Priced instructions | 624860 | 624894 |
| Complete profiles | 310 | 320 |

A private diagnostic replay confirmed all 34 unpriced executions
were LSH with canonical EA zero. They occurred in three fixture
families across ten cells. The new costs were 1900 ns each, a total
of 64600 ns. All other opcode totals and instruction and extra-step
counts agree between the sweeps. The old and new model identities
are intentionally not used for speed comparisons.

Within the v5 sweep, each of the 80 GCC O0/O2 and 80 KCC noopt/opt
matched source pairs had a lower nominal elapsed time in the optimized
configuration. This is timing-only evidence, not a complete
optimization-quality audit of resident size and provenance.

Evidence directories (under HOME/tmp):

    p10perf-ka10-runtime-v5.Zqax4uVi       v4 baseline
    p10perf-ka10-shift-witness-v1.ZaaJRG0g private diagnostic
    p10perf-ka10-zero-v5.aTp9Zrch          v5 candidate and rerun
    p10perf-ka10-install-v5.uBuZugin       previous installation backup

Model identity:

    1b1965f5fd3b5e83373e2a2e82bb148ac695c1ee35539bda431d9b8ecd5c0dfc

Installed SHA256:

    p10perf-ka10-v5.cjs  9ec9a80d2530d0e43caca198ee7d116eb35c9c26926cdee5a47ee110c38f9860
    p10run-js-v1         13e9fb9ef42ef9ddf15e302fd5d8e1ea142f59b7064cdd9737edc63a91e500fa

The installed runner retains pre-existing CTY/timer worktree
changes, as in v4. Only model selection changes in the KA10 commit.

### Readiness

KA10 is ready for the sampled compiler workloads. The sweep does not
establish exhaustive ISA or historical hardware timing coverage.
Unmodeled paths continue to be explicitly unpriced. Continue with
remaining CPU timing work before adding optional guest stack profiling
or diagnostic memory-access statistics; the latter should only take
precedence when necessary to validate CPU timing.
