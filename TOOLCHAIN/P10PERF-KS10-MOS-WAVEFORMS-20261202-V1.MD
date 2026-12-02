# KS10 MOS timing from original rendered waveforms

## Sources

The user supplied the complete scanned EK-0KS10-TM-002
technical manual (September 1979 revision, 259 PDF pages)
and KS10_MaintSch_Apr78 (249 PDF pages). Both were rendered
locally, including the original timing traces and engineering
drawings. The earlier inability to retrieve web screenshots
no longer blocks examination of these sources.

Relevant manual printed pages (one-based PDF page):
5-17 (104), 5-24 (111), 5-62 (149), 5-63 (150),
5-64 (151), 5-65 (152), 5-68 (155), 5-70 (157).
Relevant M8618-0 drawing sheets: MMC9 refresh logic sheet 9
(PDF 121), MMCA cycle logic sheet 10 (122), MMCB write logic
sheet 11 (123), MMCC clocks sheet 12 (124). The engineering
drawings are the April 1978 revision, not proof of every
later memory-controller ECO.

## Memory and bus boundaries

Figure 5-27 shows the earliest write-data cycle at the
150 ns T edge following the command/address at time zero.
The labeled nominal sequence has MEM BUSY deassert at
(600 ns) and a possible new command/address at (750 ns).
The parentheses and waveform discontinuities are important:
data can arrive later, as explicitly stated in section
5.7.4 and figure 5-10. Do not equate this example with
an unconditional fixed 750 ns command-to-command time.

Figure 5-28 shows the clean read MEM BUSY release and
DATA CYCLE assertion at 750 ns, with the possible next
command/address at 900 ns. The starred transitions are
delayed by one 150 ns clock for ECC correction. Data
starts transmission before the valid strobe; receipt
and CPU consumption are separate from array release.
The drawing shows DATA CYCLE held longer than the
initial valid-data boundary. Do not assume the whole
asserted pulse is new data or repeated completion.

Section 5.3.2 establishes that REQUEST can be asserted
at a T edge, GRANT is decided during the final bus
cycle, and the next master can transmit at the next
T edge. In idle conditions grant occurs in the request
cycle. Priority: console, UBA1, UBA3, CPU. Memory is a
slave and never requests bus mastership. An ordinary
grant provides at least two bus cycles; command/address
extends the reservation to at least three. MEM BUSY
holds the arbiter until the operation completes.
The next grant may therefore precede the next command.

Section 5.7.6 describes hardware read-pause-write:
a combined read/write command holds MEM BUSY after
the read response until the write completes, unless
uncorrectable data aborts the operation. This is not
the same as an ordinary virtual CPU read with a write
permission test, which need not issue a combined bus
operation. The present CPU adapter has not implemented
the general RPW path for UBA partial-word transfers.

## Engineering drawing observations

MMCB sheet 11 shows separate WR DATA, DATA HOLD, SET WE,
WE and WE CLR signals. WE is latched via E506, while
WE CLR is generated via E606 and the WE/CAS path.
MMCA sheet 10 uses the WE CLR path to clear CAS.
Consequently a write cannot be modeled by waiting for
data alone: row/column selection and the write path
converge before termination. The drawing also separates
MEM BUSY XMIT, MEM BUSY and NOT BUSY. A new constant
for arbitrary delayed writes must be derived by tracing
these clocked paths; do not infer it from DSKFA residuals.

The v7 private port currently uses a six-tick recovery
after write ACK plus an idle grant boundary. It has no
separate historical BUS GRANT event. The early-write
waveform is sufficient to reject six post-data ticks
as an exact historical recovery constant. It does not
by itself prove the correct late-data formula or the
mapping between the abstract adapter ACK and actual
T/R clock events.

## Refresh

Section 5.7.9 and figure 5-31 show:
- 100-count interval (nominal 15 us), 128 row addresses.
- Request at 0, REF ADD EN at 150 ns, RAS asserted
  approximately 325 ns, REF DONE at 600 ns, request
  and REF ADD EN cleared at 750 ns in idle example.
- RAS pulse approximately 300 ns.
- Refresh waits for memory to become inactive.
- If the interval counter reaches 31 while refresh
  remains pending, REF ERR is set. The hardware forces
  completion of a hung write without corrupting data.

MMC9 sheet 9 identifies E419/E420 as the interval counter,
with preset 99 (binary 01100011). Its terminal-count
MMC9 COUNT 200 L feeds the reload gate E305 and the
row-address decrement enable E417/E418. The refresh
request latch E807 is set by terminal count and held
until REF DONE. Thus reload and row advance are not
driven by refresh completion. The interval continues
through a deferred refresh. E502 decodes the high
counter bits for the pending-refresh error path.

MMCB sheet 11 E607/E408 implements REF ADD EN from
REFRESH REQ and NOT BUSY, with the hold path until
REF DONE. E805/E704 produces REF DONE from T5,
REF ADD EN and absence of DATA STROBE. Refresh is an
array-controller operation, not a periodic CPU stall.
The arbitration interaction if a new command arrives
during refresh needs separate verification; figure
5-31 alone does not establish a global bus lockout.

## Next implementation

Derive the normal and late-write cycle state transitions
from MMCA/MMCB/MMCC, then separately represent request,
grant, command, data strobe, array release and next
command. Verify the isolated controller against the
diagram boundaries, including delayed write data, ECC
and refresh overlap, before integrating a new private
CPU preparation version. Preserve the existing v7
measurements and do not claim new calibration until
the CPU and original diagnostic have been rerun.

This stage is source analysis only. No timing constants,
RTL, production emulator or reference measurements have
been changed. KS10 remains active, KA10, KI10 and KL10
remain deferred.
