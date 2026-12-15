# P10PERF KS10 DSKFA

Historical research and qualification from 2026-12-02. Model fingerprints, measurements and limits are retained. The current backend is described in P10PERF-KS10-RTL-BATCH.MD; no physical calibration or new qualification is claimed here.

<a id="reference-profile"></a>

## KS10 DSKFA class observation, p10perf v8

### Scope and usage

The optional kn10-ks-perf-v1 executable is a KS10 KLH10 batch
core with a bounded post-dispatch observer. It is separate from
the production kn10-ks-batch-v1 and kn10-ks-its-batch-v1 executables.
Build and install it with daimos-tools/build-kn10-ks-perf-v1.sh.
The script copies the upstream sources and batch adapter into
a unique private build tree, patches only the copy, and installs
the versioned executable. It uses the current batch adapter
(including the existing counted-step changes).

    export TMPDIR=${TMPDIR:-$HOME/tmp}
    P10PERF_KS_V1=1 \\
      P10RUN_NATIVE_RUNNER="$PDP10_PREFIX/bin/kn10-ks-perf-v1" \\
      p10run --machine ks10 --emulator klh10 --mode deposit \\
        --workdir "$TMPDIR/ks10-perf-v1" --expect got=11 probe.s
    p10perf report "$TMPDIR/ks10-perf-v1/guest.report.txt"

The analyzer p10perf-v8.py recognizes the P10PERF_KS_V1
profile in a successful KS10 KLH10 batch report. It looks up
reference values in the installed ks10-v1.tsv and records
the reference table SHA256 separately from the source-derived
model identifier. No timing constants are duplicated in C.

### Evidence and interpretation

DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC:
https://www.techtravels.org/KS10FPGA/DSKFA.pdf

The 123 diagnostic cases are preserved in ks10-v1.tsv.
An additional public original hardware report identifies
microcode version 117 and CPU number 4097:
https://groups.google.com/g/pidp-10/c/fzHxB-N54rI

The original diagnostic source, exact loop subtraction and
cache/memory configuration have not been recovered. Therefore
a match means an explicit diagnostic class reference, not
proven equality of physical measurement conditions. The
reference-cost subtotal must not be interpreted as total
elapsed time, a lower bound, or a calibrated speed estimate.
The compare command rejects these profiles even when all
instructions have a class match. Case 55's source-column
disagreement is not resolved or priced.

The 32 supported case identifiers are:
5--19, 21, 24--26, 38--40, 64--65, 95--96, 99, 102,
117--120. This covers selected direct unindexed instruction
forms, not all opcodes in each broad family. The memory vs AC
classification uses architectural effective address; it does
not infer cache hits. The observer has 124 case counters and
512 unmatched opcode counters, each uint64_t (5088 bytes plus
small fixed state). The profiling switch is off by default.

Record only completed outer dispatches. Terminal JRST 4 is
excluded; recorded count plus one must equal the batch step
count. Indexed, indirect, unsupported arithmetic and other
unmatched instructions are counted, but not assigned costs.
Actual PI/trap dispatch, interrupted instructions, XCT,
paging, user-mode execution, UUOs and I/O invalidate the
profile. The backend does not change CPU semantics or access
guest memory again to observe operands.

### Verification

The registered tools/test-p10perf-ks10-v1.py suite passes
against both a private staged build and the shared installation.
It exercises all 32 case mappings, checks guest values, tests
repeatability and disabled profiling, rejects XCT profiles and
malformed records, and verifies that timing comparison is
refused. The direct five-instruction fixture has 8660 ns
reference-cost subtotal; the indexed MOVE/IMULI fixture has
two matched and two unmatched instructions, with 3500 ns
reference subtotal. The reference CLI suite passes. Script
ownership audit reports zero issues.

Twenty-four archived reports, four each of PDP-6 V1/V2/V3,
KA10 V1/V2 and KI10 V1, retain identical JSON under v7/v8.
No new physical hardware accuracy or host overhead measurement
has been performed.

Build evidence: HOME/tmp/p10run-kn10-ks-perf-v1.xUw1uH.
Private installation: HOME/tmp/p10perf-ks10-v1-stage.Jahgp9ju.
Previous analyzer backup: HOME/tmp/p10perf-v8-install.RtISno4V.

Installed SHA256:
kn10-ks-perf-v1
5d4dcbe6b7ca59ad648c822d56107211d95142864832c29e5667d80bd094ac90
p10perf
df1cc432490844718c1a59ae52066cd3ac452a658caa4162464c24fbb6f1e894

Next: recover exact DSKFA test instructions/operands and timing
methodology, use microcode V117 timing to model real instruction
paths and memory/cache effects, and establish calibration
before enabling performance comparison.

<a id="dskfa-loops"></a>

## KS10 DSKFAA0 loop reconstruction and native T-clock verification

### Corrected source extraction

The original DSKFAA0 source listing (April 1978) lines 626 and
731--733 establish the polarity of CSHFLG: zero permits cache use,
so SKIPN does not skip the CACHE+512 setting. A nonzero flag
inhibits cache and skips that setting, leaving CACHE+2000.
Lines 5452--5457 explicitly place code and operands together
at a page boundary for cache-resident timing.

The earlier p10perf-source-v1 DSKFA extraction reversed the
two labels. The new installed p10perf-source-v2 emits
p10perf-dskfaa0-v2 with corrected groups_per_loop values.
All other extracted values and the microcode extraction
interface are unchanged. The loop calculator requires v2
and rejects old files. Existing v1 is retained for reproduction
of previously archived experiments only.

### Original diagnostic construction and calculation

Installed p10perf-dskfa-v1 reproduces SETRUN, ITRCLK and CALC:

    p10perf-source-v2 dskfa dskfa.seq > dskfa-fixtures-v2.json
    p10perf-dskfa-v1 dskfa-fixtures-v2.json loop 031155 --layout cache_allowed
    p10perf-dskfa-v1 dskfa-fixtures-v2.json calculate measurements-v1.json

SETRUN starts at 035104, copies complete groups until reaching
or exceeding the configured limit, relocates Y=1 to the next
word's address, then appends AOJA AC10,035104.
The 512-word footprint ends at 036000, giving 444 code words;
the 2000-word footprint ends at 040720, giving 1932 words.
Whole groups may cross the nominal end by up to two words.

ITRCLK computes iterations as completed loops times the number
of groups per loop plus the integer quotient of interrupted
PC minus CODE divided by group width. Raw time is
1000000000 divided by iterations, truncated to an integer.
CALC adds or subtracts raw referenced values, including self
references, divides by the specified positive integer and
clamps negative results to zero. Missing values are explicitly
unpriced. Raw halfword range and extraction identity are
validated. The external measurement format is a JSON object
containing extraction_sha256, layout, and either raw_ns
(address-to-ns map) or timer_observations (address-to-object
map with loops and six-digit octal pc). The result remains
uncalibrated.

### Verified RTL loop experiments

The registered testkit test test-p10perf-dskfa-rtl-v1.py
executes full loop bodies, not just finite instruction fragments.
It compares the entire fetched stream against two copies of
the constructed loop, verifies the closing AOJA incremented
AC10 once and validates the complete microinstruction trace.
The measured interval between the two closing AOJA fetches
includes one branch and one entire repeated body. This is
not the original one-second timer-interrupt measurement.
The FPGA cache remains disabled in BOTH loop layouts.
The label refers only to the original diagnostic's footprint.

The unmodified upstream historical-speed experiment passed
17 runs: two hidden baselines and 13 printed cases in the
512-word footprint, plus cases 5 and 19 in the 2000-word
footprint. A private native T-clock experiment also passed
11 runs (two hidden baselines and cases 1--9) in the short
footprint. It changes the test harness phase-clock period
from 80 to 150 ns and extends the upstream fractional divider
increment from 32 to 33 bits so equality of input and target
clock rates generates one tick per phase-1 clock. At equality
the original 32-bit increment would overflow to zero.
No upstream checkout or installed CPU emulator is modified.

The two shift baselines execute precisely 15 and 35 DP-only
shift steps per iteration. The unmodified FPGA runs these
at the 80 ns phase period, producing a measured incremental
81 ns instead of the expected 150 ns. At the native T-clock
period, the observed 3000 ns difference over 20 additional
shifts gives exactly 150 ns. This isolates a timing defect,
without fitting a correction constant to the measurement.
All other selected corrected timings are unchanged after
integer rounding. The original DEC manual EK-0KS10-TM-002
section 5.2.2 specifies fast shifts at the full T-clock rate.

| DSKFA case | Operation | 80 ns FPGA phase | Native T clock | Hardware |
| ---: | --- | ---: | ---: | ---: |
| 1 | Clock cycle from LSH difference | 81 | 150 | 151 |
| 2 | Indexing increment | 300 | 300 | 303 |
| 3 | Indirect increment | 900 | 900 | 910 |
| 4 | Indexed indirect increment | 900 | 900 | 910 |
| 5 | MOVEI | 2105 | 2105 | 1220 |
| 6 | MOVSI | 2255 | 2255 | 1520 |
| 7 | MOVE AC | 2405 | 2405 | 1520 |
| 8 | MOVE memory | 2855 | 2855 | 1520 |
| 9 | MOVEM | 2705 | 2705 | 2280 |

Times are integer nanoseconds after applying the original CALC
rules. The FPGA sample conversion uses the nominal 150 ns
T-clock period, not the measured hardware 151 ns. Absolute
instruction times are still substantially wrong. Do not treat
these as calibrated KS10 costs or enable performance compare.

### Remaining KS10 work

DEC EK-0KS10-TM-002, sections 4.10, 5.2.2, 5.6.1--5.6.4:
https://bitsavers.org/pdf/dec/pdp10/KS10/EK-OKS10-TM-002_tech_Sep79.pdf

The original has a 512-word virtual-address direct-mapped cache,
with page/context tags, valid bits, cacheable mapping checks,
paging enable, and microcode cache inhibition. A physical
reference cannot leave a valid cache entry. A valid hit follows
the AC-read path rather than waiting on MOS memory. Writes
update memory and cache. Main memory cycle time is 900 ns.
The current RTL has no historical cache. The testbench provides
immediate external acknowledgement; its artificial read stretch
is not the complete historical memory schedule. Source text
was checked; PDF screenshot retrieval failed.

Next: implement and independently validate the virtual cache
directory and hit/miss paths, reconstruct the full DSKFA
runtime/paging setup and memory-cycle timing, reproduce the
one-second timer measurement, and validate all 123 cases.
The original hardware report's exact switches/memory configuration
and DFMP discrepancy remain unresolved. The user requires
KS10 completion before KA10, then KI10, and only then KL10.
No further KL10 development in this stage.

### Evidence and verification

All 250 loop layouts and correction arithmetic pass. The
source-v2 synthetic and original-listing tests pass, including
all 123 reference labels. Both installed extraction and
calculation tools pass. Full-loop trace validation passes for
17 default and 11 native-T-clock runs. Testkit ownership
audit: zero issues.

Local evidence (licensed originals and traces not committed):
HOME/tmp/p10perf-microcode-v1.vyx6sxly/dskfa-fixtures-v2.json
HOME/tmp/p10perf-dskfa-evidence-v2.sVrYJdft/summary-v1.json
HOME/tmp/p10perf-dskfa-native-t-v1.7ILOgrXT/summary-v1.json

Installed SHA256:
p10perf-source-v2 db873890872293a97624aa46aea6c52affd954d8e774fe9bb465b17c8f23ca2c
p10perf-dskfa-v1 d9c25d01171e86d39c6e3c42d914789c75caf0467a59cc7136e58fb9fddcda9c

The installed p10perf-v10 analyzer and all guest emulator
executables are unchanged. No physical timing calibration,
full diagnostic execution or compiler matrix was completed.

<a id="dskfa-long-layout"></a>

## KS10 DSKFA original cache-inhibited long loop layout

### Original source and fixture

DSKFAA0 listing, START lines 731--734 selects CODSIZ
as CACHE+decimal 2000 if CSHFLG is nonzero, otherwise
CACHE+decimal 512. SETRUN lines 769--783 copies whole
instruction groups until T reaches CODSIZ, then appends
AOJA CC,CODE. CACHE is 035000, CODE is 035104. The
short closing AOJA is at 036000; long closing AOJA is
at 040720 for the tested single-word groups.

The registered test-p10perf-dskfa-rtl-paged-v9.py adds
--layout cache_inhibited, disables cache in that mode
and maps the additional executive pages 037 and 040
using EPT locations 617 and 620. The underlying core
remains private preparation v10. The short cache-off
control remains available with --cache-off-control;
that is intentionally a different experiment from the
original long footprint. Longer watchdog limits permit
longer finite loops; no clock or timing parameter changes.

### Verified results

All seven original long-layout finite-loop experiments
pass instruction-stream validation, AOJA count, complete
microsequencer replay, refresh checks and write-strobe audit.
Each uses 1932 groups per traversal rather than 444.

| Case | Short cache-off ns | Long cache-off ns |
| ---: | ---: | ---: |
| 5 MOVEI | 1878 | 1876 |
| 8 MOVE | 3006 | 3001 |
| 9 MOVEM | 3221 | 3215 |
| 40 ADDM | 5993 | 5986 |
| 52 DMOVEM | 4507 | 4500 |

The long hidden raw LSH and MOVEI baselines give
4201 and 1876 ns respectively. All selected printed
results differ by less than 0.2 percent from the
same-core short-footprint cache-disabled controls.
This is not a cache-disabled physical KS10 reference
comparison. The two finite-loop sizes have different
branch overhead and refresh phases.

The seven complete traces contain 15477 writes with
zero premature acknowledgements and 3177 refresh
completions across their measured intervals. There
are no cache hits. The ownership audit covers 632
scripts with zero issues.

Reproduce:
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v9.py \
        --rtl V10_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json \
        --layout cache_inhibited --cases 5,8,9,40,52

Evidence:
HOME/tmp/p10perf-dskfa-long-v10.trFDqDSe
Short controls:
HOME/tmp/p10perf-dskfa-refresh-v1.iXXRNxso

This stage verifies selected original long loops,
not all 123 long-layout cases or original timer-driven
execution. The production emulator and timing table
are unchanged. KS10 calibration remains open.

<a id="dskfa-paged"></a>

## KS10 split MOS write port and initial cache-enabled DSKFA

### Split write port

The private preparation tool p10perf-ks10-rtl-prepare-v5.py
extends v4, using the versioned transfer, memory and CPU
memory v3 modules and p10perf-ks10-mos-port-v2.sv.
Write requests can reserve the memory controller before data
is ready. The backing store sees the write only after the
command has been granted and the microcode reaches its write
data phase. ACK and cache fill are qualified by data readiness.
The CPU still waits for the backing-store ACK at consumption;
the original split command/data signal timing is not completely
reproduced. The minimum nominal command occupancy is six
T clocks, seven for a corrected read; write recovery after
data is an explicit parameter, currently six ticks, not
a measured historical constant. ECC remains disabled in
the integrated CPU. Cancellation suppresses the response
and preserves the remaining minimum occupancy.

The standalone port-v2 test passes 64 checks, including late
write data after eight clocks, backing ACK delay, early data,
aborts and recovery. All four prior paged CPU fixtures pass
unchanged. MOVE total clocks are 2639 cache-off / 2633 cache-on;
ADDM 2628 / 2622. Both save six clocks. The actual selected
DSKFA write traces do not yet demonstrate a grant before
the write data becomes ready; that separation is verified
in the standalone port, not proven on these guest paths.

### Original finite loops with real paging

test-p10perf-dskfa-rtl-paged-v1.py runs the v5 core at the
nominal 150 ns T clock, with actual WREBR 20000 enabling
KI-style executive paging. The original operands and code
are loaded at their original addresses; EPT word 600 maps
page zero, word 616 maps virtual page 035 to physical 035,
and word 617 maps page 036 to physical 036. The setup
initializes AC3 and the loop counter then jumps to CODE.
Both hidden timing baselines and selected original SETRUN
bodies execute twice; the measured interval is between the
two closing AOJA instruction loads. The fetched instruction
stream, loop counter, and complete microsequencer trace
are validated. No complete DSKFA timer or original executive
initialization is claimed.

The short layout uses 444 repeated instruction words and
the closing AOJA at 036000. All timings below use this
layout. Cache-off runs are controlled comparisons using the
same footprint, not the original 2000-word inhibited layout.

| Case | Operation | Cache on ns | Reference ns | Cache off control ns |
| ---: | --- | ---: | ---: | ---: |
| 1 | Clock period | 150 | 151 | -- |
| 2 | Index overhead | 300 | 303 | -- |
| 3 | Indirect overhead | 900 | 910 | -- |
| 4 | Indexed indirect overhead | 900 | 910 | -- |
| 5 | MOVEI | 1206 | 1220 | 1806 |
| 6 | MOVSI | 1505 | 1520 | -- |
| 7 | MOVE AC | 1506 | 1520 | 2106 |
| 8 | MOVE memory | 1506 | 1520 | 3006 |
| 9 | MOVEM | 2257 | 2280 | 3606 |

The values are integer nanoseconds after original CALC
corrections, with no fitted offsets. All nine differ by
less than 1.2 percent from the reference. The nominal 150 ns
simulation T clock versus the measured 151 ns clock explains
much, but not necessarily all, of the differences. No general
hardware calibration is implied. Case 8 records 888 cache
hits per measured loop (instruction and operand), while
case 5 records 444; the cache-off controls have zero hits.
Case 9 records 443 hits, and external write completions.
Counts of grants and ACKs within the interval need not be
identical because the endpoints may intersect an outstanding
transaction.

### Verification and reproduction

Port-v2 64 checks; four full paged CPU runs; 19 finite-loop
runs (including repeated baselines and six cache-off runs)
pass. The two hidden baselines agree between the two runs.
Ownership audit: 616 scripts, zero issues.

Local evidence:
HOME/tmp/p10perf-ks10-split-write-v1.oYrX5RJs/rtl
HOME/tmp/p10perf-ks10-split-write-evidence-v1
HOME/tmp/p10perf-dskfa-paged-v1.lq8fLMIu/summary-v1.json
HOME/tmp/p10perf-dskfa-paged-v2.YLRVucWK/summary-v1.json

Example:
    python3 p10perf-ks10-rtl-prepare-v5.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v1.py \
        --rtl NEW_RTL --extraction dskfa-fixtures-v2.json

Remaining: expand original diagnostic cases with correct
operand/AC setup and control flow, reproduce the longer
cache-inhibited layout and original timer, verify refresh,
write recovery, page faults and interrupts, and calibrate
all 123 printed cases. Nine of 123 have been compared in
this private nominal model; no installed p10perf calibrated
comparison mode is enabled. KA10, KI10, KL10 remain deferred
in that order.

<a id="dskfa-expanded"></a>

## KS10 DSKFA expanded finite-loop measurements

### Scope and reproducibility

The private V130R1 CPU prepared by
p10perf-ks10-rtl-prepare-v5.py is unchanged. The new results
extend the finite-loop experiments, not the original
one-second timer measurement. The nominal T clock remains
150 ns. No per-instruction fitted timing offsets are used.

P10PERF-KS10-DSKFA-RESULTS-EXPANDED-MIXED.TSV records all 123
reference rows, 114 simulated results and nine pending
rows. The stage column identifies the fixture revisions.
The merged evidence is not a single uniform full diagnostic
run. The first nine results and early arithmetic sweep used
a simplified initial AC0; later runs reproduce TIMEX AC0
and the arithmetic-overflow trap instruction. Do not mark
the aggregate as calibrated.

### Arithmetic and control flow

Original DSKFAA0 listing TIMEX lines 806--807 initialize
AC0 with JSP LOCUUO (265000035054) and store it at 41.
The DSQDA diagnostic subroutine listing, $SMI lines
2332--2333 and $MEPAG lines 2501--2502, initializes
executive trap instruction 421 to JFCL (255000000000).
The v2 paged fixture includes both initializations and
retains trap handling. It removes only the specifically
observed JFCL at 421 from the expected loop instruction
stream, not its execution time. Case 40 ADDM with the
simplified initialization gave 2407 ns instead of 4150 ns.
Restoring the original operand and trap instruction gives
4108 ns, including 157 actual overflow traps in 444 groups.
The original AC0 initialization without the trap instruction
was observed to fail; that failing run is not included.

The v2 fixture also raises the elapsed watchdog from 20 ms
to 100 ms and the microinstruction watchdog to 500000:
two double-precision multiply loops require more than
20 ms even at the reference rate. DFMP and DFDV pass,
at 63007 and 52507 ns respectively. DFMP reference text
is 63350 ns, while its printed comparison column says
65350 ns; both are retained, and the error uses the
printed diagnostic text.

The v3 paged fixture checks explicitly expected taken
skip, indirect JRSTF and JSR streams, omitting only the
original literal relocation/return-storage words from
the expected executed sequence. It saves a checkpoint
after each validated loop. All 42 selected runs pass
(40 printed cases including the MOVE baseline, two hidden
baselines). The v4 fixture additionally checks nested
XCT JFCL and both one-word BLT variants. All eleven
selected runs pass, including the two hidden baselines.

### Source extraction correction

The original DSKFA listing uses a separate two-digit
P,S,I,X,Y byte-pointer format for literals 035014--035017
and 035020--035025. The earlier decoder incorrectly
treated the two leading six-bit fields as opcode/AC.
For example, listing 26 07 0 00 035051 must be assembled
as 260700035051, not 026340035051. All ten corrected
words were independently checked. No other operand,
instruction group, correction or layout changes.

Installed p10perf-source-v3 emits p10perf-dskfaa0-v3.
Installed p10perf-dskfa-v2 requires this schema, rejecting
old extraction files. The original source SHA256 remains
unchanged. Regenerate:

    p10perf-source-v3 dskfa dskfa.seq > dskfa-fixtures-v3.json
    p10perf-dskfa-v2 dskfa-fixtures-v3.json loop 033026 --layout cache_allowed

The v4 paged fixture uses the new calculator and extraction:

    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v4.py \
        --rtl NEW_RTL --extraction dskfa-fixtures-v3.json \
        --cases 8,9,73,74,75,76,77,78,79,80,81,82,83,84,85,86,87,88,89,90,91,92,93,94

The corrected-byte run passes all 26 loops (24 printed
cases including MOVE/MOVEM, two hidden baselines).
All five seven-bit LDB positions give 4654 ns versus
4700 ns; all five DPB positions 5707 versus 5760 ns.
The six-bit cases still differ by approximately 3--5
percent. Do not use any earlier incorrect-pointer
results for cases 74--77,79--94. The aggregate uses the
corrected extraction for every case 73--94.

### Current coverage and limitations

Of the 114 measured printed cases, 97 are within 1.5
percent of the original reference, and 113 within 5
percent. The 17 exceptions to the 1.5-percent bound:
DMOVEM (case 52, +11.629 percent), single-word LSH
(cases 64--65), six-bit ILDB/IDPB (71--72), and six-bit
LDB/DPB (83--94). DMOVEM gives 3907 ns versus 3500 ns.
The actual trace has two writes eight T clocks apart.
The provisional six-clock post-write recovery and
command/data boundary are suspected contributors;
no recovery parameter is fitted to this result.

The original 1978 technical manual EK-0KS10-TM-001,
sections 5.2.6 and 5.6.1.3, separates write command,
data strobe and subsequent memory busy release. It does
not give a verified integer write-recovery constant in
the accessible text. The timing diagram screenshots
could not be retrieved. The exact write recovery remains
unverified, as does refresh, arbitration and full timer
initialization.

Pending printed cases:
35 MUUO, 36 LUUO, 57--61 internal PI/pager operations,
62 WRIO and 63 RDIO (RH11 address). The user/monitor
trap context and actual internal/external I/O timing
must be reproduced. Full original DSKFA initialization,
cache-inhibited long layout, one-second measurement,
consistent v4 reexecution, and broader fault/interrupt
validation remain open. No KA10, KI10 or KL10 model
development in this stage.

### Evidence

Local HOME/tmp evidence directories, all uncalibrated:
A: p10perf-dskfa-paged-v1.lq8fLMIu and
   p10perf-dskfa-paged-v2.YLRVucWK
B: p10perf-dskfa-arithmetic-v1.zAnlo45y
   (validated and renamed completed traces before DFMP
   watchdog abort; rejected incomplete DFMP not included)
C: p10perf-dskfa-double-v2.jSMpsQKn
D: p10perf-dskfa-trap-v1.02Tdk1EQ
E: p10perf-dskfa-byte-shift-v1.KrRFBxf7
   (only cases 64--72 used; incorrect pointer cases excluded)
F: p10perf-dskfa-control-v1.MqZILvK5
G: p10perf-dskfa-corrected-byte-v1.jojjj53U
H: p10perf-dskfa-xct-blt-v1.ezxHIjwb

Corrected extraction SHA256:
c01e2ee5014db91b6af53151d50af62ff25f1492bea04b6df5001ff59cadf29a

Installed tools SHA256:
p10perf-source-v3:
6ab4ef8d8b85a456c06aef08f1adac47f229640b2fd04f99a50e9b43873e6dbd
p10perf-dskfa-v2:
c93934ac78e26f7cb3a0ffd68269ada792d439669503e90fec2578513708505b

Source and calculation tests pass on the installed tools,
including 250 loop layouts and original listing checks.
Script ownership audit: 621 scripts, zero issues.
The production analyzer and emulators are unchanged.

<a id="dskfa-complete-coverage"></a>

## KS10 DSKFA complete finite-loop coverage

### Scope

All 123 printed DSKFAA0 reference cases now have validated
finite-loop observations, using the private V130R1 CPU
prepared by p10perf-ks10-rtl-prepare-v5.py. No CPU timing
constant was changed in this stage. The nominal T clock
is 150 ns. These are not measurements of the original
one-second timer-driven diagnostic and are not calibrated.
The aggregate combines several fixture revisions.

P10PERF-KS10-DSKFA-RESULTS-COMPLETE-MIXED.TSV supersedes
the incomplete V1 table for coverage reporting. The older
114 measured rows are unchanged. The nine formerly pending
rows now contain observations with separate provenance.

### Internal I/O, UUO and pager cases

| Case | Operation | Nominal ns | Reference ns |
| ---: | --- | ---: | ---: |
| 35 | MUUO | 14101 | 15340 |
| 36 | LUUO | 2837 | 4070 |
| 57 | CONO PI | 7206 | 7280 |
| 58 | CONI PI | 2856 | 2880 |
| 59 | CONO PAG | 107303 | 109130 |
| 60 | DATAO PAG load UBR | 107903 | 109940 |
| 61 | DATAO PAG load AC block | 3910 | 3650 |
| 62 | WRIO | 9456 | 14250 |
| 63 | RDIO | 9756 | 15460 |

All cases pass the original generated instruction stream,
AOJA counter and dynamic microsequencer checks. Cases 57
and 58 were saved after validation in the v4 run, which
subsequently rejected case 59 because it incorrectly
required a cache hit on every cache-enabled test.

The v5 fixture reproduces original DSKFA START lines
735--737, placing MONUUO (035053) in vectors 430 and
431. It explicitly validates each MUUO return instruction
JRSTF @425, and each LUUO JSP LOCUUO / JRSTF @0 sequence.
The original CALC corrections are applied to the measured
raw times, not fitted offsets. Case 35 raw 18314 ns minus
4213 ns gives 14101 ns; case 36 raw 8856 ns minus
4213 and 1806 ns gives 2837 ns. The architectural paths
execute, but the discrepancies require investigation.

The v6 fixture records actual cache-sweep microinstructions.
Cases 59 and 60 each record 114108 sweep events in 444
iterations and cover all 256 paired cache offsets. They
have zero cache hits. The other cases retain the original
cache-hit assertion. All five v6 runs pass, including the
two hidden baselines.

### External I/O experiment

The v7 fixture builds the upstream UBA, RH11 and required
EDGETRIG module alongside the private CPU, using original
KS10FPGA RTL from commit
38fed42bc5022ee71c938351676807a2800fe7d2.
It routes only UBA1 RHCS1 address 776700 to the peripheral.
The remaining peripheral slots are inactive; an idle
Massbus endpoint supplies ready/present status and immediate
register acknowledgement. No drive media, DMA, or actual
drive register timing is modeled. The UBA/RH11 runs on
the nominal native T clock, not a separately calibrated
historical bus clock. Unsupported external accesses and
unexpected DMA are rejected.

Both WRIO and RDIO tests pass. Each records 888 acknowledged
RH11 device transactions across two traversals, with 444
in the measured interval. The write data is zero on every
WRIO. All device addresses and directions match the original
operand. The added final assertions were verified against
the saved successful traces; the full core was not rebuilt
after adding those postprocessing assertions.

These observations characterize the upstream UBA/RH11 and
idle endpoint in this test configuration, not historical
Unibus or physical drive latency. The large deviations do
not justify assigning a fitted bus-delay constant.

### Accuracy summary

123 measured; 99 within 1.5 percent, 101 within 2 percent,
117 within 5 percent. Six exceed 5 percent:

| Case | Operation | Error percent |
| ---: | --- | ---: |
| 35 | MUUO | -8.077 |
| 36 | LUUO | -30.295 |
| 52 | DMOVEM | +11.629 |
| 61 | DATAO PAG load AC block | +7.123 |
| 62 | WRIO | -33.642 |
| 63 | RDIO | -36.895 |

Remaining smaller deviations include six-bit byte operations
and the pager sweep cases. The earlier DFMP reference
discrepancy is preserved.

### Evidence and remaining work

Local HOME/tmp evidence:
I: p10perf-dskfa-internal-io-v1.LGM8p7ev
J: p10perf-dskfa-uuo-v1.SbX5nMVO
K: p10perf-dskfa-pager-v1.sp3Vs6AZ
L: p10perf-dskfa-rh11-v1.TpdhZqPL

Registered testkit paged-v5, v6 and v7. Script ownership
audit: 624 scripts, zero issues. The original source
extraction remains v3; installed production emulators
and p10perf are unchanged.

Priorities: investigate actual write-command, data-strobe
and recovery timing (DMOVEM, UUO), differences between V117
and V130 microcode, AC-block change timing, historical
Unibus and Massbus register access latency. Then execute
one uniform fixture revision across all 123 cases, verify
the original 2000-word cache-inhibited layout and actual
timer/interrupt measurement. Refresh, protection faults,
interrupt and DMA integration remain open.

Functional coverage is complete for these finite-loop
fixtures, not for the entire KS10. KS10 calibration is
not finished; KA10, KI10, KL10 remain deferred in order.

<a id="dskfa-uniform-v10"></a>

## KS10 DSKFA uniform refresh-enabled finite-loop regression

### Verified scope

All 125 runs (123 printed cases plus two hidden baselines)
pass the same v8 fixture against private CPU preparation
v10. This uses the corrected v3 operand extraction, original
TIMEX AC0, arithmetic-overflow instruction at 421, original
UUO vectors, 512-word short footprint, cache enabled,
nominal 150 ns T clocks, integrated MOS refresh and ordinary
I/O timing candidate. Both loop traversals, closing AOJA,
nested instructions, complete microsequencer replay and
external RH11 transactions are checked. The CPU and fixture
do not change between cases. There are no failed cases.

P10PERF-KS10-DSKFA-RESULTS-UNIFORM-REFRESH.TSV supersedes
the mixed-revision V2 comparison for nominal finite-loop
timings. The new report utility p10perf-dskfa-report-v1.py
recomputes raw ns from clock and group counts and CALC
from the extraction, validates schema and full coverage,
and includes hashes of the extraction, reference and
summary. It rejects a checkpoint unless explicitly given
--checkpoint. The testkit verifies a real checkpoint and
a synthetic full report, rejecting eleven corrupt inputs.
The report checker is not a second execution of the CPU;
full trace replay is performed by the original fixture.

### Result summary

123 measured; 99 within 1.5 percent, 103 within 2 percent,
118 within 5 percent. Five cases exceed 5 percent:

| Case | Operation | v10 ns | DEC ns | Error percent |
| ---: | --- | ---: | ---: | ---: |
| 35 | MUUO | 14208 | 15340 | -7.379 |
| 36 | LUUO | 2850 | 4070 | -29.975 |
| 61 | DATAO PAG AC block | 3910 | 3650 | +7.123 |
| 62 | WRIO | 10206 | 14250 | -28.379 |
| 63 | RDIO | 10806 | 15460 | -30.103 |

DMOVEM is 3535 ns against 3500 ns (+1.000 percent).
The six-bit byte and shift residuals remain; SETZM and
SETOM are each 2004 ns versus 1970 ns (+1.726 percent).
CONO PAG and DATAO PAG load UBR are now 107359 and
108053 ns versus 109130 and 109940 ns respectively.
DFMP reference text and comparison-column discrepancy
is preserved. The reference does not identify physical
cache/memory configuration.

Measured intervals contain 25445 refresh completions,
43842 control enables during refresh, 4358 cache hits
during refresh and 5250 active refresh clocks overlapping
an external request. The latter is not a count of CPU
stall clocks. ADDM still observes 157 arithmetic traps.

### Reproduction

    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v8.py \
        --rtl V10_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json \
        --cases "$(seq -s, 1 123)" --evidence NEW_EVIDENCE
    python3 ../daimos-tools/p10perf-dskfa-report-v1.py \
        dskfa-fixtures-v3.json \
        ../daimos-tools/p10perf-reference-v1/ks10-v1.tsv \
        NEW_EVIDENCE/summary-v1.json

Evidence:
HOME/tmp/p10perf-dskfa-uniform-v10.K0nLKtDx
Private CPU:
HOME/tmp/p10perf-ks10-refresh-cpu-v1.vFZNWvXO/rtl

The uniform result is not calibration of physical KS10
hardware, and not execution of the original one-second
timer-driven diagnostic. Selected cache-inhibited long
loops passed separately (see LONG-LAYOUT document).
Historical peripheral latency, UUO discrepancies,
protection/interrupt behavior, precise late-write and
refresh arbitration, DMA and original timer calibration
remain open. Production p10perf and emulators are unchanged.
KS10 remains active, KA10, KI10, KL10 deferred in order.

<a id="outlier-analysis"></a>

## KS10 timing outlier analysis and ordinary I/O clock candidate

### Source-backed clock behavior

DEC EK-0KS10-TM-002 (September 1979), section 5.2.2:
https://bitsavers.org/pdf/dec/pdp10/KS10/EK-OKS10-TM-002_tech_Sep79.pdf

Normal processor cycles use the encoded T duration (300
through 750 ns at the nominal 150 ns T clock). Memory
delays can extend this duration; fast shifts use independent
data-path enables. The manual does not establish a general
I/O exemption from normal T timing.

The upstream FPGA intentionally inhibits timing stretch
while VMA holds an I/O address, to avoid repeated peripheral
operations, especially WRU and vector transactions. The
private v6 preparation restricts this exemption to controller
zero, WRU and vector transactions. This is a bounded
experimental candidate, not an accepted general replacement
for the upstream handshake logic. Console and interrupt
paths have not been retested with stretching.

Reproduction:

    python3 p10perf-ks10-rtl-prepare-v6.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v7.py \
        --rtl NEW_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json --cases 62,63

The generated CPU source is byte-identical to the successful
private experiment. The ROMs and memory recovery parameters
are unchanged. Both hidden baselines remain unchanged.

| Case | Previous ns | v6 candidate ns | DEC ns |
| ---: | ---: | ---: | ---: |
| 62 WRIO | 9456 | 10206 | 14250 |
| 63 RDIO | 9756 | 10806 | 15460 |

All four loops pass the v7 architectural stream, AOJA,
microsequencer and external transaction assertions.
The measured interval includes 444 acknowledged RH11
operations per case; two traversals have 888. WRIO
uses 30212 T clocks instead of 27992; RDIO 31988
instead of 28880. There are no added fitted delays.
Both traces execute the same number of microinstructions
as before (13770 and 14658, respectively). In the
preliminary trace comparison, 2220 WRIO and 3108 RDIO
ordinary non-shift microinstructions had intervals shorter
than their encoded T minimum. The candidate has zero such
short intervals. The remaining I/O timing differences
are substantial, and the idle Massbus endpoint and FPGA
UBA still do not reproduce the original bus timing.

### V117 versus actual V130R1 control words

The new p10perf-ks10-trace-compare-v1.py reads the verified
V117 extraction and actual 4K FPGA ROMs, replays a complete
trace using p10perf-ks10-seq-v2 and aggregates executed
control words over the interval between closing AOJAs.
It compares the lower 96 bits of each 108-bit microword
(excluding only the 12-bit successor address). It reports
all possible V117 payload matches, not a guessed relocation.
The same encoded payload does not prove equivalent dispatch
or control flow. It also reports observed and encoded
interval sums and short non-shift intervals. Space usage
is bounded by the control store, not trace length.

The final comparator requires native T-clock samples and
validates each AOJA marker against its actual CR/EX/IR-load
edge and opcode. It accounts for every clock between the
two boundaries, including the final AOJA edge and excluding
the initial edge. The registered comparison test passes for
the actual before/after WRIO traces and rejects a corrupted
marker. Preliminary comparisons of all six outliers and
both revised I/O traces also passed full ROM replay.

The following source-backed observations result from those
preliminary comparisons and the original listings:

- LUUO and DMOVEM: every observed payload exists in V117.
  No microcode replacement or fitted timing correction is
  justified on this evidence alone.
- Case 61 AC-block load: V130R1 adds a mask at 3567, clearing
  unrelated bits in AR left half. V117 2333 goes directly to
  3513. This adds two nominal T clocks, or 300 ns, to the
  path, explaining the bulk of the 260 ns measured excess.
  Retain the newer operation; do not remove a functional
  mask to emulate an older benchmark timing.
- MUUO: V130R1 GETPCW includes changed payloads at 3603,
  3604 and 2401. The changed process-context word packing
  and UBR representation require a separate historical
  comparison. A payload match elsewhere is not evidence
  of identical semantics.
- WRIO and RDIO: all observed control payloads have V117
  matches. The missing historical latency is not explained
  by the changed microcode addresses.

### Remaining hardware timing

DMOVEM trace: consecutive write grants and acknowledgements
are eight T clocks apart, including the six-tick provisional
post-data recovery. LUUO trace: the local-UUO instruction
write reaches main memory and the vector at 41 hits cache.
The original LUUO microcode after address relocation matches
the observed path; the timing discrepancy remains unexplained.

TM-002 sections 5.3.5--5.3.6 and 5.7.4 distinguish bus
command, write data and the subsequent memory busy release.
The alternate manual mirror
https://www.filibeto.org/dec/hardware/EK-0KS10-TM-002.pdf
also provides Figure 5-27 text and signal names, but not a
reliable numerical interpretation of the signal edges.
Screenshot retrieval failed on both mirrors. The six-tick
write recovery remains provisional; it was not changed to
fit DMOVEM. The original bus write delay ends at grant,
while the integrated model still waits for data ACK at
consumption. This and the original request/grant sequence,
refresh and arbitration require further investigation.

### Evidence and status

HOME/tmp/p10perf-ks10-io-clock-v1.Bzkhjaan/rtl
HOME/tmp/p10perf-ks10-io-prepared-v1.sHuGdEx5/rtl
HOME/tmp/p10perf-dskfa-io-clock-v1.NSWiKv5Z
HOME/tmp/p10perf-ks10-trace-comparison-v1.8HE2ZMlD
(the last directory contains preliminary open-interval
comparison summaries; the final comparator uses the
closed-right interval described above).

The prior 123-case V2 comparison table remains unchanged,
because the v6 candidate has not had a uniform rerun and
general I/O regression. Testkit ownership audit: 625
scripts, zero issues. No installed production emulator
or p10perf analyzer change. KS10 calibration remains open;
KA10, KI10 and KL10 remain deferred in order.
