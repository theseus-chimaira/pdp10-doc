# KS10 V117 microsequencer validation and RTL execution

## Installed replay utility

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

## RTL cross-validation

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

## Complete CPU functional smoke test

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

## Reproduction and status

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
