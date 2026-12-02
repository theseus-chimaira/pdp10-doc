# KS10 cache directory and NICOND prefetch state

## Sources and scope

DEC EK-0KS10-TM-002 (September 1979), sections 5.4.4.2,
5.5.3, 5.6.1 and 5.6.4:
https://bitsavers.org/pdf/dec/pdp10/KS10/EK-OKS10-TM-002_tech_Sep79.pdf

The assembled original V117 listing confirms AREAD prefetch
and the NEXT INST dispatch. The FPGA source is the clean
KS10FPGA commit 38fed42bc5022ee71c938351676807a2800fe7d2.
The DEC text was retrieved; web PDF screenshot retrieval failed.

## Cache component

daimos-tools/rtl-v1/p10perf-ks10-cache-v1.sv implements the
512-word direct-mapped virtual cache. The low nine virtual
address bits select a slot, and virtual page and user/exec
space identify its contents. A hit requires a virtual non-AC
memory read, paging and console cache enable, no microcode
inhibit, no fault, a valid cacheable mapping with matching
address space and a matching valid directory entry.

Successful main-memory reads and writes replace the selected
slot, even if the cache cannot currently be used. Physical
transfers invalidate the resulting directory entry. Sweep
invalidates both 256-word banks at the selected offset.
Reset clears validity as a simulator initialization operation;
this does not model historical reset or sweep elapsed time.
The module models 512 data words and 512 11-bit logical
directory entries, a total of 24064 bits (3008 bytes).
Parity, error injection and bus timing are outside its scope.

The transfer-completion interface must be driven by actual
successful main-memory transfers, never held bus requests,
write tests, AC accesses, cache hits, I/O or aborted cycles.
Sweep and transfer-completion events are exclusive.
The component is not attached to the full CPU yet.

## NICOND memory-cycle defect

Upstream cpu.sv ties memory_cycle to zero. Consequently normal
NEXT INST dispatch cannot detect an already started prefetch.
The original V117 DROM MOVEI entry has READ=1, VMA=0; AREAD
starts the prefetch at the VMA already set to the next PC.
DEC section 5.4.4.2 describes the memory-cycle dispatch bit.

The independent rtl-v1/p10perf-ks10-memcycle-v1.sv latch
tracks start, wait and abort on an enabled clock. Start
takes precedence over wait when a microinstruction completes
one cycle and starts another. Abort and reset clear the latch.
A private prepared VMA module derives these events from the
existing cycle decoder. It exports pending state to NICOND.

Prepare a new private copy using:

    python3 p10perf-ks10-rtl-prepare-v1.py UPSTREAM NEW_RTL

The tool checks the upstream revision and relevant clean
source files, refuses existing destinations and modifies only
the copy. It does not install or modify any production emulator.
No new cache behavior is enabled by this preparation.

For MOVEI, the observed V130R1 IR-load-to-IR-load control path
previously included 0117,0363,0213,1515,0107. With the new state
it contains 0117,0363,0213,1515, then returns directly to 0117.
The observed interval decreases from 14 to 9 T clocks.
One extra read setup microinstruction and its artificial
memory read wait are eliminated. This is a real prefetch
state correction, not a fitted timing offset.

## Native T-clock DSKFA finite-loop results

The prior test-p10perf-dskfa-rtl-v1.py runs with --native-t-clock
on the private prepared CPU. Both original and corrected runs
use the 512-word footprint and cache disabled. All 11 selected
runs (cases 1--9 and two baselines) pass the fetched-stream,
AOJA counter and dynamic microtrace checks. The testbench
still acknowledges external memory immediately; the upstream
speed logic supplies an artificial read wait.

| DSKFA case | Operation | Before ns | After ns | Original hardware ns |
| ---: | --- | ---: | ---: | ---: |
| 1 | Clock period | 150 | 150 | 151 |
| 2 | Index overhead | 300 | 300 | 303 |
| 3 | Indirect overhead | 900 | 900 | 910 |
| 4 | Indexed indirect overhead | 900 | 900 | 910 |
| 5 | MOVEI | 2105 | 1355 | 1220 |
| 6 | MOVSI | 2255 | 1505 | 1520 |
| 7 | MOVE AC | 2405 | 1655 | 1520 |
| 8 | MOVE memory | 2855 | 2105 | 1520 |
| 9 | MOVEM | 2705 | 2705 | 2280 |

The 750 ns reduction in cases 5--8 is observed, not applied as
a universal correction. MOVEI is still about 11 percent slow;
MOVSI is about 1 percent fast. Cache data and directory must
be integrated with correctly decoded virtual references,
paging, memory completion, sweep and bus scheduling. The
current continuous FPGA bus request is not a historical
transaction-completion signal. The prefetch change has not
been validated against all paging, trap, interrupt and I/O
paths. Do not enable calibrated comparison on this basis.

## Tests and evidence

Registered tests:
- test-p10perf-ks10-cache-v1.py: 15124 vectors pass against
  independent reference directory and data model, including
  all 512 lines, every lookup flag combination, physical fills,
  virtual conflicts, space tags, sweeps and mixed accesses.
- test-p10perf-ks10-prefetch-v1.py: all 64 latch transition
  combinations pass; optional --evidence checks the actual
  DSKFA prefetch path and corrected measurements.
- Script ownership audit: zero issues.

Private corrected RTL and full-loop evidence:
HOME/tmp/p10perf-ks10-prefetch-v1.RHfU4hHn/evidence-v1
Reproducible preparation verified in:
HOME/tmp/p10perf-ks10-prepared-v1.63mmofXW/rtl

The installed p10perf-v10, KS10 profiler and emulator binaries
are unchanged. Next: attach the cache to a properly defined
memory-cycle interface and verify the paged hit/miss paths,
then reproduce the original diagnostic initialization and
measure all 123 cases. Keep KA10, KI10 and KL10 deferred in
the user-specified order.
