# KS10 timing outlier analysis and ordinary I/O clock candidate

## Source-backed clock behavior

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

## V117 versus actual V130R1 control words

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

## Remaining hardware timing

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

## Evidence and status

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
