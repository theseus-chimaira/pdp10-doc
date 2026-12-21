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

Complete the Type 166 reference and common instruction reference
format first. For KA10, integrate the AAP KA10 Verilog CPU in fpdpga
(ka10/ka10.v) and qualify the memory interface against MA10 timing
before completing the remaining nominal formulas. Use the actual RTL
instruction boundaries and memory handshake observations as a separate
model reference, rather than inventing whole-instruction costs. Its original tb/tb_ka10.v uses a Type 161C memory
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

## Assembly inventory and target instruction domain (2026-12-16)

The completed retained-source inventory is consolidated in
pdp10-testkit/manifests/P10PERF-KA10-ASM-INVENTORY.json. It records
source hashes, per-host/form counts, representative locations and a
separate numeric KA10 work list. The scope includes hand-written and
generated assembly in the current checkouts and retained build trees
on Charybdis, Basilisk, Kerberos and Termux, plus the historical
TENEX, ITS, ITS-Vault and ITS-138 source/listing pass. It contains
2,591,099 path observations (including overlapping rescans and copies),
not that many distinct files. Charybdis: 2,413,835 paths, 103,303 distinct
text contents, 2,301,485 duplicate text contents, 9,047 binary skips.
All five reports have no read errors except three vanished Termux paths.
Detailed evidence: HOME/tmp/ka10-asm-inventory.j2nfvhXD, including
full/content.sqlite and the individual reports. The manifest stores
hashes of those reports and the current DAS and timing-model sources.

The 585 distinct lexical candidates include 583 with PDP-10-signature
file evidence and two ambiguous-only names. Lexical evidence is not
proof of assembled or executed instructions. Apply DEC-10-HGAA-D
(May 1968), Appendix A and sections 2.9, 2.10 and 2.12, rather than
using the DAS nonbase flag as a hardware availability oracle. All
358 ordinary numeric slots have candidate evidence: 130-177, 200-246,
250-256, 260-277 and 300-677 (octal). Aliases are not extra opcodes.
The current model has shared scalar stages for 283, restricted nominal
formulas for 68, and no price for seven: UFA, DFN, FADL, FSBL, FMPL,
FDVL and XCT. The shared stage classification does not establish
complete operand or exception coverage.

| Remaining family | Opcode slots | Without a price |
| --- | ---: | ---: |
| Stack, subroutine and control | 10 | 0 |
| Byte and BLT | 6 | 0 |
| Multiply and divide | 16 | 0 |
| Shift and JFFO | 7 | 0 |
| Floating point, including UFA and DFN | 35 | 6 |
| Nested XCT | 1 | 1 |
| Total | 75 | 7 |

The work list also retains all eight I/O functions, whose encoding
includes the device field, JRST flag/interrupt/user/halt functions and
combinations, all 16 JFCL masks, and UUO entry/dispatch classes. HALT is
terminal and has no ordinary following-fetch interval. Codes 247 and
257 are no-ops on an unmodified KA10 without special hardware, not the
later CIRC/MAP operations. Device response, privilege, interrupt and
trap paths require distinct observation; do not assign arbitrary
fixed peripheral or monitor-service times. Unimplemented operations
(including absent optional hardware) use the appropriate trap paths.

Source-specific spellings need separate treatment. The additional
99 definitions record actual TENEX and ITS/SITS source locations:
TENEX PROLOG defines JSYS as 104B8 and CALL as PUSHJ P,0, while the
DEC appendix uses CALL for monitor UUO 040. ITS defines .CALL as UUO
043, and named subfunctions such as .LOSE and .VALUE share that opcode.
The KAFLG-conditional XCT modifier aliases in TENEX require review of
custom hardware/monitor semantics. Do not equate later CPU instructions
or dialect aliases with a matching early numeric encoding. Ordinary
DAS encodings agree with the retained validated mnemonic table.

The original lexical scanner does not expand all macros or decode
numeric instruction words, and it misses leading-dot mnemonics; the
source-definition supplement establishes examples, not exhaustive
expansion. Archived/compressed or deleted historical sources are not
claimed covered. The manifest explicitly keeps source_complete false.
Use the existing testkit and Policy acceptance criteria for actual
operand/address forms, assembler rewrites, semantic and timing probes,
including nested XCT, I/O and traps. No new verification policy or
runtime timing schema is introduced by this inventory. Complete the
75 regular slots, the special domains, full memory/stack accounting
and MA10 RTL qualification before applying KA10 GCC optimization costs.
After the PDP-6 reference work, use the MA10 RTL reference first for
the remaining KA10 timing stages.

## Executing the KA10 RTL reference (2026-12-16)

FPDPGA commit 1b5abfed2956bfe3989ffb25651e95f6d2350983 is used
without changes to its CPU, delay primitives or Type 161C controller.
daimos-tools supplies a restricted 16K CPU-only batch wrapper and the
original 161C or an experimental single-port MA10 controller. Build
with the repository-local build-p10perf-ka10-rtl.py --rtl pointing to
FPDPGA, --destination an unused directory, and --memory 161c or ma10.
The optional Makefile target install-ka10-rtl-model takes KA10_RTL_BUILD
and installs the selected model, executable and identity metadata.
The normal host-tool installation owns p10perf-ka10-rtl-batch.
Select the model explicitly, for example:

    export P10PERF_KA_RTL_BUILD="$PDP10_PREFIX/share/daimos-tools/ka10-rtl/ma10"
    p10run --machine ka10 --emulator ka10-rtl --mode deposit --exec-mode step --expect got=5 probe.s

The adapter shares the existing absolute DXR and batch request decoder.
The batch wrapper measures successive IT0 edges at 20 ns per tick.
Repeated IT1 during indirect address calculation retains the original
opcode and AC; HALT is excluded. On the step limit the CPU clock freezes
before the next IT0 is consumed while the memory clock drains pending
restoration/write cycles, before architectural readback. The model
identity binds RTL inputs, Verilator version, native executable and
the adapter/decoder. Unsupported opcodes (including XCT) fail closed.

The MA10 candidate uses the published 200 ns address acknowledge,
550 ns read access (rounded to 560 ns) and 1000 ns ordinary cycle.
It holds the bank across read/pause until processor write restart and
allows a new request on the completion edge. Backing storage is the
existing AAP 16K RAM; destructive read/restore is modeled logically.
The 580 ns pause boundary assumes T1 at nominal ACK and adds the
80/216/70 ns T1-T4 delays from DEC-10-HIAA-D section 4.4. The resulting
420 ns tail is an inferred value, not a measured T5-T7 interval.
See Table 1-1 and sections 4.3-4.5 in the MA10 manual cited above.
Full signal timing diagrams were not retrievable; MA10 bus timings,
KM10 timing, memory-contention attribution and CPU delay calibration
remain unqualified. This is not a calibrated physical-machine model.

Charybdis (Verilator 5.054) and Basilisk (5.048) both pass the same
five SIMH/RTL assembly fixture comparisons on both memory models:
indexed, indirect, chained indirect, 28 scalar intervals and
484 read/pause fixture intervals (521 intervals total). The existing
41 scalar/read-pause opcode expectations and all readback checks
agree; HALT, exact STEP_LIMIT, wrong-word and unsupported-XCT controls
pass. The two hosts agree on every fixture's aggregate tick count.
The shared fixtures remain in pdp10-testkit/tools/p10perf_ka10_fixtures.py;
the existing runner is used by test-p10perf-ka10-rtl-batch.py.
The selected p10run, adapter and both model artifacts are installed
under HOME/cross on Charybdis and /usr/local on Basilisk. Prior p10run
executables are backed up. Installed MOVEI/ADDI/MOVEM smoke tests:
161C 146/244/324 ticks, experimental MA10 63/79/95 ticks, identical
guest results. No MA10 timing admission: the diagnostics use the
distinct KA10_RTL_161C / KA10_RTL_MA10_EXPERIMENTAL tags and the
existing P10PERF nominal analyzer rejects these reports. No default
backend, compiler source, nominal cost or physical-machine claim changes.

Evidence: HOME/tmp/ka10-rtl.2HGERCNc on Charybdis and
HOME/tmp/ka10-rtl.J4Itgu0U on Basilisk (drain-* builds,
test-drain-*.log and installed-* smoke reports).

### MA10 phase and fetch-boundary refinement (2026-12-16)

The experimental single-bank MA10 controller now separates T5-T6
(216 ns in DEC-10-HIAA-D, quantized to 220 ns) and T5-T7
(366 ns, quantized to 380 ns). T6 commits the captured write, and T7
completes the internal cycle. The 580 ns T5 anchor (200 ns nominal ACK
plus the 80/216/70 ns T1-T4 delays, rounded up) and a 40 ns residual
turnaround keep the ordinary bank occupancy at 1000 ns. The manual's
930 ns internal cycle and the CPU-visible 1 us nominal configuration
are distinct; the anchor/turnaround are still approximations, not
calibrated cable and pulse propagation times.

IT0 initiates an instruction fetch before the core bank accepts it.
The adapter preserves the IT0 intervals and additionally accumulates
actual MA10 fetch-accept-to-fetch-accept intervals by opcode, in
fixed-size counters (KA10_RTL_FETCH_TOTAL / KA10_RTL_FETCH_OP).
The last interval of a STEP_LIMIT is omitted from the fetch totals:
the CPU is frozen before that next request, so its grant is unobserved.
HALT remains excluded. No new nominal P10PERF timing format or
compiler cost is admitted. Example: the installed MOVEI/ADDI/MOVEM
smoke test has 237 IT0 ticks and 261 fetch ticks; MOVEM is 95 IT0
ticks but 119 fetch ticks because of residual bank occupancy.

The original FPDPGA rtl/gendly.py explicitly floors nanosecond delays
to 20 ns ticks. A separate experimental copy regenerated those delays
with nearest rounding, ties upward, leaving other primitives and the
clock unchanged. Its five fixture readbacks match the original.
The following times are sums of observed fetch intervals, not a
per-opcode tolerance or physical-machine qualification.

| Fixture | Intervals | Original RTL ns | Nearest ns | Nominal ns |
| --- | ---: | ---: | ---: | ---: |
| Indexed | 3 | 5900 | 6060 | 6320 |
| Indirect | 2 | 5500 | 5560 | 5680 |
| Chain | 4 | 8660 | 8920 | 9300 |
| Scalar | 28 | 55000 | 55880 | 58110 |
| Read/pause | 484 | 933700 | 954180 | 980060 |

Nearest rounding reduces aggregate discrepancies but may change pulse
ordering. Do not select or tune delay values by fitting instruction
totals. The alternative remains an isolated experiment on Charybdis.
In particular, the FPGA delay generator, CPU and original 161C
controller remain unchanged. CPU delay/pulse-amplifier calibration
and independent MA10 bank release qualification remain open.

Both hosts pass the existing five fixture comparisons (521 intervals
per memory model), HALT, STEP_LIMIT, wrong-word and unsupported-XCT
controls with the refined adapter. MA10 fetch totals reproduce the
earlier independent trace extraction on both hosts: 295, 275, 433,
2750 and 46685 ticks. Both models and the adapter are installed on
Charybdis and Basilisk with prior artifacts backed up. Installed
smoke tests pass on both hosts; the nominal analyzer remains separate.

Evidence: HOME/tmp/ka10-quantization.s1NIpdDG on Charybdis
(nearest experiment, observer-* builds, test-observer-*.log and
installed-* reports); HOME/tmp/ka10-rtl.J4Itgu0U on Basilisk
(observer-* builds, test-observer-*.log, installed-observer-* reports).
The original trace evidence is in HOME/tmp/ka10-rtl.2HGERCNc/signal-trace.

### Finer-clock experiment (2026-12-16)

Two isolated 5 ns MA10 builds retain the original KA10 CPU source.
Both regenerate the explicit delay counters from AAP's gendly.py
with clock=5, quantize the MA10 phase boundaries to 5 ns, keep the
1000 ns nominal bank occupancy and preserve the 60 Hz oscillator's
physical period. The first build retains the original PG/PA/DCD
primitive logic, reducing their consuming-edge separation to 5 ns.
The second preserves their 20 ns consuming-edge separation with a
three-stage pulse pipeline, retains the original 20 ns DCD level
history and aligns the write-data capture and read-data setup.
The pulse remains a single clock enable, not an analog waveform.

Both builds reproduce all five existing linked fixture readbacks and
521 fetch intervals. Charybdis and Basilisk produce identical observed
bus-event, instruction-interval and readback records for every fixture
of each build. The read/pause fixture includes 225 write restarts;
restart-to-data delay is 5 ns in the first build and 20 ns in the
second. The observed fetch-interval sums are:

| Fixture | Original 20 ns | Native 5 ns | Preserved PA/DCD 5 ns | Nominal |
| --- | ---: | ---: | ---: | ---: |
| Indexed | 5900 | 5215 | 5920 | 6320 |
| Indirect | 5500 | 5160 | 5500 | 5680 |
| Chain | 8660 | 7510 | 8720 | 9300 |
| Scalar | 55000 | 47855 | 55300 | 58110 |
| Read/pause | 933700 | 825305 | 938650 | 980060 |

All times in ns. The large underestimate of the native 5 ns variant
shows why changing only the clock and explicit delays is insufficient.
Preserving the original consuming-edge separation removes most of
that change; it does not independently establish a physical PA delay.
Even the 5 ns preserved variant is not more accurate in these totals
than the prior nearest-rounding 20 ns experiment.

DEC KA10 Maintenance Manual, Appendix A.1.2-A.1.3, printed A-1/A-2,
distinguishes pulse-sampled logic from the delay lines. The delay
labels exclude associated gating and amplifier propagation:
https://www.bitsavers.org/pdf/dec/pdp10/KA10/KA10ProcMaintMan.pdf
DEC-10-HIFB-D PDP-10 Interface Manual, pp. 4-32/4-33, specifies the
B611 standardizer's output pulse width as 30-40 ns and input-output
delay as at most 20 ns, with additional delay for parallel input gates.
It also specifies input width, spacing and recovery constraints:
https://ftpmirror.your.org/pub/misc/bitsavers/www.computer.museum.uq.edu.au/pdf/DEC-10-HIFB-D%20PDP-10%20Interface%20Manual.pdf
These are module-specific specifications, not a basis for assigning
all FPDPGA pa/dcd instances a universal physical delay. The extracted
manual text was available; rendering the scanned PDF pages failed.
Physical calibration still requires mapping relevant control paths
and actual module types, gating and propagation. The combinational
adder in ka10.v and the explicit E-stage delays must not be assigned
extra operand-dependent carry costs without corresponding KA10
hardware evidence.

Neither experimental model is adopted or installed. This replay
covers existing bounded guest fixtures, not a complete stop/error or
peripheral regression for the finer clock. The production 20 ns MA10
binaries on both hosts are byte-identical to their prior installed
observer builds. No changes to FPDPGA, the existing nominal costs,
the installed adapter or GCC. No additional Policy or permanent test
format was needed.

Evidence: HOME/tmp/ka10-resolution.ehnnn74r on Charybdis and
HOME/tmp/ka10-resolution.g1u3xvDd on Basilisk (native/preserved builds,
fixture results and event logs).

### Schematic-derived IA correction (2026-12-16)

The scanned DEC-10-HMBB-D KA10 Maintenance Volume II Set 1 (May
1970) was retrieved from the following mirror and its actual
drawings rendered locally:
https://archive.decromancer.ca/bitsavers.org/pdf/dec/pdp10/KA10/DEC-10-HMBB-D_KA10_Maint_Vol2_Set1_May70.pdf
The file has 167 PDF pages; printed schematic page 83 is PDF page
86 (one-based). Drawing KA10-0-IA identifies the AT2-to-AT3 delay
line B311 at 1S30 as 165 ns. The adjacent AT1 and AT3 delay lines
are 90 ns. The original FPDPGA source 1b5abfe instead instantiates
dly90ns for a_dly2. Change that one instance to dly165ns, retaining
AAP's original delay generator and 50 MHz primitives. The upstream
revision remains available in git. This is a schematic correction,
not fitting to instruction totals; the 1970 drawing is the reference
for the corrected model, not proof of every earlier hardware revision.

The E (printed p.72, PDF p.75), F1 (74/77), IA (83/86), MC1
(101/104), and S1 (122/125) drawings contain actual B311 and B611
instances. In particular E has the 90/265 ns FT9 paths and B611
ET0 amplifier at 1T26; ET0 fanout contains additional distributed
amplifiers (ET0A/B/C/D/E/F/H). FPDPGA collapses the distributed
pulses into ET0. Full path calibration must account for the actual
fanout destination, not assign a generic additional delay to ET0.
S1 also shows ST1A through B311 1R13 (90 ns) into ST9, and DST7
entering the ST1A amplifier path. RTL currently connects s_dly2
to ST1, leaves st1_D unused, and bypasses the delay from ST1A.
This separate store/interrupt/division path discrepancy is not
changed by the IA correction and needs targeted qualification.

Both corrected 161C and MA10 models pass the existing five fixture
comparisons (521 intervals per model) and four stop/error controls
on Charybdis and Basilisk. All five fixture timing totals agree
between hosts. With the nominal MA10, observed fetch totals change
only for the indexed and chained-indirect/indexed fixtures: 295
to 299 and 433 to 437 ticks, respectively (80 ns each, because
the original generator floors 90 ns to 80 and 165 ns to 160).
The indexed MOVE itself changes from 2260 to 2340 ns. Other
MA10 fetch totals remain 275, 2750 and 46685 ticks. The 161C
fixture aggregate IT0 counts are unchanged because the altered
internal path is hidden by the slower memory in these fixtures.

Both tested models are installed and smoke-tested on both hosts;
prior artifacts are backed up. No changes to the PDP-6, delay
generator, MA10 controller, installed batch adapter, nominal
P10PERF costs or GCC. The MA10 remains experimental; no new
verification policy or timing schema was introduced. The existing
testkit expected fetch totals are updated to the source-derived
correction. Full hardware pulse calibration and ST1A-path work
remain open.

Evidence: HOME/tmp/ka10-control.9tsEFsaV on Charybdis (downloaded
manual, rendered IA/E/F1/MC1/S1 images, qualified-* builds,
test-*.log and prior-install), HOME/tmp/ka10-control.TURyiPEq
on Basilisk (qualified-* builds, test logs and prior-install).

### Schematic-derived store-cycle correction (2026-12-16)

DEC-10-HMBB-D drawing KA10-0-S1, printed p.122 (PDF p.125,
one-based), shows DST7 entering the ST1A amplifier via B134
1R17 and ST1A passing through B311 1R13 (90 ns) before the
ST9 amplifier B611 1R14. The RTL previously bypassed ST1A
for DST7, passed ST1A directly to ST9 and connected its
unused 90 ns delay to ST1. Correct s_pa3, s_pa10 and s_dly2
accordingly, renaming the delayed signal st1a_D. The original
50 MHz generator represents 90 ns by four 20 ns ticks;
ST1A-to-ST9 now takes 100 ns rather than 20 ns. DST7-to-ST9
takes 120 ns rather than 20 ns. The existing direct ST1 and
other store-completion paths are unchanged.

An isolated instrumented comparison on Charybdis and Basilisk
reproduces identical traces for IBP, IDIVI zero and two-word BLT
before and after the correction. All expected readbacks agree
with SIMH. The additional delay overlaps bank occupancy for
the core-memory IBP and two-word BLT examples; their fetch
intervals remain 2580 and 5900 ns. IDIVI zero changes from
2120 to 2220 ns. These are measured experimental MA10 RTL
times, not qualified physical times or new nominal costs.

Reuse the existing registered test-p10perf-ka10-rtl-batch.py
and shared fixture module. Admit only the additional opcodes
133 (IBP), 231 (IDIVI) and 251 (BLT) to the bounded adapter.
Six fixtures cover ordinary IBP, byte-pointer rollover and
fast memory, IDIVI zero and positive/negative successful
division, two-word core BLT and mixed fast/core BLT. The
five prior fixture totals remain unchanged. The six new
MA10 fetch interval counts and ticks are:

| Fixture | Intervals | Before ticks | Corrected ticks |
| --- | ---: | ---: | ---: |
| IBP | 3 | 354 | 354 |
| Divide zero | 5 | 470 | 475 |
| BLT | 4 | 523 | 523 |
| IBP boundary | 4 | 483 | 487 |
| Division | 8 | 2647 | 2647 |
| BLT mixed | 11 | 1244 | 1248 |

The complete eleven-fixture regression (556 instruction
intervals per model) and four stop/error controls pass on both
hosts with each memory model. All corresponding fixture totals
agree between hosts. Both tested models are installed and the
installed divide-zero smoke checks pass; prior artifacts are
backed up. No changes to the MA10 controller, delay generator,
PDP-6, nominal costs or GCC. The restricted admission does not
qualify every operand, alias, flag or interrupted BLT case;
the interrupt-triggered ST1A path and distributed E-stage
amplifiers still need separate hardware-path qualification.
No additional Policy or permanent timing format was required.

Evidence: HOME/tmp/ka10-store.hhpG1jS8 (Charybdis) and
HOME/tmp/ka10-store.FGmDcPbD (Basilisk), including isolated
replay.log, traces, qualified-* builds, test logs, installed
smoke reports and prior-install.

### Schematic-derived ET0A / shift-counter correction (2026-12-16)

DEC-10-HMBB-D drawing KA10-0-E (printed p.72, PDF p.75)
distributes ET0 through B611 amplifiers ET0A (1F19), ET0B
(1K05), ET0C/D (1K25), ET0E (1M10), ET0F (1S32) and ET0H
(1R26). The B311 165 ns ET0 DEL A line originates at ET0A,
not ET0. The RTL previously collapsed these distributed
signals to ET0, with its unused et0_dela line driven by ET0.

Drawing KA10-0-SCSR (printed p.128, PDF p.131) supplies a
specific additional correction: ET0A with SC SBR (ET0)
feeds the SCT0 amplifier B611 1B17 directly. Only the
SR GO LEFT branch passes through the separate B311 1A18
140 ns line and SRT1 amplifier, then SCT0. The RTL formerly
used the 140 ns delayed central ET0 for both branches.
Model ET0A with one existing pa primitive, feed SC SBR
directly from it, feed the left shift delay from ET0A, and
also correct the source of the unused 165 ns ET0 DEL A
line. Do not equate that unused line with the SCSR delay,
or change other ET0 consumers without their actual drawings.
The original 50 MHz primitive timing is retained.

The observed ET0-to-SCT0 interval changes from 160 to 40 ns
for right shifts and from 180 to 200 ns for left shifts
(including zero-count shifts using the left branch).
This is a schematic-derived correction, not a fit to
published instruction totals; the shorter byte timings may
increase existing absolute nominal discrepancies.

Both hosts reproduce identical isolated candidate/baseline
fetch counts and functional results. Three new fixtures
reuse the nominal PCjs byte sources and cover ordinary
ASH/ROT/LSH (zero, indexed zero, left/right, negative data),
core-memory byte operations and fast-memory byte pointers.
SIMH independently agrees with the expected readbacks.

| Fixture | Intervals | Before ticks | Corrected ticks |
| --- | ---: | ---: | ---: |
| Shifts | 16 | 1484 | 1472 |
| Bytes | 11 | 3389 | 3359 |
| Byte fast | 5 | 1346 | 1334 |

The prior eleven fixture totals remain unchanged. The bounded
batch adapter now also admits ILDB/LDB/IDPB/DPB (134-137)
and ASH/ROT/LSH (240-242). The complete fourteen-fixture
regression (588 instruction intervals per memory model)
and four stop/error controls pass on both hosts. Both tested
models are installed and post-install shift tests pass.
The nominal PCjs division/byte/BLT regression also passes
after extracting shared byte fixtures. No change to nominal
costs, GCC, PDP-6, the MA10 controller or delay generator.
No new verification scheme or report format was introduced.

Full operand/flag/alias coverage, the other distributed
execution pulses and remaining SCSR B312 loop-delay
calibration are not established by these tests. The
166/161C/MA10 hardware timing domains remain separate;
the MA10 model is still experimental.

Evidence: HOME/tmp/ka10-execute.Bwfwr3I2 (Charybdis) and
HOME/tmp/ka10-execute.uRZazhO5 (Basilisk), including
replay.log, baseline/candidate builds, qualified-* builds,
regression logs, installed shift reports and prior-install.
Local signal traces are under run-*-*/trace.log on Charybdis.
The E and SCSR renderings are in HOME/tmp/ka10-control.9tsEFsaV.
The public web PDF viewer failed; the local scanned drawings
were successfully rendered and inspected.

### SCSR B312 nominal loop-period correction (2026-12-16)

DEC-10-HMBB-D drawing KA10-0-SCSR, printed p.128 (PDF p.131),
specifies B312 adjustments in terms of repeated SCT3 pulses
during ROT and SCT2 pulses during MUL, not bare delay-line
propagation. The scanned drawing contains handwritten
154 ns and 190 ns settings; the latter replaces a printed
280 ns value. These machine/revision-specific annotations
do not establish the nominal 1968 configuration. DEC-10-HGAA-D
uses 150 ns per shift and 130 ns additional time per multiplier
bit transition. Keep that nominal domain separate from the
handwritten adjustments.

The old RTL used dly150ns for SCT3 and dly280ns for SCT2.
Actual consecutive SCT3 periods were 180 ns without SCT2;
consecutive SCT2 periods with adjacent multiplier transitions
were 480 ns. Both included additional pulse-amplifier stages
and the SCT3 loop. Correct the nominal model to a 120 ns
SCT3 delay and 100 ns SCT2 delay: at 50 MHz, the base period
is 120 + 2*20 = 160 ns and the transition period is
100 + 120 + 3*20 = 280 ns. The 160 ns period is a quantized
approximation to 150 ns, not an exact calibrated physical
delay. Add dly120ns through the existing gendly.py generator;
the generated delay file differs only by that module.

An isolated diagnostic records SCT0-4 and instruction fetch
boundaries. ROT by eight positions gives eight SCT3 pulses,
seven consecutive periods of 180 ns before and 160 ns after.
The alternating multiplier fixture gives 35 SCT2 pulses,
34 consecutive periods of 480 ns before and 280 ns after.
The existing readbacks, pulse counts and stop boundaries
are preserved. All 14 previously linked fixtures and the
new ROT/MULI/IMULI/IMUL fixture agree with their functional
references. Four existing MA10 fixture totals change because
the same subroutine is shared by shift, multiply, byte and
division operations:

| Fixture | Intervals | Before ticks | Corrected ticks |
| --- | ---: | ---: | ---: |
| Shift | 16 | 1472 | 1463 |
| Bytes | 11 | 3359 | 3186 |
| Byte fast | 5 | 1334 | 1262 |
| Division | 8 | 2647 | 1947 |
| New shift/multiply loop | 13 | 2951 | 2487 |

The remaining ten fixture totals are unchanged. Add only the
tested multiply opcodes 220, 221 and 225 to the bounded batch
adapter. Fifteen fixtures (601 instruction intervals per
memory model) and four stop/error controls pass on both
hosts; all corresponding fixture totals agree. Both builds
are installed, verified byte-identical to tested artifacts,
and the installed loop fixture passes. Previous binaries
are backed up. No changes to the nominal P10PERF costs,
PDP-6, MA10 controller or GCC. The existing testkit and
report protocol remain in use.

This establishes the selected nominal loop timing, not
calibration of the annotated 1970 hardware, complete
multiply/divide operand/flag coverage, or the remaining
distributed ET0 paths. The handwritten SCT2 setting cannot
be represented exactly at 50 MHz and is not adopted.
The web PDF viewer failed; the locally retrieved schematic
was rendered and inspected.

Evidence: HOME/tmp/ka10-shift-loop.gUsANO6D (Charybdis)
and HOME/tmp/ka10-shift-loop.NiOnfuob (Basilisk), including
baseline/candidate and qualified-* builds, test logs,
installed reports and prior-install. Local loop pulse logs
and candidate-replay.log establish the complete periods.
The SCSR rendering and detail are in
HOME/tmp/ka10-control.9tsEFsaV.

### Distributed shift-counter register control (2026-12-16)

DEC-10-HMBB-D KA10-0-SCC1 and SCC2 (printed pp.126-127,
PDF pp.129-130, one-based) identify the distributed execution
pulses for SC/SCAD register control. SCC1 uses ET0A for
SC NEGATE SETUP, SCAD SC+BR and SC-BR setup, and SCAD ALL DIS.
SCC2 uses ET0A for SC FM SCAD with BYF5 or IR DFN, and ET0C
for SC FM BR (FSC/shift) and SC MD SETUP. The RTL previously
used the central ET0 for all seven terms. Connect those
terms to their documented sources. At the existing 50 MHz
resolution, ET0C (B611 1K25) and ET0A (B611 1F19) are
parallel amplifiers of ET0 with identical digital timing;
reuse the single pulse generator via a named ET0C alias.
Do not add another serial pulse amplifier or duplicate
equivalent state. Local register strobes retain the existing
synchronous abstraction. Physical propagation differences
between modules are not claimed to be represented.

Replay of the 15 previously linked MA10 guest fixtures
preserves the complete stop/readback and timing records.
The full existing regression (601 instruction intervals
per model, four stop/error controls) passes with both 161C
and MA10 on Charybdis and Basilisk. On Charybdis, comparison
against the preceding installation's reports confirms exact
equality of all 601 IT0 interval records for each memory
model, and all MA10 fetch totals and per-opcode aggregates.
Corresponding fixture timing totals agree across both hosts.
The new binaries are installed, checked byte-identical to
the tested artifacts, and the post-install shift/multiply
fixture passes on each host with each memory model. No new
verification scheme, test fixture, delay constant, opcode
admission, nominal P10PERF cost or GCC change is required.

This fixes the SC/SCAD source selection, not the remaining
distributed execution paths. ARC1/ARC2, AD1, BR1 and PC1
show why later work must preserve the relative ordering of
AR/BR capture, adder-control changes, condition evaluation
and PC updates. In particular, ARC1 and BR1 show ET0D for
AR-from-AD and BR-from-AR paths; PC1 shows ET0H for PC
control. Do not shift these individual consumers without
their associated data and condition paths. The original
schematics were inspected from the locally rendered PDF;
the public web PDF viewer was inaccessible.

Evidence: HOME/tmp/ka10-et0-register.TzND68aj (Charybdis)
and HOME/tmp/ka10-et0-register.d5IJmUxL (Basilisk), including
model builds, test logs, post-install reports and backups.
SCC1/SCC2 and PC1 renderings are in
HOME/tmp/ka10-control.9tsEFsaV.

### Distributed data-path and PC execution control (2026-12-16)

The locally rendered DEC-10-HMBB-D drawings ARC1/ARC2
(printed pp.58-59), AD1 (p.50), ARF (p.61), BR1 (p.65),
MQ1 (p.104), PC1 (p.110) and E (p.72) identify another
group of central ET0 terms that belong to distributed
execution pulses. Restore the documented ET0C, ET0D and
ET0H source selection together, rather than delaying
individual operand transfers independently of their
associated adder controls and condition sampling.

ET0C supplies the AR clear and selected left-half loading
terms, AD halfword increment/decrement control and the
DFN-specific carry-clear term. ET0D supplies the AR adder
loads, AR halfword transfers, BR-from-AR, MQ-from-AD and
associated AD operand/carry enable changes. ET0H supplies
the AR-from-PC and POPS AR-from-MQ terms, arithmetic flag
control and the execution-time PC load/skip terms. The
existing ET0A pulse is reused for ET0C/D/H because the
parallel B611 amplifiers have equal modeled latency
at the original 50 MHz resolution. The register updates
retain their existing synchronous abstraction; local
register-amplifier propagation is not independently
calibrated or added a second time.

The isolated MA10 candidate reproduces all 15 previously
linked fixture readbacks and fetch totals. The existing
full regression passes on both hosts for both memory
models: 601 instruction intervals and four stop/error
controls per host/model. Exact comparison of Charybdis
reports with the preceding installation shows that all
601 individual IT0 intervals per memory model and all
MA10 fetch totals and per-opcode aggregates are unchanged.
All corresponding fixture timing totals agree across
hosts. Both models have been installed and their binaries
compared with the tested artifacts. The post-install
shift/multiply smoke fixture passes on both hosts for
both memory models. Previous artifacts are backed up.

No opcode admission, fixture format, verification policy,
delay generator, memory controller, nominal P10PERF cost
or GCC change was made. This regression does not qualify
all changed source terms: stack transfers, halfword and
Boolean families, flag-dependent branches, UUO, I/O and
floating-point cases outside the existing bounded domain
still require targeted functional qualification. Remaining
ET0B/E/F and other execution pulse consumers and the
physical register/gate propagation remain open. The
public web PDF viewer and screenshot request failed;
the locally retrieved drawing images were inspected.

Evidence: HOME/tmp/ka10-et0-data.hf8JRsKY (Charybdis)
and HOME/tmp/ka10-et0-data.ob6Zpwik (Basilisk), including
model builds, full regression logs, installed reports and
prior-install backups. Local schematic crops are in
HOME/tmp/ka10-control.9tsEFsaV.

### Remaining distributed ET0 consumers and stack fixture (2026-12-16)

DEC-10-HMBB-D drawing BTMP (printed p.67, PDF p.70)
identifies ET0B at the fixed-point multiply start and MPF1
setting; BYTE (p.68, PDF p.71) identifies ET0B at both
byte-pointer branches. DSDV (p.71, PDF p.74) identifies
ET0A at DIV T0. EX (p.73, PDF p.76) identifies ET0E
for the IOT BLK illegal-operation clear and JRST mode
synchronization. CPA (p.69, PDF p.72) identifies ET0F at
the pushdown-list overflow detector. The parallel ET0B/E/F
B611 outputs reuse the existing digital ET0A pulse. Only
the confirmed source terms are reassigned; the local
register and gate abstractions remain unchanged.

All 15 prior MA10 fixtures retain their functional results.
Five fetch sums change as follows (20 ns ticks):

| Fixture | Previous | Corrected |
| --- | ---: | ---: |
| IBP | 354 | 355 |
| IBP boundary | 487 | 489 |
| Bytes | 3186 | 3192 |
| Byte fast | 1262 | 1264 |
| Shift/multiply loop | 2487 | 2490 |

The other ten prior fetch sums remain unchanged. Extract
the existing nominal stack guest into the shared fixture
module and admit only the six additionally exercised
opcodes 260-263 (PUSHJ/PUSH/POP/POPJ), 405 (ANDI) and
505 (HRLI). Its SIMH, PCjs and RTL readbacks agree. The
MA10 fetch total is 1138 ticks for ten intervals, versus
the existing nominal 23950 ns; 161C IT0 total is 3456
ticks. No nominal costs are changed. This does not qualify
stack overflow handling, executive-mode transitions, I/O
or the complete halfword/Boolean families.

Sixteen fixtures (611 intervals per memory model) and four
stop/error controls pass on both Charybdis and Basilisk;
corresponding fixture totals agree. Both model binaries
were installed, compared byte-for-byte to tested artifacts,
and passed the installed stack smoke checks. Previous
artifacts are backed up. No changes to the delay generator,
MA10 controller, PDP-6, nominal costs or GCC. Reuse the
existing registered testkit and report protocol. The
remaining central ET0 terms, distributed ET1/ET2 paths,
local gate propagation and independent MA10 bank release
still need qualification. No full nominal matrix rerun
was performed for the shared stack-source extraction;
the unchanged source was tested directly in PCjs.

Evidence: HOME/tmp/ka10-et0-rest.EqLs6ijN (Charybdis)
and HOME/tmp/ka10-et0-rest.ujAdW3bL (Basilisk), including
model builds, stack-check and replay logs, regression
logs, installed reports and prior-install backups.
Local BTMP/BYTE/DSDV/CPA drawing renders are in
HOME/tmp/ka10-control.9tsEFsaV.

### Distributed ET1/ET2 control (2026-12-16)

DEC-10-HMBB-D E (printed p.72, PDF p.75) shows three
parallel B611 outputs for each of ET1 and ET2. The
90 ns ET2B DEL line is driven by ET2B, not ET2.
S1 (p.122) uses ET2B DEL for the non-looping JFFO
store start. JFFO (p.93) sets JFFO F1 from ET0A and
starts its loop from ET2B DEL. Restore those sources.
Use one existing pa primitive per parallel fanout
group, with named aliases for the equivalent 50 MHz
outputs. No change to the original 215 ns ET1 delay
or the 90 ns line itself.

ARC1/ARC2, AD1, BR1, MQ1, PC1, MA1, BTMP and DSDV
identify the related distributed data and control
terms. Reassign them together: ET1A/B/C for AR, adder,
BR/MQ and MA; ET2A/B/C for AR, adder, PC, BLT and
division control. The original shared synchronous
register abstraction remains. The four central ET1/2
floating-point terms are not yet reassigned; the
candidate is not a complete physical reconstruction.

All sixteen preceding MA10 fixtures retain their
readbacks. Five fetch totals change (20 ns ticks):

| Fixture | Previous | Corrected |
| --- | ---: | ---: |
| BLT | 523 | 525 |
| BLT mixed | 1248 | 1252 |
| Division | 1947 | 1949 |
| Divide zero | 475 | 476 |
| Stack | 1138 | 1143 |

The other eleven totals are unchanged. Reuse the
existing nominal JFFO/JSA/JRA control and division-mode
guest sources in the shared fixture module. Add bounded
opcode admission for 243, 266, 267, 230 and 235.
The control fixture measures 1071 MA10 fetch ticks
(9 intervals); the division-mode fixture 2833 ticks
(12 intervals). Their 161C IT0 totals are 2879 and
5063 ticks. SIMH agrees with all expected readbacks.
The existing PCjs control and division/byte/BLT
nominal regression passes after fixture extraction.

Eighteen fixtures (632 intervals per memory model)
plus four stop/error controls pass on both Charybdis
and Basilisk. Corresponding fixture timing totals
agree between hosts. Both tested binaries are installed
and the post-install control guest passes on both hosts
with both memory models. Previous artifacts are backed
up. No change to nominal costs, MA10 controller, delay
generator, PDP-6 or GCC; the existing test protocol
is retained. Broader halfword/Boolean/test/flag and
floating-point coverage, remaining central pulse terms,
physical gate propagation and independent MA10 bank
release still need qualification.

Evidence: HOME/tmp/ka10-et12.RINgPjuF (Charybdis)
and HOME/tmp/ka10-et12.zeVYLKvC (Basilisk), including
model builds, candidate replay, targeted check logs,
full regression logs, installed reports and backups.
Local E/S1/ARC1/ARC2/AD1/BR1/MQ1/PC1/MA1/JFFO/BTMP/DSDV
drawing renders are in HOME/tmp/ka10-control.9tsEFsaV.

### Halfword and Boolean RTL qualification (2026-12-16)

Reuse the existing independent DEC halfword-transfer and Boolean
truth-function oracles and the nominal PCjs matrix source generator.
Move these functions into the shared p10perf_ka10_fixtures.py
module without changing their source operands, expected words or
nominal timing references. Exercise all 64 halfword (500-577) and
64 Boolean (400-477) opcodes, with both core and fast E, including
the existing opposite-sign halfword inputs. Each of the four guests
checks 128 words (AC and E per opcode). SIMH and the RTL run the
same linked image and agree with the oracle. The existing observer
also records every target opcode exactly once per matrix. Admit
the two complete opcode ranges to the bounded batch adapter
(126 new opcodes beyond the previously admitted ANDI/HRLI).
No CPU RTL correction was required.

| Matrix | Intervals | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: |
| Halfword core | 448 | 50004 | 201176 |
| Halfword fast | 448 | 47884 | 175288 |
| Boolean core | 448 | 50260 | 200564 |
| Boolean fast | 448 | 48276 | 175288 |

These totals include setup and result-recording instructions.
They are observed RTL timings, not new nominal DEC costs.
The prior eighteen fixtures retain their measured totals.
The expanded existing regression passes 22 fixtures (2424
intervals per memory model) and four stop/error controls on
Charybdis and Basilisk. All corresponding fixture totals agree.
The full existing nominal PCjs core regression, including its
halfword/Boolean and compare/test matrices, passes after the
source extraction. Both models have been installed and compared
byte-for-byte with the tested binaries; all four post-install
matrix guests pass on each host and memory model. Previous
artifacts are backed up.

This is opcode coverage for the existing matrix, not exhaustive
operand, AC/E alias, indexed/indirect, flag or interrupt coverage.
No additional verification policy or report format is required.
No change to the CPU, memory controller, delay generator, nominal
P10PERF costs or GCC. Remaining compare/test and branch families
can reuse their existing nominal matrix next. Floating-point,
executive/interrupt paths, physical gate propagation and
independent MA10 bank release remain open.

Evidence: HOME/tmp/ka10-logic.D8VEp3NB (Charybdis) and
HOME/tmp/ka10-logic.nU87pnjr (Basilisk), including candidate
builds, test-*, full-*, installed-* logs and prior-install
backups. The nominal core regression log is nominal.log on
Charybdis.

### Compare, conditional jump and bit-test RTL qualification (2026-12-16)

Reuse the existing DEC condition oracle and nominal PCjs compare/test
generator from test-p10perf-ka10-core.py in the shared fixture module.
The ten matrix guests retain their original operands, expected
accumulator and branch results, and nominal timing references.
Six comparison guests exercise 50 opcodes each (CAI/CAM/JUMP/SKIP,
AOJ/SOJ, AOBJP/AOBJN) for negative, zero and positive conditions,
with core and fast E. Four bit-test guests exercise all 64 opcodes
600-677 with zero/nonzero mask intersections and core/fast E.
The 556 cases check 1112 result and branch-marker words per model.
The SIMH and RTL linked images agree, and the existing interval
observer records each target opcode once per matrix. Admit the
114 additional opcodes (306 distinct opcode values total, with
JRST functions still restricted). No CPU RTL change was required.

| Matrix | Intervals per guest | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: |
| Compare core | 375 | 37757 | 146248 |
| Compare fast | 375 | 37437 | 142600 |
| Test core | 480 | 49408 | 189880 |
| Test fast | 480 | 48768 | 182584 |

These are complete fixture totals including setup and readback
instructions, not physical timing estimates. On Charybdis the
expanded existing regression passes 32 guests (6594 intervals
per memory model) and four stop/error controls. All 2424 prior
individual interval records and MA10 per-opcode aggregates are
unchanged. The full nominal PCjs core regression passes. Both
models are installed on Charybdis, byte-identical to their tested
artifacts; all ten post-install matrix guests pass per model.
Previous binaries are backed up. No changes to the CPU, memory
controller, delay generator, nominal costs or GCC.

Basilisk lost SSH connectivity during the isolated candidate build.
Its new builds, regression and installation are not qualified;
no installation command was issued there for this change.
The last verified Basilisk installation is the preceding
halfword/Boolean checkpoint (22 guests, 2424 intervals per model).
The new source admission and local qualification do not establish
exhaustive operand, alias, flag, interrupt or physical timing
coverage. Stack overflow, remaining floating-point and executive
paths and independent MA10 bank release remain open.

Evidence: HOME/tmp/ka10-compare.UAdwKGro (Charybdis), including
test-*, full-*, installed-* logs, nominal.log and prior-install.
The interrupted candidate workspace on Basilisk is
HOME/tmp/ka10-compare.v7VVjYjA; remote.log records the disconnect.

### Floating rounding correction (2026-12-16)

The existing FADR guest exposed a functional error in both memory
models: a positive half-mantissa-step addition returned 201400000000
instead of 201400000001. SIMH and the existing PCjs oracle agree.
DEC-10-HMBB-D KA10-0-NRNL (printed p.108, PDF p.111), B611 1D19,
combines the sticky-bit and positive-sign conditions with OR, not AND.
Correct nr_round accordingly; no delay constants change.

Reuse the two existing floating guests and add six signed FADR
rounding boundaries (quarter, half and three quarters of one ULP).
The nine exercised opcodes 132, 140, 144, 145, 150, 154, 160, 164
and 170 are admitted. MA10 fetch totals are 4100, 1552 and 4087
ticks for 20, 9 and 18 intervals; corresponding 161C IT0 totals
are 9659, 4202 and 9587 ticks. The nominal PCjs floating test passes.
On Charybdis, 35 guests and 6641 intervals per model plus four
stop/error controls pass; all 6594 previous timing records remain
unchanged. Both tested binaries are installed, with all three
floating guests passing after installation.

Basilisk is intentionally powered off, as confirmed by the user.
Its last verified installation remains the 22-guest checkpoint.
No new connection attempts or installations are required while off.
Remaining floating modes, execution pulse sources and physical
timing are not qualified by these tests. No nominal costs or GCC
changes. Evidence: HOME/tmp/ka10-float.2PT1BpqB on Charybdis.

### Ordinary floating arithmetic mode qualification (2026-12-16)

The existing shared fixture module now generates two floating
arithmetic mode guests, using exact operands 1.5 and 0.5. Each
exercises all seven non-long forms of FAD, FSB, FMP and FDV:
ordinary, memory, both, rounded, rounded immediate, rounded
memory and rounded both. Expected AC and E words follow from
the exact representable results 2, 1, 0.75 and 3 and the
instruction's destination mode. SIMH and the RTL agree with
all 112 expected words across core and fast E. The existing
interval observer checks each of the 28 target opcode values
exactly once in each guest. No CPU RTL change was necessary.

| Fixture | Intervals | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: |
| Floating modes, core | 196 | 30707 | 97859 |
| Floating modes, fast | 196 | 29267 | 83443 |

These totals include preparation and readback instructions.
The bounded adapter admits the 20 newly exercised values
(335 distinct opcode values total). Charybdis passes the
existing expanded gate: 37 guests, 7033 intervals per model
and four stop/error controls. All 6641 prior individual timing
records and MA10 fetch aggregates remain identical. Both
tested binaries are installed, checked byte-for-byte, and
pass both matrix guests after installation. Prior artifacts
are backed up.

This is opcode/destination-mode coverage with exact positive
operands, not exhaustive rounding, exponent, sign, alias or
flag coverage. Long floating forms (141/151/161/171), UFA/DFN,
remaining distributed execution pulses and physical timing
are still open. Basilisk remains intentionally powered off;
its last verified installation is the 22-guest checkpoint.
No changes to nominal P10PERF costs, GCC, CPU, memory
controller or delay generator. The existing registered
test gate and report format are reused.

Evidence: HOME/tmp/ka10-float-modes.urJ93VS8 on Charybdis,
including both builds, test-*, full-*, installed-* logs and
prior-install backups.

### Long and legacy floating opcode qualification (2026-12-16)

DEC-10-HGAA-D (May 1968), section 2.6, pp.2-38 to 2-41,
specifies KA10 long floating result words with a separate
exponent field in the low word. FDVL returns a quotient
and a floating remainder, not a generic double-length
quotient. UFA writes AC+1 while preserving AC and E;
DFN negates AC and the low fraction in E.

Two guests in the existing shared fixture module exercise
130/131/141/151/161/171 with core and fast E. Exact witnesses
cover FADL with a nonzero low word (one plus half a ULP),
FSBL and FMPL with zero low result, exact FDVL with zero
remainder, UFA with preserved input operands, and DFN
with a zero low fraction. Check AC, AC+1 and E against
the specified results; SIMH and the RTL agree with all
36 expected words. The existing observer verifies all six
opcode values in each guest. No CPU RTL change was needed.

| Fixture | Intervals | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: |
| Long/legacy float, core | 54 | 7768 | 25754 |
| Long/legacy float, fast | 54 | 7537 | 23123 |

The adapter admits the six additional opcode values
(341 total); all 35 KA10 floating opcodes now have
targeted functional witnesses. Charybdis passes the
expanded existing regression: 39 guests, 7141 intervals
per memory model and four stop/error controls. All 7033
previous timing records and MA10 aggregates are unchanged.
Both tested models are installed, compared byte-for-byte
and pass both new guests after installation. Previous
artifacts are backed up.

This is opcode coverage, not exhaustive long arithmetic
qualification. Nonzero FDVL remainders, DFN with a nonzero
low fraction or nonzero preserved E exponent/sign field,
long normalization and exception flags need further tests.
Remaining distributed floating pulse sources, physical
timing and independent MA10 bank release remain open.
The online PDF text was accessible but its screenshot
requests failed. No changes to nominal costs, GCC, CPU,
memory controller or delay generator. Basilisk remains
intentionally powered off; no connection attempts made.

Evidence: HOME/tmp/ka10-long-float.jwwBauWl (Charybdis),
including both builds, test-*, full-*, installed-* logs
and prior-install backups.

### Floating execution pulses and FDVL correction (2026-12-17)

DEC-10-HMBB-D drawing ARI (printed p.62) uses ET1B
for the DFN exponent transfer from SCAD and FSC sign
extension. SCC2 (p.127, B141 1C23) uses ET2A for the
FSC shift-counter load; NRNL (p.108) uses ET2B for
the FSC normalization start. FPFM (p.81) uses ET0B
for FMP exponent calculation and ET0 DEL A for ordinary
FDV exponent calculation, not central ET0 and ET0 DEL.
Connect the six terms to those sources. The existing
165 ns ET0 DEL A line from ET0A is now used. No new
delay constants, registers or amplifier primitives are
required; the existing parallel fanout abstraction remains.

The new nonzero-remainder FDVL witness (1 / 3) failed
identically in the preceding installed MA10 model and
in the six-source candidate with both memory models:
quotient 177525252524 rather than 177525252525, remainder
147400000000 rather than 146200000000 (octal). Thus the
functional defect predates these timing corrections.
FDV (p.77, PDF p.80), B312 1E01 and B611 1E04,
branches after FDT1 DEL using AD0B, not AR0. Correct both
complementary FDT1 DEL conditions to ad[0]. The corrected
candidate returns the expected quotient and remainder
in both memory models.

Reuse the shared long-floating guest generator for
FDVL 1/3, DFN with a nonzero low fraction and preserved
nonzero E high field, and FMPL (1+2**-26)**2, which has
a nonzero low result. Both core and fast E guests check
AC, AC+1 and E against independently derived exact words.
All 18 expected words per model agree with SIMH and the
corrected RTL. The two new guests have 27 intervals each;
MA10 fetch totals are 4107/3996 ticks (core/fast),
and 161C IT0 totals are 13042/11689 ticks.

| Prior fixture | Old MA10 fetch ticks | Corrected ticks |
| --- | ---: | ---: |
| Floating modes, core | 30707 | 30728 |
| Floating modes, fast | 29267 | 29288 |
| Long float, core | 7768 | 7769 |
| Long float, fast | 7537 | 7538 |
| Floating arithmetic | 4100 | 4104 |
| Floating exceptional/rounded | 1552 | 1555 |

The six-source candidate and final corrected candidate
have identical prior MA10 fixture totals. The other
33 prior guests retain their individual timing records
and aggregates exactly in both memory models. All 39
prior readbacks and stop records remain identical.
The expanded existing regression passes 41 guests,
7195 intervals per model and four stop/error controls
on Charybdis. Both installed binaries compare byte-for-byte
with the tested artifacts, and the two new guests pass
on each installed model with identical timing. Previous
artifacts are backed up.

No opcode admission change (341 total), new verification
protocol, nominal cost, GCC, memory controller or delay
generator change. FDVL sign, remainder and exponent
boundary coverage is not exhaustive; exception flags,
remaining central ET0 terms, executive/interrupt paths,
physical propagation and independent MA10 bank release
remain open. Basilisk is intentionally powered off.

Evidence: HOME/tmp/ka10-float-pulses.NcWqASw3, including
fpga and fixed candidates, replay and replay-fixed logs,
fraction-baseline.log, fraction-*, fixed-fraction-*,
full-* and installed-* logs, prior-install backups.
Local ARI/SCC2/NRNL/FPFM/FDV drawing renders are in
HOME/tmp/ka10-control.9tsEFsaV.

### Floating exception flags and JFCL (2026-12-17)

DEC-10-HMBB-D ARF (printed p.61) defines the arithmetic
flags, their transfer to the AR left half, and selective
JFCL clearing. The four new independent architectural
witnesses use JSP to save the flags, HLRZ/ANDI to isolate
OV/FOV/FXU/DCK, and JFCL 1 to test and clear FOV. A second
JSP checks that other flags remain set, and a second JFCL
must not jump. Each witness starts in a separate guest to
avoid carrying sticky FXU/DCK between cases.

| Case | OV | FOV | FXU | DCK |
| --- | ---: | ---: | ---: | ---: |
| Exact FMP (1 * 0.5) | 0 | 0 | 0 | 0 |
| FMP exponent overflow | 1 | 1 | 0 | 0 |
| FMP exponent underflow | 1 | 1 | 1 | 0 |
| FDV by zero | 1 | 1 | 0 | 1 |

All sixteen result/branch checks agree with the specified
flags and SIMH on both memory models. The existing RTL
already implements these paths correctly. Admit opcode
values 255 (JFCL) and 265 (JSP), for 343 total values.
No change to the CPU RTL is necessary.

| Fixture | Intervals | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: |
| Exact | 18 | 1843 | 5530 |
| Overflow | 18 | 1843 | 5530 |
| Underflow | 18 | 1843 | 5530 |
| Divide zero | 18 | 1598 | 5285 |

The existing regression passes on Charybdis with both
memory models: 45 guests, 7267 intervals per model and
four stop/error controls. All 7195 prior timing records,
fetch aggregates and readbacks are unchanged. Both tested
models are installed and byte-compared with the candidate
binaries. All four flag guests pass after installation
with identical timing. Previous artifacts are backed up.

This is targeted exception and FOV branch/clear coverage,
not exhaustive exception operand coverage or qualification
of all JFCL masks, carry/overflow combinations, JRSTF flag
restoration, interrupt delivery or stack overflow. Reuse
the existing test gate and report format. No changes to
nominal costs, GCC, CPU, memory controller or delay
generator. Basilisk remains intentionally powered off.

Evidence: HOME/tmp/ka10-flags.rjqbFsHF on Charybdis,
including both builds, simh.log, test-*, full-*,
installed-* logs and prior-install backups.

### JRSTF and complete JFCL mask matrix (2026-12-17)

Extend the existing shared flag fixture generator with all
16 combinations of the four arithmetic flags (OV, CRY0,
CRY1, FOV) crossed with all 16 JFCL AC masks. JRSTF
loads the initial arithmetic flags through an indexed
effective-address word, without enabling user mode or
changing interrupt state. In half the initial patterns,
FXU and DCK are set together; in the other half both
are clear.

JSP captures the restored flags before JFCL and after
selective clearing. Each case checks both snapshots,
the first branch decision, and the second JFCL not
branching after the selected flags have been cleared.
The expected words follow the arithmetic flag bitmask
and are independently verified against SIMH. All 256
cases (1024 checked words) agree for each memory model.
No CPU RTL modification is required. Extend the existing
batch admission for opcode 254 to JRST function AC=2
(JRSTF); the previously admitted AC=0 and AC=4 remain.
The number of distinct admitted opcode values remains
343. Other JRST functions remain rejected.

Each of the sixteen guests executes 304 measured
instruction intervals: 24416 MA10 fetch ticks or
83832 161C IT0 ticks per guest. The full existing
regression now passes 61 guests, 12131 intervals per
memory model, and four stop/error controls. All 7267
prior interval records, fetch aggregates and readbacks
remain unchanged. Both tested binaries are installed
on Charybdis and byte-compared with the candidates.
All sixteen new guests pass again on each installed
model, with identical timing. Previous artifacts are
backed up.

This qualifies arithmetic flag restoration and the
complete JFCL mask/initial-pattern cross product,
not every effective-address form of JRSTF or restoration
of privilege, byte-interrupt and other executive state.
FXU/DCK are exercised together, not independently in
this matrix. Stack overflow, remaining central ET0
consumers, interrupts, physical propagation and MA10
bank release remain open. No change to nominal costs,
GCC, CPU RTL, delay generator, memory controller or
verification protocol. Basilisk remains powered off.

Evidence: HOME/tmp/ka10-jrstf.IsX7cI9a, including both
builds, simh.log, test-*, full-*, installed-* logs,
compare-full.py and prior-install backups.

### Pushdown-list alarm and internal APR I/O (2026-12-17)

The CPA pushdown-list overflow flag is separate from the
arithmetic flags saved by JSP. Exercise PUSH, PUSHJ, POP
and POPJ with normal and wrapping left-half stack counts.
For each instruction, verify the resulting count, right-half
address, stored/popped value or return address, and the
CPA alarm through architectural CONI 0. Check the initial
clear state, alarm after the operation, persistence across
a benign instruction, and clearing by CONO 0,400000.
The observed status mask is 200000 (octal).

All eight guests and 56 expected words agree with SIMH
on both memory models. The existing ET0F overflow-detector
mapping requires no further CPU RTL change. Admit only
opcode 700 with AC=4 or AC=5 (APR CONO/CONI). Other APR
functions and external device opcodes remain rejected.
Two rejection controls exercise APR DATAI and PI CONI.
The admitted APR control/status instructions are not a
qualification of every possible CONO control word or
interrupt delivery; only the tested alarm path is covered.

| Instruction | Intervals per guest | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: |
| PUSH | 31 | 3831 | 11046 |
| PUSHJ | 33 | 3966 | 11502 |
| POP | 30 | 3722 | 10588 |
| POPJ | 33 | 3942 | 11502 |

Normal and wrapping cases have identical complete fixture
totals within each memory model. The expanded existing
regression passes 69 guests, 12385 intervals per model,
and six stop/error controls on Charybdis. All 12131 prior
interval records, readbacks and fetch aggregates remain
unchanged. Both tested binaries are installed, compared
byte-for-byte, and pass all eight alarm guests again with
identical timing. Previous artifacts are backed up.
There are now 344 admitted opcode values, with the
function restrictions above. No changes to CPU RTL,
delay generator, memory controller, nominal costs or GCC.
Basilisk remains intentionally powered off.

Evidence: HOME/tmp/ka10-stack-alarm.h0M7kCFb, including
both builds, simh.log, test-*, full-*, installed-* logs,
compare-full.py and prior-install backups.

### Internal priority interrupt control (2026-12-17)

The PI control/status guest exercises eight CONO control words:
reset, enable and disable channel masks, PI on/off, and reset
after enabling. CONI reads the active bit and seven channel
enable bits. All eight expected words agree with SIMH and
both RTL memory models. The existing PI RTL needs no change
for these functions. Extend opcode 700 admission to AC=12/13
(decimal), i.e. CONO/CONI for device PI (4), alongside the
already admitted APR functions (AC=4/5). Other I/O remains
rejected; APR DATAI and PI DATAI are rejection controls.

The separate channel-1 software request guest installs a JSR
at vector 42 (octal), enables PI, requests the channel, and
checks the handler result and resumed execution. SIMH passes.
In the initial RTL candidate the MA10 observer rejects an
unexpected instruction fetch address; the 161C observer reaches
the vector JSR and rejects opcode 264. A normal IT0 fetch
can be abandoned when PI is recognized at IT1, and the next
IT0 addresses the vector rather than the interrupted PC.
The existing per-instruction accounting does not distinguish
these cases. Neither observation establishes an RTL CPU
interrupt-delivery defect. Before extending the supported
domain, qualify the actual vector and resume boundaries and
the JSR/return path without treating discarded instructions
or vector bus activity as ordinary instruction intervals.

Apply the existing unsupported-domain rule explicitly:
reject at PI recognition or PI cycle before reporting a
successful timing profile. The guarded builds reject the
dispatch witness with "interrupt dispatch not qualified";
the independent SIMH run remains a positive control.
No new report format or verification policy is introduced.

The PI control guest has 40 intervals: 6120 MA10 fetch ticks
and 15168 161C IT0 ticks. The expanded existing regression
passes 70 guests, 12425 intervals per memory model, and
seven stop/error controls on Charybdis. All 12385 prior
interval records, readbacks and fetch aggregates are unchanged.
Both guarded binaries are installed, compared byte-for-byte
and pass PI control and dispatch rejection again. The number
of admitted opcode values remains 344. No CPU RTL, memory
controller, delay generator, nominal costs or GCC changes.
Basilisk remains intentionally powered off.

Evidence: HOME/tmp/ka10-pi.TUb4aKZa, including initial and
guarded builds, test-*, dispatch-*, full-*, installed-* logs,
compare-full.py and prior-install backups.

### Initial-fetch PI dispatch and return (2026-12-17)

The isolated signal trace of the existing channel-1 witness
shows that IT1 recognizes PI after the normal PC fetch.
The interrupted PC is retained. PI T0 and the next IT0
start the vector fetch at 42 (octal). The vector JSR
saves that PC, PIH is set, and JRST 10 dismisses the held
level and resumes the same PC. Both CPU/memory models
return the SIMH reference words without a CPU RTL change.

Correct the bounded batch observer instead of modifying CPU
timing. On PI recognition at the initial IT1, discard the
pending ordinary instruction and undo its tentative budget
count. For the next IT0, calculate the vector address from
the selected PI channel and verify it at fetch/decode.
Record the actual vector JSR with its vector address, not
the interrupted PC. Accept only the non-offset, non-overflow
JSR vector path with AC=0; reject ordinary JSR for now.
JRST 10 is admitted only with a held PI level. Unsupported
interrupted address chains, BLT interruption and overflow
vectors still fail rather than emit ordinary timings.

Two exploratory diagnostic records separate the abandoned
fetch overhead from the executed instructions:

    KA10_RTL_PI_ENTRY interrupted_pc vector ticks
    KA10_RTL_PI_FETCH interrupted_pc vector ticks

The first is measured from the discarded IT0 to vector IT0;
the second from the discarded memory accept to vector
memory accept, for MA10 only. Ordinary IT0 and MA10 fetch
aggregates exclude these overhead records. The adapter
checks the vector/address and count correspondence, and
preserves the existing ordinary interval and stop schemas.
Thus ordinary aggregates plus the corresponding PI overhead
account for the entire measured sequence. These remain RTL
diagnostics, not qualified nominal P10PERF costs.

For the original witness, the old diagnostic trace counted
14 instruction fetch slots, including the abandoned MOVEI.
The corrected observer counts 13 executed instructions
including HALT, with 12 ordinary completed intervals and
one separate PI entry. The measured intervals are:

| Section | MA10 IT0 ticks | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: |
| Abandoned fetch to vector | 46 | 50 | 129 |
| Vector JSR | 109 | 129 | 357 |
| Entire witness, ordinary intervals | 1653 | 1673 | 4199 |
| Entire witness, including entry | 1699 | 1723 | 4328 |

Seven additional independent witnesses check software
requests on channels 1 through 7: exact vector address,
saved PC, PIH while in the handler, PIH cleared after
dismissal, handler execution once, and resumed instruction
execution once. All 35 checked result words per model agree
with SIMH. Each channel guest has 21 ordinary completed
intervals (MA10 IT0 2935, fetch 2955; 161C IT0 8221 ticks)
plus the same separate entry overhead. Three budget controls
stop immediately before dispatch, after vector JSR, and
after dismissal. Three rejection controls cover non-JSR
vectors, ordinary JSR and JRST 10 without PIH.

The full existing regression on Charybdis passes 78 guests,
12584 ordinary instruction intervals per memory model and
12 stop/error controls. All 12425 earlier ordinary interval
records, readbacks and fetch aggregates are identical.
The tested observer, adapter and both native models are
installed; all eight PI dispatch guests and the three
budget controls pass again with identical timing. Previous
models and adapter are backed up. 345 distinct opcode
values admitted, including restricted vector JSR (264).

Scope: single software-request PI entry at initial IT1,
with JSR and JRST 10 return, on each of the seven channels.
Simultaneous/nested requests, CPA interrupt delivery,
user-mode transitions, alternate/overflow vectors, interrupted
BLT/address chains, and physical timing calibration remain
unqualified. No CPU RTL, memory controller, delay generator,
nominal costs or GCC changes. Basilisk remains powered off.

Evidence: HOME/tmp/ka10-pi-trace.4vXQDN1W, including
trace-*, candidate-*, channels-*, full-*, installed-* logs,
compare-full.py and prior-install backups.

### Simultaneous and nested priority interrupts (2026-12-17)

Extend the shared PI guest fixtures with two priority witnesses.
The first requests all seven enabled channels simultaneously,
checks their service order (1 through 7), each saved PC and
PIH mask, and resumption of the main program only after all
seven dismissals. The second enters channel 4, requests
channels 1 and 7 while 4 is held, and verifies that channel 1
preempts 4 while channel 7 waits until 4 is dismissed. The
nested held mask, restored outer held mask, saved PCs and
execution order are checked architecturally. All 36 result
words and ten vector entries per memory model agree with
SIMH and independently specified expected results.

The original observer incorrectly reports a stall on the
third return followed by another PI entry in the longer
161C simultaneous-request guest. At the fourth discarded
fetch, the absolute startup threshold of 20000 clocks has
elapsed, pending is clear and discarded is set. The raw
diagnostic trace confirms correct completion of all seven
interrupts without a CPU RTL change. Correct the watchdog:
a discarded fetch with an outstanding PI entry is still
active, and its original IT0 remains the timeout origin.
The 20000-clock bound is not increased.

| Fixture | Ordinary intervals | MA10 IT0 ticks | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: | ---: |
| Simultaneous seven channels | 101 | 12563 | 12559 | 42563 |
| Nested 4 / 1, deferred 7 | 56 | 7285 | 7297 | 23220 |

Each PI entry costs 46 IT0 ticks and 50 fetch ticks in the
MA10 model. For 161C the initial entry costs 129 ticks;
successive entries immediately following dismissal cost
211 ticks in these witnesses. The simultaneous guest has
one 129-tick and six 211-tick entries; the nested guest
has two 129-tick and one 211-tick entries. These costs
are separate from the ordinary aggregates above. No new
report format, verification policy or nominal timing
costs are introduced.

Charybdis: full existing regression passes 80 guests,
12741 ordinary intervals per memory model and 12 stop/error
controls. All 12584 previous ordinary intervals, PI entry
and fetch records, other fetch aggregates and readbacks
remain unchanged. Both tested models are installed and
byte-compared against their candidates; both new witnesses
pass after installation with identical timing. Previous
models are backed up. The admitted opcode count remains
345. No change to CPU RTL, memory controller, delay
generator, Python adapter or GCC.

This qualifies simultaneous software requests on all seven
channels and the tested higher/lower-priority nesting
sequence, not every possible nesting depth or request
arrival boundary. CPA interrupt delivery, alternate vectors,
interrupted BLT/address chains, executive mode transitions
and physical timing remain open. Basilisk remains powered off.

Evidence: HOME/tmp/ka10-pi-priority.Bwyjji8L, including the original
test-*, raw trace-161c.log, fixed-*, full-*, installed-*
logs, compare-full.py and prior-install backups.

### CPA overflow interrupt delivery (2026-12-17)

Three additional architectural witnesses exercise CPA requests
instead of software PI requests. PUSH with a wrapping stack count
requests channel 3; ADDI with maximum positive integer plus one
requests channel 2; FMP with maximum positive exponent times two
requests channel 6. The latter two enable their respective
overflow interrupt sources with APR CONO. Each guest checks
the actual APR alarm status, the held PI level, the saved
interrupted PC, handler execution once, and resumed execution
once. The handler clears its alarm before JRST 10; the arithmetic
and floating cases also disable the corresponding interrupt
enable. APR CONO disable and flag clear are separate bits
(040 and 010 for OV, 0400 and 0100 for FOV, respectively).
PDL clear is 0400000. All numbers in these control words
are octal. The initially attempted disable-only control words
did not clear the flags in SIMH; corrected the test setup,
not the CPU or expected result.

All 21 result words per memory model agree with SIMH.
The existing observer handles the initial-fetch entry path
without any change. Reuse its entry checker with a case-specific
MA10 IT0 interval instead of assuming every entry is 46 ticks.

| Fixture | Ordinary intervals | MA10 IT0 ticks | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: | ---: |
| PDL overflow | 33 | 4501 | 4545 | 12502 |
| Arithmetic overflow | 32 | 4384 | 4404 | 12406 |
| Floating overflow | 32 | 4750 | 4770 | 12950 |

Separate PI entry records:

| Source | Interrupted PC | Vector | MA10 IT0 ticks | MA10 fetch ticks | 161C IT0 ticks |
| --- | --- | --- | ---: | ---: | ---: |
| PDL | 001011 | 000046 | 70 | 50 | 329 |
| OV | 001010 | 000044 | 46 | 50 | 195 |
| FOV | 001010 | 000054 | 46 | 50 | 129 |

These are discarded-fetch-to-vector measurements, not
source-assertion-to-handler latency. The preceding memory
activity affects IT0-to-IT0 intervals; the MA10 accepted
fetch separation is 50 ticks in all three witnesses.

Charybdis: 83 guests, 12838 ordinary intervals per memory
model and 12 stop/error controls pass on the installed models.
All 12741 prior intervals, PI records, fetch aggregates and
readbacks remain identical. Installed binaries and adapter
are unchanged from their previous qualified checkpoints;
no rebuild or installation was required. 345 opcode values
remain admitted. Only the shared test fixtures and existing
regression are extended. No CPU RTL, nominal cost, GCC,
memory controller or delay generator change.

Scope: PDL, OV and FOV delivery with the tested APR assignments,
acknowledgment and ordinary JSR-vector return. Other CPA
sources (including clock, memory protection and nonexistent
memory), masked/disabled sources, repeated assertion and
mixed CPA/software priority cases remain unqualified.
Basilisk remains intentionally powered off.

Evidence: HOME/tmp/ka10-cpa-pi.94xZT59C, including test-*, full-*
logs and compare-full.py.

### CPA nonexistent-memory and clock interrupt delivery (2026-12-17)

Extend the shared CPA witness with read and write requests
to octal address 40000, immediately beyond the installed 16K
memory. Use the same memory capacity in SIMH via an additional
set CPU 16K initialization command; its default 256K would
not generate the intended alarm. Both requests deliver a CPA
interrupt on channel 5. All seven architectural result checks
per guest pass on both models and SIMH, including actual alarm,
quittierung (CONO APR 010000 plus channel), saved PC, held level
and exactly-once resume. These witnesses do not assert the
operand value returned by an unacknowledged read.

The CPU's existing gdly100us memory response timeout generates
NXM without changes to the bus or memory. IT0 intervals of the
faulting MOVE/MOVEM are 5075/5084 ticks (MA10) and 5158/5249
ticks (161C). The following discarded fetch to vector has
46/129 IT0 ticks respectively; MA10 fetch separation is 50 ticks.

The clock guest clears and disables the clock interrupt, polls
the real clock flag, then enables channel 4 and its CPA clock
source. It checks the latched flag before enabling, active flag
and enable in the handler, saved PC, PIH, disabled clock
interrupt and exactly-once resumption. It uses the unmodified
50 MHz divider (833334 clocks per 60 Hz pulse). No injected
timer state or accelerated divider is used. SIMH agrees with
the common architectural checks but reported a set clock flag
after disable/clear in the initial diagnostic run. Since its
clock is host-scheduled, a new tick can set the flag again;
the actual cause of that observation was not independently
traced. Keep the raw post-clear status as a separate RTL check
(after_flag=0), and require the enable bit clear in all models.
The polling iteration counts are model-specific.

| Fixture | MA10 intervals | MA10 IT0 ticks | MA10 fetch ticks | 161C intervals | 161C IT0 ticks |
| --- | ---: | ---: | ---: | ---: | ---: |
| NXM read | 31 | 9274 | 9294 | 31 | 16946 |
| NXM write | 32 | 9346 | 9366 | 32 | 17183 |
| Clock | 6750 | 837520 | 837540 | 2386 | 845815 |

All three witnesses use the existing PI entry and return
observer; the clock vector is 000050, the NXM vector 000052.
The clock entry is 46/129 IT0 ticks (MA10/161C), and 50 MA10
fetch ticks. The long polling test uses an explicit bounded
200000-instruction budget; the other guests retain 600.

Charybdis: 86 guests and 12 stop/error controls pass on both
installed models. Ordinary intervals total 19651 (MA10)
and 15287 (161C). All 12838 previous ordinary interval
records, PI records, fetch aggregates and readbacks are
unchanged. Installed binaries are byte-identical to the
prior qualified builds; no rebuild or installation was
necessary. Only test fixtures and the existing regression
are extended. 345 admitted opcode values unchanged. No CPU,
memory, observer, adapter, nominal cost or GCC changes.

Scope: genuine NXM operand read/write alarm and clock flag
latch with deferred interrupt enable. Direct enabled-clock
arrival at arbitrary instruction boundaries, repeated clock
interrupts, memory protection and user/executive transitions
remain unqualified. Basilisk remains intentionally powered off.

Evidence: HOME/tmp/ka10-cpa-nxm.ZUM8H2gO, including test-*, clock-*,
clock-fixed-*, full-* logs and compare-full.py.

### User mode and relocation protection (2026-12-17)

Five architectural guests configure PR/RL and PRB/RLB via
APR DATAO and enter user mode via JRST 1. The first two
exercise lower-segment operand read/write protection and
verify the user flag before the fault and executive flag
in the JSR interrupt handler. The other three exercise
actual relocation: lower code/data displaced by 2000 octal
words, upper data at virtual 400000 mapped to physical
4000, and a read-only upper segment whose protected write
leaves the physical data unchanged. The guests verify the
APR protection flag, saved PC and the relocated data where
applicable. The handler clears the protection flag and
dismisses the interrupt using JRST 10 to an executive
continuation. They do not yet resume the user program.

DEC-10-HGAA-D (May 1968), section 2.14, p.2-80, memory
protection flag bit 22, explicitly permits the saved PC
to point to the faulting instruction or its successor.
The diagnostic read-abort path in FPDPGA retains the
faulting PC (before ET0), whereas SIMH saves its successor.
Both write-abort paths save the successor. Retain the
separate exact expected PC values; do not modify CPU or
SIMH to force agreement. All common result words agree.
The PDF text was accessible; the web page-image request
failed, so no page-image verification is claimed.

The MA10 observer previously assumed physical fetch address
equals PC. For lower user-segment instruction fetch, check
the accepted bus address against virtual PC plus RL shifted
by ten bits, modulo 18 bits. Keep executive and vector
fetch addresses unchanged. Retain virtual PC in interval
records. Reject unsupported upper-segment user instruction
fetch and out-of-range relocated MA10 fetch. Allow only
APR DATAO (700 AC=3) and JRST 1 in addition to the prior
admission; the distinct opcode count is unchanged.

| Guest | Intervals | MA10 IT0 ticks | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: | ---: |
| Lower read protection | 34 | 4166 | 4190 | 11385 |
| Lower write protection | 34 | 4188 | 4212 | 11407 |
| Lower relocation | 30 | 4574 | 4574 | 13977 |
| Upper writable relocation | 29 | 3732 | 3732 | 10773 |
| Upper read-only relocation | 28 | 3630 | 3630 | 10337 |

PI channel 3 vector 000046: 51 MA10 IT0 and fetch ticks,
202/180 161C IT0 ticks for these read/write aborts.
Vector JSR is 110/357 IT0 ticks (MA10/161C).

Charybdis: 91 guests and 12 stop/error controls pass.
19806 MA10 and 15442 161C ordinary intervals. All prior
19651/15287 interval records, fetch aggregates, PI records
and readbacks are identical. Both candidate binaries
installed, byte-compared, all five new guests pass again
with identical timing. Previous models backed up.

Scope: lower user instruction fetch, tested lower and upper
operand relocation and protection, vector JSR entry and
executive dismissal. User-mode return via JEN, user I/O
permission, illegal instruction fetch, all PR boundaries,
upper code and interrupted address/BLT chains remain open.
No CPU RTL, memory controller, delay generator, Python
adapter, nominal cost or GCC changes. Basilisk remains off.

Evidence: HOME/tmp/ka10-protection.DhaMbMOL, initial diagnostic
builds/test logs, candidate builds and logs, reloc-simh.log,
full-*, installed-* logs, compare-full.py, prior-install.

### JEN return to relocated user mode (2026-12-17)

Two additional architectural guests exercise interrupt return
via JEN (JRST 12, octal). Enter user mode through JRSTF with
the initial flags 550140 (octal). A wrapping PUSH generates
a PDL alarm on channel 3. The vector JSR saves the user PC
and flags. In the executive handler, check the saved word,
clear the CPA alarm and clear the current arithmetic flags
with JRSTF before returning through JEN @handler. The resumed
user code snapshots the restored flags, increments a counter
once, and attempts a protected write. A second interrupt on
the same channel proves that the first JEN dismissed the
held level. The final handler checks its executive state,
the resumed user results and the stored stack value, then
dismisses to an executive HALT.

One guest uses identity relocation; the other copies its
user code/data 2000 octal words higher and configures RL
accordingly. All sixteen expected result words per model
agree with SIMH. The existing physical-fetch check handles
relocation after JEN without modification.

Admit JRST AC=12 octal (10 decimal), only in executive
mode with a held PI level. Restrict JRST 10 similarly.
An extra rejection control covers JEN without PIH. Reuse
the existing PI entry checker with per-entry MA10 IT0
expectations. No CPU RTL change.

| Guest | Intervals | MA10 IT0 ticks | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: | ---: |
| Identity | 57 | 6799 | 6818 | 19783 |
| Relocated | 60 | 8761 | 8780 | 27337 |

Both guests have two PI entries at vector 000046.
The PDL entry has 70/329 IT0 ticks (MA10/161C), and
the protection entry has 51/180 ticks. MA10 fetch
separation is 51 ticks for both; vector JSR costs
110/357 IT0 ticks. These entry records are separate
from the ordinary instruction totals.

Charybdis: 93 guests and 13 stop/error controls pass.
19923 MA10 and 15559 161C ordinary intervals. All prior
19806/15442 ordinary intervals, PI records, fetch totals
and readbacks are identical. Both candidate binaries
installed, byte-compared and both JEN guests pass again
with identical timing. Previous models backed up.

Scope: indexed JRSTF entry to user mode, indirect JEN
return after a PDL interrupt, restored flags, lower
user relocation and repeated same-channel service.
Other JEN addressing modes, user-I/O permissions,
unprivileged illegal operations, upper code, instruction
fetch protection and interrupted BLT/address chains
remain open. The existing JRST 10 rejection diagnostic
also covers JEN. No CPU RTL, memory controller, delay
generator, Python adapter, nominal costs or GCC changes.
345 admitted opcode values unchanged. Basilisk remains off.

Evidence: HOME/tmp/ka10-jen.94gMFvP2, including both builds,
simh.log, test-*, full-*, installed-* logs, compare-full.py
and prior-install backups.

### Basilisk catch-up qualification (2026-12-17)

Basilisk is online again. Build both native memory models with
Verilator 5.048 from the same FPDPGA base and byte-identical
modified CPU, delay generator, generated delays, runner, adapter
and shared test sources as the Charybdis JEN checkpoint. The
isolated build preserves the clean Basilisk Git checkouts.
The existing installed KS10 request decoder is byte-identical.

The full existing gate passes 93 guests and 13 stop/error
controls on each memory model. All 19923 MA10 and 15559 161C
ordinary instruction interval records, fetch aggregates, PI
entry/fetch records, stop records and readback words exactly
match the Charybdis checkpoint, including the bounded clock
polling witness. No CPU, toolchain or timing change is needed.

The initial sudo invocation required a password. System-wide
installation subsequently succeeded via doas -n, using the
existing install-ka10-rtl-model target for both models and
install for the adapter. Every installed artifact is byte-
identical to its qualified candidate. The full 93-guest and
13-control regression passes again on each installed model;
all 19923/15559 ordinary intervals, PI records, fetch totals,
stop records and readbacks exactly match the pre-install
reports and thus Charybdis. Previous installation backups
are retained. No permissions were changed.

Evidence: HOME/tmp/ka10-basilisk-sync.5VcXD9XK on Charybdis contains the
copied regression logs and reports; HOME/tmp/ka10-current.qKgNUZq2
on Basilisk contains the verified sources, native builds,
regression logs and previous installation backups.
Post-installation evidence: installed-*.log and
compare-installed.py on Charybdis; installed-*.log on Basilisk.

### User I/O permission and monitor UUO (2026-12-17)

Two architectural guests enter user mode with USER and UIO
set by executive JRSTF (14000 octal). In user mode, APR CONO
changes the PIA to 5, CONI reads the value into user memory,
and CONO restores PIA 3. User JRSTF clears UIO; a subsequent
user JRSTF requesting UIO cannot restore it. A PDL interrupt
collects the saved flags and user results in executive mode.
Both identity and lower relocation by 2000 octal words are
tested, with 14 expected words per memory model matching SIMH.

Three additional guests attempt CONI APR, CONO APR and HALT
without UIO. SIMH executes a monitor UUO through physical
040/041 (octal). On Charybdis, isolated raw RTL traces of both
memory models confirm the UUO decode, executive trap state,
stored instruction at 040 and JSR at 041. The handler checks
the stored instruction, saved user flags, executive state,
unchanged operand and unchanged APR PIA. All 15 words per
model agree with SIMH. These diagnostics do not emit the
qualified instruction timing protocol; the trap and vector
fetch boundaries still need qualification.

The regular observer explicitly rejects unprivileged admitted
I/O and privileged JRST functions rather than attribute a
monitor UUO and its vector to an ordinary instruction.
Existing restrictions on JRST 10/JEN and other opcodes remain.
Reuse the existing unsupported-domain rule and regression;
no new verification policy or report format is introduced.
Three additional rejection controls check that these guest
requests fail without a successful timing aggregate.

| Guest | Intervals | MA10 IT0 ticks | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: | ---: |
| Identity | 57 | 6595 | 6614 | 18973 |
| Relocated | 60 | 10993 | 11012 | 36145 |

Both positive guests have a PDL entry on channel 3 at vector
000046, with 70/329 IT0 ticks (MA10/161C), 51 MA10 fetch
ticks, and vector JSR 110/357 IT0 ticks.

Charybdis and Basilisk: all 95 ordinary timing guests and
16 stop/error controls pass per memory model; 20040 MA10
and 15676 161C ordinary intervals. All 19923/15559 prior
intervals, PI records, fetch aggregates and readbacks are
unchanged. Cross-host comparison also matches the three
rejected guest diagnostics; their 12 partial interval rows
per model are not counted as successful guest intervals.
The initial cross-host counter included those rows and was
corrected without changing any guest result.

Both tested native models installed on both hosts (doas -n
on Basilisk), all installed artifacts compared byte-for-byte,
and both positive and three rejection guests pass again with
unchanged timing. Previous installations backed up; clean
Basilisk checkouts retained. No CPU RTL, memory controller,
delay generator, Python adapter, GCC or nominal timing cost
change. 345 distinct admitted opcode values unchanged.

Scope: tested APR user I/O and UIO grant, clear and attempted
regrant; functional monitor UUO diagnostic only. Qualified
UUO timing/return, other I/O devices and functions, user HALT
with UIO, other privileged traps, upper code and instruction
fetch faults remain open.

Evidence: HOME/tmp/ka10-user-io.APZWjQsg on Charybdis and
HOME/tmp/ka10-user-io.H5Xz9eXr on Basilisk, including both native
builds, test-*, full-*, installed-* logs and prior-install
backups. Charybdis also contains diagnostic builds, trace-*
logs and compare-full.py / compare-hosts.py.

### Monitor UUO timing and JRSTF return (2026-12-17)

Qualify the previously rejected unprivileged direct APR
CONI/CONO and HALT witnesses. The initial IT1 decodes the
privilege violation; ET0 and the store cycle deposit the
trap instruction at physical 040 (octal). At the next IT0,
PC is still the faulting PC and MA is 040; E UUOF, E XCTF
and EX ILL OP identify the execution vector. The actual
fetch is at physical 041, not the PC or relocated user
address. The qualified vector is a direct JSR with AC=0.
The handler runs in executive mode. No CPU RTL change.

Count the faulting trap slot and vector JSR separately
against the batch budget, unlike a discarded PI fetch.
Keep the trap overhead outside ordinary instruction and
MA10 per-opcode aggregates. The existing diagnostic format
is extended with the following separate records:

    KA10_RTL_UUO_ENTRY fault_pc 000041 opcode ticks
    KA10_RTL_UUO_FETCH fault_pc 000041 opcode ticks

ENTRY is IT0-to-vector-IT0; FETCH is MA10 accepted
fetch-to-vector-accepted-fetch. The vector JSR is an
ordinary interval with PC=000041. The adapter validates
the allowed trap records, vector count and fetch record
correspondence and subtracts trap slots from the ordinary
interval/fetch-count equations. No nominal P10PERF schema
or costs change.

The three original witnesses agree with SIMH for all
15 result words. A fourth guest uses JRSTF to enter user
mode with flags 550140 (octal), traps on CONI, checks the
saved successor PC and flags, clears current flags in the
handler, then returns via indirect JRSTF. It checks the
restored user flags, exactly-once resume, unchanged operand
and a second trap on HALT with correct saved PC. All seven
additional words agree with SIMH.

| Guest | Ordinary intervals | MA10 IT0 ticks | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: | ---: |
| CONI privilege trap | 23 | 2648 | 2653 | 8731 |
| CONO privilege trap | 23 | 2648 | 2653 | 8731 |
| HALT privilege trap | 23 | 2648 | 2653 | 8731 |
| JRSTF return and second trap | 33 | 3438 | 3426 | 11796 |

Each of the three single-trap guests has one entry of
98 MA10 IT0 / 117 MA10 fetch / 340 161C IT0 ticks.
The return guest has two entries: 98/117/326 and
100/117/350 ticks. Vector JSR costs 129/458 IT0 ticks
(MA10/161C). These entry records are excluded from the
ordinary totals above. The single-trap guests stop after
25 slots including HALT; the return guest after 36.

Five boundary controls: STEP_LIMIT immediately before the
trap and after the vector JSR, rejection of a budget limit
between the trap store and vector fetch, rejection of a
non-JSR vector and an indirect unprivileged CONI. Existing
ordinary JSR, XCT, PI vector and other admission rules
remain. The three previous privilege rejection controls
become ordinary successful guests. There are now 18 controls.

Charybdis and Basilisk: all 99 guests and 18 controls pass
per model, 20142 MA10 and 15778 161C ordinary intervals.
The five UUO entry records per model are separate from
these counts. All previous 20040/15676 successful interval,
PI, fetch and readback records remain unchanged. All new
and old reports, including the new UUO entry/fetch records,
match across hosts. Both tested binaries and adapters are
installed on both hosts (doas -n on Basilisk), byte-compared
with the qualified candidates; four UUO guests and five
boundary controls pass again with identical records.
Prior installations backed up. 345 opcode values unchanged.
No CPU RTL, memory controller, delay generator, nominal
cost or GCC change.

Scope: direct unprivileged APR CONI/CONO/HALT, physical
monitor vector 040/041 with direct JSR, identity user
return via JRSTF and repeated trap. Other UUO opcodes,
local UUO, relocated monitor-UUO return, trap offset,
alternate vectors and indirect/indexed trap initiators
remain unqualified. The batch cannot stop successfully
in the intermediate trap/vector boundary.

Evidence: HOME/tmp/ka10-uuo.5XSgWN08 on Charybdis and
HOME/tmp/ka10-uuo.T6wM0J0Z on Basilisk, including native
builds, test-*, full-*, installed-* logs, prior-install
backups and local compare-full.py / compare-hosts.py.

### Local UUO matrix and long BLT progress (2026-12-17)

Two architectural guests exercise all 31 local UUO opcodes
001-037 (octal) with a nonzero AC and direct effective
address. The executive guest uses physical 040/041; the
user guest relocates its code, data and local vector by
2000 octal words. The vector JSR and indirect JRSTF return
preserve the mode. Every stored trap instruction and saved
user-mode flag is checked, with 124 expected words per
memory model matching SIMH. The relocated user guest
finishes via a monitor HALT privilege trap and copies its
result arrays back to the original linked addresses.
This also witnesses a relocated monitor trap entry, not
a relocated monitor JRSTF return.

Extend the existing UUO observer to recognize local
user vectors (EX ILL OP clear), checking the relocated
physical MA10 fetch address while retaining virtual 041
in the timing record. Executive UUOs and monitor traps
retain the physical vector address. Reuse the existing
UUO ENTRY/FETCH records and budget equations. The adapter
admits the 31 additional UUO opcodes in these records.
Other UUO forms and non-JSR vectors remain unsupported.

The initial fixture generated .set aliases with octal
digits in expressions interpreted in decimal and attempted
to export addresses beyond the linked TEXT section. DLINK
correctly rejected the invalid map. Use real result labels
and copy relocated results back to the linked image;
no assembler or linker fix was needed.

The first candidate also exposed a false watchdog timeout
during the long BLT copying the user segment on 161C.
Keep the existing 20000-clock no-progress bound but restart
it at each BLT T1 iteration boundary, with a hard maximum
of 262144 iterations (18-bit address space). The original
IT0 remains the interval origin. Scalar and PI waits
retain their original bounds. No CPU or delay changes.

| Guest | Ordinary intervals | MA10 IT0 ticks | MA10 fetch ticks | 161C IT0 ticks |
| --- | ---: | ---: | ---: | ---: |
| Executive local UUOs | 251 | 27971 | 27227 | 103856 |
| Relocated user local UUOs | 265 | 49925 | 49322 | 184509 |

All 31 executive UUOs have 88 MA10 IT0 / 112 MA10 fetch /
340 161C IT0 ticks per entry; all 31 relocated user UUOs
have 98/117/340 ticks. The final user monitor trap has
98/117/340 ticks. Vector JSR intervals are 129 MA10 ticks
for executive/monitor, 134 for local user; 458 for all
161C cases. The new 63 UUO entry records per model are
separate from ordinary aggregates.

Charybdis and Basilisk: 101 guests and 18 controls pass per
model, with 20658 MA10 and 16294 161C ordinary intervals.
All prior 20142/15778 intervals, PI/UUO records, fetch
aggregates and readbacks are unchanged. Complete records
match across hosts. Both tested binaries and adapters are
installed and byte-compared on both hosts (doas -n on
Basilisk); both new guests pass again with identical timing.
Prior installations backed up; clean Basilisk checkouts
retained. 376 distinct admitted opcode values, including
344 of 360 values in octal 130-677. The 16 missing values
in that regular range are 222,223,224,226,227,232,233,234,
236,237,244,245,246,247,256,257. These include undefined
or reserved forms; raw opcode counts do not measure
complete addressing, operand or physical timing coverage.
136 of the full 512 possible values remain unadmitted,
including UUO/reserved/device-specific I/O encodings.

Scope: direct local 001-037 with JSR vector, executive
and relocated user mode, and long BLT progress bound.
Indirect/indexed UUOs, other monitor opcodes, relocated
monitor return, arbitrary vector instructions, BLT
interruptions and physical timing remain open. No CPU RTL,
memory controller, delay generator, nominal timing cost
or GCC changes.

Evidence: HOME/tmp/ka10-local-uuo.IGjWJ9rc on Charybdis and
HOME/tmp/ka10-local-uuo.0V9b69n9 on Basilisk, including initial
candidate failure logs, final native builds, full-*
and installed-* logs, prior-install backups and local
compare-full.py / compare-hosts.py.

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

### PCjs functional baseline and UFA/DFN (2026-12-17)

Project scope now includes PCjs functional qualification and
CPU corrections, separately from its nominal timing model.
A diagnostic projection of the 112-guest RTL regression on
Basilisk initially passed 72 guests, failed 38 and deferred
two NXM guests requiring a 16K memory configuration.
Integer modes and double shifts pass. Long floating, PI,
stack alarms, protection, relocation and UUOs remain
incomplete. This diagnostic projection is not a new policy
or acceptance gate; the existing registered tests are reused.

Implement UFA in the existing PCjs signed-limb floating
addition path, with no left normalization and AC+1 result.
Implement DFN by negating the 36-bit high word and 27-bit
low fraction, retaining the nine high bits of E. Neither
operation requires BigInt or changes to the nominal cost model.

The new negative-unit UFA witness exposed a SIMH KA10 defect:
minus one plus minus one returned zero rather than
575400000000 octal (minus two). The common normalization
path skipped the required negative-unit right shift for UFA,
then cleared the exponent of the resulting zero fraction.
Use the existing right-normalization operation for this
KA10 UFA case without enabling left normalization or changing
other CPU targets. Rebuild the native pdp10-ka executable.

Shared legacy float fixtures check 13 ordinary cases plus
one negative-unit boundary, each with a core and AC operand.
All 84 expected words per emulator agree with FPDPGA MA10,
SIMH and PCjs. Reuse the registered floating regression;
legacy cases remain unpriced. Existing nominal floating
results unchanged. Both hosts have the corrected SIMH and
PCjs installed; targeted checks pass after installation.
The SIMH change also passes the full existing RTL regression:
Charybdis 101 guests / 18 controls and Basilisk 112 guests /
18 controls per memory model. All previous result and timing
records match exactly. Charybdis still lacks the separate
13-opcode integer RTL expansion installed on Basilisk.

Scope: exact tested UFA/DFN operands, not exhaustive
unnormalized inputs, exponent/flag boundaries or aliasing.
Four long modes FADL/FSBL/FMPL/FDVL remain unimplemented in
PCjs at this checkpoint. No GCC or nominal cost changes.

Evidence: HOME/tmp/ka10-simh-ufa.v8dBQswV and ka10-pcjs-float.jkzD8br2
on Charybdis, HOME/tmp/ka10-simh-ufa.e1fQqXlf and ka10-pcjs-current
on Basilisk. Initial PCjs diagnostic results in
p10run-backend-regression.ztgij4s2 on Basilisk.

### PCjs long floating modes and KA10 negative-half normalization (2026-12-17)

Implement FADL, FSBL, FMPL and FDVL in PCjs using the existing
floating arithmetic and exact Number limbs. Long add/subtract/multiply
return the signed high word and unsigned low fraction with a separate
exponent. FDVL consumes both AC fractions and returns quotient and
remainder using two 27-bit limbs. No BigInt or nominal price changes.

The signed FADL witness -1 + 2**-27 exposed a SIMH/RTL difference.
SIMH previously returned 577000000001 / 000000000000; both RTL
memory models return 576400000000 / 146400000000 (octal). Both
pairs encode the same numerical value. DEC KA10 maintenance
normalization description and KA10-0-NRNL test the high fraction:
AR9 set and AR10-35 clear terminates left normalization, independent
of the low fraction. Correct the SIMH KA long-mode normalization
loop and PCjs long-mode normalization accordingly. Ordinary/rounded
boundary semantics remain separately unqualified.

The shared testkit gains twelve signed/zero/remainder cases each
with core and fast E; includes nonzero AC+1 dividend and zero
divisor preservation. All 40 targeted runs (ten guests per SIMH,
PCjs, MA10 and 161C) pass: 210 exact result words per model. The
existing registered PCjs floating test passes, including previous
nominal timing checks. Reuse the registered RTL test, counting each
expected opcode with its actual multiplicity instead of assuming
unique opcodes. Both full RTL regressions pass on Charybdis: 103
guests and 18 controls per memory model, 20874 MA10 and 16510 161C
ordinary intervals. All 220 prior reports per model retain their
exact timing, stop and readback records. New signed fixtures:
108 intervals each, MA10 fetch ticks 16793/16313, 161C IT0 ticks
52798/47685 (core/fast E respectively).

Source and test changes integrated into the existing working trees;
private native SIMH register sanity passes. No new installed binaries,
commit/push, RTL, compiler or nominal timing changes. Basilisk's
separate integer expansion, further exponent/flag/address aliasing
and PCjs interrupt/protection/UUO semantics remain open. No physical
hardware qualification. Evidence HOME/tmp/ka10-pcjs-long.UmByep7m
(final.log, float-gate.log, full-ma10-verified.log,
full-161c-verified.log and private candidates). Online PDF page
renders were unavailable; the maintenance manual text and existing
NRNL RTL logic support the observed normalization boundary.

### PCjs pushdown alarms and executive priority interrupts (2026-12-17)

Correct CONO APR to use E as the 18-bit control word, not the
contents of E. Keep PDL separate from the architectural PS flags.
Use one full-word stack adjustment for PUSH/PUSHJ/POP/POPJ; carry
out (or borrow) sets the sticky APR alarm, including right-half
address wrap. The KA10-0-CPA PDL detector uses AD carry out, not
a test of the resulting left half. Add the APR channel assignment,
arithmetic/floating overflow enables and status/clear functions.

Implement PI PIO/PIR/PIH and active state in CPUState, with reset
and snapshot state. CONO PI changes the controls or requests;
CONI PI returns active, enabled and held masks. A pending higher
priority request is selected before the next ordinary instruction.
Fetch the executive vector through the existing instruction-fetch
path without advancing the interrupted PC. Accept the non-I/O
vector level, retain lower held levels, and dismiss the highest
held level with JRST 10. APR PDL, arithmetic and floating overflow
requests enter the same PI path; no separate batch CPU or nominal
interrupt price. PI dispatch causes the existing nominal observer
to report an unavailable timing profile.

All 22 existing stack/PI/APR guests pass on SIMH, PCjs, MA10 and
161C: eight stack alarm cases, PI controls and dispatch, seven
channels, simultaneous/nested requests and three APR sources.
Four new shared guests check three stack-pointer boundary cases
per instruction (12 cases, 36 exact result words). All 104 focused
runs pass (26 guests and 194 checked words per model). Reuse the
registered KA10 control and RTL tests. The new RTL guest intervals
are 33/39/33/36 (PUSH/PUSHJ/POP/POPJ); MA10 fetch ticks are
4095/4500/4041/4155, 161C IT0 ticks 11731/13099/11743/12415.

Both full RTL regressions pass on Charybdis: 107 guests and 18
controls per model, 21015 MA10 and 16651 161C ordinary intervals.
All 224 prior reports per model retain their timing, stop and
readback records exactly. Registered control, core, division/byte/
BLT, float, indexed and zero-shift tests pass with the private
PCjs candidate. The existing JFFO/JRA prices are unchanged;
interrupt delivery remains unpriced.

Scope: executive initial-fetch software/APR PI, tested JSR vector
and dismissal, not arbitrary combined control words, user-mode
entry, I/O vector pairs, mid-instruction interrupts, other devices,
clock, NXM, relocation, protection or UUO. The current PCjs CPU
explicitly rejects user-mode and I/O-vector dispatch rather than
claiming support. State serialization was updated but not separately
qualified. Sources and existing tests integrated into working trees;
no live install or commit/push. No SIMH, RTL, compiler or nominal
cost changes in this step. Evidence HOME/tmp/ka10-pcjs-pi.FF4e3C3a
(check.log, carry.log, control-gate.log, nominal.log, full-ma10.log,
full-161c.log).

### PCjs APR nonexistent memory and clock (2026-12-17)

Use real populated memory blocks. An absent CPU core read latches
APR NXM and returns zero; an absent write latches NXM without a
receiver. Direct/debugger reads retain the invalid-word sentinel
and do not latch APR. Other bus errors retain the previous stop
behavior. The shared APR CONO/CONI and PI paths handle NXM clear,
clock flag clear and clock interrupt enable/disable. The existing
CPU cycle timer latches the 60 Hz clock independently of enable;
this is approximate emulator time, not physical KA10 calibration.
The clock timer is included in reset/save/restore and old snapshot
timer-array compatibility, not independently qualified here.

A sentinel MOVE from address 40000 with 16K core exposed another
SIMH KA10 discrepancy: AC retained 123; both RTL models returned
zero. AR is cleared at the read request and MC NXM RD restarts
without a memory response. Correct SIMH KA10 absent reads to zero
and continue absent writes without a receiver, preserving NXM-stop
behavior. The private native register sanity check passes.

The new shared operand fixture checks ten exact words: last valid
word, no false alarm, cleared read result, sticky NXM, clear,
absent write alarm, unchanged valid neighbor, final clear. All
four models agree. Existing NXM read/write interrupt and deferred
clock enable guests pass on PCjs and corrected SIMH. PCjs also
checks after_flag=0 (as RTL does); SIMH's host-scheduled raw clock
flag may reassert. The batch adapter accepts decimal
P10RUN_PCJS_MEMORY_WORDS (16K-word multiples up to 256K, default
256K), validates image bounds and rejects outside-core readbacks.
Four invalid capacity controls and an outside-readback control pass.
The nominal observer rejects NXM timing even without PI; verified
against both the installed older model and current source model.
No nominal cost changes. All six registered PCjs test groups pass
with the installed-model candidate observer; the current source
observer's new NXM guard is tested separately.

Charybdis full RTL: 108 guests and 18 controls per memory model,
21055 MA10 and 16691 161C ordinary intervals. All 232 prior reports
per model retain identical timing, stop and readback records. New
NXM operand fixture: 40 intervals, MA10 IT0/fetch 15103/15127 ticks,
161C IT0 25168 ticks. No RTL, GCC or physical timing changes.
Source/test changes integrated locally, not installed or published.
Scope: tested executive operand NXM and deferred clock interrupt;
NXM fetch/indirect/RMW and stop-switch behavior, repeated enabled
clock arrival, state serialization, user-mode transitions and
relocation/protection remain separately unqualified.
Evidence HOME/tmp/ka10-pcjs-apr.jICdp3qO: nxm-probe.log, check.log,
operand.log, simh-build.log, control-gate-retry.log, nominal-retry.log,
source-guard.log, final-controls.log, full-ma10.log, full-161c.log.

### PCjs relocation, protection, JEN and UIO (2026-12-17)

APR DATAO loads both PR/RL and PRB/RLB pairs and the upper
write-protect bit. The shared CPU address mapping uses inclusive
1K-word block limits, lower segment priority and 18-bit relocation
wrap. Fast accumulators and executive/vector accesses bypass
relocation. Protected reads do not deliver an operand; protected
writes do not reach the bus. The APR protection alarm uses the
existing PI path. CPU abort handling discards the failed address
continuation. Debugger instruction inspection shares the address
mapping without generating an architectural protection alarm.

For user-mode PI, preserve USER through vector JSR so the saved
word includes the interrupted flags, bypass relocation for the
vector and its operands, then enter executive mode. JEN restores
the saved flags and PC and dismisses the held level. Restore UIO
using the privilege of the issuing instruction: executive may
set it; user may clear it but may not grant it. Unprivileged I/O
and privileged JRST operations are prevented from executing;
actual monitor UUO delivery remains to be implemented.

All eleven protection, relocation, JEN and UIO guests pass on
SIMH, PCjs, MA10 and 161C (70 result words per model). PCjs follows
the RTL saved-PC behavior for read aborts (faulting instruction),
while SIMH saves its successor; DEC permits both. Write aborts
save the successor. Two new boundary guests check fast ACs,
the last permitted lower word, indexed access, physical and
unrelocated guards, preserved AC and protected read/write.
Each has 49 ordinary intervals. MA10 IT0/fetch ticks are
7384/7384 (read) and 7406/7406 (write); 161C IT0 ticks are
24497 and 24519. PI channel 3 entry is 51 MA10 IT0/fetch ticks
and 202/180 161C IT0 ticks. All six registered PCjs test groups
pass, including rejection of nominal PI/JEN timing profiles.

Full RTL: 110 guests and 18 controls per memory model,
21153 MA10 and 16789 161C ordinary intervals. All 234 prior
reports per model retain their timing, stop and readback records.
Sources and fixtures integrated locally, no install or push;
no SIMH, RTL, compiler or nominal cost changes. Scope is the
qualified operand/relocation and JSR/JEN cases. Upper code,
protected instruction fetch, RMW/byte/BLT restart details,
other user PI vector forms, snapshot and debugger integration
remain separately unqualified. Next: monitor/local UUO delivery.
Evidence HOME/tmp/ka10-pcjs-protection.hYkdm33O: check.log,
boundary.log, control-gate.log, nominal.log, full-ma10.log,
full-161c.log.

### PCjs local, monitor and unassigned UUOs (2026-12-17)

Reuse the CPU instruction-fetch path for UUO execution. Deposit
opcode, AC and resolved E with I/X cleared; local user UUOs use
relocated 040/041, monitor UUOs use physical 040/041, unassigned
100-127 use physical 060/061. Preserve USER and the saved flags
until the monitor vector JSR completes, then enter executive.
Local JSR retains user mode. No PI hold is acquired or dismissed.
User I/O and privileged JRST without UIO enter the monitor trap
instead of stopping as undefined; UIO follows the KA10 EX logic.
Other vector instructions are explicitly rejected. The pending
UUO state is reset and serialized with the CPU state, not yet
separately snapshot-qualified.

The four new shared guests exercise 000, 040-077 and 100-127,
each in executive and relocated user mode, with indexed and
indirect examples and indirect JRSTF return. Together with the
existing 31 local opcodes in both modes, three privilege traps
and monitor return guest: ten guests, 378 expected words per
model. All pass on PCjs, corrected SIMH, MA10 and 161C. The
SIMH unassigned 060/061 path previously incremented PC at the
trap as well as vector JSR; inhibit the trap PC increment on KA
as in the 040/041 path. Both RTL models confirm exact return
without skipping the next instruction. Native SIMH register
sanity passes. The generic UNIMPLEMENTED regression now uses
an unsupported device, not opcode zero (a valid monitor UUO).

Extend the existing bounded RTL observer and adapter to both
vector pairs and explicit 000-127, retaining privilege-trap and
vector restrictions. Exact entry/fetch and vector JSR checks
remain separate from ordinary intervals. The new witnesses are:

| Guest | Intervals | MA10 IT0 | MA10 fetch | 161C IT0 |
| --- | ---: | ---: | ---: | ---: |
| Monitor executive | 302 | 32522 | 31754 | 118580 |
| Monitor relocated user | 310 | 37755 | 37133 | 138424 |
| Unassigned executive | 199 | 22103 | 21551 | 82126 |
| Unassigned relocated user | 205 | 26150 | 25699 | 97392 |

114 successful guests and 18 controls per RTL memory model on
Charybdis, 22169 MA10 / 17805 161C ordinary intervals, all 238
prior reports per model unchanged (stop/readback and timing
records). 433 observed/admitted numeric opcode values versus
376 previously; the 57 additions are explicit UUO opcodes.
All six PCjs registered test groups pass, with UUO nominal timing
explicitly unavailable. No CPU RTL, GCC or nominal cost changes.
Source/test changes integrated locally; private RTL and SIMH
builds, no install or commit/push. Existing installed RTL models
retain their prior admission until deployed with the new adapter.

Scope: JSR vectors, tested direct/indexed/indirect explicit UUOs,
local/monitor relocation and JRSTF return; arbitrary vector
instructions, indexed/indirect privilege traps, nested trap and
PI combinations, secondary CPU trap offset and snapshot state
remain unqualified. The RTL admission still has the previously
listed 16 unadmitted values in the regular 130-677 range.
Evidence HOME/tmp/ka10-pcjs-uuo.7MlYnaxp: check.log, matrix.log,
matrix-ma10.log, matrix-161c.log, matrix-simh-final.log,
simh-build.log, control-gate.log, nominal.log and full-* logs.

### Complete regular opcode matrix and XCT (2026-12-17)

Recover the eleven previously qualified Basilisk integer-mode
and double-shift fixtures and the thirteen additional RTL opcode
admissions from HOME/tmp/ka10-integer.KbEzeydT on Basilisk.
Keep their arithmetic oracles and exact timing assertions; all
original MA10/161C interval totals match on Charybdis. This
reconciles IMULM/B, MUL/M/B, IDIVM/B, DIV/M/B and ASHC/ROTC/LSHC.
PCjs already implements these tested operations.

Two additional guests cover base KA10 reserved 247/257 (no
optional hardware) and XCT. Both RTL models preserve the AC pair,
operand word and checked flags for 247/257. PCjs now uses its
existing NOP operation; SIMH KA 247 must not fall through to the
unassigned UUO after its optional ITS/WAITS cases. The native
SIMH build and register sanity check pass. XCT needs no PCjs CPU
change for these guests. Extend the existing RTL observer to
recognize executive XCT and nested target fetches, retaining the
original PC until a target instruction completes or transfers.
The target must be inside linked core; vector/user XCT and an
incomplete XCT at the budget boundary are rejected. The existing
unsupported-XCT control now uses an out-of-image target. The
XCT observer charges each fetched slot as an exploratory ordinary
interval, not a nominal whole-instruction price.

| Guest | Intervals | MA10 IT0 | MA10 fetch | 161C IT0 |
| --- | ---: | ---: | ---: | ---: |
| Reserved control | 18 | 1700 | 1724 | 6196 |
| XCT, nested/indirect/indexed/skip/transfer | 20 | 1631 | 1655 | 5736 |

All thirteen added guests and 424 checked words pass in SIMH,
PCjs and both RTL memory models. Reuse the existing registered
control and division/byte/BLT tests. The RTL regression's optional
--pcjs RUNNER executes the same fixture/result oracle in PCjs
with 16K populated core, RTL's permitted protected-read PC and
raw clock flag, and a separate PCjs microstep budget. This is
an extension of the existing regression, not a new verification
scheme. The complete PCjs projection passes 127/127 guests and
4211 result words; the two RTL suites each pass the same 127
architectural guests and 4211 result words against SIMH (with
its previously documented permitted saved-PC/raw-clock differences).
Each RTL suite passes 19 controls. There are 23354 MA10 and
18990 161C ordinary intervals. All 246 prior reports per model
retain the timing, stop and readback records; the unsupported
XCT rejection fixture is intentionally revised. The six existing
PCjs test groups pass with the installed-model candidate observer
(after correcting an initial test-script argument error); the
current source observer separately rejects nominal XCT timing
and leaves 247/257 unpriced.

449 observed numeric opcode values: all 360 values in 130-677
(including the two reserved no-ops), all 88 in 000-127, and 700.
Only 701-777 remain outside the observed numeric inventory;
these are device-dependent I/O encodings, not missing ordinary
instructions. This is not exhaustive addressing/operand or
exception coverage. User/fast-memory XCT, other vector forms,
interrupted instruction execution and external I/O are not newly
qualified. No CPU RTL, GCC or nominal cost changes. Tested
sources and existing tests integrated locally, private builds
only, no install or commit/push. The previous installed models
are unchanged. Evidence HOME/tmp/ka10-regular.8E48Gqwr:
Basilisk source/log copy, probe*.log, simh-build.log, build-*.log,
full-*.log, nominal.log, nominal-retry.log, source-nominal.log.

### Alternate PI vectors and interruptible BLT (2026-12-17)

Five executive vectors (PUSHJ, JSP, JSA, JRST, AOS) and three
relocated user vectors (PUSHJ, JSP, AOS) extend the existing
JSR fixtures. A non-I/O vector accepts PI; only the hardware
AR FM PC(J) transfer class leaves user mode. Vector operands
bypass relocation while the interrupted USER flag remains
available for the saved PC word. AOS accepts PI and retains
user mode, addressing physical rather than relocated core.

SIMH KA JSA saves PC without the normal increment during PI,
transfers to E+1 and accepts the interrupt. The KA address
translation suppresses relocation throughout a PI vector, not
only for its fetch. The unassigned flag bits of the full
PUSHJ return word exposed an independent RTL defect: AR LT
FM FLAGS previously left unrelated bits from the previous
AR contents in the saved word, including indirect/index bits.
Assign the full 18-bit flag half at the existing pulse, with
all unused bits zero (DEC-10-HGAA-D section 2.9). This also
applies to JSP and JSR. The original indirect PUSHJ return
now passes, with the entire saved word checked in executive
and relocated-user mode. No delay or memory model change.

A ninth guest triggers a real APR NXM while BLT crosses the
16K boundary. Both RTL models interrupt after the completed
word, save the next source/destination pair in AC and retain
BLT PC. The handler records the unmodified next destination,
clears APR and dismisses PI. The resumed transfer completes
with AC retaining the saved pair, not the terminal address.
SIMH KA now samples PI between words independently of its
host event cadence. PCjs retains a single internal BLT pair
across host scheduling steps, without re-fetching or changing
AC; a real interrupt commits the pair before vector dispatch.
The CPU state extension serializes this pair; snapshot and
interactive debugger integration are not separately qualified.
The nominal observer follows actual continuation reads/writes,
retaining the previous cost formula and microstep accounting.
Interrupted BLT remains unavailable for nominal pricing.

| Guest | Intervals | MA10 IT0 | MA10 fetch | 161C IT0 |
| --- | ---: | ---: | ---: | ---: |
| Executive PUSHJ | 18 | 2566 | 2586 | 6621 |
| Executive JSP | 18 | 2411 | 2431 | 5935 |
| Executive JSA | 20 | 2705 | 2725 | 7079 |
| Executive JRST | 15 | 2113 | 2133 | 5021 |
| Executive AOS | 14 | 2045 | 2065 | 4793 |
| User PUSHJ | 42 | 6394 | 6418 | 20357 |
| User JSP | 41 | 6199 | 6223 | 19671 |
| User AOS | 38 | 6012 | 6012 | 19355 |
| Interrupted BLT | 25 | 18524 | 18548 | 24944 |

Nine new guests and 66 checked words/model pass on SIMH,
PCjs, MA10 and 161C. The existing RTL observer/adapter admits
these additional bounded non-I/O vector forms. The former
JRST rejection control now rejects unqualified MOVEI vectors.
The complete 136-guest projection passes 4277 readbacks per
model. Both RTL suites pass 19 controls, 23585 MA10 and
19221 161C intervals; all 254 previous SIMH/RTL guest reports
per memory model have identical timing, stop and readback
records. All 127 previous PCjs guest reports retain stop and
readback data. All six registered PCjs groups pass, including
an initially failed test-script import/iteration fixed on retry;
current source observer also passes division/byte/BLT and
indexed tests. No GCC or nominal cost changes. Tested working
trees integrated locally, no install or commit/push.

Evidence HOME/tmp/ka10-pi-vectors.TU59IAQE: probe-final-native.log,
probe-fixed-ma10.log, probe-fixed-161c.log, full-ma10.log,
full-161c.log, control-retry.log, nominal.log, source-nominal.log.
Scope excludes PI I/O and overflow vectors, user JSA/JRST,
protected BLT restart, byte/RMW and interrupted indirect chains,
other vector instruction forms, and physical timing qualification.

### Byte phase PI and protection restart (2026-12-17)

Qualify BYT7A/IT1 interrupt recognition and the saved BYF6
(byte interrupt/BIS) state. Two user-mode protection witnesses
increment a valid ILDB/IDPB pointer and fail the second-phase
access. The handler records the untouched target and AC, the
once-incremented pointer and saved USER/BIS flags, extends the
lower segment and retries with JEN. No second increment; final
BIS is clear. SIMH saves the successor for this protection abort;
PCjs and both RTL models save the byte instruction PC. The guest
explicitly repairs the saved PC for the retry, preserving flags.

Two executive witnesses resolve an indirect address through
absent 16K core, yielding a pointer location in fast AC0. The
following pointer memory request samples the NXM alarm. At
BYT7A/IT1, PI interrupts ILDB/IDPB with BIS set, the original
PC and AC intact, and the pointer increment already committed.
The handler repairs the index and returns using JEN. The target
and final pointer match all four models. Four negative controls
instead read the pointer itself from absent core (ILDB, IDPB,
LDB, DPB): no PI is latched at the byte phase boundary, so the
instruction finishes before PI and BIS is clear in the saved
word. This distinguishes the actual hardware boundary from
unconditional PI polling between host decode steps.

SIMH KA now latches enabled bus requests at memory requests
(PIR STB), excludes held channels and inhibits sampling during
PI cycles. Use the existing modify-cycle state so the completion
of a combined core RMW is not another request. PI arbitration
uses the latched PIR rather than the live IOB lines. PCjs shares
its APR sampling and physical memory access helpers, caches the
pointer after its first phase (no redundant read), and allows
only a previously latched PI request at the byte boundary. BIS
is set for all four two-phase byte instructions. For combined
byte pointer RMW, check write permission at the read phase and
distinguish the combined write from a new request. The initially
combined treatment of the DPB target is corrected below.
The nominal observer forwards
the memory-cycle qualifier and retains existing byte prices.

Extend the existing bounded RTL observer: a decoded byte at
BYF5/BYF6/IT1 with a pending PI closes its partial interval at
IT1, then measures entry to the vector separately. In MA10 the
partial fetch interval likewise ends at IT1, and PI fetch overhead
starts there; no double counting or additional instruction fetch.
No CPU RTL or delay changes. Witness totals:

| Guest | Intervals | MA10 IT0 | MA10 fetch | 161C IT0 |
| --- | ---: | ---: | ---: | ---: |
| Protected ILDB restart | 49 | 7262 | 7267 | 22619 |
| Protected IDPB restart | 49 | 7321 | 7345 | 22682 |
| ILDB byte-phase PI | 30 | 9254 | 9272 | 16538 |
| IDPB byte-phase PI | 30 | 9332 | 9350 | 16796 |
| ILDB absent pointer | 28 | 8581 | 8601 | 15287 |
| IDPB absent pointer | 28 | 8634 | 8654 | 15340 |
| LDB absent pointer | 28 | 8565 | 8585 | 15271 |
| DPB absent pointer | 28 | 8618 | 8638 | 15324 |

Byte-phase PI entry is 6 ticks (both models), MA10 fetch entry
12 ticks; the original instruction partial interval is 5212
MA10 / 5384 161C ticks for each incrementing byte witness.
The interrupted byte remains unavailable for nominal pricing.

Eight additional guests / 72 result words per model pass.
Full 144-guest projection, 4349 result words/model; 19 controls
per RTL model. 23855 MA10 and 19491 161C ordinary/partial
intervals. All 680 prior guest reports (544 SIMH/RTL, 136 PCjs)
retain their timing, stop and readback records where present.
All six existing PCjs test groups pass with the current source
observer. Native SIMH register sanity passes. Source/test
changes integrated locally, no install or commit/push. No GCC
or nominal cost changes. Evidence HOME/tmp/ka10-byte.xhmkWYTD:
probe-native.log, probe-rtl-ma10.log, probe-rtl-161c-retry.log,
full-ma10.log, full-161c.log, gates.log, simh-build.log.
Initial absent-pointer PI expectations were rejected by hardware;
retest the actual entry boundary. A premature 161C run before
its build completed was repeated successfully. Scope: these
byte pointer/target, protection and PI boundary witnesses. Other
RMW instructions, arbitrary interrupted indirect chains, upper
read-only byte targets, timed external requests, snapshot and
debugger integration remain separately unqualified.

### Combined and separate memory cycles at protection and NXM (2026-12-17)

Qualify the KA10 FCE PSE versus FCE/SCE distinction, not a
blanket atomicity rule. For a combined core request, write
protection is checked before the read response, ALU evaluation,
flag changes or AC stores. The RTL retains the instruction PC;
SIMH records the successor for this protection fault. For a
separate read/write or pure store, ST1 can store AR to AC before
ST6 requests the protected write. SAC2 follows the write, so the
second AC remains unchanged if that request is denied.

PCjs uses the existing read/write memory-cycle qualifier for
arithmetic, logical, self-transfer, halfword-preserving, AOS/SOS,
EXCH and DFN combined operations. MOVES, SETMM and SETMB must
perform the read/restore cycle even when the value is unchanged.
Halfword memory fill variants do not need a destination read;
shared halfword handlers select the correct cycle. DIVB stores
the first AC before the separate memory write, then AC+1.
DPB/IDPB target accesses use FCE/SCE (unlike the combined
pointer increment): DBT1 clears BIS before the target store.
A protected read still preserves BIS for restart; a write-only
violation in the upper read-only segment does not.

SIMH KA separates floating and integer multiply/divide operand
reads from their stores, writes the first AC before a split
both-mode store, handles pure-write Boolean both forms in the
same order, and qualifies EXCH/DFN/SETMB as combined requests.
The deposit-byte target read is not a modify request and BYTI
clears after it succeeds. Other processor variants retain the
previous compile-time paths; only KA was rebuilt here.

Nineteen protected upper-segment guests test the initial AC,
flags, protected word, neighboring guard and APR alarm. Three
more test AC+1 on MULB, IDIVB and DIVB. Six NXM guests test a
zero read, discarded write, complete AC update and saved PI PC;
AOSA also proves the skip occurred before PI. Three JEN guests
repair the upper segment and retry ADDB/AOSA/EXCH, proving the
result, overflow flags and skip/transfer take effect once.

| Witness | Intervals | MA10 IT0 | MA10 fetch | 161C IT0 |
| --- | ---: | ---: | ---: | ---: |
| Combined upper protection (12 forms) | 32 | 4014 | 4014 | 11919 |
| Protected IMULB | 32 | 4403 | 4403 | 12484 |
| Protected FADB | 32 | 4169 | 4169 | 12250 |
| Protected IDPB target | 32 | 4498 | 4498 | 12677 |
| Protected MULB | 34 | 4576 | 4576 | 13156 |
| Protected IDIVB | 34 | 4856 | 4856 | 13436 |
| Protected DIVB | 34 | 4868 | 4868 | 13448 |
| NXM ADDB | 29 | 8701 | 8721 | 15926 |
| NXM AOSA | 28 | 8559 | 8579 | 15439 |
| JEN ADDB restart | 39 | 5002 | 5009 | 15426 |
| JEN AOSA restart | 38 | 4855 | 4862 | 14939 |
| JEN EXCH restart | 39 | 4994 | 5001 | 15418 |

31 new guests / 210 result words per model. Both complete
175-guest RTL matrices and the PCjs projection pass with the
final candidates (immutable final-tests snapshot).
4559 readbacks per model; 24854 MA10 and 20490 161C intervals
(including the supplementary witnesses). 19 control cases per
RTL model. All 720 prior guest reports retain timing, stop and
readback data where present, including SIMH raw examine values.
All six existing PCjs groups pass (three supplemental double-word
cases separately checked on all four backends). Native KA register
sanity passes. Existing registered control/RTL timeouts enlarged
to 300/600 seconds for the larger suite. No CPU RTL, delay,
nominal cost, GCC or verification protocol changes.
Source/test changes integrated locally; no install or commit/push.

Evidence HOME/tmp/ka10-rmw.zKdU502v: probe-corrected.log,
probe-nxm.log, probe-retry.log, probe-double.log, double-final.log,
setmb-retry.log, simh-rebuild.log, final-ma10.log,
final-161c.log, gates.log. Initial protection literal/handler,
stale private build and accidentally overwritten prior IDPB
expected time corrected; reruns pass. Remaining scope: arbitrary
interrupted indirect chains, protected fetch and BLT restart,
other operands/aliases and protection combinations, timed external
PI requests, I/O/overflow vectors and physical qualification.

### Interrupted indirect address resolution (2026-12-17)

AT4 clears AR before requesting the next indirect word. MC ILLEG
ADR during address resolution, like a missing core response,
returns to IT1 with zero. This differs from a protected operand
read abort. Four indexed multilevel MOVE/AOSA witnesses exercise
terminal NXM and lower segment protection, including the resulting
AC0 operand, AC result, skip and saved PC/USER state. AOSA skips
before the APR vector is taken. SIMH KA shares its existing memory
read helper with an explicit indirect-cycle qualifier; PCjs
propagates the corresponding qualifier through readWord and its
nominal observer. Both now preserve the zero address response
rather than aborting the instruction on indirect protection.

Two further witnesses use a genuine 60 Hz clock request to break
an open two-word indirect chain. The executive and relocated user
cases save the original MOVE PC and unchanged AC, repair the chain
in the handler and restart via interrupt dismissal/JEN. User
relocation is retained and the original physical address chain
is untouched. PCjs tests the latched PI request after each AT4
response, before evaluating its returned I/X/Y bits. SIMH already
handles the clock-driven interruption at this boundary. This
qualification does not admit interrupted XCT or UUO/vector chains.

The existing RTL observer recognizes AT4 -> IT1 separately from
byte-phase PI and initial fetch PI. Partial instruction and PI
entry intervals are separated without another fetch. The progress
watchdog allows returned indirect words with clock enabled for at
most one million ticks of the incomplete instruction; ordinary
stalled detection remains in place. Two supplemental rejection
controls (clock disabled and PI disabled) pass on each model, with
no timing result. No CPU RTL, delay or nominal cost change.

| Guest | Intervals | MA10 IT0 | MA10 fetch | 161C IT0 |
| --- | ---: | ---: | ---: | ---: |
| NXM MOVE | 38 | 9620 | 9640 | 19589 |
| NXM AOSA | 37 | 9523 | 9543 | 19147 |
| Protected MOVE | 38 | 5082 | 5089 | 15475 |
| Protected AOSA | 37 | 4982 | 4987 | 15043 |
| Executive indirect clock | 24 | 835248 | 835262 | 840295 |
| User indirect clock | 41 | 836345 | 836339 | 844574 |

Both clock witnesses take 6 ticks from interrupted IT1 to PI
entry on both RTL models; MA10 fetch entry is 16/17 ticks.
These are RTL observations, not qualified physical delays.
Six new guests and 45 checked words per model. The two complete
181-guest RTL suites and PCjs projection pass 4604 readbacks/model;
25069 MA10 / 20705 161C intervals. All 875 previous guest reports
(700 SIMH/RTL, 175 PCjs) retain timing, stop and readback records.
19 existing plus two separately executed supplemental RTL
controls pass per model. Six registered PCjs groups pass, with
an additional interrupted-indirect nominal-pricing rejection.
The separately checked controls are incorporated in the existing
registered scripts. SIMH native register sanity passes. Source
and tests integrated locally; no install or commit/push.
Evidence HOME/tmp/ka10-indirect.v9ujbqO9: probe-native-final.log,
clock-final.log, user-clock-final.log, full-ma10.log, full-161c.log,
gates.log, watchdog.log, profile-unpriced.log. Initial RTL clock
probes hit the old watchdog; bounded progress extension and
retests pass. Other indirect protection combinations, fetch
protection/NXM, protected BLT restart, PI I/O and overflow vectors
and external I/O remain unqualified.

### Ordinary instruction fetch faults (2026-12-17)

IT0 clears IR/AR. A protected or absent instruction fetch
returns zero at IT1. Without a latched PI the CPU executes
monitor UUO 000, saves the successor of the faulting PC and
retains the APR alarm. A pending PI instead discards the zero
word, saves the original PC and does not change location 040.
A protected fetch with a previously latched NXM request must
still set PRM before accepting PI, leaving both alarms set.
Three guests exercise these cases with unchanged operand AC
at entry and the saved USER state. The pending-PI witness first
completes AOSA with a missing operand and skips to the protected
lower-segment boundary. SIMH KA reuses the address-phase read
helper for IT0 as well as AT4; PCjs does likewise and performs
the discarded instruction read before ordinary PI dispatch.

The existing RTL observer admits a single observed ordinary
fetch fault, requiring MC ILLEG ADR or MC NXM RST, zero IR/AR
at IT1 and a matching PI or UUO entry. At this qualification
stage, an out-of-image successful fetch was rejected. Missing
core grants invalidate the
MA10 grant-to-grant totals for the whole guest, including PI/UUO
fetch records; IT0 intervals remain experimental measurements.
The adapter checks the fault/entry association and does not emit
nominal timing. No CPU RTL, delay or cost-model changes.

| Guest | Intervals | MA10 IT0 | 161C IT0 |
| --- | ---: | ---: | ---: |
| NXM fetch / UUO | 25 | 2955 | 9497 |
| Protected fetch / UUO | 26 | 3195 | 9993 |
| Protected fetch / pending PI | 34 | 9276 | 17787 |

IT0 to faulted IT1 is 5012 ticks for NXM, 24 for protection,
on both models. UUO entry from IT0 is 5060/5064 ticks for NXM,
77/112 for protection (MA10/161C). Protected fetch with PI takes
30 ticks from IT0 to vector entry on both models. These are
RTL measurements, not physical timing qualification.

Three new guests/21 words per model. Complete 184-guest RTL
suites and PCjs projection pass 4625 readbacks/model; 25154
MA10 / 20790 161C intervals. All 905 previous guest reports
(724 SIMH/RTL, 181 PCjs) retain timing, stop and readback records.
21 RTL controls/model, six registered PCjs groups and three
supplemental nominal-pricing rejections pass. The latter and
exact fault-IT1 assertions are incorporated into the registered
tests after separate confirmation. SIMH native register sanity
passes. Source and tests integrated locally; no install/push.
Evidence HOME/tmp/ka10-fetch.dAn657Rc: probe-native-final.log,
probe-final-ma10.log, probe-final-161c.log, full-ma10.log,
full-161c.log, gates.log, profile-unpriced.log. Initial private
diagnostic misindexed the DEC-numbered PC; corrected before
qualification. Scope excludes repeated fetch faults, upper
segment fetch, vector fetch faults, fast-memory execution,
protected BLT restart and external I/O.

The subsequent installed-core fetch correction (2026-12-21)
removes the artificial DXR allocation restriction without
changing the 16K memory, protection logic, NXM observation or
MA10 grant accounting. The loader still bounds the image and
initial entry. Ordinary qualified core execution may use words
outside it; actual vector-entry records distinguish low-core
ordinary instructions from PI/UUO. See
P10RUN-EMULATOR-BACKENDS.MD, Installed-core execution, for the
directed qualification and remaining reference gates.


### Protected BLT restart (2026-12-17)

BLT inhibits ordinary PC increment until BLT T2, the successful
final transfer. A protected source read or destination write enters
ST9 via MC ILLEG ADR DLY, without the BLT T3 PI path. The original
AC pair and BLT PC therefore survive a protection abort, even after
successful earlier writes. This is different from an ordinary PI at
BLT T3, which saves the next pair in AC. Protection is not a rollback:
completed writes remain visible. Returning via JEN restarts with the
original pair, repeating any previously completed writes.

Five relocated-user witnesses exercise lower source and destination
protection after two words and on the first word, plus a read-only
upper destination. The handler records AC, PC, USER, APR and all
three destination words. It changes the first source word, repairs
the protection registers, clears APR and returns with the original
saved PC and flags. The repeated first transfer is demonstrated by
the modified value; the final AC remains the original pair. SIMH
already agrees with both RTL models. PCjs now keeps PC at BLT during
either memory request and increments it only on successful final
transfer. No change to SIMH, FPDPGA, observer or nominal costs.

| Guest | Intervals | MA10 IT0 | MA10 fetch | 161C IT0 |
| --- | ---: | ---: | ---: | ---: |
| Source fault after two words | 59 | 8065 | 8070 | 26435 |
| Destination fault after two words | 59 | 8136 | 8141 | 26761 |
| First source fault | 59 | 7815 | 7820 | 25616 |
| First destination fault | 59 | 7886 | 7891 | 25845 |
| Read-only upper destination | 59 | 7886 | 7891 | 25845 |

Five new guests/60 readbacks per model. The complete 189-guest
RTL suites and PCjs projection pass 4685 words per model;
25449 MA10 / 21085 161C intervals. All 920 prior guest reports
(736 SIMH/RTL and 184 PCjs) retain timing, stop and readback records.
21 RTL controls/model, six registered PCjs groups and all five new
nominal-cost exclusion checks pass. The private fixture generator
initially emitted decimal protection words rather than octal;
corrected before the final targeted and complete runs. Evidence
HOME/tmp/ka10-blt-protect.1WoYWEEn: probe-retry.log, full-ma10.log,
full-161c.log, gates.log, profile-unpriced.log. Source/test trees
integrated locally; no install or commit/push. Scope excludes
other protection/aliasing combinations, repeated faults without
APR servicing, and XCT or PI-vector BLT.

### APR DATA/BLK interrupt vectors (2026-12-17)

The even PI slot executes DATAI/DATAO or a BLKI/BLKO data
transfer without advancing the interrupted PC. PI HOLD accepts
and PI RESTORE immediately dismisses the request unless PI OV
is set. BLK increments the full pointer by 1000001 octal and
performs the data transfer even on overflow. A carry into PI OV
continues at the odd vector; the tested JSR there holds the
channel until JRST 10/JEN. Ordinary BLK skips only without
carry. Eight PI guests exercise internal APR data input/output,
both BLK directions with and without overflow, and relocated
USER/UIO DATAI and BLKI overflow. Two ordinary BLK guests check
both skip outcomes, pointer and data words. APR DATAI uses zero
console switches in the headless configuration; APR DATAO is
verified through subsequent relocation. User-vector operands
bypass relocation and USER/UIO survive return.

FPDPGA bug: IR[12] switched from BLK to DATA at ET0, before
ET0A's distributed AR transfer. This lost the updated pointer
(BLKI stored data into the pointer, BLKO retained the old pair).
Move the IR transition to ET0A, preserving decode until the
parallel register-transfer pulses. The observed BLKI trace has
ET0/ET0A at ticks 3106/3107 with AR 777776001054 and AD
777777001055; before write response AR is 777777001055, and
IOT T1 then resolves the data address 001055. This is measured
RTL behavior; independent physical propagation is not qualified.
SIMH KA now clears the selected PIR after successful even data
vectors (existing PDP6 logic). PCjs shares its block I/O helper,
acknowledges even data vectors, continues overflow at the odd
slot, bypasses user privilege for PI I/O and handles headless
APR switch input. No GCC or nominal cost changes. The observer
records PI_OVERFLOW separately and checks the corresponding
consecutive even/odd intervals; ordinary fetch-grant accounting
is retained. Admission is limited to internal APR data, and an
odd JSR after overflow. Other PI I/O control forms, external I/O,
nonzero console switches, fast-memory/other block-pointer cases
and protected vector operands remain unqualified.

| Guest | Intervals | MA10 IT0 | MA10 fetch | 161C IT0 |
| --- | ---: | ---: | ---: | ---: |
| DATAI | 28 | 4142 | 4143 | 12466 |
| DATAO | 28 | 4141 | 4142 | 12463 |
| BLKI | 28 | 4219 | 4220 | 12720 |
| BLKO | 28 | 4217 | 4218 | 12706 |
| BLKI overflow | 38 | 5436 | 5437 | 16902 |
| BLKO overflow | 38 | 5439 | 5440 | 16893 |
| User DATAI | 45 | 6332 | 6356 | 21051 |
| User BLKI overflow | 58 | 7931 | 7955 | 26629 |
| Ordinary BLKI | 18 | 2695 | 2700 | 9223 |
| Ordinary BLKO | 18 | 2681 | 2686 | 9185 |

Ten new guests/88 checked words per model. The 189 previous
matrix guests plus ten corrected suffix guests pass on both
RTL models, SIMH and the PCjs projection, 4773 words/model;
25776 MA10 / 21412 161C intervals. All 945 previous guest reports
(756 SIMH/RTL and 189 PCjs) retain timing, stop and readback.
Six PCjs groups (including ten nominal-price rejections), SIMH
register sanity and 23 RTL controls/model pass. The full run
initially stopped at the overly uniform odd-vector timing
assertion (BLKO odd JSR 105/258 ticks, BLKI 124/453); subsequent
suffix and control runs use the same source-bound binaries.
Replace the obsolete APR DATAI rejection with external DATAI;
the private extracted control script initially omitted a helper,
then passed all controls. The registered full test was corrected;
no single final 199-guest invocation after those assertion edits.
The ordinary BLK fixture initially used legacy packed full-word
relocation arithmetic with a negative section addend, rejected by
DLINK. DAS.SIXMD specifies explicit independent halfwords for
this case, not general full-word relocation arithmetic. Using
that representation is correct for a block pointer; no assembler
or linker change was made. Source/test trees integrated locally;
no install or commit/push. Evidence HOME/tmp/ka10-pi-io.xe7B4Oq5:
probe-final-ma10.log, probe-final-161c.log, probe-user.log,
probe-ordinary-final.log, blki-trace.log, full-ma10.log,
full-161c.log, final-suffix-ma10.log, final-suffix-161c.log,
final-controls-ma10.log, final-controls-161c.log, gates.log.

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
legacy UFA/DFN (now implemented for tested PCjs operands), and interrupt/paging cases until a real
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
