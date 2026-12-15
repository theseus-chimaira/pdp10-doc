# P10PERF KS10 DSKFA

Current diagnostic reconstruction and nominal RTL measurements. The
production timing backend is described in P10PERF-KS10-RTL-BATCH.MD.
These experiments do not establish physical KS10 calibration or execute
the complete original timer-driven diagnostic.

<a id="reference-profile"></a>

## KLH10 diagnostic-class reference

The optional kn10-ks-perf observer is built with
`daimos-tools/build-kn10-ks-perf.sh`. It is separate from the production
KLH10 batch executable. Select the observer explicitly:

    export TMPDIR=${TMPDIR:-$HOME/tmp}
    P10PERF_KS_V1=1 P10RUN_NATIVE_RUNNER="$PDP10_PREFIX/bin/kn10-ks-perf" \
      p10run --machine ks10 --emulator klh10 --mode deposit \
        --workdir "$TMPDIR/ks10-perf" --expect got=11 probe.s
    p10perf report "$TMPDIR/ks10-perf/guest.report.txt"

The 123 diagnostic cases are preserved in
`daimos-tools/p10perf-reference/ks10.tsv`. Original DSKFAA0 report:
https://www.techtravels.org/KS10FPGA/DSKFA.pdf
The public report identifies microcode V117 and CPU 4097:
https://groups.google.com/g/pidp-10/c/fzHxB-N54rI
The physical cache/memory configuration is unknown. A class reference
subtotal is not elapsed time, a lower bound or calibrated speed.
The analyzer refuses timing comparison of these profiles. Case 55's
source-column disagreement remains unresolved.

Supported case identifiers: 5--19, 21, 24--26, 38--40, 64--65,
95--96, 99, 102, 117--120. The observer has 124 case counters and
512 unmatched opcode counters, each uint64_t (5088 bytes plus fixed
state). It records completed outer dispatches; the terminal JRST 4
is excluded, and recorded count plus one must equal the batch step
count. Unsupported forms remain unpriced. PI/trap dispatch, interrupted
instructions, XCT, paging, user mode, UUOs and I/O invalidate the
profile. Observation does not reread guest operands or alter CPU semantics.

<a id="dskfa-loops"></a>

## Original diagnostic and corrected extraction

DSKFAA0 (April 1978), lines 626 and 731--734: CSHFLG=0 permits cache
and selects CACHE+512; nonzero inhibits cache and selects CACHE+2000.
Lines 5452--5457 place code and operands together at a page boundary.
The current extraction also correctly decodes the separate P,S,I,X,Y
byte-pointer fields for all ten literals 035014--035017 and
035020--035025. For example, 26 07 0 00 035051 is 260700035051.
The canonical extractor emits p10perf-dskfaa0-v3; the calculator rejects
older schemas. Do not use results based on the reversed polarity or
incorrect byte-pointer decoding.

### Original diagnostic construction and calculation

p10perf-dskfa reproduces SETRUN, ITRCLK and CALC:

    p10perf-source dskfa dskfa.seq > dskfa-fixtures.json
    p10perf-dskfa dskfa-fixtures.json loop 031155 --layout cache_allowed
    p10perf-dskfa dskfa-fixtures.json calculate measurements.json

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

## Independent unpaged clock regression

`test-p10perf-dskfa-rtl.py` executes both original loop footprints on
the unmodified upstream KS10FPGA CPU (cache disabled). The native-T
option widens the upstream fractional divider increment in a private
copy from 32 to 33 bits so equality of phase and target clock generates
one tick per phase-1 clock instead of zero. It changes the phase period
from 80 to 150 ns. This is a separate regression, not the current
paged MOS/cache model. The complete fetched stream and AOJA count
are checked with microsequencer replay.

    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl.py \
        --rtl UPSTREAM --extraction dskfa-fixtures.json
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl.py \
        --rtl UPSTREAM --extraction dskfa-fixtures.json --native-t-clock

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

## Current paged finite-loop fixture

<a id="dskfa-paged"></a>

The current test uses the canonical MOS/refresh CPU preparation
from clean upstream KS10FPGA commit
38fed42bc5022ee71c938351676807a2800fe7d2. The nominal T clock is 150 ns.
Real WREBR 20000 enables executive identity-mapped paging. EPT word
600 maps page zero, 616 maps page 035, 617 maps page 036 (and 037
for the long layout), and 620 maps page 040 for the long layout.
TIMEX initializes AC3, AC0 and location 41; EPT+421 holds the
original overflow JFCL; MUUO vectors 430 and 431 point to 035053.
Two traversals of each finite loop execute; the measured interval is
between the two closing AOJA fetches. The counter, complete fetched
instruction stream, nested XCT, skip and UUO paths and every observed
microinstruction are validated. Cache sweep tests (cases 59,60) must
visit all 256 paired directory offsets instead of requiring a hit.
Other cache-enabled cases require hits; disabled cases require none.
Refresh must complete within each measured interval, with no MOS
operations admitted during active refresh or overdue refresh.

Cases 62 and 63 use the actual upstream UBA, RH11 and EDGETRIG
RTL; only UBA1 RHCS1 776700 is routed. The idle Massbus endpoint
reports ready/present and immediately acknowledges register access.
Each short loop has 444 measured RH11 operations (888 over two
traversals); all addresses/directions and zero WRIO data are checked.
Unexpected DMA and unsupported accesses are rejected. This is not a
model of disk media, drive register timing or historical bus latency.

Reproduce the full short-footprint regression with system Verilator:

    python3 p10perf-ks10-rtl-prepare.py UPSTREAM PREPARED
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged.py \
        --rtl PREPARED --peripherals UPSTREAM \
        --extraction dskfa-fixtures.json \
        --cases "$(seq -s, 1 123)" --evidence NEW_EVIDENCE
    python3 p10perf-dskfa-report.py dskfa-fixtures.json \
        p10perf-reference/ks10.tsv NEW_EVIDENCE/summary.json

The report recalculates CALC from validated observations, validates
schema and complete coverage, and records the extraction, reference
and summary hashes. Incomplete evidence requires --checkpoint.
The manual report test exercises a real checkpoint and synthetic full
coverage, rejecting eleven corrupt inputs. This is not a second CPU run.

<a id="dskfa-uniform"></a>

## Uniform cache-enabled measurements

All 125 runs (123 printed cases plus two hidden baselines) pass with
one uniform model. The current comparison is
P10PERF-KS10-DSKFA-RESULTS-UNIFORM-REFRESH.TSV. It supersedes the older
mixed-model and mixed-fixture tables.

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

<a id="dskfa-long-layout"></a>

## Cache-inhibited long footprint

The original long footprint is selected by --layout cache_inhibited;
cache is disabled, additional executive code pages are mapped, and
the finite-loop watchdog permits the longer execution. The separate
--cache-off-control mode disables cache on the short footprint; it
is not the original long layout. These modes do not change clock
or memory timing constants.

    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged.py \
        --rtl PREPARED --peripherals UPSTREAM \
        --extraction dskfa-fixtures.json --layout cache_inhibited \
        --cases 5,8,9,40,52 --evidence LONG_EVIDENCE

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

The seven long traces contain 15477 writes with zero premature
acknowledgements and 3177 measured refresh completions. No cache
hits were observed. This does not cover all 123 long-layout cases.

<a id="outlier-analysis"></a>

## Timing limits and source comparison

DEC EK-0KS10-TM-002 (September 1979), section 5.2.2:
https://bitsavers.org/pdf/dec/pdp10/KS10/EK-OKS10-TM-002_tech_Sep79.pdf
Normal cycles use encoded T duration (300--750 ns at nominal 150 ns);
fast shifts use independent datapath enables and memory can extend
cycles. The current ordinary-I/O timing candidate retains controller
zero, WRU and vector exemptions; historical I/O and interrupt timing
are not established. Do not fit peripheral latency to benchmark values.

### V117 versus actual V130R1 control words

p10perf-ks10-trace-compare.py reads the verified
V117 extraction and actual 4K FPGA ROMs, replays a complete
trace using p10perf-ks10-seq and aggregates executed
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
marker.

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

### Remaining work

Exact late-write recovery and refresh arbitration, UUO timing,
peripheral latency, protection/interrupt behavior and DMA remain open.
The nominal model uses provisional write recovery; the manual separates
command, data strobe and subsequent memory busy release but does not
establish a verified integer recovery constant here. Compare actual
command/data timing and V117 versus V130R1 before making changes.
The original one-second TIMEX/ITRCLK MOVEI case passed on the separate
abort-admission model (see P10PERF-KS10-TIMEX.MD). Full all-case timer
coverage, long-layout coverage and calibration remain open. No fitted
corrections. The subsequent scope decision in TIMEX freezes further
KS10 calibration while KA10 and KI10 integration proceeds.

## Current verification

2026-12-15: original extraction is byte-identical to the previous
corrected extraction. All 250 generated layouts and calculation tests
pass. The prepared CPU was regenerated from the pinned upstream tree;
125 short-layout and 7 long-layout observations and CALC results match
historical measurements exactly. Both independent unpaged modes pass
(17 default and 11 native-T runs); their observations and calculated
values also match, after accounting for the older summary's omitted
native_t_clock=false field. The system Icarus V117 mux test passes
64307 vectors and rejects 13 ambiguous V117 DISP/01 combinations.
The current smoke and report regressions pass. Canonical scripts retain
real schema identities; historical campaign source is in Git, not
separate active runners. Evidence for the complete repeat:
HOME/tmp/dskfa-consolidation.Jlusex. No installed guest emulator,
physical calibration or full compiler-matrix acceptance is implied.
