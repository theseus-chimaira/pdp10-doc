# KS10 DSKFA class observation, p10perf v8

## Scope and usage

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

## Evidence and interpretation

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

## Verification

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
