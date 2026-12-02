# KS10 write data strobe synchronization

## Historical behavior

DEC EK-0KS10-TM-002 (September 1979), sections 5.2.2,
5.6.1 and 5.6.2 distinguish the command/address grant
from the actual transmission of write data. The grant
ends the write-delay enable. The second memory
microinstruction transmits the DP word with the
processor cycle clock and asserts the bus data-cycle
signal. Read data, by contrast, must be available
before the consuming processor cycle can execute.

Source:
https://www.filibeto.org/dec/hardware/EK-0KS10-TM-002.pdf

The 1978 preliminary field-service material confirms
that row and column selection can precede data arrival:
https://bitsavers.org/pdf/dec/pdp10/KS10/prelimKS10_fsRef.pdf
(MOS memory write cycle, printed pages MEM-5--MEM-6).

The original engineering drawings were located:
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/KS10/KS10_MaintSch_Apr78.pdf
(M8618 sheets 10--12, MMCA/MMCB/MMCC). Screenshot
retrieval failed; the extracted descriptions do not
give enough signal connectivity to derive the exact
write recovery. The numeric recovery constant remains
unverified. No benchmark-fitted offset was introduced.

## Correction

The private preparation tool
p10perf-ks10-rtl-prepare-v7.py extends v6 and changes
the MOS port write_ready condition from adapter_wait
to adapter_wait AND NOT ksWAIT. The latter is the
independent encoded microinstruction TIME stretch.
This prevents acknowledgement before the write
microinstruction reaches its execution clock.

Do not gate the port with clkenEX directly: that would
create a feedback dependency through the adapter's
memory-completion stall. The experimental port still
requires backing acknowledgement before retirement.
It is not a complete reconstruction of the independent
historical grant/transmitter/array recovery logic.

## Verification

The v7 paged DSKFA fixture passes twelve finite-loop
runs (ten printed cases and two hidden baselines).
All guest instruction-stream, AOJA, ROM replay and
RH11 transaction checks pass.

| Case | Corrected nominal ns |
| ---: | ---: |
| 5 | 1206 |
| 8 | 1506 |
| 9 | 2257 |
| 40 | 4108 |
| 52 | 3907 |
| 61 | 3910 |
| 62 | 10206 |
| 63 | 10806 |

These eight corrected results equal their previous
v5/v6 values. MUUO and LUUO raw times also equal
their previous values (18314 and 8856 ns). The
current selection does not rerun their correction
dependencies, so the v7 summary leaves their
corrected timings null. Do not treat those nulls as
failed executions or independently recalibrated UUOs.

The registered test-p10perf-ks10-write-strobe-v1.py
audits actual KSMOS write acknowledgement events
against the corresponding KSRTL clock. The previous
LUUO trace has 891 writes, of which 888 occur while
the execution clock is stretched. In the revised
trace all 891 coincide with CR and EX enabled and
no speed wait. The measured LUUO interval contains
444 write grants before the data wait. Across all
twelve new traces, 7140 writes occur at execution
clocks and none occur prematurely.

The correction therefore improves event fidelity
without explaining the remaining DMOVEM/UUO elapsed
timing discrepancy. No memory recovery parameter
was changed.

Reproduce:
    python3 p10perf-ks10-rtl-prepare-v7.py UPSTREAM NEW_RTL
    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v7.py \
        --rtl NEW_RTL --peripherals UPSTREAM \
        --extraction dskfa-fixtures-v3.json \
        --cases 5,8,9,35,36,40,52,61,62,63

Local evidence:
HOME/tmp/p10perf-ks10-write-strobe-v1.0Q42pfHm/rtl
HOME/tmp/p10perf-dskfa-write-strobe-v1.OW2mRZBU
Previous LUUO trace:
HOME/tmp/p10perf-dskfa-uuo-v1.SbX5nMVO/cache-on-031763-v1.txt

Script ownership audit: 626 scripts, zero issues.
The existing 123-case coverage table and production
tools remain unchanged. The v7 core is a private
experimental candidate, not a fully calibrated KS10.

## Next priorities

Separate actual memory-port release from the next
bus arbitration decision, verify original write
recovery from the engineering drawings, and model
periodic refresh (TM-002 5.7.9: 100 T-clock count
between refresh requests, serviced when memory is
idle). The refresh occupancy and overrun path must
not be silently approximated by a fitted constant.
General protection fault, interrupt and DMA tests,
uniform DSKFA execution, original long layout and
timer measurements remain open. KS10 stays active;
KA10, KI10 and KL10 remain deferred in order.
