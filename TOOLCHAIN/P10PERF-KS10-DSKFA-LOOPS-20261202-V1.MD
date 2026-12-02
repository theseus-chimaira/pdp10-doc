# KS10 DSKFAA0 loop reconstruction and native T-clock verification

## Corrected source extraction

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

## Original diagnostic construction and calculation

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

## Verified RTL loop experiments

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

## Remaining KS10 work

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

## Evidence and verification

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
