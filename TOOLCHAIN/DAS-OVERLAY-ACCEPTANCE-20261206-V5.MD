# DAS V5 overlay end acceptance

2026-12-06. Scope: PDP-6 SIMH, D6FS, native DAS only. TSFS/DTFS
excluded explicitly; MEMFS not a minimum-memory target. Host DAS
phase-pair semantics unchanged. No non-SIMH guest qualification.

## Correctness repairs

V4 opened its overlay before closing inherited stdin/stdout.
Without inherited stdin, OPEN could return descriptor 0, which
setup closed. Both concurrent children failed. Release the two
unused stream slots before acquiring the overlay descriptor.
V4 also exhausted its reserved 1024-word stack at eight nested
macro invocations; separate tests reproduced include exhaustion.
Crash leftovers made subsequent scratch creation fail.

V5 uses a 25-entry explicit expansion frame array (400 words):
main file + eight include + eight macro + eight repetition levels.
A single buffered source reader suspends parent read-ahead by
rewinding only unread words and saves decoder state. Macro and
iterator metadata are bounded arrays. The resident FILE table
grows from 12 to 13 entries. Independent depth test scratch
directories prevent one failing case contaminating the next.
No supported nesting limit is reduced.

## Size (decimal 36-bit words)

Resident stage TEXT 1746; linked image 2476. BSS 11775 including
10400-word overlay window. Stack 1024, origin 16. Logical extent
15291; rounded user extent 15360. Separate U-area 328. Total
directly owned peak 15688; remaining 696 to 16384.
Overlay TEXT: layout 10111, prepare 1905, emit 10379, finish
8562, cold 10004, setup 1134. All overlay DATA/BSS zero.
DOVL01 42123 words, base 007433 octal, identity 211716421274 octal.

## Actual SIMH results

| Suite | Probes | Observed exits | Max stack |
| --- | ---: | ---: | ---: |
| Plain stress | 48/48 | - | - |
| Observed stress | 63/63 | 26 | 643 |
| Observed standard regression | 25/25 | 13 | 777 |
| Installed public command | 28/28 | 14 | 778 |

53 observed process exits, each VM 15360 and direct owned peak
15688, all bad=0. Stack includes startup. Max 778 leaves 246
reserved stack words. Instrumented SIMH is a private read-only
observer build; ordinary simulator also passes. Kernel maps are
byte-identical to the frozen clean DAIMOS 5ddb81d3 guest.
Combined 8 INCLUDE + 8 REPT + 8 macro levels, eight iterators,
18 conditionals, multiple REPT iterations, ASCII7/SIXBIT source
resumption, distinct simultaneous process slots, correct DXR/DOBJ
outputs, controlled depth errors and scratch cleanup passed.
The seven loader CPU tests pass including bad payload/header/
directory, truncation and failed parent restoration. These loader
tests exercise target machine instructions with a test monitor;
they are not full kernel filesystem fault injection.

## Build and installation

make native publishes das.dxr and DOVL01 after strict 15360-word
packer gate and manifest relink verification. The published pair
is byte-identical to the stress-tested V5 pair. DAIMOS D6FS root
packaging installs /OPTION/BASE/EXEC/DAS and the matching read-only
/OPTION/BASE/LIBEXEC/DAS/DOVL01; no native DAS1/DAS2 files. Guest
listing and ordinary PATH command passed. Fresh installation
runner performs actual boot build and compares the installed
build products against the accepted pair. The production source
packaging change is also in the current DAIMOS checkout; its
concurrent DSH changes were not part of this guest qualification.
Legacy native reference build targets and host DAS2 remain.
No shared prefix installation and no git commit by this task.

The native user manual and README describe the new implementation.
SIXMD validation passes. The installation guest used the previously
built manual; updated text was validated on the host, not reread
with MAN in the guest. The process-slot naming scheme is not an
atomic exclusive-create guarantee. Abrupt termination may leave
scratch files. Arbitrary backing mutation, all low-memory startup
and shared/transient allocation costs, compaction/swap and exhaustive
failure injection are not certified by these tests. No claim of
an unconditional global physical bound or measured performance
improvement; runtime profiling and further RAM reduction are
separate engineering tasks.

## Evidence

/home/theseus/tmp/das-acceptance-20261206-v1.9Vn4eJ
Plain stress: iterative-guest-v1/guest-v1/run/results.tsv
Observed stress: iterative-observed-v1/guest-v1/run/results.tsv
Observed regression: iterative-regression-v1/guest-v1/run/results.tsv
Installed command: install-v5/guest-v1/run/results.tsv
Each guest log is in its run/simh.log. Loader: loader-v1.log.
Production pair: native-publish-v1/das.dxr, native-publish-v1/DOVL01.
Testkit: tests/validation/das-acceptance-20261206-v1,
including install-run-v5.sh.
SHA256:
- das.c: aebbc1b5cc03baedaf10d878e19e2dfe0feb943509cab6e377f3757a0cfcf781
- das_native_runtime.h: fd1c47bf6023807616e0e28bf380c2868c2903d344970814bce9c5acf62586c1
- das.dxr: 872daeeaf6fb385848627c259c92a557799d75b82223518095044e8a350c2574
- DOVL01: 25c11778af6d0fb3775c8c028d71651ea951a8a6a4556d9be34ed35393e063e4
