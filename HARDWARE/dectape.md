## 2026-11-14 v1575: operator-trust DTVOL2 writable profile

DAIMOS has explicitly accepted the weaker operating rule that a
trusted operator retains every mounted writable DECtape reel until
successful unmount or root's completed poisoned-owner discard. The
v1571 hardware proof that Type-551 cannot detect a silent external
reel exchange remains correct but is no longer a release blocker.
The kernel still handles partial writes, short reads, real device
faults, cache invalidation, MM pins, exclusive provider leases and
physical DTVOL2 DIRTY/CLEAN seals. The v1575 administrative discard
no longer tests a newly installed reel's 72-bit ID itself: the next
independent mount does so, while the original DIRTY reel is refused.
This is not permission for live exchange of a writable reel or an
automatic recovery of a poisoned legacy V1 tape. See
`STATUS/KCORE-FEATURE-STATE-V1575.MD`.

## 2026-11-14 v1574: reverse-write Type-136 count overrun fixed

DAIMOS's real PDP-6 Type-551/Type-136 driver had an independent
reverse-write completion bug: after the last of 128 reverse DATAO
words, the handler reloaded `storage_count=0200`. The next DCT
write acknowledgments were processed as another data stream and
could corrupt unrelated physical tape blocks without a guest error.
v1574 retains the original two write ACKs and leaves reverse WRITE
at zero count; reverse READ still restores its prior word count.
Exact full-reel tests, original forward/reverse regressions and
two executed unsafe code mutations establish the correction.
This is separate from the site's operator-trust assumption about
reel exchange; operator trust does not make a transfer bug safe.
See `STATUS/KCORE-FEATURE-STATE-V1574.MD`.

## 2026-11-14 v1571: physically silent reel exchange, no generation interlock

Two complete unchanged production KCC/PDP-6 boots on valid DTVOL2
CLEAN reels tested a **silent** physical DTC3 media change. An
independent second reel had different two-half 72-bit identity,
complete valid salted CLEAN RBN0 and full native directory. After
the first reel was mounted RO, real guest PID1 blocked on CTY with
no DTC3 I/O while SIMH DETACHed and ATTACHed the second reel in a
single monitor episode. With no observed read failure, the original
VFS FSINFO/STAT/CHDIR all still succeeded and UNMOUNT completed.
Both reel SHA-256 digests stayed unchanged. This is a NEGATIVE
proof of the missing physical media-generation signal, not safe
permission for a live reel exchange or any production V2 write.

The 1966 DEC TU55 *Instruction Manual*, section 3.3, describes
placing REMOTE/OFF/LOCAL in OFF to release the brakes for loading
or removal, then returning to LOCAL/REMOTE. The program can issue
no command during this mechanical operation. Switching OFF and
back does not supply this Type-551 guest with a durable counter or
hardware mechanism that binds verified RBN0 to the next physical
WRITE. The documented TU55 WRITE LOCK switch can inhibit writing
but does not guarantee continuous retention of the same reel.
Manual: https://www.bitsavers.org/pdf/dec/dectape/tu55/H-TU55_MaintMan_Nov66.pdf
(chapter 3, section 3.3, plus table 3-1).

A true writable-volume guarantee requires a physically enforced
lock/retention mechanism that prevents changing reels while a
write is permitted; mere polling, software epochs, RBN0 rereads,
temporary select status and operator acknowledgments do not
provide an atomic physical no-exchange guarantee. DAIMOS v1555
therefore keeps production DTVOL2 READ-ONLY, with P0-B OPEN.
See `STATUS/KCORE-FEATURE-STATE-V1571.MD`.

## 2026-11-12 v1517: PDP-6 Type-551 simulated detach status

DAIMOS testkit `daimos-dtc-select-status-v1517.sh` executes
real PDP-6 Type-551 search/select commands and captures CONI 0214
status in memory. On local source-built SIMH and the installed
simulator, an unattached DTC0 reports `000004` octal; when attached
it reports `001000`; after detach it again reports `000004`.
An unrelated unattached DTC7 also reports `000004`. All four
real PDP-6 HALT PCs are verified; testkit commit `3536d98`.

`sims/PDP10/pdp6_dtc.c` models an unavailable selected transport
as `DTB_ILL` when its simulator `UNIT_ATT` flag is clear. This
must **not** be extrapolated to original Type-551 physical-reel
removal behavior. A Type-551 select/illegal error can represent
other invalid selection/command conditions, and a tape with no
readable timing/mark signal can instead cause a bounded timeout.
The original TU55/TU56 maintenance descriptions document the
REMOTE/OFF/LOCAL switches. In particular the TU56 documentation
states that its analog SELECT ECHO selection detector is not
used with 550, 551 or 552 controllers. Therefore `DTB_ILL`
is not an independently validated "reel removed" notification.

See `STATUS/KCORE-FEATURE-STATE-V1517.MD`; no automatic
root-tape HALT or new RAM state was introduced.

# PDP-6 DECtape: sequential transfer and seek timing

## AAP Type-551/555 emulator measurements (2026-10-25)

The PDP-6 uses the Type-551 DECtape controller, Type-555 transport and
Type-136 data control. The AAP emulator models tape motion as one tape-line
step per scheduled controller event, at 30,000 events per simulated second
(`pdp6/emu/dt.c`, `makedt()` and `dtcycle()`).

An AAP controller-level experiment formatted a tape with the existing
`test_dt.c` harness and performed one continuous forward read. The test
counted Type-136 data words accepted and the number of scheduled DECtape
events. Its results were:

| Quantity | Result |
| --- | ---: |
| Forward-read tape-line events | 931,570 |
| Simulated elapsed time | 31.052333 s |
| 36-bit words transferred | 73,984 |
| 128-word data blocks transferred | 578 |
| Sustained transfer rate | 2,382.56 36-bit words/s |
| Equivalent packed data rate | 10,721.5 bytes/s (approximately 10.72 kB/s) |
| Mean time per 128-word block | 53.72 ms |

The duration here is **simulated tape time**, not emulator host-wall time.
This experiment exercises the emulated controller and data control, not a
DAIMOS guest filesystem read; guest CPU overhead, filesystem dispatch,
interrupt processing and buffering may lower effective application throughput.

## Seek/rewind speed

In the current AAP model, the Type-555 tape advances by the same amount on
each motion event whether the controller is reading useful words or simply
moving the tape to another block. **Seeking, winding forward and rewinding
therefore have the same linear tape speed as streaming reads**; a seek does
not have a separate higher-speed winding mode. Reads additionally incur
block framing and control overhead, so the useful-word rate is lower than
the raw tape-line rate.

The configured tape extent is 988,288 line positions (`DTSIZE` in
`pdp6/emu/dt.c`). At 30,000 line events/s, the calculated full extent takes
988,288 / 30,000 = **32.943 s** in either direction. This is a model-based
calculation, **not an independently timed end-to-end seek test**. Startup,
reversal, controller acquisition and stopping can add delay; the actual
distance between readable end blocks can be smaller than the total extent.

| Tape distance | Approximate AAP motion time |
| --- | ---: |
| 10% | 3.29 s |
| 25% | 8.24 s |
| 50% | 16.47 s |
| 75% | 24.71 s |
| 100% | 32.94 s |

For uniformly distributed independent source and destination positions, the
mean distance is one-third of the tape, or about 10.98 s of motion. From a
fixed end to a uniformly distributed destination, the mean distance is half
the tape, or about 16.47 s. These estimates exclude command overhead and
direction reversal.

## Implications for DAIMOS TSFS

* Avoid unnecessary reversals and long-distance seeks, particularly for
  metadata needed repeatedly during filesystem operations.
* Prefer contiguous sequential reading and arrange related data physically
  close together. Unlike a disk, DECtape seek latency grows directly with
  the distance traversed along the tape.
* At the measured rate, each avoided 36-bit stored word saves approximately
  0.420 ms of sequential tape-transfer time. Compression is beneficial only
  if its CPU/decompression costs and any extra seeks do not erase that gain.
* Type-136 transfers can overlap CPU work, but sustained decompression while
  streaming remains to be verified with guest-side DAIMOS measurements.

The timing figures above characterize the **current AAP implementation**.
They must not be presented as separately measured historical hardware
performance or as measured DAIMOS filesystem throughput.

## 2026-12-02: AAP independent Type-555 transport motion v1

The Type-551 has one Type-136 data-transfer path. The selected transport
alone supplies its timing/mark/data tracks to the controller; unselected
transports can retain motion. This is physical positioning, not autonomous
block-number recognition by each drive. References:

- DEC H-555, December 1964, pp. 1-4--1-5 and 2-2--2-4. Figure 2
  specifies relay command acceptance delays; the GO and direction relays
  latch, and deselection retains the last motion command.
  https://bitsavers.trailing-edge.com/pdf/dec/dectape/555/H-555_555dectapeDrive_Dec64.pdf
- DEC H-551, pp. 2-9, 2-11, 3-1--3-3. Selection connects the heads and
  motion command lines. The command register's GO and REV bits control
  the selected transport. Delay code 1 is 35 ms for reselection of a
  moving tape, code 2 is 225 ms for reversal, and code 3 is 300 ms for
  startup. The scan's Chapter 5 programming section is not supplied.
  https://bitsavers.trailing-edge.com/pdf/dec/dectape/551/H-551_551dectapeCtlr.pdf

AAP's `newemu/ut.c` provides the reference for local motion state and
servicing all transports. The legacy `emu/dt.c` now advances every
mounted moving Type-555 on each existing tape service tick, with one
shared controller decoder and unchanged Type-136 peripheral slot 4.
Each `Dx555.motion` is authoritative (-1 reverse, 0 stop, +1 forward).
One integer per drive retains a pending nominal start/reversal hold.
Controller UT START delay no longer freezes an already moving transport
or any unrelated drive. Delay codes use 0/1050/6750/9000 nominal
30,000-line/s service ticks, replacing 0/600/4800/9000.

CONO motion levels are applied to the previous selection before switching,
and to the new selection afterward, following newemu's command ordering.
To leave a tape moving in its original direction, issue GO with that
direction and all unit-select bits clear, then select and command the
other unit. This avoids applying an opposing command to the old selection.
The exact simultaneous select/motion relay propagation is not calibrated.
The controller reacquires mark timing on reselection; no second data path
or decoder is introduced.

The existing 18-line reversal coast and raw-image end behavior are
retained as approximations. A transport's pending delay follows it across
deselection. I/O RESET stops all modeled transports and clears their
pending holds; unmount also stops the affected drive. H-555 documents a
separate ALL STOP input, but the precise Type-551 wiring and processor-stop
behavior have not been independently established; reset-all is a
conservative emulator policy, not a verified circuit-level ALL STOP model.
Relay acceptance delays, mechanical acceleration/braking, unselected
tape run-off, and the task scheduler's absolute physical timing remain
outside this change. No CPU scheduler or guest OS change.

Standalone verification is in `pdp10-testkit`, without DAIMOS:

    ./run-misc-tests.sh run-id aap-dectape-motion-v1

The registered test builds the actual Type-551/555 and Type-136 sources,
generates three disposable raw tapes from a patterned SIMH halfword
image, and verifies 128 exact 36-bit words from one tape while two
others advance at equal rates in opposite directions. It also checks
reverse block number 014 after background positioning, stop isolation,
reselection during the controller delay, pending startup across
deselection, local reversal and reset/unmount. All three raw images remain
byte-identical. The original controller fails the first background
motion assertion; the corrected controller passes. Existing test_dt,
test_dc and test_pclk pass; the headless build is warning-clean with
-Werror. The testkit inventory and ownership audits pass.

This establishes standalone concurrent positioning, not a DAIMOS
parallel-I/O scheduler or complete physical timing verification. No
DAIMOS boot, filesystem or performance result is claimed.

## Paper-tape bootstrap comparison

The PDP-6 Type-760 high-speed paper-tape reader is rated at approximately
**400 frames/characters per second**; the Type-761 punch is approximately
**63.3 characters per second**. Assuming six 6-bit tape frames per 36-bit
word (before format-specific overhead), the reader accepts approximately
66.7 words/s, compared with the measured 2,382.56 words/s DECtape stream.
The frame count depends on the actual paper-tape encoding; do not confuse
host file byte counts with physical tape frames without checking the format.

Build artifacts inspected on 2026-10-25 in the DAIMOS PDP-6 boot output
(artifacts timestamped 2026-10-24):

| Artifact | Measured size | Hypothetical Type-760 reading time |
| --- | ---: | ---: |
| `kcore.rim` | 10,476 `deposit` words | 157.14 s (2 min 37 s) |
| `kinit.rim` | 18,487 `deposit` words | 277.31 s (4 min 37 s) |
| Both stages | 28,963 words | 434.45 s (7 min 14 s) |
| `stage1-dsk.pt` | 4,213 host bytes | 10.53 s **if** one byte equals one tape frame |

The `.rim` artifacts here are **SIMH deposit-command text files**, not
physical RIM-format paper tapes. Their `deposit` line counts measure loaded
words, not encoded tape length. The full-stage times above assume exactly
six frames per word and omit tape leaders, checksums, record framing and
CPU/loader overhead. They are lower-bound reading estimates, not measured
paper-tape boot times. The smaller `stage1-dsk.pt` is the current disk-boot
bootstrap loaded via the paper-tape reader; it subsequently loads the rest
of the operating system from disk, rather than feeding both stages through
the reader. Its byte-based estimate is conditional on frame encoding.
