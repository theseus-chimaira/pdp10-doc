# PDP-10 JavaScript KI10 emulator

## Architecture and operation

PDP10-JS provides the original standalone browser frontend and a headless
Node.js host. Both use the same CPU, floating-point, controller and boot
scripts; no npm packages or ahead-of-time compilation are required.
The Node host compiles the classic scripts into one lexical scope using
vm.compileFunction. Its callbacks supply terminal I/O, panel switches,
asynchronous image reads and a printer sink. CTY input is queued until
the guest accepts it. The browser retains its original graphical panel
and VT52 display; the Node host does not provide a remote panel server.

Install from the checkout with PDP10_PREFIX set:

    PDP10_PREFIX="$HOME/cross" make install
    pdp10-js --media-dir /path/to/images

Alternatively run node node.js --media-dir /path/to/images from the
checkout, or open pdp10.html in the original browser environment.
The boot monitor starts automatically. Enter HELP or BOOT DPA0.
Ctrl-] exits an interactive Node session; Ctrl-C is sent to the guest.
The Node CTY is a raw seven-bit stream, not a VT52 renderer.

The Makefile checks the runtime scripts and all 30 bundled diagnostic
images, stages the source snapshot without privilege and uses privilege
only for installation if the prefix is not writable.
It requires Node.js, Python 3 and Git. The share/pdp10-js symlink selects
the installed snapshot; bin/pdp10-js launches the adjacent node.js or,
with --batch REQUEST, the canonical daimos-tools p10run-js adapter.
SOURCE-COMMIT.txt records the source revision and marks modified tracked
source. Previous installed snapshots are retained for rollback.

RP03 images are dpa0.dsk through dpa3.dsk; TM10B tape filenames are
mta0.tap through mta2.tap. The default media directory is the current
working directory. By default local media are opened read-only; guest disk writes
remain in the RAM cache and are discarded on exit. Each cache miss
reads at most one 1 MiB block; a partial final block is zero padded.
Disk words use the existing SIMH little-endian eight-byte container.
The optional --printer FILE configures a host callback; guest LPT
dispatch remains disabled. No guest printing acceptance is implied.

## Host platform scope

The Node host is in scope on Alpine Linux x86-64, Debian Linux x86-64
and Android/Termux AArch64. OpenBSD octeon (MIPS64) is intentionally
excluded from PDP10-JS build, installation and regression qualification:
Node.js is not installed on Kerberos (OpenBSD 8.0 octeon), and the
OpenBSD lang/node port restricts ONLY_FOR_ARCHS to amd64, aarch64,
i386, powerpc64 and riscv64 (checked 2026-12-15).
See https://github.com/openbsd/ports/blob/master/lang/node/Makefile.
Record this platform as not applicable, not as a failed build.
No alternate runtime or Node.js port is required. This exception is
specific to PDP10-JS and does not change the four-host scope of other
repositories. The remaining host qualification is recorded below.

### Current host qualification (2026-12-15)

Source: b578caa311c071b1eb304336891170b7fd2ac9f5.
Basilisk reports Devuan GNU/Linux 7 (Debian-based), x86-64,
Node.js v26.13.1. A private installation from the exact committed
source passed syntax checks, source comparisons, the existing CTY and
RP03 host regression, 92163 independent XCT shift cases and the
canonical P10RUN HALT/word-readback smoke. No warnings or deprecation
messages occurred. No system-prefix installation or original-media
TOPS-10 boot was performed on Basilisk.
Evidence: HOME/tmp/pdp10-js-host-qualification.CIPpLiE9/basilisk.log.
Termux AArch64, Node.js v24.18.0, passes the same committed-source
private installation, source comparisons, host regression, 92163 XCT
shift cases and P10RUN HALT/word-readback smoke with no warnings or
deprecation messages. Both remote hosts used identical source and test
inputs, verified by SHA256. Strict SSH host-key verification was restored
using the previously trusted ED25519 key. Evidence:
HOME/tmp/pdp10-js-host-qualification.CIPpLiE9/termux.log.
Alpine remains qualified as described below. All three supported hosts
have now passed the scoped build/install and host regression checks.
OpenBSD MIPS64 remains not applicable. Neither remote host has received
an updated production-prefix installation or a real-media TOPS-10 boot
in this qualification.

## Reference media

### Original disk media

Local installation: $HOME/pdp10-images/tops10-603a-ki10/

| Image | Bytes | 36-bit words |
| --- | ---: | ---: |
| dpa0.dsk | 81904640 | 10238080 |
| dpa1.dsk | 81912832 | 10239104 |
| dpa2.dsk | 81913856 | 10239232 |
| dpa3.dsk | 81920000 | 10240000 |

Source: https://skn.noip.me/pdp10/ (not bundled in Git).
All 40956416 stored words were scanned for valid 36-bit values in
eight-byte little-endian containers. SHA256SUMS is alongside the images.
Images are shorter than the controller's nominal full geometry; the
current cache zero-pads reads at EOF. Source media remain read-only.
Guest writes are volatile by default.

    node node.js --media-dir "$HOME/pdp10-images/tops10-603a-ki10"

At the boot prompt enter boot dpa0, press RETURN when prompted,
and follow the historical startup/login example in README.md.

## Regression and acceptance

Run the existing native host and real TOPS-10 boot tests from
daimos-testkit (no historical branch required):

    node tests/host/pdp10-js-node.cjs "$HOME/git/pdp10-js"
    node tests/host/pdp10-js-boot.cjs "$HOME/git/pdp10-js" \
        "$HOME/pdp10-images/tops10-603a-ki10"

The second test optionally accepts historical diagnostic program names
after the media path; those require DIAMON.SAV in the guest search path.
The daimos-testkit Makefile also provides pdp10-js-host-tests,
pdp10-js-boot-tests, pdp10-js-diagnostic-tests (exploratory standalone
runs, not acceptance), and pdp10-js-daimos-boot-tests (SKIP until DAIMOS
supports KI10).

### KLAD tape restore (2026-12-28)

Recover the original BACKUP archive from
https://pdp-10.trailing-edge.com/tapes/klad_sources.tap.bz2 and mount the
decompressed tape as mta0.tap in the media directory. After TOPS-10 boot
and LOGIN 1,2, enter the following guest commands:

```text
R BACKUP
TAPE MTA0:
REWIND
RESTORE DSK:DIAMON.SAV[1,2]=ALL:DIAMON.SAV[*,*],DSK:SUBRTN.SAV[1,2]=ALL:SUBRTN.SAV[*,*],DSK:DBK*.SAV[1,2]=ALL:DBK*.SAV[*,*],DSK:KLDDT.SAV[1,2]=ALL:KLDDT.SAV[*,*]
EXIT
RUN DIAMON
```

On Charybdis, BACKUP reported Done and DIAMON 0.14 reached its command
prompt without a missing-KLDDT warning. No direct disk-image injection
was needed; restored guest files are volatile, so repeat the restore for
new sessions. The restore and monitor startup have been verified, but
individual diagnostic results and automated guest restore remain open.
The recovered DBKAA-DBKAG and KLDDT SAV-to-JavaScript conversions are
recorded in pdp10-js/diags/README.md. DBKCB remains missing.

The independent shift-count oracle lives in pdp10-testkit:

    python3 tools/test-ki10-shift-count-v1.py --cpu-root "$HOME/git/pdp10-js"

| Check | Result |
| --- | --- |
| Local block read, EOF, missing image, cache padding, printer callback, panel switches | PASS |
| CTY HELP, missing disk recovery, synthetic RP03 bootstrap to HALT | PASS |
| Original RP03 BOOTS, TOPS-10 startup, login, SYSTAT | PASS |
| KI10 shift count decoding, indexed forms and accumulator wrap | PASS (92163 actual XCT cases) |
| Full DEC diagnostics, graphical browser execution | Not established |
| Original KLAD BACKUP tape restore and DIAMON startup | PASS |
| Guest printer I/O, persistent writes, remote panel | Not qualified |

The 2026-12-15 consolidation replay passed the host and original-media
boot tests both before and after the build-script changes; the shift
oracle passed against the new staged snapshot. The committed source b578caa was installed on the development host;
installed source comparisons, the canonical batch launcher, host test
and original-media boot/login/SYSTAT pass. The CPU, floating-point,
I/O, boot, browser and diagnostic sources are unchanged. Only the Node
help text changed. Real boot reached KI603 system 514 with 64 job slots.
The historical 2026-11-25 boot showed 8002 pages free, a monitor prompt
in about 20 seconds and a complete acceptance test in about 25 seconds.
Offline RPA, RPB and DPB messages are expected. Current timings are not
a performance qualification.

The earlier Termux installation (2026-11-27, a302500, Node.js v24.18.0)
passed the host regression both in staging and as installed, and launcher
help. Original TOPS-10 media were unavailable on that host; no OS boot
or browser acceptance was established. The current build consolidation
was replayed on the development host using Node.js v26.13.1, not Termux.
Historical package and hash remain in the Git history of the former
HOST-PDP10-JS-TERMUX document.

The bundled diagnostic images preserve their original DEC names and
upstream documentation. The full standalone diagnostic harness,
remaining correctness work and device limitations are tracked in the
pdp10-js TODO.md; no new CPU or device features are implied.

## Hardware coverage

### Processor and memory

KI10 instruction-level emulation, not cycle-accurate. One processor.
36-bit words, 18-bit virtual addresses, 22-bit physical addresses,
512-word pages and four banks of 16 accumulators. Physical storage is
hardcoded to 4194304 words (8192 pages) in a JavaScript Array. Number
represents individual 36-bit words exactly; wide operands are split.

Implemented CPU groups (octal):

| Opcodes | Functions |
| --- | --- |
| 000-077 | LUUO/MUUO handling |
| 100-177 | Byte operations, floating point, double-word operations |
| 200-277 | Moves, integer arithmetic, shifts, stack, JRST/XCT/MAP |
| 300-377 | Comparisons, jumps, skips |
| 400-477 | Boolean operations |
| 500-577 | Half-word operations |
| 600-677 | Bit testing and modification |
| 700-777 | Device I/O |

Executive/user and public/concealed modes, page mapping and protection,
PXCT, arithmetic flags and traps, indexed/indirect addresses and
seven-level priority interrupts have implementations. Floating-point
single, double and long formats are present but incomplete and not
fully verified. Opcodes unsupported by the actual KI10 must still trap;
do not introduce later processor instructions as KI10 workarounds.

### Device inventory (octal I/O addresses)

| Device | Address | Current implementation / limitation |
| --- | --- | --- |
| APR | 000 | Arithmetic processor control, data switches, clock; timer reset and I/O reset incomplete |
| PI | 004 | Priority interrupt controls and status; accuracy audit needed |
| PAG | 010 | KI10 pager and processor serial number 514; accuracy audit needed |
| PTP | 100 | Constant only, no paper tape punch handler |
| PTR | 104 | Stub; DATAO affects panel address/operating switches, no paper tape input |
| TTY | 120 | Single CTY, busy/done and interrupts; raw Node characters, browser VT52 |
| LPT | 124 | Handler and host output callback exist; dispatcher case commented out |
| DPC | 250 | RP03 read/write, seek, recalibrate, DMA and interrupts; four online drives |
| MTC/MTS | 340/344 | TM10B, three units, SIMH tape reads/compare/spacing/rewind; partial, no writes |

RP03 nominal geometry: 406 cylinders, 20 surfaces, 10 sectors per
track, 128 words per sector = 81200 sectors and 10393600 words per
drive. DMA control words support 18/22-bit addressing. Ordinary writes
modify the RAM cache and, in writable mode, synchronously update the image; controller read-verify and write-header commands
are incomplete. Only dpa0.dsk through dpa3.dsk are online in the
current controller.

TM10B models record/file spacing, read and compare commands, rewind
and core-dump packing. Controller status, concurrency, unload and
error behavior need verification. Original KLAD BACKUP tape restore
passes; other tape operations remain unqualified.

Not implemented: DECtape, Type 340 and Type 30 displays, drum
storage/controllers, card reader, multiple terminal lines / DC10,
RH10/RH20 Massbus and RP04/RP06, networking, KA10/KL10/KS10 variants,
multiprocessor operation. These are inventory gaps, not commitments
to implement every device.

## Persistent RP03 sessions

Source c6f9e05 adds opt-in Node --writable and browser ?writable
with the OpenBSD httpd/slowcgi disk CGI. Modified byte ranges are
written synchronously and fsync completes before success. Exclusive
session locks protect writable images. Use private copies of reference
media. Log out of TOPS-10 before closing the writable session. Browser
Close writable session releases locks; Node Ctrl-] exits the host.
On 2026-12-28 the user confirmed BASIC save, session close, restart
and program reload under TOPS-10 6.03A. JavaScript syntax and C99 CGI
syntax checks passed. Automated host qualification passes on Linux (Charybdis), including
DMA across cache blocks, restart, exclusive locks, bounds and injected
write/fsync failures. The CGI protocol and fault-injection tests also
pass on OpenBSD (Alekto). Source bbb3ca5 and testkit 0d7c6a37.
Failed session acquisition cancels clock timers; unauthorized CGI
release returns 403. Failed synchronization reports an error but does
not roll back written bytes. CGI tests invoke the executable directly;
full httpd/slowcgi integration was not automated.

Node.js 24.24.0 is installed on Alekto. The complete native Node and
CGI host regression passes on Linux and OpenBSD with emulator 38ff640
and testkit 3a96e4d5. Browser REBOOT now reloads the bootstrap after
CPU reset, rejects active RP03 transfers and guards pending main
callbacks. The RP03 completion callback spelling is corrected.
Focused restart tests pass, as does real TOPS-10 6.03A boot, login
and SYSTAT on Charybdis. Interactive browser reboot and full hardware
reset semantics remain unqualified.

### Fatal emulator shutdown

The shared panic() handler stops instruction execution immediately and
unwinds the failing operation. Both writable hosts already fsync each
completed write before reporting success, so no additional write-back
cache flush is needed. An interrupted DMA range is not committed from
an inconsistent cache. Guest filesystem buffers and unacknowledged
writes are not guaranteed durable; this is not a guest OS shutdown.

Node cancels timers, ignores outstanding read completions, releases
image locks and restores the terminal in CLI mode (exit status 1).
Browser panic stops the CPU and clock, releases the writable session
through the existing CGI, reports the error and requires a page reload
to restart. A failed release is reported and may be retried with Close
writable session. No guest media are changed in read-only mode.

Charybdis: host regression includes a forced bounds panic after durable
DMA, release/reacquisition of image locks and prevention of restart.
The browser test uses the classic scripts with a mocked CGI transport,
including release failure/retry. Real TOPS-10 6.03A boot, login and
SYSTAT pass. Live browser panic and native CLI exit status have not
been independently exercised; existing CGI storage regressions pass.

### DBKAH clock/PI correction (2026-12-28)

The original DBKAH manual and source describe a standalone PI test
that repeatedly dismisses clock interrupts while executing an indirect
jump loop. See the KLAD archive dbkah.txt and dbkahm.mac (INDPI macro)
and the independent SIMH KI10 implementation (dev_apr, check_irq_level).
The clock flag plus enable and nonzero PIA constitute a level request.
Previously the JS interrupt queue consumed it after the first delivery,
leaving DBKAH spinning at 036416 with APR 003001 and an empty queue.
The shared PI selector now samples the asserted clock request directly;
APR CONO clears the clock flag only when commanded, and disabling the
interrupt does not clear the flag. JEN releases the held PI level but
does not acknowledge the device request.

The focused host regression failed before the change (one delivery
rather than three), then passed including disable, re-enable and clear.
Bundled standalone DBKAH at its documented entry 030000 completed
three iterations through the end branch at 041111 back to 030057
without HALT, in 73586 observed instructions (Charybdis, exploratory
run). Host/CGI regression and real TOPS-10 boot/login/SYSTAT pass.
The earlier DIAMON transcript returned for DBKAA, DBKAB and DBKAD-DBKAG;
DBKAC was not found and must not be counted as a pass. Restoring SUBUSR
in addition to SUBRTN, DIAMON and KLDDT still reproduced DBKAH's user
mode illegal instruction at PC 030707 before the clock fix. User-mode
qualification and DBKAI/DBKDA investigation remain open. The standalone
result does not establish full DEC diagnostic acceptance.

### DBKDA long floating-point multiplication correction (2026-12-28)

Standalone DBKDA exposed an erroneous nonzero second result word at
032124 (FMPL 1,3): AC1=744124202161 and E=730436507430 produce
301570431576,000000000000 (octal). Both the DEC self-check and SIMH
KI10 agree. The shared long-result writer must determine the low
exponent (high exponent minus 27) before wrapping the high exponent
into its eight-bit field. The low word is zero when its exponent
cannot be represented; the high-word fraction and overflow/underflow
flags remain intact. This also applies to FADL and FSBL through the
shared writer.

The host regression reproduces the original failure and then passes
17 SIMH-derived FMPL vectors covering the original operands, both
signs and exponent boundaries (both words and arithmetic flags).
Runtime syntax checks, host/CGI regressions and real TOPS-10 boot,
login and SYSTAT passed. Standalone DBKDA replay advances to
032125 (FDVL 1,3), where AC1=670332322361, AC2=040771076556 and
E=164205366111 must trigger divide check without modifying either
accumulator. The independent SIMH run confirms this next defect.
DBKDA is not yet a diagnostic pass. DBKAI reached its banner but
completion was not established. The DBKAH user-mode trace identifies
DATAI APR,1 at 030707 with USR set and IOT clear; this requires
startup-contract investigation rather than relaxing I/O privilege.

### DBKDA long floating-point division correction (2026-12-28)

FDVL at 032125 must leave both accumulators unchanged and set divide
check when the unsigned dividend fraction is at least twice the
divisor fraction, including a zero divisor. The previous implementation
used double-precision operand decoding and a quotient-based check
that could miss this boundary. FDVL instead consumes the two 27-bit
fraction fields; AC+1's sign and exponent are ignored. The new
implementation divides using two exact integer limbs, produces a
normalized quotient and an unnormalized remainder with independent
exponents, and does not allocate arbitrary-precision integers.
The remainder retains the dividend sign.

The host regression fails before the correction and passes afterward:
44 SIMH KI10 reference vectors cover the DBKDA operands, divide-check
boundaries, non-normalized input, signs, quotient/remainder and flags.
An additional deterministic sample of 2000 arbitrary 36-bit operand
triples agrees with SIMH for both accumulators and arithmetic flags.
Runtime syntax, host/CGI regressions and real TOPS-10 boot, login and
SYSTAT passed. Standalone DBKDA advances to FADL at 032130 (AC1=737706164201,
AC2=440044733306, E=665463046004). DEC and SIMH both expect
666146114007,056777776143; JS produces 666146114007,056777776144.
This is the next unresolved defect, not a full diagnostic pass.
