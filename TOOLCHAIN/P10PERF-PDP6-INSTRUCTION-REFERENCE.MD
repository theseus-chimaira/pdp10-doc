# P10PERF PDP-6 instruction reference

## Reference configurations

DEC F-61, February 1964, printed p. 12, table 2:
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/brochures/F-61_PDP-6_Brochure_196402.pdf

The fast figures assume instructions and operands initially in fast
memory. The slow figures assume instructions and operands in the
same core module and allow an index reference. These are class
summaries, not exact instruction/operand fixtures. They explicitly
do not establish complete program execution times.

The July 1965 F-61 revision, printed p. 13, instead specifies
non-overlapped 1.75 us core memory (163C/164E), 400 ns fast-memory
accumulators, executive mode and arithmetic averages over random
operands. Its figures cannot directly validate the current 161C
core memory configuration.
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-61_PDP-6_Brochure_Jul65.pdf

## Complete instruction tests

The registered testkit test aap-instruction-reference includes
the native APR source and observes the existing direct APR pulse callback
at the two IT0 boundaries. It executes directly from the actual
162 fast memory, or from the 161C core module with fast
accumulators. No batch loader policy is weakened. It checks the
guest result and exact current logical timing baseline. These
are logical ticks, nominally comparable to ns, NOT a validated
physical timing measurement.

| Instruction | 162 fast ticks | 161C core ticks | F-61 fast ns |
| --- | ---: | ---: | ---: |
| MOVE | 1981 | 8471 | 1900 |
| MOVEI | 1601 | 3971 | 1500 |
| ADD | 2651 | 8661 | 2700 |
| SUB | 2871 | 8881 | 2900 |
| IMUL | 9892 | 15902 | 14500 |
| IDIV | 16386 | 22396 | 23400 |
| AND | 2461 | 8471 | 2700 |
| ASH 18 | 3630 | 6000 | 4700 |
| FAD | 4302 | 10312 | 5800 |
| FSB | 5706 | 11716 | 6000 |
| FMP | 9262 | 15272 | 12400 |
| FDV | 14367 | 20377 | 18400 |

The 24 fixed probes use known exact operands. The additional 32
full positive 35-bit magnitude MUL pairs have an independent
two-word product oracle and average 14334.50 fast-memory ticks.
The 32 sampled signed IDIV pairs have an independent quotient
and remainder oracle and average 19665.0625 ticks. These
deterministic distributions are not specified by the DEC table.
All 88 probes pass. The registration/ownership audit passes.

The fast MOVE, ADD, SUB and sampled MUL values are within
5 percent of the corresponding published class values. MOVEI
differs by 6.7 percent; sampled IDIV by -16.0 percent; ASH 18
by -22.8 percent. These comparisons are diagnostic, not exact
error estimates. Do not tune individual constants just to
force agreement with class averages.

## Host throughput

Compared the installed carry-aware batch backend against the
previous binary retained at:
HOME/tmp/aap-carry-calibration-v1.ODpPv4Ea/aap-installed-before-carry-v1

Same archived request and executable image, profiling disabled,
five executions each in alternating order. 65541 guest
instructions (ADDI, SUBI, ADDI, SOJG loop including long carry
chains), identical HALT and result records. Median child CPU
time (user + system):

- Previous: 0.157757 s
- Carry-aware: 0.158667 s
- Change: +0.577 percent

Median wall time 0.159232 s versus 0.160090 s.
This short host benchmark does not establish a general overhead
bound or statistical significance. It indicates that the helper
does not impose a large cost on this workload.

Evidence: HOME/tmp/aap-instruction-reference-v1.3KapRj7M
Direct tests: final-reference-v1.log
Host timing: host-benchmark-v1.txt
Host workload: HOME/tmp/p10run-backend-regression-v1.k2_dvcs8

No production emulator changes or new installations in this
stage. Next investigate complete shift and divide pulse paths,
including the difference between the quoted class averages and
the actual tested operands. Keep 161C memory timings separate
from the 163C/164E reference. Address acknowledgement, exact
read/write restart occupancy, relocation and interleaving remain
open. The 3--5 percent workload accuracy target is not established.

## Extended memory configurations and shift coverage

The reference test now covers 17 fixed instruction cases in four
configurations, plus the 64 existing sampled arithmetic cases:
132 probes in total. The original two configurations and exact
baselines are preserved. Added core instructions with fast-memory
operands and accumulators, and core-only execution without Type 162.
The fixed IDIV case now checks the remainder as well as quotient.
Each probe releases its APR, memory modules and channels; power-up
has a bounded settling loop. Temporary directories use their own
versioned prefix.

| Instruction | All fast | Core code/data, fast AC | Core code, fast data/AC | All 161C |
| --- | ---: | ---: | ---: | ---: |
| MOVE | 1981 | 8471 | 4351 | 10350 |
| MOVEI | 1601 | 3971 | 3971 | 5650 |
| ADD | 2651 | 8661 | 5021 | 15050 |
| SUB | 2871 | 8881 | 5241 | 15050 |
| IMUL | 9892 | 15902 | 12262 | 20932 |
| IDIV | 16386 | 22396 | 18756 | 31706 |
| AND | 2461 | 8471 | 4831 | 15050 |
| ASH/ROT/LSH 18 | 3630 | 6000 | 6000 | 10450 |
| ASHC/ROTC/LSHC 18 | 4530 | 6900 | 6900 | 19850 |
| FAD | 4302 | 10312 | 6672 | 15342 |
| FSB | 5706 | 11716 | 8076 | 16746 |
| FMP | 9262 | 15272 | 11632 | 20302 |
| FDV | 14367 | 20377 | 16737 | 25407 |

The six left-shift/rotate forms use identical positive input
and an 18-bit count. Both words are checked for paired forms.
The double-word fast-memory forms are within 3.6 percent of
the F-61 1964 shift class value, while the single-word forms
are 22.8 percent below it. Their unweighted six-form mean is
4080 ticks, 13.2 percent below the class figure. The reference
does not specify its instruction weighting, operands or exact
pulse boundaries. No arbitrary shift delay was added.

A second host benchmark compared the saved pre-carry binary
with the currently installed carry-aware binary. Two loops of
20000 iterations each perform ADDI, SUBI and SOJG, one cycling
between zero and one and the other repeatedly crossing a
30-bit carry boundary. Same request/image; five alternating
runs per binary, profiling off, identical output. Wall-time
medians in seconds:

| Loop | Previous | Carry-aware |
| --- | ---: | ---: |
| Short carry | 0.148433 | 0.147552 |
| Long carry | 0.148230 | 0.149319 |

The differences are below one percent in this measurement
and are not statistically established overhead bounds.
No new physical timing accuracy claim follows from them.
Evidence: HOME/tmp/aap-instruction-reference-v1.COJI8ykm,
final-expanded-v1.log and host-bench-v1.json.
All 132 reference probes and script ownership audit pass.
No production emulator changes or full sweep in this stage.

## Expanded arithmetic operand distributions

The reference suite now runs 364 probes. The preceding
132 retain their exact timing baselines. Added:

- 32 positive double-word dividends, each tested with
  positive and negative divisors using DIV, for 64 probes.
  Construct the dividend from a known nontrivial quotient,
  divisor and remainder, then split it at bit 35. Both
  result words are independently checked.
- 26 pairs of exact FAD/FSB operands with exponent
  alignment distances 1--26 bits; 26 exact FMP products
  and corresponding FDV quotients with short normalized
  fractions, for 104 probes.
- 32 FMP and 32 FDV cases using positive full-precision
  27-bit normalized fractions, with an independent
  54-bit integer multiplication/division oracle for the
  unrounded positive result, for 64 probes.

All run with instruction and data in Type 162 fast memory.
All semantic and exact aggregate cost assertions pass.

| Sample | Count | Total ticks | Mean ticks |
| --- | ---: | ---: | ---: |
| DIV, positive divisor | 32 | 651342 | 20354.44 |
| DIV, negative divisor | 32 | 720377 | 22511.78 |
| FAD, exponent alignment | 26 | 141427 | 5439.50 |
| FSB, exponent alignment | 26 | 172731 | 6643.50 |
| FMP, exact short fractions | 26 | 259262 | 9971.62 |
| FDV, exact quotient | 26 | 415497 | 15980.65 |
| FMP, full precision | 32 | 474834 | 14838.56 |
| FDV, full precision | 32 | 643794 | 20118.56 |

The full DIV sample is more informative than the original
uniform single-word IDIV sample, which often has a very
small quotient. The floating-point results demonstrate
large operand-dependent variation around DEC's published
class figures. They do not prove that the historical
means correspond to any particular distribution. No new
arithmetic delay was introduced merely to fit those figures.
The 3--5 percent physical workload accuracy target remains
unverified. Further calibration needs exact reference
workloads or circuit-level validation of omitted propagation.

Evidence: HOME/tmp/aap-memory-final-v1.gyZ5FqNN,
final-reference-v1.log. Registry/ownership audit passes.

## Current direct reference qualification

2026-12-15: all 364 existing instruction reference probes pass with
AAP source 8b6bf4e42ebad98779c8d6a22f5821f54c87a447. The C fixture
is unchanged; before/after output is byte-identical, including all
aggregate ticks. The canonical registry entry also passes through
run-id. Pulse cancellation, carry, memory latency/relocation,
DECtape and APR layout regressions pass on the same source revision.
Evidence HOME/tmp/aap-batch-consolidation.3HMJQP.

## Current instruction batch qualification

2026-12-15: the 34 historical Batch50/Batch100 groups are now canonical
instruction-named roots. The original host build lacked an explicit C
dialect, and the old console milestone producer was deliberately removed
by AAP commit ac603e8. The repair uses explicit C99 and the testkit's
existing direct APR pulse callback, not restored production diagnostics.
The test-only aap-batch-probe.c executes the real current APR through
the existing native fixed-origin DXR batch loader. Preserve the original
Moby core/Type 162 fast memory configuration and observe IT0/ET0A from
the actual pulse clock. HALT is accepted only after the actual executive
HALT instruction and its completion pulse; malformed loader replies and
execution limits fail. The existing milestone parser is unchanged.

All 2900 cases (ten groups of 50, 24 groups of 100) pass. For each case,
the original and consolidated guest generators yield identical input
words and expected results, and both checkers pass on the same actual
execution record with identical complete tick totals. The common oracle
retains exact PC sequences, opcode order, XCT nesting, BLT/byte
continuation, pointer updates, doubleword and memory readbacks. No
instruction result or timing record is synthesized. The original
production console trace is not restored and the production P10PERF
aggregate profiling interface is unchanged.

The direct instrumentation regression passes 20 cases / 60 executions
(trace output disabled once and enabled twice per case). Canonical
BLT overlap run-id passes 100/100. Static coverage family labels remain
identical (177); both DAIMOS-testkit coverage consumers work with the
canonical aap-kernel-coverage.py path. These are fixture and static
source results, not full instruction-path coverage, new physical timing
calibration or qualification of all other historical console tests.
Evidence HOME/tmp/aap-direct-batch.7LyB6q (all.log, failures.json,
instrumentation.log, dispatch.log, coverage-before.txt, coverage-after.txt).

## Canonical instruction sample reference (2026-12-16)

The first detailed reference table is now
`daimos-tools/p10perf-reference/pdp6-instructions.tsv`, accessible with
`p10perf reference --machine pdp6 --dataset instructions`. The original
23-row DEC class reference and default command are unchanged. The new
file is host-side data, not guest RAM and not a general timing formula.
The existing installation target includes the TSV; uninstall removes it.

The existing direct APR reference fixture optionally exports checked
samples to the path in AAP_REFERENCE_TSV. It retains all original
assertions and default output for the original cases. Each sample
records the actual instruction word, address and memory configuration,
input AC pair, operand, checked result words and complete IT0-to-IT0
logical ticks. A dash means the second AC result was not checked.
Exact-baseline rows assert the individual timing; sample rows assert
results, with the original aggregate timing checks where present.
Do not infer an untested result word, memory access count, formula,
interrupt timing or physical machine latency from a row.

The current 396 samples span 27 distinct numeric opcodes. The original
364 rows reproduce byte-for-byte, and 32 additional samples cover all
eight Type 166 long floating forms, four memory configurations each.
The expected AC/MQ words come from the existing independent FAM/FDV
result oracles. The new samples reproduce their initial observations
with exact interval assertions. In particular 145/155/165/175 use
memory operands on PDP-6, not KA10 immediate operands. These are
bounded successful cases; exceptional inputs, flags, aliasing and
other address forms are not newly qualified by these 32 samples.

| Operation | Opcode (octal) | Fast 162 | Core code/data, fast AC | Core code, fast data/AC | All 161C |
| --- | --- | ---: | ---: | ---: | ---: |
| FADL | 141 | 6872 | 12882 | 9242 | 22192 |
| FADRL | 145 | 7587 | 13597 | 9957 | 22907 |
| FSBL | 151 | 5621 | 11631 | 7991 | 20941 |
| FSBRL | 155 | 5621 | 11631 | 7991 | 20941 |
| FMPL | 161 | 11182 | 17192 | 13552 | 26502 |
| FMPRL | 165 | 11182 | 17192 | 13552 | 26502 |
| FDVL | 171 | 22427 | 28437 | 24797 | 37747 |
| FDVRL | 175 | 22427 | 28437 | 24797 | 37747 |

These ticks belong to AAP source
86235db3fe4fa10bb174f319addb7d0fbe272399 and the operands in the TSV.
The reference CLI and existing PDP-6 aggregate regression pass. To
reproduce the raw sample rows from the same model and fixture:

    export TMPDIR=${TMPDIR:-$HOME/tmp}
    mkdir -p "$TMPDIR"
    AAP_REFERENCE_TSV="$TMPDIR/pdp6-instruction-samples.tsv" \
        sh pdp10-testkit/misc/compat/test-aap-instruction-reference.sh
    grep -v '^#' daimos-tools/p10perf-reference/pdp6-instructions.tsv \
        | cmp - "$TMPDIR/pdp6-instruction-samples.tsv"

Run from the common source root. A changed model requires a separate
qualification, not replacement of expected values to force agreement.
Evidence HOME/tmp/pdp6-instruction-reference.3r9eikIx. No new runtime
observer or acceptance mechanism; no production installation in this
step.

The initial Type 166 inventory projection in
`pdp10-testkit/manifests/P10PERF-PDP6-ASM-INVENTORY.json` maps the
retained KA10 inventory to the prior bounded compiler timing audits
and current samples. It excludes 130, 131 and 243 on the basis of the
current PDP6 implementation and existing architectural evidence, and
uses the rounded-long Type 166 names. Of 355 candidate numeric slots,
330 have some mapped bounded timing evidence; 25 still need timing
evidence review. This is not a complete native ISA proof: reconcile
with the original Type 166 documentation and existing noncompiler
fixtures before finalizing the work list. In particular earlier
semantic floating tests are not automatically timing proofs, and the
330 include historical audits, not 330 freshly qualified slots.

The existing PDP6-AAP-BROAD-COVERAGE-GATE manifest now points to the
canonical renamed batch and instrumentation fixtures. The report runs
again (18/19 mandatory criteria resolved); its strict mode still
rejects incomplete coverage. No acceptance criterion was relaxed.
Linked kernel hotpaths remain open; the existing interrupt/I/O
exclusions do not establish qualified interrupt or I/O timings.

## Closing the initial opcode timing inventory (2026-12-16)

The 25 previously unmatched numeric candidates now have direct
reference samples on AAP source
5efbfda1e79000ca7f51f6ebd4a87ddfefa1f35b. The reference fixture shares
its existing APR setup, observer, cleanup and export paths with the
new contextual cases. All 396 prior rows reproduce every previous
field, including the logical interval. The next outer IT0 PC is now
checked on every case. The new data address and checked data-result
fields distinguish the seeded data slot from E (not necessarily the
same address on control transfers). AC1/AC2 are the observed words;
XCT and JSR use the unused AC field zero in these fixtures. The TSV
header records these distinctions. A dash means no data result check,
not a proof of absent memory access.

The 156 new cases reproduce their initial observations under exact
interval assertions, covering four memory configurations:

| Domain | Opcode slots | Cases |
| --- | ---: | ---: |
| AOBJP/AOBJN, single XCT of MOVEI, JSR/JSP/JSA/JRA | 7 | 36 |
| FADM/FADB, FSBM/FSBB, FMPM/FMPB, FDVM/FDVB | 8 | 32 |
| MULB/IDIVB/DIVB | 3 | 12 |
| JUMPA and selected AOJ/SOJ conditions | 7 | 76 |
| Total | 25 | 156 |

AOBJ uses inputs on both sides of the sign transition without
cross-half carry. AOJ/SOJ check negative, zero and positive updated
results. JSR/JSP check the saved PC with initially clear flags; JSA
checks the saved AC and linkage word, and JRA checks restoration.
XCT checks the completed outer interval and inner MOVEI result, not a
separate fabricated inner timing. All new cases check AC2, and 60
also check the data slot. Memory-destination arithmetic uses known
exact successful operands. The arithmetic flags, address variants,
recursive XCT and exceptional outcomes remain separate qualifications.
No new SIMH replay is claimed for these samples.

The canonical TSV now contains 552 direct samples, 52 distinct
numeric opcodes and 256 individual exact-baseline assertions. The
remaining 296 samples retain their result and aggregate assertions.
The current model and fixture hashes are bound in the table header.
The Type 166 inventory maps some bounded timing evidence to all 355
candidate slots. Additional historical manifests were joined for 18
of the 25 slots (36,328 potentially overlapping rows), with source
hashes and sample bounds; those historic rows were not newly replayed.
This is closure of the initial inventory mapping, not exhaustive ISA,
operand, memory, or special-domain timing qualification. The original
Type 166 architecture review remains necessary. The strict broad gate
remains closed at 18/19 mandatory criteria resolved. No production
emulator or timing model change, new acceptance system, or installation.
Evidence HOME/tmp/pdp6-reference-expansion.2VMBdYZT, including the
prior table, first and repeated exports and historical join. The
reference CLI passes against the updated TSV.

## Independent reference replay and floating address sweep (2026-12-16)

The existing reference CLI test now accepts an optional PDP-6 SIMH
executable (`--simh`). It deposits each reference instruction and its
actual AC/data input words, clears flags, executes a single outer
instruction using SIMH STEP, checks the reported next PC, and examines
AC1, the selected AC2 result, and any selected data result. The input
word and address placement are not reassembled or translated to another
instruction. The checker retains the console script, complete response
and per-case outcome. It rejects missing or unexpected console records
and non-step completion. This uses the existing reference test root,
not a new Policy gate. SIMH validates semantics, not the physical
Type 162/161C storage residence or AAP pulse timing.

All 552 current reference samples (52 opcodes), including all 156 new
ones, pass with zero discrepancies. The installed SIMH binary reports
12053ced; the current SIMS source has identical PDP10 files at
bbfa0e9ed66716615dd45765830fc26c8f40a6c4. The later makefile/build
changes were not rebuilt for this comparison. Binary SHA256:
4b4e1e707f26e35c4b2d7b4e9858bb2442f7a27c320201fe598a84b452d90a39.
Evidence HOME/tmp/pdp6-reference-simh.9na20ky2.

Reproduce from the common source root:

    python3 pdp10-testkit/tools/test-p10perf-reference.py \
        --analyzer "$PWD/daimos-tools/p10perf.py" \
        --simh "$PDP10_PREFIX/bin/pdp6"

The existing FAM and FDV independent result oracles were also rerun
with --address-sweep and both installed backends. FAD/FSB/FMP: all 24
forms, 1920/1920 per backend; FDV: all eight forms, 640/640 per backend.
Each case checks AC, AC+1, the memory result and flag snapshot. Five
address classes (direct, indexed, indirect, indexed-indirect and AC)
and both initial AC+1 seeds are represented. All linked images agree
between backends within each batch. No oracle or cross-emulator
mismatches. These are bounded semantic requalifications, not a new
measurement of every timing formula or all exceptional inputs. The
actual installed AAP, SIMH, assembler, linker and runner hashes were
unchanged throughout the sweep. Evidence:
HOME/tmp/pdp6-reference-address.TMfwup9E (logs and backend hashes),
HOME/tmp/pdp6-fam-v65.06in3crm (1920 result rows), and
HOME/tmp/pdp6-fdv-v64.mkhllove (640 result rows).
The inventory records their hashes and replay scope separately from
the timing evidence. The 552-row timing TSV is unchanged. No production
emulator or timing model changes and no installation. Broad coverage
still requires the architectural inventory review, full timing context,
other operand/address/exception domains, I/O, UUOs and interrupts.

## Address timing requalification (2026-12-16)

The existing direct APR timing suites reproduce their reference matrices
on AAP source 5efbfda1e79000ca7f51f6ebd4a87ddfefa1f35b: EA 26,853
complete intervals and 26,853 FT0 stage observations; word/control
addressing 3,600 intervals; extended transfer 3,956; extended ordinary
word 49,440. Total 83,849 current interval rows, possibly overlapping.
The transfer and word formula checkers additionally check 1,486 and
13,056 older reference rows respectively. All exact; those latter rows
are historical data, not separate new executions. The existing
EA/transfer/word formulas are unchanged. The bounded executive,
noninterleaved core-code/fast-AC fixture does not establish all memory
topologies or exceptional contexts. Evidence
HOME/tmp/pdp6-ea-requalification.3XJQLH2P. The inventory stores hashes
and separates current observations from older formula checks.

## UUO dispatch reference (2026-12-16)

The existing direct APR reference fixture now checks all 64 numeric
UUO encodings 000-077 with AC field 1, direct E=01234, initially clear
flags, executive mode and a JSR 0,01200 vector at 041. It checks the
saved word at 040, preserved vector, link at 01200, preserved AC1/AC2
and next PC=01201. The vector and link always reside in core. Three
configurations distinguish fast code/fast ACs, core code/fast ACs,
and core-only. Each opcode uses the same fixed vector fixture, not an
OS-specific service routine. The observer records the actual uuo_t2
pulse (vector read request) and the next outer IT0.

| Configuration | IT0 to uuo_t2 | uuo_t2 to IT0 | Total logical ticks |
| --- | ---: | ---: | ---: |
| Fast code, fast ACs | 1830 | 9300 | 11130 |
| Core code, fast ACs | 5750 | 9300 | 15050 |
| Core only | 5750 | 9300 | 15050 |

All 192 cases reproduce the initial observations, with exact entry
and total assertions. All 552 ordinary rows retain their values.
The separate canonical table is
`daimos-tools/p10perf-reference/pdp6-traps.tsv`. Retrieve with
`p10perf reference --machine pdp6 --dataset traps`. It is installed
by the existing reference install target, but not installed in this
step. The historical default table and ordinary runtime pricing remain
unchanged. This interval includes the vector instruction, not the
handler body; it must not be added as an independent ordinary opcode
price on top of that vector. Timing refers to the same AAP revision
as the address requalification, not physical measurements.

The existing optional SIMH replay now handles additional seeded and
checked memory words. All 192 UUOs and all 552 ordinary cases pass
without discrepancy. Evidence HOME/tmp/pdp6-uuo-reference.pFi7CTUT
(two identical exports), HOME/tmp/pdp6-reference-simh.rellqszo
(ordinary replay), HOME/tmp/pdp6-reference-simh.7qr2gxjh (UUO replay).
The inventory binds source, table, binary, and result hashes. To
reproduce trap samples from the common source root:

    export TMPDIR=${TMPDIR:-$HOME/tmp}
    mkdir -p "$TMPDIR"
    AAP_TRAP_REFERENCE_TSV="$TMPDIR/pdp6-trap-samples.tsv" \
        sh pdp10-testkit/misc/compat/test-aap-instruction-reference.sh
    grep -v '^#' daimos-tools/p10perf-reference/pdp6-traps.tsv \
        | cmp - "$TMPDIR/pdp6-trap-samples.tsv"

Use the existing reference test with --simh for both sample tables.
User mode/protection/relocation, indirect and indexed UUOs, other
unassigned encodings, nested traps, PI and I/O still need qualification.
The existing strict broad gate is not relaxed. No new runtime observer
or verification gate, no production emulator changes or installation.

## User UUO relocation and SIMH correction (2026-12-16)

The direct UUO reference now covers 576 cases: all 64 encodings in
three storage configurations, executive mode and user mode with
RLR=0 or 1. User PR=0 permits logical addresses through 01777.
The instruction is placed at its physical fetch address; ACs and
low fast addresses bypass relocation. The fixed vector and linkage
are physical executive addresses 040/041/01200. The saved return
word contains the original user flag; JSR completes in executive
mode. For nonzero RLR, physical 02040 is seeded and must remain
unchanged (192 cases). All 192 earlier trap rows and all 552 ordinary
rows retain every original field. The new 384 samples repeat exactly.

| Configuration | Executive entry | User entry | User total |
| --- | ---: | ---: | ---: |
| Fast code, fast ACs | 1830 | 1830 | 11130 |
| Core code, fast ACs | 5750 | 5850 | 15150 |
| Core only | 5750 | 5850 | 15150 |

Vector interval is 9300 logical ticks in every tested case. Core
user fetch adds 100 logical ticks even with RLR=0; fast fetch does
not. These are bounded IT0-to-IT0 intervals, not physical measurements.

The installed SIMH binary (12053ced) failed 93/576 rows: opcodes
001-037 with nonzero RLR in all three configurations. It incorrectly
relocated the save at 040 and vector fetch at 041. An initial
write-only fix did not resolve the second problem. The corrected
PDP6-only page_lookup uses the existing ill_op latch to inhibit
relocation, matching Type 166 EX ILL OP in AAP relocate(); reset
also clears ill_op and ex_uuo_sync. USER remains set until JSR saves
the original flags. No guest workaround, no later-CPU source path
changes. The new simulator passes register sanity, all 576 trap
and all 552 ordinary replay cases, including the relocation guard.
The existing CLI reference test remains the entry point.

Evidence HOME/tmp/pdp6-user-traps.HoOOFUVL (AAP exports, isolated
fault diagnosis and build), HOME/tmp/pdp6-reference-simh.ok2t58tc
(original 93 failures), HOME/tmp/pdp6-reference-simh.p8xreduy and
HOME/tmp/pdp6-reference-simh.ho715rph (corrected replay).
The candidate SIMH source and binary hashes are in the inventory;
no installation or full system regression in this step. Protection
violations, indexed/indirect and nested traps, PI and I/O remain open.
The existing strict broad gate is unchanged.

## Indexed and indirect UUO dispatch (2026-12-16)

The existing direct reference probe and SIMH STEP replay now cover
six fixed effective-address forms for every UUO 000-077. The original
576 rows retain all previous fields. The 2880 new cases use index
AC4=1, a single indirect pointer at logical 5 or 0500, and final EA
01234; the stored word at 040 contains opcode/AC and resolved EA,
not the original indirect/index fields. Pointer and index words remain
unchanged. For user RLR=1 the original physical core pointer at 0500
is a distinct sentinel (07654), and the relocated pointer at 02500
supplies EA 01234. This explicitly checks relocation during address
resolution before EX ILL OP suppresses relocation for vector dispatch.
The 02040 guard is retained. Three memory configurations and executive,
user RLR=0, and user RLR=1 (PR=0) are exercised for each form.

Additional entry ticks relative to the direct executive case:

| Fixed EA form | Fast code/AC | Core code, fast AC | Core only |
| --- | ---: | ---: | ---: |
| Indexed | 670 | 0 | 4700 |
| Indirect low | 580 | 0 | 4700 |
| Indirect core | 4500 | 4700 | 4700 |
| Indexed-indirect low | 1225 | 0 | 9400 |
| Indexed-indirect core | 5250 | 4700 | 9400 |

For user mode add 100 to the executive entry interval for core code;
with fast code add 100 only for a core pointer. The vector interval
remains 9300 ticks. Zero additional ticks in the core-code/fast-AC
cases reflect overlap in the actual memory schedule, not a free EA
operation or a general address formula. Low pointer residence is
core in the core-only configuration. These costs apply to the exact
specified inputs and memory configurations, not arbitrary address
chains or index carry patterns.

All 3456 rows reproduce exactly, including 1152 relocated UUO store
guards and 384 relocated-pointer guards. All 3456 also pass semantic
SIMH STEP replay with the preceding corrected PDP6 build; no additional
emulator source change is needed. All 552 ordinary rows retain their
values and pass SIMH replay. The existing TSV now includes the address
form, index word and logical/physical pointer address and contents.
Inventory hashes bind the current fixture, reference data and simulator.
Evidence HOME/tmp/pdp6-uuo-address.ko27hJZK,
HOME/tmp/pdp6-reference-simh._zrlzytf (ordinary), and
HOME/tmp/pdp6-reference-simh.cu4a3anh (traps).
No new acceptance gate or installation. Protection violations, NXM,
deeper address chains, nested traps, other unassigned encodings, PI,
I/O and full-system qualification remain open.

## APR protection and NXM reference (2026-12-16)

The existing direct APR fixture now includes 24 bounded fault cases:
MOVE and MOVEM, three storage configurations, protection at user
RLR=0/1 PR=0, executive NXM, and user NXM at RLR=017 PR=1. The
installed core is 16K. User NXM resolves logical 02000 to physical
040000, while core code remains at 037000. PI6 is enabled, APR PIA=6,
memory disable is off, and physical 054 executes JSR 01200. The
observer records the failed memory request, actual fault pulse, IAT0
and the first handler IT0. It asserts the saved PC/USER linkage,
AC results, exclusive fault latches, held PI6, executive entry and
unchanged guard words. Protected reads retain the faulting PC;
protected stores save PC+1. NXM reads complete with cleared MB;
NXM stores complete without a receiver. Both save PC+1.

AAP had a stale write-data bus bug when NXM generated WR RS without
a memory receiver. The subsequent read ORed that stale word into MB.
The APR now releases its write data after WR RS independently of a
memory receiver. SIMH PDP6 memory paths now complete NXM reads with
zero and NXM writes without a store; a transient protection-read
abort inhibits PC increment. The direct cross-emulator fixtures pass
with these source candidates, not the previously installed binaries.

All 24 new intervals repeat exactly. Fault detection from request is
150 ticks (protection) or 100000 ticks (NXM). User core fetch adds
100 ticks to the executive NXM case. Timing includes PI6 entry and
fixed JSR, not the handler. All 552 ordinary and 3456 UUO data rows
remain identical on the AAP candidate. SIMH replay passes 552+3456+24
cases, including PC, saved linkage, ACs, guard words and (fault cases)
MEMPROT, NXM, PIH and executive state. SIMH is a semantic oracle,
not the timing reference. The reference CLI exposes the new dataset:

    p10perf reference --machine pdp6 --dataset faults

Raw data and candidate build: HOME/tmp/pdp6-apr-faults.4DQ31RR9.
SIMH evidence HOME/tmp/pdp6-reference-simh.y46d15as (ordinary),
HOME/tmp/pdp6-reference-simh.jbwy5x7e (UUO),
HOME/tmp/pdp6-reference-simh.2a3_vtu8 (faults). Current source,
fixture, table, replay and binary SHA256 values are bound in the
inventory. These samples do not establish protection/NXM semantics
for instruction fetches, indirect chains, read-modify-write, disabled
PI, the memory-disable switch or arbitrary handlers. Other PI
channels, I/O, deeper traps and full-system qualification remain open.
No new acceptance gate or installation.

Additional current-source AAP regressions passed: memory latency,
relocation/interleaving, both transfer suites (extended suite 3956
exact rows), basic addressing 50/50, BLT overlap 100/100, memory
increment/decrement 100/100 and byte word boundary 100/100. The
existing P10PERF aggregate regression also passes; this is not a
claim that the source candidates were installed. Broad gate stays
18/19, linked-kernel-hotpaths remains incomplete.

## Instruction-fetch, indirect and RMW fault paths (2026-12-16)

The 24 direct fault cases are retained and 32 more cases are now
checked on the existing APR fixture: eight instruction fetch faults,
12 single-indirect MOVE pointer faults and 12 AOS read-modify-write
faults. The observer stops at the actual handler IT0 after PI6 JSR,
not an assumed third IT0. For NXM instruction or pointer fetch the
PI is accepted during address resolution and only two IT0 pulses
occur. Protected early fetches preserve the old PC and ACs; NXM
early fetches likewise preserve them with PI6 enabled. AOS on NXM
reads cleared MB, increments it, completes the missing-memory write
and saves PC+1 with AC1=1. The tested protection failures abort AOS
before changing the accumulator. The fault table's stage column
identifies the path; a fetch row's opcode/instruction fields identify
only the intended fixture, not a successfully fetched word. The
SIMH replay does not deposit an instruction at those fetch addresses.

Core instruction fetch: 6300 logical ticks on protection, 106100
on NXM, with both AC residence configurations. Single-indirect
executive NXM: 106680 fast code, 109050 core code. AOS executive
NXM: 108530 fast code, 110900 core code/fast AC, 114780 core only.
These are fixed fixture intervals through PI6 JSR, not general EA
formulas or physical timings. All 32 additions repeat exactly;
all 24 old fault values, 552 instruction and 3456 UUO data rows
remain unchanged on the AAP source candidate.

SIMH failed to enter PI after a protected indirect pointer fetch:
six isolated cases timed out; other 26 added cases reached the
handler on the prior candidate. The PDP6-specific indirect read
failure now samples the pending PI at the aborted EA boundary,
like the instruction fetch failure path. This prevents retry of the
same protected pointer with an outstanding enabled APR request.
The candidate register sanity check and full 552+3456+56 semantic
replay pass. No additional AAP production change this step. Scope
remains one level of indirection, fixed MOVE/MOVEM/AOS cases, memory
disable off, PI6 JSR. Disabled PI, deeper chains, other RMW forms,
other interrupt channels and arbitrary handlers remain unqualified.

Evidence HOME/tmp/pdp6-compound-faults.LWZXmD7h (exports, isolated
fault runs, build), HOME/tmp/pdp6-reference-simh.augsnsf0 (ordinary),
HOME/tmp/pdp6-reference-simh.scy_7s3c (UUO), and
HOME/tmp/pdp6-reference-simh.uobpxr9r (faults). Inventory binds the
current table, fixture, source and binary hashes. No installation,
no full DAIMOS regression; the broad gate remains 18/19.

## Software PI request and JEN reference (2026-12-16)

The shared APR fixture executes actual CONO PI and JEN instructions.
PI enable, PIO=0177 and initial holds are seeded at IT0. For each of
three code/AC residence configurations the CONO matrix covers seven
single requests, competition with channel 7, requests at/below an
initial hold, requests with channel 7 held, and disabled PI. The
highest eligible channel wins; already held requests are suppressed.
All seven physical vectors contain distinct JSR linkage targets.
The selected linkage saves PC+1; the other six stay untouched. AC1,
AC2, vector words, PIH, PIR, PIO, enabled state and next PC are
checked. JEN releases the highest hold only when PI is active;
60 cases cover single holds, two holds (higher plus channel 7),
and disabled PI. Initial state is seeded, not a fully executed
nested-interrupt history. There are 165 rows (159 distinct; six
repeated CONO setups), all reproduced under exact timing assertions.

| Fixed operation | Fast code | Core code |
| --- | ---: | ---: |
| CONO PI, no accepted request | 3181 | 5551 |
| CONO PI to accepted IAT0 | 3381 | 5751 |
| CONO PI through JSR to handler IT0 | 9031 | 11401 |
| JEN direct, no pending request | 1780 | 4150 |

Logical ticks, not physical measurements. Core-code results agree
with/without fast ACs in these specific fixtures. Accepted IAT0 to
handler IT0 is 5650 ticks. The table is separate from ordinary
instruction timing and the fault/UUO references:

    p10perf reference --machine pdp6 --dataset pi

Previous SIMH candidate passed 81/105 CONO comparisons; 24 PIR
mismatches retained bits for already held channels. The Type 166
PDP6-only CONO posting path now masks PIH, matching AAP set_pir().
The selected vector and all other state matched in those comparisons.
The new candidate passes register sanity and all 165 PI semantic
replays, plus 552 ordinary, 3456 UUO and 56 fault replays (4229 total).
No AAP production change this step. All old AAP data rows remain
identical. Evidence HOME/tmp/pdp6-pi-reference.uK9lUpdh and
HOME/tmp/pdp6-reference-simh.o4fikmpk (ordinary),
HOME/tmp/pdp6-reference-simh.e4dhvs3w (UUO),
HOME/tmp/pdp6-reference-simh.6danwm4q (faults), and
HOME/tmp/pdp6-reference-simh.h71zni28 (PI). Inventory binds current
source, fixture, table and candidate binary hashes.

Not all priority pairs, pending delivery after JEN, external device
requests, user return, PI block-transfer overflow or arbitrary handlers
are qualified. No new Policy gate, no installation, no full-system
qualification. Broad gate remains 18/19.

## Executed nested and deferred PI sequences (2026-12-16)

All 21 higher/lower PI channel pairs run in each of the three memory
configurations, with two distinct executive guest programs. PI starts
active, PIO=0177, PIR=PIH=0. Distinct spaced JSR handlers save their
actual return words; guest CONO PI posts requests and indirect JEN
uses those return words. Nested runs accept L, then H while L is
held, then H again from the mainline after both JEN returns. H posts
its own held request, which must be discarded. Deferred runs accept H,
post L in H's handler, release H with JEN, then accept L and return.
The mainline completes at entry+3 after the specified trailing JFCL.
The AAP observer checks acceptance order, holds at acceptance, exact
acceptance and total intervals, saved final linkage words including
PCHNG, unchanged AC1/AC2, and final empty PIR/PIH. SIMH additionally
uses distinct intermediate execution breakpoints to examine PIH/PIR
and the first nested linkage before overwrite. All 126 rows repeat
exactly and all 126 SIMH comparisons pass (63 nested, 63 deferred).

| Fixed sequence | Fast code | Core code |
| --- | ---: | ---: |
| Nested: first accept | 3381 | 5751 |
| Nested: second accept | 18532 | 20902 |
| Nested: third accept | 55114 | 60404 |
| Nested: total | 79996 | 88206 |
| Deferred: first accept | 3381 | 5751 |
| Deferred: second accept | 27382 | 29752 |
| Deferred: total | 48144 | 57053 |

Logical ticks relative to initial IT0. Core code with/without fast
ACs has equal timing in these fixed programs. This is a whole-sequence
reference, not the standalone JEN or interrupt latency. The existing
reference test also checks all 4229 earlier cases; no old data values
changed. The first SIMH sequence attempt passed deferred cases but
failed nested cases because a repeated breakpoint observed the same
handler twice and the expected first nested JSR linkage omitted PCHNG.
Distinct intervening checkpoints and the full linkage expectation
corrected the test, not the emulator. No production emulator source
change was made this step.

    p10perf reference --machine pdp6 --dataset pi-sequences

Evidence HOME/tmp/pdp6-pi-sequences.aiaAiVRw and
HOME/tmp/pdp6-reference-simh.5e8d0269 (sequences),
HOME/tmp/pdp6-reference-simh.k5311d8t (ordinary),
HOME/tmp/pdp6-reference-simh.jm_4a_c0 (UUO),
HOME/tmp/pdp6-reference-simh.gtv36sw4 (faults), and
HOME/tmp/pdp6-reference-simh.yvzez598 (single PI).
Inventory binds current table, fixture, candidate binary and console
comparison hashes. External device interrupts, user-mode return,
deeper nesting and PI overflow during block I/O remain open. No new
Policy gate, no installation or full-system regression; 18/19.

## User PI return with relocation (2026-12-16)

All seven PI channels run in three memory configurations with PR=0
and RLR=0 or 1. A software request is already pending at initial
user IT0; the physical vector JSR saves the original USER flag and
unadvanced PC. The handler executes indirect JENF through that
linkage. The resumed user MOVEI AC1,7654 proves correct return and
relocated instruction fetch. When RLR=1 the original physical core
code contains a different immediate operand, and the relocated
vector/linkage cells are guards. AC2, full linkage, empty PIH/PIR,
restored USER and RLR, and guards are checked. SIMH additionally
checks PL and the executive handler-entry state. All 42 cases repeat
exactly and pass semantic replay. IAT0 is 200 logical ticks after
initial IT0; total through the resumed MOVEI is 20051 (fast), 22971
(core/fast AC), or 24650 (core only). These are whole fixture
intervals, not physical measurements or isolated JENF latency.

AAP initializes the pending request with set_pir. Depositing PIR in
SIMH alone does not set its internal PIPEND indication. The replay
instead executes actual CONO PI while disabled before seeding user
mode, relocation, and active PI at the starting boundary. This
preparation is outside the measured interval; no emulator source
change was made. External device request generation, arbitrary
arrival phases and user flag combinations remain unqualified.

    p10perf reference --machine pdp6 --dataset pi-user

All 4355 earlier rows retain their values and pass current replay;
4397 total semantic cases. Evidence HOME/tmp/pdp6-pi-user.1kCA0Khf
and HOME/tmp/pdp6-reference-simh.082m1d1b (user PI), with current
ordinary, UUO, fault, PI and sequence replay identities recorded in
the inventory. No new gate, installation or full-system regression.

## External PTR/PTP device PI (2026-12-16)

The shared reference fixture links the real AAP paper tape reader 760
and punch 761 device implementation (pt.c), not a synthetic request
source. All seven PIA selections run in three memory configurations
for each device. Guest CONO sets ready and PIA, the actual device
callback drives IOBus request lines, and the processor samples them.
The physical JSR vector saves PC+1. CONSO ready in the handler must
skip a poison HALT, CONO clears ready and PIA, indirect JEN releases
the hold, and a mainline JFCL precedes the final IT0. The AAP fixture
checks the selected channel, exactly one acceptance, full saved
linkage, unchanged ACs, clear PIH/PIR and clear device and bus request.
SIMH runs the same guest program with real enabled PTR/PTP models;
intermediate checkpoints verify ready/PIA and acknowledgment.
SIMH PTP reports an additional NO_TAPE_PP bit when unmounted; this
model-specific status is checked explicitly, not treated as an AAP
physical status guarantee. All 42 cases repeat exactly and pass
semantic replay. IAT0 is at 3381 (fast code) or 5751 (core code)
logical ticks; complete sequence 34513 or 39803 respectively. These
intervals include guest status/control operations and return, not
mechanical transport or asynchronous host scheduling.

    p10perf reference --machine pdp6 --dataset pi-devices

All 4397 previous reference data rows remain unchanged and pass
current replay (4439 total). No new emulator production change.
Evidence HOME/tmp/pdp6-pi-device.hNl9Bi7b and
HOME/tmp/pdp6-reference-simh.cio449q6 (device replay); current prior
replays and fixture, APR, paper tape source and simulator identities
are bound in the inventory. Device-driven completion events,
concurrent device requests, other devices, block I/O overflow and
arbitrary arrival phases are not qualified by these fixtures.
No new gate, installation or full-system regression.

## PTR/PTP transfer completion PI (2026-12-16)

42 additional fixtures exercise actual device service routines after
initiating I/O, for every PIA and three memory configurations. PTP
CONO selects PIA and DATAO supplies byte 0253; PTR starts with motor
on and CONO selects busy and PIA. The existing registered device task
is captured by the direct test and invoked once at the first IT0 after
initiating I/O. Real pipe data is written by the PTP or consumed by the
PTR; no synthetic ready flag or PIR is deposited. The handler checks
ready with CONSO, reads PTR data with DATAI, clears the device with
CONO, and returns with indirect JEN. A mainline JFCL completes the
interval. The test checks the byte and EOF, saved linkage, one accepted
channel, empty PIH/PIR and clear device/bus requests. SIMH uses real
attached files and device service events with TIME=1; checks actual
output/input contents and intermediate status/hold/linkage.

| Fixed interval | Fast code | Core code |
| --- | ---: | ---: |
| PTP completion | 9112 | 15602 |
| PTP accept | 9312 | 15802 |
| PTP total | 40444 | 49854 |
| PTR completion | 3181 | 5551 |
| PTR accept | 3381 | 5751 |
| PTR total | 44564 | 49854 |

Logical AAP ticks from initial IT0; completion to IAT0 is 200 ticks
in these controlled phases. All 42 rows repeat exactly and all 42
SIMH semantic cases pass. The 4439 earlier rows retain their values
and pass current replay (4481 total). No production emulator change.

    p10perf reference --machine pdp6 --dataset pi-transfers

Evidence HOME/tmp/pdp6-pi-transfer.tdEDsdA7 and
HOME/tmp/pdp6-reference-simh.7knabut2, including 42 tape files;
current replay identities and hashes are recorded in the inventory.
The controlled service callback is not the normal asynchronous host
scheduler or physical transport; arbitrary arrival phases, concurrent
devices, binary multi-byte transfers, other devices and BLKI/BLKO PI
overflow remain open. No new gate, installation or system regression.

## PI BLKI/BLKO overflow (2026-12-16)

84 fixtures exercise actual PTR BLKI and PTP BLKO in the even PI
vector, all seven channels, three memory configurations, and count
-2 or -1 in the left half of core pointer 01600. Both increment the
pointer and transfer byte 0253 at 01601. Without overflow only the
even vector executes and PI ends without a held channel; the odd
vector linkage sentinel is unchanged. With overflow the odd vector
executes JSR, saves entry+1, holds the channel and returns by JEN.
AAP observes the actual vector selection, acceptance, pointer, data,
linkage and final empty PI state. PTR starts actual service at the
next IT0 after CONO busy; mainline clears the reader after return.
PTP starts via CONO ready, and the output service is completed after
the measured CPU sequence; output byte and EOF are checked. SIMH
uses attached tape files and actual scheduled services; PTP delay
is 1000, PTR delay 1. Its replay checks odd-vector entry on overflow,
final pointer/data/linkage/PI state, and all 84 tape files.

| Fixed sequence | Fast code | Core code |
| --- | ---: | ---: |
| BLKI without overflow | 18093 | 26583 |
| BLKI with overflow | 40438 | 45728 |
| BLKO without overflow | 19908 | 24648 |
| BLKO with overflow | 38503 | 43793 |

Logical AAP ticks from initial IT0 through resumed mainline instruction.
IAT0 is 3381 or 5751 respectively. This is not standalone BLKI/BLKO
latency; device completion delay is excluded. All 84 rows exactly
repeat and pass semantic replay; all 4481 prior data rows remain
identical and pass replay (4565 total).

The preceding SIMH candidate incorrectly signaled PTR ready before
reading any data, including at EOF. Repeated BLKI corrupted the block
pointer and prevented normal return. PDP6 now only asserts ready on
a complete item, leaves the reader busy at EOF/unattached input, and
cancels the old service on CONO clear. Other processor paths are
unchanged. Candidate register sanity and all current replays pass.

    p10perf reference --machine pdp6 --dataset pi-block

Evidence HOME/tmp/pdp6-pi-block.cB37D9PH (including old failing PTR
runs), HOME/tmp/pdp6-reference-simh.8emsgg_r (84 tape files), and
prior replay identities in the inventory. No new gate, installation
or full system regression. Binary partial-word resume, normal
non-PI block transfers, arbitrary arrival phase and concurrent
requests remain unqualified.

## Ordinary executive I/O (2026-12-16)

48 fixed single-instruction fixtures cover all eight I/O functions
outside PI cycles. PTR supplies BLKI and DATAI, PTP supplies BLKO,
DATAO, CONO, CONI, CONSZ and CONSO. The four memory configurations
cover fast code/fast data, core code/core data with fast ACs, core
code/fast data, and core-only. Block counts -2 and -1 exercise both
skip decisions; status masks 010 and 020 exercise both outcomes
of CONSZ and CONSO. PI is disabled, the CPU is executive, and the
address is direct. Actual PTR service reads byte 0253 before initial
IT0; actual PTP output is checked after the measured interval.
The fixture asserts PC, full pointer/data, status, unchanged AC1/2
and empty PI state. SIMH uses attached files, guest CONO setup,
actual reader service and delayed punch completion outside STEP 1.
All 48 rows repeat exactly and all 48 semantic replays pass.

| Fixed operation | Fast code/data | Core code/fast data | Core code/data |
| --- | ---: | ---: | ---: |
| BLKI no overflow / overflow | 4736 / 5056 | 7106 / 7426 | 11531 / 11876 |
| DATAI | 3601 | 5971 | 6301 |
| BLKO no overflow / overflow | 4696 / 5016 | 7066 / 7386 | 15446 / 15791 |
| DATAO | 3561 | 5931 | 10051 |
| CONO | 3181 | 5551 | 5551 |
| CONI | 3601 | 5971 | 6301 |
| CONSZ / CONSO (both outcomes) | 3880 | 6250 | 6250 |

Logical AAP ticks, initial IT0 to next IT0. Core code/core data
results are identical with and without fast ACs for these cases.
No physical transport delay is included. All 4565 earlier data
rows remain unchanged and pass current semantic replay, for 4613
cases total. No new emulator production change in this step.

    p10perf reference --machine pdp6 --dataset io

Evidence HOME/tmp/pdp6-io-reference.PAJXrCiA and HOME/tmp/pdp6-reference-simh.htt4h_31
(including 48 tape files). Current source, fixture, table and replay
hashes are recorded in the inventory. No new Policy gate, installation
or full system regression. Arbitrary devices, indexed/indirect I/O,
user I/O traps, binary multi-byte and concurrent transfers remain open.

## I/O effective-address forms and unpermitted user I/O (2026-12-16)

The 48 direct executive I/O rows retain all previous data fields.
The ordinary I/O matrix now has 288 rows, six address forms across
all previous function/variant and memory cases. Indexed forms use
AC6=1 (not AC4, which is the fast block data cell); indirect pointers
are at 5 or 0500. Both index and pointer are checked unchanged.
The original per-operation timing baselines plus measured fixed
address-form deltas are asserted exactly. These deltas are specific
to the tested operation and storage layout, not a universal EA cost.
SIMH replays all 288 cases with actual device and tape data checks.

The existing UUO probe also exercises all eight functions of both
PTR/PTP in user mode with I/O permission clear, all six address
forms, three memory configurations and RLR=0/1, PR=0 (576 cases).
The physical 040 store retains opcode and function, clears I/X,
and contains resolved address 01234. Physical 041 executes JSR;
01200 saves PC+1 and USER. The relocation guards, index/pointer,
ACs, executive handler entry and exactly one UUO are checked.
Vector interval is 9300 logical ticks in every case. Entry interval
ranges from 1830 to 15250; total 11130 to 24550. Both exports
repeat byte-for-byte; all 864 I/O and I/O trap rows pass SIMH.
The AAP trap fixtures have no attached peripheral; this does not
qualify side effects on attached devices or permitted user I/O.

    p10perf reference --machine pdp6 --dataset io
    p10perf reference --machine pdp6 --dataset io-traps

Evidence HOME/tmp/pdp6-io-address.oNICv4TZ,
HOME/tmp/pdp6-reference-simh.zhsqayxu (ordinary I/O, 288 tapes),
HOME/tmp/pdp6-reference-simh.ipbl7itm (user I/O traps). All other
4565 reference data rows remain identical and pass current replay
(5429 total including I/O). No emulator source changes this step.
Inventory binds the current source, fixture, table and replay hashes.
No new policy gate, installation or full system regression.

## Permitted user I/O and attached-device traps (2026-12-16)

The existing I/O fixture also runs with USER and I/O permission set,
RLR=0/1 PR=0: 576 cases, all eight functions, six EA forms, four
memory configurations. The physical core code, pointer and data
locations follow user relocation; guards at unrelocated data cells
remain intact. Low addresses remain unrelocated. Device data,
status, PC, USER, permission and RLR are checked, with actual
single-byte input/output. The exact observed extra timing over the
executive fixture is 100 logical ticks if code is core or the
indirect pointer is core, plus 100 for BLKI/DATAI/CONI with core
code and core data. RLR=0/1 timings match. These are bounded fixture
relations, not a general timing formula. Permission is initialized
at the starting boundary, not granted by a guest APR CONO; grant
and revoke semantics remain unqualified.

The 576 unpermitted user I/O configurations are repeated with real
ready PTR/PTP devices attached. The architectural exports match the
detached trap data exactly. Additional checks preserve the operand
and next data word, unrelocated guard, ready/busy/PIA state, and
AAP device buffer and empty bus request. SIMH checks attached tape
contents and status as well as operand guards, USER cleared at
handler entry, permission clear and unchanged relocation registers.
SIMH does not expose the device buffer for direct comparison.

    p10perf reference --machine pdp6 --dataset io-user
    p10perf reference --machine pdp6 --dataset io-attached-traps

All 1152 new cases repeat exactly and pass semantic replay; 5429
prior data rows remain unchanged and pass (6581 total). No new
production emulator change. Evidence HOME/tmp/pdp6-user-io.Swe2sReR,
HOME/tmp/pdp6-reference-simh.q9w1gfww (permitted user I/O),
HOME/tmp/pdp6-reference-simh.yudvpv16 (attached traps). The inventory
binds current table, source, fixture and replay hashes. No new gate,
installation or full system regression. Concurrent device requests,
binary transfers and arbitrary arrival phases remain open.

## Competing PTR/PTP requests (2026-12-16)

147 fixtures cover all 49 ordered pairs of PTP and PTR channels in
three memory configurations. Guest CONO sets ready and PIA on each
real device while PI is disabled; CONO PI,0200 enables delivery.
Distinct channels enter in priority order, with acknowledgment and
indirect JEN between them. The shared-channel handler clears both
devices before JEN; exactly one acceptance occurs. AAP checks the
acceptance order, holds at acceptance, all seven linkage words,
unchanged AC1/2, final empty PI state, ready flags and device/bus
requests. SIMH checks intermediate device status and PIH/PIR at both
handler entries, final status and full linkage. PTP unmounted status
includes its model-specific NO_TAPE_PP bit.

| Fixed sequence | Fast code | Core code |
| --- | ---: | ---: |
| First accept | 12381 | 16853 |
| Second accept (distinct channels) | 36382 | 40854 |
| Shared-channel total | 42814 | 50206 |
| Distinct-channel total | 61614 | 69006 |

Logical AAP ticks relative to initial IT0, through the final mainline
JFCL. All 147 cases repeat exactly and pass semantic replay. All 6581
prior rows retain their values and pass replay (6728 total). No new
production emulator change. Both devices are ready before PI enable;
this is not arbitrary asynchronous transfer-completion contention.

    p10perf reference --machine pdp6 --dataset pi-contention

Evidence HOME/tmp/pdp6-apr-permission.EJcoC6R3 and
HOME/tmp/pdp6-reference-simh.o2x3fre1. Current table, source, fixture
and replay identities are bound in the inventory. No new gate,
installation or full system regression.

## Historical user IOT diagnostic and binary tape regression (2026-12-17)

The original MIT PDP-6 part3 maintenance binary was obtained from
PDP-6/nts commit 36c16419977bcdfe990837533a486d14511aae98,
maint/pdp6.part3 (SHA256
ea19e25f19f97e605689673b700fd4001b5833dc548db38d32bf164b635c80f4).
AAP readwits/SBLK decoding verified block checksums. The existing
reference tests now share the 74 original words at 04210..04307
and 04433..04444 in misc/compat/pdp6-part3-user-iot.inc. Both
emulators reach 04307 with USER and user IOT clear, linkage 04275
=004000004275 and 04303=040000004303. The fragment exercises
JRSTF, preservation of permission, JSR linkage and I/O reset. It
does not isolate the disputed APR CONO 040000/100000 masks; the
24-case model disagreement remains excluded from qualification.

The same regression includes 24 binary tape cases. In each of
three AAP memory configurations, PTR receives a complete 36-bit
word 123456701234 followed by 0..6 marked characters of word
765432107654, with unmarked bytes before both words. DATAI and
CONI verify complete data, ready/busy status, and the unchanged
second destination for incomplete input; EOF must not post ready.
PTP DATAO of 0377 and 0100 produces exactly 0277 and 0200 with
binary mode set. AAP checks actual device requests with PIO=0;
SIMH uses attached files, scheduled service TIME=1 and guest
status/data instructions. All 24 pass both models. AAP motor-on
status 0400 is model-specific here. These are semantic regressions,
not new timing rows. Partial-word continuation after EOF and
interrupt-driven binary blocks are not yet qualified.

All 6728 previous reference data rows remain identical, exact AAP
assertions and all SIMH replays pass. One original maintenance
fragment and 24 binary tape semantic tests are additional, not
counted as timing rows. No production emulator change or new
Policy gate. Evidence HOME/tmp/pdp6-history-binary.0OH6SEid,
HOME/tmp/pdp6-apr-history.o7j0EZgR,
HOME/tmp/pdp6-part3-simh.m1kyz6ie and
HOME/tmp/pdp6-binary-simh.vdqqvok6. Inventory binds the source,
fixture, excerpt, table and replay hashes. No installation.

## Binary word continuation through PI BLKI (2026-12-17)

252 new semantic cases exercise Type 760 input across an exhausted
first tape and its continuation: all initial marked-character counts
0..5, all seven PIA selections, three AAP memory configurations,
and block count -2/-1. Both fragments contain unmarked bytes.
Before continuation, CONI reports binary/busy, no ready request.
AAP observes the actual partial shift count and device request;
exchanging input descriptors at the resumed IT0 completes the
original word without any guest reader reset or CONO. SIMH attaches
both real tape files successively with PI active and TIME=1.
The even vector BLKI transfers 123456701234 and increments the
pointer once; the odd JSR/JEN vector executes only on overflow.
Linkage, AC1/2, final reader/PI state, pointer and data are checked.
AAP additionally observes exactly one accepted channel and vector
selection. SIMH checks the saved return PC before the mainline JFCL.

The preceding SIMH candidate discarded the partial word on EOF
and never restarted a busy reader on the next attachment. The
PDP6-specific reader now retains the partial value in CHL/CHR
and character count in unit u6, schedules service on a successful
busy attachment, cancels pending service on detach, and resets
partial state at a new input item/reset. The old three-character
split reproduces no transfer; the corrected candidate transfers
the entire word. Register sanity and all 252 cases pass. The first
matrix comparison had 126/252 passes because the test expected
an interrupt after JFCL rather than before it; aligning the AAP
and SIMH completion boundary resolves the test error.

All 6728 earlier timing rows remain identical and pass semantic
replay, as do the original maintenance fragment and 24 binary
tape regressions. Total: 7005 passing outcomes, including 277
additional semantic tests. No new exact timing rows. No change
to the AAP production source this step. Evidence HOME/tmp/pdp6-binary-resume.Hm90o8Lv,
HOME/tmp/pdp6-binary-resume-simh.o_435w79; inventory records all
current source, fixture, table and replay hashes. No installation
or new Policy gate. Binary BLKO, PI multiword streams, reset/abort
of partial input and arbitrary transport phases remain open.

## Binary PI streams and reader cancellation (2026-12-17)

126 additional semantic fixtures exercise binary PTR BLKI and PTP
BLKO for counts -2, -3 and -6, all seven channels and three AAP
memory configurations. The real reader consumes six marked tape
characters per word, ignoring unmarked characters; the real punch
emits one marked low-six-bit character per BLKO source word.
The even PI vector increments the block pointer on every transfer;
the final overflow enters the odd JSR vector. The handler disables
its channel using CONO PI, sets a completion word and returns by
JEN. Mainline waits for punch ready before clearing the device.
AAP checks every acceptance and hold, final empty PI state, masked
channel, memory, guard word and actual tape bytes. SIMH verifies the
odd handler entry, hold and linkage, final pointer and state, all
source/destination words, guard and actual tape contents. Exact
asynchronous linkage PC need not match across scheduling models;
it must point into the mainline wait loop.

36 more fixtures abort an incomplete PTR binary word (0..5 marked
characters) via guest CONO PTR clear or APR CONO I/O reset, with PI
disabled and masked. CONI verifies busy before and idle after the
abort, then a new CONO initiates a fresh six-character input item.
DATAI returns only the new complete word. No stale request or old
partial character affects the new item. AAP checks shift register
clear at the start of fresh input; SIMH checks actual attached tape
transfers and architectural state. AAP reports motor-on status
0400, which is not modeled as a status bit in PDP6 SIMH.

All 162 new cases pass both models, no production emulator change.
All 6728 prior timing rows remain identical and pass, as do the
277 previous additional semantic tests. Total 7167 passing outcomes
(439 additional semantic tests). No new exact timing references,
installation or new Policy gate. Evidence HOME/tmp/pdp6-binary-stream.Fz34CSqW,
HOME/tmp/pdp6-binary-stream-simh.bqdf1q9d and
HOME/tmp/pdp6-binary-abort-simh.2a4k5tbv. Inventory binds current
source, fixture, table and replay hashes. Arbitrary transport phases,
early DATAI and transport errors remain unqualified.

## APR faults without PI acceptance (2026-12-17)

The existing 56 APR fault configurations were repeated with PI
inactive, PIO channel 6 enabled, and 28 NXM cases repeated with
memory restart disabled. All 84 AAP assertions and repeated exports
match exactly. The fixture checks PC, ACs, guard words, fault flags,
actual APR device request and no accepted PI, first IT0 or an
unfinished memory request with an empty pulse queue. Protection
read/fetch/indirect/RMW aborts without PC advance; protection MOVEM
has advanced PC. Normal NXM MOVE supplies zero, indirect NXM uses
the zero address, AOS produces one, and NXM instruction fetch
executes UUO 0 via physical 040/041 and a separate JSR linkage.
The NXM timeout is 100000 ticks after its request; protection
fault delay is 150 ticks. Memory-disable prevents NXM restart;
there is no completed instruction interval. Read PC is unchanged;
MOVEM PC has advanced. Diagnostic manifest PDP6-APR-NO-PI.tsv in
pdp10-testkit contains these fixed AAP intervals and states.

The old PDP6 SIMH model has no NXMSTOP register (it existed for
KA/KI only). The new PDP6 register suppresses nonexistent-memory
restart and stops with Invalid access rather than completing the
instruction. All 28 memory-stop architectural snapshots match AAP.
SIMH does not reproduce the outstanding pulse-level bus or manual
memory-continue action. These cases cover PI inactive, not arbitrary
compound accesses or enabled PI on memory stop.

For the 56 other cases PC, ACs, USER, fault flags, guard words and
UUO linkage agree, but AAP latches PIR=2 and SIMH retains PIR=0.
APR request generation in SIMH is gated by PI enable and its external
request sampling differs from Type 166 PIR flip-flops. This is an
open model conflict, not a qualified cross-model timing dataset.
The regression reports the difference separately; the 56 rows are
not included in the matched count. The 24 earlier APR CONO permission
cases remain separate. No change to AAP source. All 6728 prior timing
rows unchanged; all 439 prior additional semantic tests pass. Total
7195 matched outcomes including 28 architectural stop snapshots.
Evidence HOME/tmp/pdp6-fault-no-pi.xFuMoWY2,
HOME/tmp/pdp6-fault-no-pi-simh.acj4vwtd. Inventory binds current source,
fixture, replay and diagnostic hashes. No new Policy gate, installation
or full system regression.

## PI request latch and withdrawn device requests (2026-12-17)

The preceding 56 normal PI-inactive APR fault cases differed only
in PIR. SIMH PDP6 now generates APR requests independently of PI
enable and samples enabled bus requests into PIR, excluding held
channels, at its instruction/address-resolution boundaries outside
PI cycles. PI enable gates acceptance, not request storage. The
successful even-vector data transfer acknowledges its latched
request without retaining a hold. Stored requests keep the pending
indication even after the external signal disappears. Memory-stop
continues to suppress sampling at the stalled access.

All 84 APR no-PI diagnostic rows repeat unchanged and now match
SIMH, including PIR. The existing 147 competing-device fixtures
also pass: the first handler retains the lower-priority pending
request. AAP explicitly checks that checkpoint; the old SIMH
expectation of zero PIR was incorrect for the 126 distinct-channel
cases and has been corrected, not bypassed.

126 additional fixed semantic cases exercise both real devices,
all seven channels and three AAP memory configurations: a channel
masked from the start does not latch the ready request; an enabled
channel latches it while PI is off, retains it after guest CONO
withdraws the signal, and services it after PI enable even if the
channel has subsequently been masked. The actual JSR linkage,
JEN return, final PI state and unchanged ACs are checked. SIMH also
checks PIR after withdrawal and subsequent channel-mask operation.
All 126 pass both models. No new exact timing rows. Arbitrary
asynchronous sampling phases are not qualified.

All 6728 prior timing rows remain identical and all 439 prior
additional semantic tests pass. Total 7377 matched outcomes:
6728 timing/semantic rows and 649 additional semantic cases,
including 28 memory-stop snapshots. Register sanity passes. The
24 disputed APR CONO permission cases remain unqualified. Evidence
HOME/tmp/pdp6-pir-latch.HShOkwMh, HOME/tmp/pdp6-fault-no-pi-simh.m7iw5696,
HOME/tmp/pdp6-device-latch-simh.8l824wlr. Current source, fixture,
table and replay identities are bound in the inventory. No new
Policy gate, installation or full system regression.

## NXM stop with active PI and indirect chains (2026-12-17)

80 additional fixed cases exercise NXM with memory restart disabled
and PI enabled, in executive or relocated user mode, across three
AAP memory configurations. The initial PIH/PIR states are 000/000
or 100/001 (channel 1 held, channel 7 pending). APR requests channel
6. The existing operand/fetch/indirect/RMW paths contribute 56 cases;
24 more exercise a failed second or third indirect read after valid
core pointers, with unrelocated guards for relocated pointers.
AAP checks the timeout, pending memory request and empty pulse
queue, unchanged held/pending channels, PC, ACs, USER, fault flags,
actual APR device request and preserved pointer/guard words. SIMH
checks the corresponding architectural Invalid access stop, flags,
PI registers and physical pointer/guard words. Both models pass.
The 80 measured fault intervals repeat exactly (100200..112650
logical ticks from IT0); no completed instruction latency is implied.
The existing 6728 timing rows and 649 additional semantic cases
remain unchanged and pass. Total 7457 matched outcomes. No new
production emulator change or timing table. The diagnostic manifest
is pdp10-testkit/manifests/PDP6-MEMORY-STOP-PI.tsv. Manual continuation,
normal restart/protection in deeper chains, and arbitrary asynchronous
arrivals during a stopped cycle remain unqualified. Evidence HOME/tmp/pdp6-memory-stop-pi.P5oOzjJX,
HOME/tmp/pdp6-memory-stop-pi-simh._owaefu7. Inventory binds current
source, fixture, manifest and replay hashes. No installation.

## Regular faults in deeper indirect chains (2026-12-17)

72 additional fixed MOVE fixtures exercise a fault at the final
indirect read at depths two, three and four after valid core
pointers. Protection (user RLR=0/1) and NXM (executive or relocated
user) use three AAP memory configurations and PI disabled/enabled.
Normal memory restart is enabled. Both emulators agree on ACs,
PC, user state, APR flags, PIR/PIH, physical linkage and preserved
pointer/guard words. With PI active, execution reaches the APR
handler; with PI inactive, NXM resolves the zero pointer and reads
AC0 (zero in these fixtures), while protection aborts the read.
The first SIMH replay matched 54/72; all 18 differences came from
an uninitialized AC0 in the replay setup. Explicitly depositing
zero reproduces the AAP setup; no emulator source change needed.

All 72 AAP intervals repeat exactly. PI-off protection intervals
are 4080..17600 ticks, PI-on 11030..24550; PI-off NXM intervals
105181..123050, PI-on 109630..123250. Boundaries differ: next IT0
without PI, handler IT0 with PI. These are bounded fixture
intervals, not universal address-cost formulas. The diagnostic
manifest is pdp10-testkit/manifests/PDP6-DEEP-FAULTS.tsv. Existing
6728 reference rows and 801 additional semantic/diagnostic cases
pass (7529 total); existing rows and earlier diagnostic exports
remain unchanged. Evidence HOME/tmp/pdp6-deep-faults.yBIbppz6,
HOME/tmp/pdp6-deep-fault-simh.it118xxv. Source and replay hashes
bound in inventory. No new Policy gate, installation or complete
system qualification. Nested traps and arbitrary deeper/indexed
chains remain open.

## NXM faults in an interrupt handler (2026-12-17)

378 additional fixed fixtures exercise executive NXM inside a PI
handler entered through guest CONO PI and JSR. All 42 ordered pairs
of distinct outer and APR channels, three AAP memory configurations,
and MOVE, indirect MOVE and AOS are covered. A higher-priority APR
interrupt nests while the outer channel is held; a lower-priority
request is deferred until the outer JEN releases its hold. The APR
handler clears NXM and returns through its own saved linkage. For a
higher-priority APR interrupt during indirect address resolution,
the saved PC still points to the failed instruction. The guest
handler advances that linkage by one using AOS before JEN, explicitly
abandoning the failed instruction rather than retrying it forever.
The original fixture omitted this recovery and repeatedly faulted;
no emulator defect or workaround was involved.

AAP checks actual acceptance order and prior holds, one NXM fault,
100000 ticks from failed request to fault, linkage words, final PI
and APR state, AC0/1/2, and repeated exact intervals. SIMH checks
both holds at APR-handler entry, the original linkage before any
recovery increment, final linkage, PC, data and cleared fault/PI.
All 378 cases pass in both models; 189 nested and 189 deferred.
The existing 6728 timing rows and 236 earlier fault diagnostic rows
are unchanged; total 7907 matched outcomes (1179 additional cases).
No emulator source change or new P10PERF timing table. Diagnostic
manifest pdp10-testkit/manifests/PDP6-HANDLER-FAULTS.tsv. Evidence
HOME/tmp/pdp6-handler-fault.Er5zas4g, HOME/tmp/pdp6-handler-fault-simh.o5akdod_.
Inventory binds current source, fixture, manifest and replay hashes.
Equal-channel faults, UUO in handlers, and arbitrary deeper nesting
remain unqualified. No installation or full system regression.

## Same-channel NXM faults in an interrupt handler (2026-12-17)

Extend the existing handler matrix to all 49 ordered channel pairs.
The 63 additional same-channel cases use the same three memory
configurations and direct MOVE, indirect MOVE and AOS faults. The
first executive handler changes its even-vector JSR with guest MOVE
and MOVEM before the NXM access. This gives the second handler its
own linkage without changing the PI configuration or emulator state.
The APR interrupt must remain deferred until the first JEN releases
the held level. Both linkages, the two acceptances on the same level,
absence of a hold at the second acceptance, the NXM status, AC results
and final PI/APR state are checked.

All 441 handler cases pass AAP and SIMH: 189 nested and 252 deferred
(including 63 same-channel cases). All AAP intervals reproduce
exactly on three exports. The previous 378 rows and all 18 earlier
reference/diagnostic exports are unchanged. Same-channel fixture
intervals span 175665..202553 logical ticks, not general timing
prices. The full existing p10perf-reference SIMH replay passes.
Total: 7970 matched outcomes (6728 timing rows, 1242 additional
semantic/diagnostic cases). No emulator source changes, installation,
new Policy gate or complete system regression. The disputed 24 APR
CONO permission cases and nested UUO/other fault paths remain open.
Evidence HOME/tmp/pdp6-same-channel.jOutEJs5 and
HOME/tmp/pdp6-handler-fault-simh.f90212mp; existing inventory binds
source, export and replay identities.

## UUO inside a held interrupt handler (2026-12-17)

The existing direct AAP test and SIMH PI checkpoint replay now cover
all 64 standard UUO encodings (000..077 octal), seven PI channels
and three memory configurations (1344 cases). Actual guest CONO PI
enters a vector JSR handler; the direct UUO stores at physical 040
and executes the JSR at 041. JRSTF through its own saved linkage
returns to the outer handler without releasing PIH. The outer JEN
then dismisses the held level. Both models verify PIH/PIR at UUO
handler entry and after JRSTF, both saved words, the vector, AC1/2
and the final mainline PC and empty PI state. AAP also checks exactly
one PI acceptance and one UUO dispatch. The first test mistakenly
expected an unflagged UUO linkage; the outer JSR sets F3 (PC change),
which the UUO JSR correctly saves. No emulator correction needed.

| Fixed sequence | Fast code | Core code (both AC modes) |
| --- | ---: | ---: |
| PI acceptance | 3381 | 5751 |
| UUO vector-read pulse | 18531 | 20901 |
| Mainline completion IT0 | 50912 | 56202 |

All times are AAP logical ticks relative to initial IT0. Both
exports match exactly; all 19 previous reference/diagnostic exports
are byte-identical. All 1344 new cases and the full existing SIMH
reference replay pass. Total: 9314 matched outcomes (6728 timing
rows and 2586 additional semantic/diagnostic cases). No new general
timing formula, Policy gate, emulator installation or full system
regression. Indexed/indirect UUO within handlers, additional pending
interrupts and recursive nesting remain open, as do the 24 disputed
APR CONO permission cases. Evidence HOME/tmp/pdp6-handler-uuo.LsThm5II,
HOME/tmp/pdp6-reference-simh.ynh3de39; manifest
pdp10-testkit/manifests/PDP6-HANDLER-UUO.tsv and inventory
handler_uuo_regression bind the checked source and replay.

## APR IOT USER control drawing reconciliation (2026-12-17)

Original DEC documents obtained from the Bitsavers mirror:

- F-65 PDP-6 Handbook, August 1964, printed pp.39-40 (PDF pp.37-38):
  the CONO APR and CONI APR tables omit IOB20/21.
- F-67 (166) Instruction Manual Vol.1, September 1965, section 8.3,
  printed p.8-7 (PDF p.179), identifies the CPA control/status
  flip-flops and refers to figure 4-13 for the bus assignment.
- F-67 (166) Vol.2, figure 4-13, printed p.25 (PDF p.32): IOB20
  sets CPA IOT USER, IOB21 clears it; CONI reports IOT USER on
  IOB20 and EX USER on IOB21. Figure 8-5, printed p.137 (PDF
  p.144), confirms IOB21 to K (zero-side input) and IOB20 to H
  (one-side input) of the 4218 CPA IOT USER flip-flop at 2M20.

    https://ftpmirror.your.org/pub/misc/bitsavers/pdf/dec/pdp6/F-65_PDP-6_Handbook_Aug64.pdf
    https://ftpmirror.your.org/pub/misc/bitsavers/pdf/dec/pdp6/F-67_166instrManVol1_Sep65.pdf
    https://ftpmirror.your.org/pub/misc/bitsavers/pdf/dec/pdp6/F-67_166instrManVol2_Sep65.pdf

The Stanford 10TO6.TED[H,DOC] (1973-05-29) lists both CONO bits
as unused. The installation/revision differences remain unresolved.
For the documented September 1965 Type 166 reference, correct
AAP wake_cpa to the drawing: CONO 100000 sets, 040000 clears,
000000 preserves IOT USER. Keep the existing JRSTF and I/O-reset
behavior from the diagnostic fix; the recovered original part3
fragment still passes. The later reversal introduced in 7414568
is not required by that fragment. SIMH already uses the drawing
assignment. Both bits asserted (140000) retains the previous
set-last software convention; hardware priority is unqualified.
The separate PDP6 FPGA RTL still uses the reversed assignments
and has not been changed or tested in this stage.

The existing APR permission matrix now passes 24/24 AAP/SIMH
snapshots, including all 12 previously different rows. Qualify 18
no-bit/single-bit cases, keeping six combined-mask rows explicitly
model-only. Exact AAP sequence intervals remain 8431 fast and
11852 core ticks. All 19 other prior exports are byte-identical;
the full AAP and SIMH reference regressions pass. The existing
SIMH checkpoint harness now includes the permission matrix; no
new Policy gate. Total 9332 qualified outcomes (6728 timing rows,
2604 additional semantic/diagnostic cases) plus six matching
model-only combined-mask snapshots. No new installation or full
system qualification. Evidence HOME/tmp/pdp6-permission-history.4VaS5W8j
and HOME/tmp/pdp6-reference-simh._k0448bq; inventory
apr_permission_regression includes document, source and replay hashes.

## PDP6 FPGA CPA permission reconciliation (2026-12-17)

Restore IOB21 clear and IOB20 set in fpdpga/pdp6/apr.v as
documented by DEC figures 4-13/8-5. Preserve I/O reset and
executive-only flag restore from the existing diagnostic fix.
The optional existing p10perf-reference replay uses the actual
APR RTL with decoded CPA signals injected, not a second latch
implementation. Reuse eight unique permission states from the
24-row AAP/SIMH manifest (memory placement is irrelevant at this
boundary); add eight reset, non-APR selection and restore checks.
Every check observes the latch and actual CPA bus bits 20/21.
The original RTL fails exactly four single-bit cases (12/16);
the corrected RTL passes all 16 twice, including the registered
reference command. Icarus cannot elaborate the existing forward
declarations; Verilator 5.054, already used for KA10, succeeds.
Existing unrelated lint warnings and shared RTL changes retained.

    python3 tools/test-p10perf-reference.py --analyzer ../daimos-tools/p10perf.py --pdp6-rtl ../fpdpga

Run from pdp10-testkit with PDP10_PREFIX set. Testbench
misc/compat/pdp6-apr-permission.sv. Evidence
HOME/tmp/pdp6-rtl-permission.CJRdgMHt and
HOME/tmp/pdp6-rtl-permission.z4igl09z; source and replay hashes
under apr_permission_regression.rtl_signal_replay in the inventory.
Two combined-mask states remain model-only. This is local signal
qualification, not complete RTL guest execution, synthesized hardware
acceptance or an added timing oracle. The 9332 qualified AAP/SIMH
outcomes remain unchanged; no install or new Policy gate.

## Consolidated PDP-6 candidate (2026-12-17)

Consolidated source revisions: pdp6 893b866, sims b617d10,
fpdpga 17611c0, daimos-tools 450f61e and pdp10-testkit e7ad53a5.
The latter binds the tested source hashes, executable hashes and
20 exact reference exports in the consolidated_candidate entry
of P10PERF-PDP6-ASM-INVENTORY.json. The 14 supplementary
PDP-6 datasets (6728 rows) and existing semantic tests are
committed independently of the in-progress KA10 work.

Private Alpine x86_64 builds of SIMH PDP6, AAP headless/serial/
network and the AAP batch adapter succeed. Full AAP reference
probes, byte-identical exports (20/20), full SIMH replay, SIMH
register sanity and 11 focused p10run backend cases pass. The
PDP6 FPGA APR signal replay passes 16/16 with the committed
shared RTL files, independently of the dirty KA10 changes.
The previously qualified 96KW full DAIMOS media, privately
cloned by the existing harness, boot through ROOT LOGIN and
DSH, pass all nine prior probes, and halt with D6FS CLEAN
(179196 blocks, 808 FCBs). Initial SYSTEM login was an invalid
harness selection, not a simulator failure. No original media
was changed. Strict broad timing coverage remains closed
(18/19 criteria); the rejection regression passes. No new
physical timing, universal ISA, or FPGA guest qualification.
No live emulator or tool installation yet. OpenBSD deferred.
The fpdpga commit 17611c0 is local; its only configured upstream
remote denies writes. Other consolidated source repositories and
this documentation are published.

Evidence HOME/tmp/pdp6-consolidation.ciWVYVFF.

## Native PDP6 deployment (2026-12-17)

The preceding consolidated source is qualified on Alpine x86_64,
Basilisk/Devuan x86_64 and Android/Termux AArch64. All 673 files
in the committed source package match on both workers. Both
workers reproduce all 20 AAP exports and pass the full SIMH
reference, register sanity and 11 focused backend checks.
Basilisk additionally passes staged SDL panel start/quit.

Alpine publishes 28 files; Android publishes 29. Previous files
are saved and absent paths recorded for rollback. Installed
file hashes, full SIMH replay, 11 backend checks and headless
start/quit pass on both. Restore the seven unchanged historical
reference tables absent on both hosts, along with the 14 new
PDP6 datasets. Android's older p10run lacked --emulator; build
and install the published 450f61e runner after all 11 PDP6 backend
checks pass in the staged prefix. Other backend families are
not qualified on Android by these tests.

Basilisk publishes 22 files using the authorized doas -n installation
path. All file hashes, full SIMH reference replay, 11 backend cases,
headless and SDL panel start/quit pass after installation. The existing
reference directory remains root:root, mode 755; no ownership or mode
correction was performed. Previous files are backed up. Use doas on
Basilisk instead of sudo for privileged installation.
Kerberos remains deferred by operator decision. No changes to
GCC, KA10, target runtime archives or the 9332 reference count.

Evidence: HOME/tmp/pdp6-deployment.d3kniwNB (Alpine previous/
under alpine); Basilisk HOME/tmp/pdp6-deployment.Ba2bgDNl;
Android TMPDIR/pdp6-deployment.wjHSvIQp. See inventory
native_deployment for all staged/installed file hashes.
