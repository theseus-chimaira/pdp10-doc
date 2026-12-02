# KS10 cache and main-memory transaction interface

## Scope

The private RTL preparation and prefetch correction from
P10PERF-KS10-CACHE-PREFETCH-20261202-V1.MD remain unchanged.
The cache is now composed with an explicit single-outstanding
transaction interface, independently tested. It is not yet
connected to the CPU's VMA/pager/backplane signals. No new
historical timing estimate is claimed.

## Transaction model

daimos-tools/rtl-v1/p10perf-ks10-transfer-v1.sv separates a
transaction start, external request and acknowledgement,
result availability and retirement. A completed read retains
its data until consumption; the external request stops after
completion even if ACK remains asserted. A cache hit satisfies
the read without generating a main-memory request. A miss
cannot turn into a hit when its own cache fill becomes visible.
Write data is supplied only when ready; stores reach main
memory, and successful read/write transfers fill the cache
once. A pure write test checks memory without filling.
Aborting or resetting the transaction clears the retained
state. Combined read/write operations must be decoded into
their actual separate transactions by the CPU adapter.

The composed interface p10perf-ks10-memory-v1.sv captures
virtual and translated physical addresses, user/executive
context, operation and page/cache eligibility on begin_cycle.
A subsequent external VMA or translation change cannot
redirect the pending fill. The caller must supply valid
translation metadata and keep write data stable from
write_ready until memory acknowledgement. ACK must correspond
to the currently asserted memory_request. The module does
not independently walk page tables, decode microinstructions,
or generate bus latency.

A begin while a transaction is outstanding is rejected unless
the old transaction is ready and consumed on the same edge.
Premature consumption and a sweep overlapping a pending
transaction are rejected without discarding that transaction.
A new invalid request, AC access, I/O, fault, or combined
read/write request is explicitly rejected. A valid standalone
sweep invalidates the selected paired cache slots.
The existing cache component's eligibility and physical
transfer invalidation behavior are retained.

## Verification

Registered pdp10-testkit tests:
- test-p10perf-ks10-transfer-v1.py: 35 checks, four fills,
  five main-memory completions, one hit. Delayed ACK,
  held ACK, same-address reads, aborts, write readiness,
  pure write tests and simultaneous retirement/start.
- test-p10perf-ks10-memory-v1.py: 95 checks, nine reads,
  two writes, five hits and eleven fills. Includes address
  metadata retention, user/executive conflicts, noncacheable
  mappings, physical invalidation, write-through, sweep and
  rejection of overlapping or prematurely retired requests.
- test-p10perf-ks10-paged-v1.py: actual V130R1 CPU with the
  existing NICOND prefetch correction. WREBR 20000 enables
  KI-style paging. EPT word 600 octal contains 520000,,520002,
  mapping executive virtual page zero to physical zero and
  virtual page one to physical two. The CPU reads 7 from
  virtual 1000 / physical 2000, adds 2, writes virtual
  1001 / physical 2001, reads it back and writes result 11
  octal at location 200. Both result locations are verified.
  The actual bus address trace confirms the translated
  accesses. The full trace passes the V130R1 ROM replay
  (1135 control enables, 4787 phase-1 clocks, 2552 sampled
  T clocks, 3652 speed-wait clocks, no bus-wait clocks).
  Cache disabled, immediate external acknowledgement;
  these counts are not calibrated timings.

The paged trace records VMA, translated bus address, mapping
flags, current microaddress, start/wait/abort signals,
prefetch pending state, ACK and outgoing data. At virtual
1001 the MOVEM sequence shows write tests at 0041 and 1404
and the actual write at 1516 (data 11 octal). At 1404 the
outgoing datapath value is zero, not the final write data.
A cache adapter must not treat a write test as a write or
commit this intermediate value. The existing prefetch
pending bit alone is not a complete bus transaction state:
in particular a pure write test is not a read or write start.

The final write-phase assertion was checked against the
captured successful execution trace. No broader paging,
interrupt, DMA, I/O or historical diagnostic validation was
performed. Script ownership audit reports zero issues.

Local paged-core evidence:
HOME/tmp/p10perf-ks10-paged-evidence-v1

## Remaining integration

Connect the transaction interface to decoded VMA start,
translation-valid, write-test, data-ready, wait and abort
events, including page-fail retry and cache sweep ordering.
Ensure response data remains available through the actual
DBM consumption phase. Verify main-memory reads, writes,
read-modify-write, paging faults and cache hits in the CPU
before implementing historical memory-cycle scheduling.
The upstream held-request bus and the new transaction
interface are not yet interchangeable. In particular, do
not drive the new interface directly from held ACK.

After functional integration, reconstruct the complete DSKFA
environment and calibrate all 123 cases. KS10 remains active;
KA10, KI10, then KL10 follow in that order. Installed p10perf
and production emulator binaries are unchanged.
