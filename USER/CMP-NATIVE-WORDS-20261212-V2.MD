# CMP native word comparison and resource profile (2026-12-12 V2)

Resource measurements superseded by COMPACT-STREAM-UTILITIES-20261212-V3.MD;
the interface and V2 evidence below remain historical.

CMP compares raw 36-bit words without interpreting S6REC headers or
padding. The authoritative command manual is DAIMOS/userland/manual/
CMP.SIXMD. V1 implements first-difference reporting, all differences
(-L), silent status (-S), either input from stdin and independent
unsigned decimal word skips. The two stdin operands and combined
-L/-S are rejected. Positions are zero-based relative to the remaining
streams. EOF before a requested skip is a difference. Equal streams
return 0, differences 1, invalid usage and I/O failures 2.

## Implementation

Two independent 16-word buffers preserve unconsumed short-read data;
the previous two 32-word buffers incorrectly treated differing short
read sizes as different lengths. Skip consumes words rather than
requiring seek, so the same semantics apply to pipes. No heap, new
kernel interface or Policy mechanism. The existing native option
scanner, reader initialization and text output/sink helpers are reused.
Silent comparisons need no output sink. The shared full-word numeric
parser in s6-number-v20261212-1.h is extracted unchanged from the
native utility implementation. The seven affected numeric utilities
(SLEEP, FACTOR, PRIME, BENCH, RAND, SEQ, MKFIFO) link to identical DXRs
before/after extraction under both GCC and KCC (14/14); all 23 existing
native-tool host tests pass.

V2 retains the two-buffer design and uses signed bounded counts and a
countdown comparison loop. Compute mismatch position only when needed
in source; generated GCC code still increments a position register.
The GCC linked size is unchanged from V1; KCC saves seven image words.

## Acceptance and measured resources

Host CMP suite: 36/36. Both source-built binaries pass DXR validation.
SIXMD check passes. The matched 96KW PDP-6 SIMH fixture (GCC kernel,
V385 DSH) passes all 44 probes, including 19 per compiler, baseline and
fixture checks. Tests include real pipes, exact redirected octal listings
and diagnostic records, empty/silent output, EOF, full-width skip and
overflow, and CLEAN D6FS shutdown. The host fixture exercises unequal
short reads and injected read/write/close failures. No system-wide
release or hardware acceptance is claimed.

The V28 read-only instruction/VM observer binds the ordinary DXR2 images
using immutable unrelocated TEXT word pairs. The V1 signatures were
checked against the fixture's plain executable images; only expected CMP
images matched. V2 rebuilds the observer with the actual candidate maps
and image words. 39 observed launches in the final suite: seven old
CMP, sixteen each new GCC/KCC. No guest or installed simulator change.

All sizes are native 36-bit words (decimal):

| Build | TEXT | DATA | BSS | Observed stack max | Logical VM peak |
| --- | ---: | ---: | ---: | ---: | ---: |
| Old GCC | 916 | 1 | 45 | 118 | 2048 |
| GCC V2 | 1665 | 1 | 46 | 149 | 3072 |
| KCC V2 | 2225 | 1 | 45 | 154 | 4096 |

Stack occupancy includes startup arguments (SP max minus initial VM
minus 1025 boundary, i.e. SP max - (initial VM - 1025)). All runs have
zero observed heap growth and no invalid BRK/stack samples. Observed
maxima are not formal bounds. The 1024-word stack reserve is unchanged.
The observer owner-associated MM peak is 2376/7496/8520; the new builds'
extra 4096 beyond logical VM and 328-word U-area is not assigned to
private CMP storage by this measurement. Do not equate this owner sum
with steady-state program RAM.

Matched equal-file comparison: 1320 raw words from D6FS.

| Build | Sampled user instructions |
| --- | ---: |
| Old GCC | 15364 |
| GCC V1 | 20365 |
| GCC V2 | 17478 |
| KCC V1 | 28722 |
| KCC V2 | 21624 |

V2 improves the initial GCC candidate by 14.2 percent and KCC by
24.7 percent. Relative to the old GCC comparison path, final GCC
uses 13.8 percent more instructions and one additional KW logical VM.
The feature and correctness expansion dominates the 32-word buffer
saving. Counts exclude kernel/device time and are not wall-clock or
hardware timing. Further shared libc size work is not part of this
per-utility task.

## Evidence

Tests are owned by daimos-testkit:
tests/host/cmp-v20261212-1 and tests/validation/cmp-v20261212-1.
Make targets test-cmp-v20261212-1 and test-cmp-native-v20261212-1.
The native driver requires explicit matched kernel fixture, shell,
baseline and candidate DXRs and the observer simulator. Existing
daimos-dsh-vm-observer-20261207-v28.py supports plain DXR binding.

Evidence under HOME/tmp/cmp-v20261212-1.xH8JNZ: base, gcc, kcc,
gcc-v2, kcc-v2, observer-v2, native.log, native-v2.log and the 14
before/after numeric-tool DXRs under reuse-gcc/reuse-kcc. Final guest
evidence HOME/tmp/edcore-dsh-live-v4-gcc-off.SIWFSZ.

Old GCC DXR SHA256:
95d45d19b64cb442ba7157de5485dfc9c4ee671691eaca4e76b77e860789a4e5.
GCC V2 DXR SHA256:
5bba53c1341594e52f1c5a5b9ea1d14ec9478f0e05b2dcdbba5f8e03d5ab3f72.
KCC V2 DXR SHA256:
dc0c200ec38299b4bc45354243cfb9a2149a485ad7866744b39bd625c4c85435.

Individual CMP scope complete on the tested fixture. Production image
installation, commit and integrated release acceptance remain separate.
