# P10PERF KS10 MICROCODE

Historical research and qualification from 2026-12-02. Model fingerprints, measurements and limits are retained. The current backend is described in P10PERF-KS10-RTL-BATCH.MD; no physical calibration or new qualification is claimed here.

<a id="microsequencer"></a>

## KS10 V117 microsequencer validation and RTL execution

### Installed replay utility

daimos-tools/p10perf-ks10-seq-v1.py is installed as
p10perf-ks10-seq-v1. It consumes the original KS10 V117 extraction
from p10perf-source-v1 and newline-delimited JSON observations:

    p10perf-source-v1 microcode --machine ks10 ks117.html > ks117-fields-v1.json
    p10perf-ks10-seq-v1 ks117-fields-v1.json observed-trace-v1.jsonl

The input format uses decimal integers for address, next,
observed opcode and AC, and active dispatch inputs. The skip10,
skip20 and skip40 masks have bit zero for selector 1. Optional
reset and page_fail fields must be Boolean. Dispatch J, AREAD and
A/B field values are derived from the observed opcode and AC.
Externally observed return addresses and other datapath-derived
mux values are still required where selected. Trace continuity
and populated addresses are checked. The tool does not simulate
the return stack or the architectural datapath.

The canonical sorted control-store and dispatch-store SHA256
values identify exactly the recovered V117 image:

Control:
d041f149fcc47e0ebaef445f280aa3f668d1027455911989bf1bee0ee6afdb98
Dispatch:
42cff6c3bf43f6464bde1336d1fd2eedd5622840ee07e312bfa3875f0a28ddac

The 2010 control words contain 14 distinct dispatch encodings and
24 distinct skip encodings. The active-low selectors and raw J
field are taken from the DEC listing and checked against the
original upstream KS10FPGA DISPATCH and SKIP modules.

The special V117 DISP/01 at address 3051 (divide sign return)
selects multiple sources. The evaluator accepts only inputs for
which the FPGA's low datapath selection and an OR of the low
return bits yield the same address. Other inputs are explicitly
rejected. This does not claim that FPGA mux priority reproduces
the original hardware for this case.

The encoded 2+T sum, fast-shift word count, memory-control word
count and call-word count are observations, not elapsed time or
a lower bound on it. No arbitrary memory wait, cache behavior or
fast-shift clock duration is introduced.

### RTL cross-validation

Upstream KS10FPGA commit:
38fed42bc5022ee71c938351676807a2800fe7d2
https://github.com/KS10FPGA/KS10FPGA

The registered test tools/test-p10perf-ks10-seq-v1.py checks
synthetic inputs, source integrity, the constructed ten-step
startup path (20 encoded T ticks), and optionally the original
control store and unmodified RTL modules. The optional RTL test
uses 32 deterministic input vectors per control word, including
all-zero and all-one values. All 64307 accepted vectors match;
13 ambiguous DISP/01 inputs are rejected. The test checks
combinational address selection, not the entire CPU or all
possible combinations of hardware input signals.

Icarus Verilog cannot elaborate the full upstream CPU's
SystemVerilog interface ports. Its mux-only test works.

### Complete CPU functional smoke test

Verilator 5.054 with development headers elaborates and builds
the upstream CPU core and its SystemVerilog bus interface.
The independent testkit fixture
tools/test-p10perf-ks10-rtl-v1.py requires a local upstream
checkout, gawk and Verilator. It generates ROM files in a
versioned temporary directory using the upstream AWK scripts
and upstream V130R1 4K microcode, not the V117 extraction.
No upstream source is modified or included in the repository.

The test supplies 256K words of synthetic memory and only the
console instruction read. Memory acknowledgements are immediate.
The phase clocks must continue cycling during synchronous reset;
the first experimental harness held them fixed during reset and
failed. Correcting the harness resolves that failure without
altering upstream logic.

The test enters power-on halt at 641 observed control enables,
executes a console JRST to 100 octal, then MOVEI 1,3; ADDI 1,2;
MOVEM 1,200; HALT. It reaches final halt at 727 control enables
and verifies memory 200 octal contains 5. The final registered
fixture also rejects unexpected I/O and addresses outside its
memory range. The original memory location is initialized to a
non-result sentinel. The first ten microaddresses agree with
the constructed V117 startup sequence, but this is not a full
V117 dynamic trace or a claim that the two revisions are equal.

The test runs at FPGA speed with timer and cache disabled.
The upstream historical-speed option has T-clock stretching
and a read-wait rule, but lacks original cache behavior and
does not reproduce all historical paths. The current smoke
test is not a historical timing model.

### Reproduction and status

Both tests passed; the script ownership audit reports zero
issues. The installed replay utility is separate from the
unchanged p10perf-v10 analyzer. No DAIMOS guest or installed
emulator core was changed.

Local experimental evidence:
HOME/tmp/p10perf-rtl-v1.830pf3K5/fullcpu-v1
build-v1.log, run-v1.log (failed initial reset harness);
build-v2.log, run-v2.log (corrected harness).
The private Icarus and Verilator packages and upstream checkout
are in the parent directory.

Installed replay utility SHA256:
598edb4611c3eded009973914b10f21108b1e9d4e608be5b65314da44eac980e

Remaining calibration work: observe complete dynamic paths
with matching microcode identities, reproduce the DSKFA runtime
loop and original memory/cache settings, validate the clock
and wait-state model against measured diagnostic values. The
existing KS10/KL10 reference profiles remain uncalibrated.

<a id="microtrace"></a>

## KS10 dynamic V130R1 microcode traces

The installed p10perf-ks10-seq-v2 utility retains the original
V117 replay interface and adds an FPGA-specific replay mode:

    p10perf-ks10-seq-v2 crom-v1.dat trace-fast-v1.txt \
        --fpga-drom drom-v1.dat

It verifies the exact generated V130R1 4K control and dispatch
ROMs (upstream AWK generators, serial number 2020). The identity
hashes use one lowercase 27-digit hexadecimal word per line,
including zero-filled unused entries.

CROM:
2784665421c98a0fe1582c4b1836e9d0b8f185c3d584ad4c3ab77707d0340d33

DROM:
5780928f29443df2ad808b61675d6feac48f5ce46a6a1bc995e643abd9fb66e8

The FPGA replay is deliberately distinct from the original V117
model. It uses the FPGA's 4K page-fail target and dispatch mux
priority for DISP/01. The historical ambiguity remains rejected
in V117 mode.

### Observation format

One KSRTL record per phase-1 rising edge after reset. Hexadecimal
fields in order: clock sequence (starting at 1), current and
next microaddresses, observed CROM and DROM words, opcode, AC,
DIAG, RET, MUL, PF, NI, BYTE, EA, SCAD, NORM, DP18, DP32,
skip40/20/10 (SV bit ordering), page-fail, CR/DP/EX enables,
load-IR flag, DBUS opcode, bus wait, speed wait, T-tick sample.

The KSRTL_END record contains the decimal total phase-1 clocks.
Replay rejects missing clocks, missing or inconsistent end
markers, wrong ROM words, DROM latch inconsistencies, invalid
addresses and incorrect control-store successors. It independently
derives J/AREAD and A/B dispatch fields from the latched DROM.
The initial all-zero DROM register is a Verilator simulation
condition, not an assertion about physical power-up state.

The checker streams records and uses fixed-size ROM tables.
The test harness itself captures finite text traces. No new
guest RAM or installed guest instrumentation is required.
The replay does not independently execute the datapath, stack,
clock-enable or bus logic; these inputs are observed.

### Verified execution

tools/test-p10perf-ks10-rtl-v2.py in pdp10-testkit builds the
unmodified upstream CPU and generates its ROMs privately.
Upstream commit 38fed42bc5022ee71c938351676807a2800fe7d2.
See P10PERF-KS10-MICROCODE.MD#microsequencer.

The arithmetic smoke test stores 5 at location 200 octal
in both modes. Actual traces include initialization, console
startup, guest execution and halt.

| Observation | FPGA speed | Historical-speed option |
| --- | ---: | ---: |
| Phase-1 clocks | 727 | 3154 |
| CR enables | 727 | 726 |
| DP enables | 727 | 726 |
| Encoded TIME sum | 1675 | 1673 |
| Sampled FPGA T ticks | 387 | 1681 |
| Speed-wait clocks | 0 | 2428 |
| Bus-wait clocks | 0 | 0 |

One fewer control enable occurs in the stretched run. The two
startup/console paths are not assumed identical. The immediate
memory acknowledgement fixture produces no external bus waits.

The v2 tool passes the existing V117 tests, including the 64307
accepted RTL mux vectors and 13 intentionally rejected ambiguous
vectors. Corrupted CROM observations, dropped phase-clock records
and truncated traces are rejected.

### Initial original DSKFA instruction groups

The optional --dskfa argument accepts the local DSKFAA0 extraction
JSON from p10perf-source-v1. The fixture uses ten original
single-word groups, each repeated sixteen times, starting at
the original CODE address 035104. It initializes AC3 to zero
as in the original LOOP setup, loads the listed operand data
and checks the actual fetched instruction stream. Only the
first-to-last IR-load boundaries within each group are counted
(15 intervals). The final sentinel store and HALT are checked.

This is not a reproduction of the complete original timer-driven
diagnostic. There is no AOJA loop, original interrupt routine,
complete historical initial state or cache model. The selected
groups do not need the SETRUN Y=1 relocation.

| DSKFA case | Operation | 15 intervals: phase clocks | CR enables | FPGA T samples |
| ---: | --- | ---: | ---: | ---: |
| 5 | MOVEI | 394 | 75 | 211 |
| 2 | Indexed MOVEI | 450 | 90 | 240 |
| 3 | Indirect MOVEI | 562 | 120 | 300 |
| 4 | Indexed indirect MOVEI | 562 | 120 | 300 |
| 6 | MOVSI | 422 | 90 | 225 |
| 7 | MOVE from AC | 450 | 90 | 240 |
| 8 | MOVE from memory | 534 | 90 | 285 |
| 9 | MOVEM | 506 | 105 | 270 |
| 13 | SETZ | 422 | 90 | 225 |
| 16 | SETO | 422 | 90 | 225 |

Full finite fixture trace: 8209 phase clocks, 1753 CR enables,
3742 encoded TIME ticks, 4377 FPGA T samples, 6456 speed-wait
clocks, no external bus-wait clocks. All replay checks pass.

Case 2--4 hardware values describe differences from a separately
measured hidden MOVEI baseline. Do not compare the absolute
finite-group totals to those differences. Using the finite case
5 total as an experimental baseline, observed incremental T
samples are 29, 89 and 89 over 15 intervals, respectively.
At 150 ns per sampled T tick these are 290, 890 and 890 ns
versus the published 303, 910 and 910 ns. This is only an
illustration of the observed path differences, not calibrated
accuracy. Absolute MOVEI gives 2110 ns versus 1220 ns in the
hardware table, and other costs differ too. The upstream
historical-speed option and cache-disabled memory environment
are not equivalent to the original measurement conditions.

### Reproduction and limits

Both new tool and test are committed. Installed v2 is separate
from v1 and the unchanged p10perf-v10 analyzer. Testkit ownership
audit: zero issues. No DAIMOS or installed guest emulator changed.
The trace protocol was tightened during development to include
clock sequence and end count; earlier experimental traces lack
these fields and are not accepted by the final installed checker.

Local evidence:
HOME/tmp/p10perf-rtl-v1.830pf3K5/trace-evidence-v4

Installed v2 SHA256:
792963802f884e9075d0a267d9046c29ce2a60b1e5de783cfd3e22b0cb7814c9

Next: reproduce complete DSKFA finite loop bodies, include AOJA
overhead and original subtraction/division rules, then implement
historical memory/cache timing and compare to the 123 measured
cases. No KS10 or KL10 calibrated comparison model is enabled.
