# KS10 nominal MOS port integration

The private preparation tool p10perf-ks10-rtl-prepare-v4.py
extends v3, retaining local write tests and the verified cache
adapter. It copies rtl-v1/p10perf-ks10-mos-port-v1.sv into
the private CPU tree. Upstream and installed tools are unchanged.

The experimental core requires a native 150 ns phase-1 clock
(CLKFRQ=6666667). The divider increment is widened to 33 bits.
The old FPGA mSHORT read-delay condition is removed from the
clock stretch. The global NXM memWAIT no longer gates execution;
the adapter's result-consumption stall and the original I/O wait
do. NXM monitoring remains on the actual backing-store request.

## Model

The port grants one outstanding memory request when idle.
A clean read responds six ticks after grant, and the optional
corrected input adds one tick. In the actual CPU integration
corrected is tied low; ECC data correction is not implemented.
The backing store is requested at the modeled response boundary.
A delayed backing ACK holds the port; a cancelled read reserves
the remainder of the modeled cycle without returning data.
The next grant is on a subsequent tick after response, not
a simultaneous release/grant boundary. Cache hits bypass the
port. The existing adapter metadata capture can itself stall
the CPU for a clock. These details are not sub-clock accurate.

The store path remains provisional: grant occurs only after
write data is available, response is one tick later and six
additional recovery ticks are reserved by default. This is
not the original split command/data write protocol and is
distinct from the earlier standalone event-level MOS model.
Do not interpret the provisional write recovery as a measured
hardware constant. Refresh, DMA, NXM recovery and historical
bus arbitration remain unvalidated. No calibrated comparison
mode is enabled.

## Tests

Registered testkit test-p10perf-ks10-mos-port-v1.py passes 39
directed checks, including six/seven-tick read response,
backing-store delay, cancellation and provisional write
recovery. Five grants, four responses. An initial testbench
assertion sampled a combinational signal before it settled;
the test now checks after the signal propagation interval.

test-p10perf-ks10-mos-paged-v1.py builds the prepared CPU
using native clock timing and checks real paged MOVE/MOVEM
and ADDM fixtures with cache enabled and disabled.
All four runs pass architectural, external transfer and
full microsequencer replay checks.

| Fixture | Cache off clocks / waits | Cache on clocks / waits |
| --- | --- | --- |
| MOVE/MOVEM | 2640 / 168 | 2634 / 162 |
| ADDM | 2629 / 164 | 2623 / 158 |

The first pair has 1135 control enables per run, the second
1130. The traces show seven and five control enables,
respectively, while a transaction is pending and unready,
with either cache setting. Thus memory/CPU overlap occurs.
Each verified cache read saves six clocks (900 nominal ns).
These observations include initialization and halt, not a
DSKFA instruction timing. The overlap assertion was also
checked against the saved traces after the full-core run.
Ownership audit: 614 scripts, zero issues.

Local evidence:
HOME/tmp/p10perf-ks10-mos-port-v1.16rKEzx5/rtl
HOME/tmp/p10perf-ks10-mos-paged-evidence-v1

## Next work

Connect a verified split-command write protocol, reproduce
historical refresh and exact read/port release boundaries,
then run DSKFA finite loops in a valid cache-enabled paging
environment. The precise historical cache hit timing, full
diagnostic initialization, fault and interrupt behavior,
and 123-case calibration remain open. KS10 remains active;
KA10, KI10, KL10 are deferred in that order.
