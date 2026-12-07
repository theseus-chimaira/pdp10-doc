# PDP-6 DCS transmit readiness, bounded wait and HELP integrity (v40)

## Reproduction

The v39 HELP DAS file-output probes passed with both KCC and GCC,
while terminal output was incomplete. A fresh 96K GCC v260 V39
guest on the installed SIMH, using the same DSH V37 DXR/DSHOVL02,
passed every substring probe yet received only 739 of 1858 expected
normalized HELP characters. SIMH SHOW DCS STATISTICS after HALT
reported 1154 stalled transmissions, queue capacity 256 bytes,
and 1380 total transmitted bytes on line zero. Thus a substring
PASS did not demonstrate output integrity. The first normalized
HELP difference is at index 282. The simulator's existing DATAO
handler ignores tmxr_putc_ln's SCPE_STALL; the old driver issued
DATAO without testing the v79 DCSB readiness contract.

## Correction

The PDP-6 driver selects the send line, tests DCSB CONI bit 0100
with CONSO, and issues DATAO only when ready. Each select/test/send
transaction excludes scheduler PI6 only; the saved PI6 enable bit
is restored on both branches. Other interrupt levels and the global
PI gate remain untouched. Every unsuccessful poll releases that
exclusion before retrying. The poll budget is 0200000, consistent
with the existing CTY bounded-poll convention; exhaustion returns
the explicit -2 timeout instead of successful delivery. No new
resident queue, per-line state or stack words. KA10 code is unchanged.

The paired SIMH change retains the v79 readiness bit but corrects
its behavior for disconnected and unconfigured valid physical lines.
They accept output into the void, as DATAO previously did; a missing
TCP connection is not a permanent hardware busy state. A connected
line must have the space required by tmxr_putc_ln, including TELNET
escaping and the serial-port capacity rule, and meet transmit timing.
The model rechecks disconnect after polling the queue. This is the
documented PDP-6 SIMH interface, not a new claim about physical
Type 630 hardware. Deploy the driver and model together. The old
model may report a false permanent busy on disconnected lines;
the new driver then returns its bounded timeout. No simulator or
kernel installation performed here.

## Acceptance

Two fresh full-profile 96K D6FS system builds (KCC and private GCC
v260) with the fixed model and unchanged V37 shell both pass all
10 focused probes and reach orderly HALT with CLEAN D6FS. The
new exact HELP comparator derives the selected text from DAS.SIXMD
and verifies every character, including line boundaries, and the
post-HALT DCS statistics. Both runs receive all 1858 normalized
characters; zero stalls/drops, 2534 total transmitted bytes each.
The old installed-model/old-driver control fails that comparator.

A separate fresh KCC 96K run with the matched fixed simulator
passes all 16 extended pipeline probes, including eight stages,
failed-launch reaping and orderly HALT. DCS line zero reports
1094 transmitted bytes, no stalls/drops, and D6FS postflight CLEAN.

The new source-linked native PDP-6 test exercises disconnected
line zero, unconfigured line 15 with eight configured lines, invalid
line 16, PI6 already excluded and global PI disabled. On the fixed
model the valid lines return success; on the freshly built old
model the same driver takes the bounded -2 timeout. Both preserve
the tested PI state. Both native runs PASS. This does not constitute
physical Type 630 or KA10 validation, nor a complete long-running
multiline contention test.

DCS object TEXT 61 -> 73 words, DATA 0 and BSS 2 unchanged.
KCORE DXR unchanged in both builds: KCC 025267/000416 and GCC
024776/000416 (image/BSS, octal). No new DSH RAM measurement;
observed logical PS size remains 14336 words. Full 115-probe
DSH conformance and job-control acceptance remain separate gates.

## Reproduction and identities

Testkit tests/validation:

    daimos-dcs-statistics-20261207-v40.sh
    daimos-dcs-help-compare-20261207-v40.py
    daimos-dcs-tx-state-20261207-v40.sh
    daimos-dcs-tx-state-20261207-v40.s

The existing probes/daimos-help-das-output-20261207-v39.txt
provides the focused HELP file/terminal probes. Evidence root:
HOME/tmp/dsh-dcs-tx-v40.uOqyCx. Control SIMH source 7211d5a;
fixed model is that source plus the DCS readiness change.

    control SIMH 62f651013d722e7cc72a9fe6960e29f2572e45692f06aeb1f0dda8aafee37971
    fixed SIMH   74e47b7d6c5400647187c0cc9e28bf3d61f10d84281b1f84e88548d6922ea1fe
    KCC DCS DXR  5e1178fbcffa8977cdf8b1df91445709c524d4c58a9b22ac1650cfc7165c252f
    GCC DCS DXR  5593e3ba677311bd106cab6a35a1816b699276db9e8fe73074b972ba029e736a

Both fresh simulator builds passed their internal register checks.
Guest runs under HOME/tmp:

    edcore-dsh-live-v4-gcc-off.JStwyM (installed model control)
    edcore-dsh-live-v4-kcc-off.CpmsL8 (fixed KCC)
    edcore-dsh-live-v4-gcc-off.E5epMk (fixed GCC)
    edcore-dsh-live-v4-kcc-off.sVdYm8 (pipeline regression)
    daimos-dcs-tx-state-v40.Z28hXG (native state/timeout controls)
