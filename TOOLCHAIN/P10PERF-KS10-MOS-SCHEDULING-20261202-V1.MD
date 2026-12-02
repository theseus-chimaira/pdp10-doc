# KS10 local write tests and MOS memory scheduling

## Historical source

DEC EK-0KS10-TM-002 (September 1979), sections 4.10, 5.6,
5.6.1, 5.7.4--5.7.6 and figures 5-27/5-28:
https://archive.computerhistory.org/resources/access/text/2024/09/102748567-05-0001-acc.pdf

DEC EK-0KS10-TM-001 (October 1978), sections 5.2.6 and 5.6.1:
https://bitsavers.org/pdf/dec/pdp10/KS10/EK-0KS10-TM-001_KS10_Tech_Oct78.pdf

The CPU does not perform an external memory transfer for a
pure write test: that operation checks whether a write would
page fail. The real write is separate. A read with a write
test may use a valid cache entry once permission is checked.
The CPU starts memory independently of microcode. A subsequent
MEM WAIT stops the processor if the read response is still
pending. A write command obtains the bus before the write
data need be supplied; the CPU write delay ends at bus grant.
A single MOS controller has a nominal 900 ns cycle, no
interleaving, and a 150 ns additional ECC correction delay.
The 1978 text identifies the 900/1050 ns clearing/bus release
point. The 1979 timing diagram text extraction is approximate;
web PDF screenshots failed and a direct download was denied.
The exact sub-clock data-strobe alignment remains unverified.

## Corrected transfer semantics

The private preparation tool p10perf-ks10-rtl-prepare-v3.py
retains the earlier NICOND and cache integration patches and
uses the versioned transfer, memory and CPU memory v2 RTL
modules. V1 modules and preparation remain reproducible.
The original page-failure check suppresses unauthorized
references; the transaction interface receives already
validated mapping permission. A pure write test completes
locally, never issues a bus request or fills cache. A read
with write-test permission is now eligible for cache hits.
Actual stores are still separate write-through transactions.

The eight full-core paged-v3 MOVE/MOVEM and ADDM runs pass
with cache disabled/enabled and immediate or synthetic
three-phase-clock delayed ACK. Architectural values and
one-shot external transfers are checked, and every trace
passes the microsequencer replay. In the MOVE fixture the
pure permission test is absent from the external transaction
sequence. The RMW fixture retains the actual read-test and
write, and the final read uses cache when enabled.

| Delayed fixture | Prior bus-wait clocks | Revised |
| --- | ---: | ---: |
| MOVE cache off | 108 | 102 |
| MOVE cache on | 105 | 99 |
| ADDM cache off | 102 | 99 |
| ADDM cache on | 99 | 96 |

These counts include startup and halt and use the synthetic
ACK delay, not original MOS timing. The transfer-v2 unit test
passes 38 checks, four fills, four external completions and
two cache hits, including a validated read-test hit.

## Standalone event model

p10perf-ks10-mos-v1.py uses integer nominal T clocks, constant
state, and no per-instruction guest memory allocation.
An uncontended read reserves the single memory controller
until command+6 ticks (clean) or command+7 ticks (corrected).
The read wait is max(0, response-consume). A local read does
not reserve MOS memory. Write command grant and data arrival
are distinct: data cannot be transmitted before the clock
after the command. Controller availability is the greater
of command+6 and data+explicit recovery. The recovery
parameter is required and is not a calibrated historical
constant. The CPU write wait is measured to command grant,
not controller recovery. Requests must arrive in time order.
The model is deliberately conservative at whole-clock
resolution, with response and next command available at the
same modeled boundary for reads. It is not a complete
backplane arbiter or a physical gate-level timing model.

The registered test-p10perf-ks10-mos-v1.py passes 17278
schedules (13182 exhaustive write scheduling combinations
and 4096 mixed transactions), plus directed overlap, ECC,
local-read and invalid-input checks.

## Scope and next integration

The MOS scheduler is not attached to the CPU clock-control
logic yet. The earlier global FPGA memory wait and read
stretch are still present in the tested core. Correctly
gate execution only at consumption, distinguish command
grant from data delivery, and model early write reservation
and late write recovery before performing timing experiments.
Refresh (15 us periodic request), arbitration with DMA,
NXM, abort and sub-clock phase alignment remain unmodeled in
the standalone scheduler. Full DSKFA runtime/calibration
and protection-fault testing remain outstanding.

Registered tests: transfer-v2, paged-v3, mos-v1.
Ownership audit: 612 scripts, zero issues.
Private evidence:
HOME/tmp/p10perf-ks10-local-test-v1.lHtucUAm/rtl
HOME/tmp/p10perf-ks10-local-test-evidence-v1

No installed emulator or p10perf-v10 analyzer was changed.
KS10 remains the only active processor model. KA10, KI10
and KL10 follow in that order.
