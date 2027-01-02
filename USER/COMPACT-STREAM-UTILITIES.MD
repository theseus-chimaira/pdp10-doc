# CAT and CMP native stream utilities

CAT and CMP share the compact stream library; the authoritative user
manuals remain in DAIMOS/userland/manual. The current build uses
`STREAM_COMMON`, `libc/syscall-select.awk`, `libc/s6-getflags` and
`u_cmp`. The following records preserve the historical design and
qualification, including earlier resource measurements superseded by
the compact implementation. Historical image and observer identities
remain unchanged. The current test targets are `test-cat`, `test-cmp`,
`test-cat-native`, `test-cmp-native` and `test-cat-profile`.

## Ordinary LIBC word transfers and DD

The ordinary LIBC `u_write_words_count` returns the number of native
36-bit words successfully written, advancing through positive partial
writes and stopping on zero, error or an invalid returned count.
`u_write_words_all` retains its complete-write status contract by
checking that count. The compact CAT/CMP assembly implementation is
unchanged. DD uses the counted helper for partial-transfer statistics,
checked decimal operands and signed seek offsets, and a bounded
32-word buffer independent of logical input/output block sizes.
The DD manual defines the command interface. `test-dd` and
`test-dd-native` cover the implementation. On 2026-12-30 the host
DD/CAT/CMP suite passed 183 cases; native GCC/KCC DD passed 16 probes
on each of PDP-6 DCS and KA10 CTY.

The 2026-12-31 DD pressure review keeps input/output descriptors in
the two halves of one word, and the diagnostic descriptor and ownership
bits in another. Valid descriptors are bounded by SYS_RUN_FD_MAX.
The transfer chunk is a signed integer bounded by the 32-word buffer;
block sizes, remaining counts and transferred words retain full width.
No change to the command interface, seek checks or partial-write
accounting. GCC -Os PDP-6 DD has no compiler spill slots (formerly two),
TEXT falls from 530 to 521 words, and its stack frame from 48 to 46
words. KCC KA10 TEXT remains 738 words; its frame grows by one word.
Ten host DD cases cover transfers, errors, upper descriptor indices
and owned/borrowed close behavior. Native acceptance on PDP-6 and KA10
again passed 16 DD probes per machine with GCC and KCC executables.
Execution time has not yet been measured against the old implementation.

## Compact shared stream implementation

Historical record: Compact CAT and CMP stream utilities (2026-12-12 V3).

This optimization supersedes the resource measurements of the accepted
CAT and CMP V2 reports. Their command interfaces and manuals are unchanged.
The primary objective is to reduce resident initialized code/data and
cross a logical VM allocation boundary, then improve execution speed.

### Shared library design

The existing syscall-select-v1.awk selects seven required veneers from
the authoritative syscall.s: exit, open, close, read/write words,
writechar and procctl. No duplicated UUO definitions. CAT and CMP link
the same compact stream profile (userland/Makefile STREAM_COMMON_V3),
instead of extracting the full u.c object from the ordinary utility
archive. Reuse existing native puts, put-s6, put-uint, put-octal and
uint-s6 assembly members as needed. The stream profile omits unused
string conversion, dirent and sink-flush code; it buffers only short
reports. Its 22 data-word sink holds132 characters, sufficient for
the maximum102-character RUN argument plus existing diagnostic labels.
Data streams do not use that sink. Ordinary libc clients retain their
previous sink and all general-purpose functions.

The shared flag-only parser s6-getflags-v20261212-3 accepts a packed
alphabet of up to six short flags. Each alphabet position maps to a
flag bit; grouped flags can span multiple SIXBIT words. Stop at the
first operand or '--', treat '-' as an operand, preserve recognized
flags on error for silent diagnostic policy. The existing general
getopt implementation remains available for commands with option
arguments. This specialization avoids its larger descriptor and
per-option cursor overhead.

Native write-words-all-v20261212-3.s implements the existing complete
write contract using pointer/count advancement for partial positive
writes and failure on zero/error/overreported writes. The C reference
remains in u.c. CMP uses word-equal-prefix-v20261212-3.s and
s6-decimal36-v20261212-3.s; their portable reference entries are in
stream-words-v20261212-3.c, reusing the existing bounded numeric parser.
The full unsigned decimal specialization bounds the accumulator by
floor((2^36-1)/10) and the last allowed digit before shifting/adding.
The equal-prefix helper returns the first unequal index or full count;
the caller retains independent short-read buffers and mismatch reporting.

CAT coalesces the already validated S6REC header with the first
payload transfer. Formatted file/pipe output splices whole left-aligned
SIXBIT words, tracking pending bits instead of six individual character
operations. It discards unused input padding only when formatting;
plain validated -6 copying still preserves the exact input words.
TTY output remains character-based. Use signed bounded record lengths
and counts (24-bit S6REC length). The legacy u_text_copy_line adapter
is retained as a separate archive member and no longer linked by CAT.
Both input and output stream buffers remain bounded at16 words each.
No line-sized buffer, utility heap, new kernel interface or Policy change.

### Linked size and observed logical VM

All sizes are decimal native 36-bit words.

| Utility/compiler | V2 image | V3 TEXT | DATA | BSS | V2 VM | V3 VM |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CMP GCC | 1666 | 973 | 1 | 25 | 3072 | 2048 |
| CMP KCC | 2226 | 1297 | 1 | 24 | 4096 | 3072 |
| CAT GCC | 1764 | 981 | 1 | 24 | 3072 | 2048 |
| CAT KCC | 2326 | 1318 | 1 | 24 | 4096 | 3072 |

Each saves one KW logical VM, retaining the existing 1024-word stack
reserve. CMP V3 maximum sampled stack134/140 words (GCC/KCC), vs V2
149/154. CAT V3 stack by raw/-6/-NE GCC85/92/125, KCC89/96/131.
These include startup arguments and are observed maxima, not formal
bounds. Zero observed heap growth. Owner-associated peak sums include
the separate328-word U-area and may include another4096 transient
words; this previously observed extra allocation remains unattributed.
Do not treat that sum as private program RAM. No invalid stack/BRK
samples. No change to memory admission, the observer or the guest kernel.

### Matched performance and functional acceptance

Qualified 96KW PDP-6 SIMH fixture, GCC kernel and V385 DSH. Same
1320-word input workload and exact word comparisons used by V2.
CMP compares two equal D6FS files; CAT copies65 S6REC records from
D6FS to MEMFS, including a1000-character line. The -NE output totals
1385 words. Sampled user instructions (not elapsed time):

| Mode | GCC V2 | GCC V3 | KCC V2 | KCC V3 |
| --- | ---: | ---: | ---: | ---: |
| CMP equal | 17478 | 13757 | 21624 | 17308 |
| CAT raw | 3567 | 3557 | 4684 | 3829 |
| CAT -6 | 14243 | 11566 | 18958 | 14900 |
| CAT -NE | 302973 | 132191 | 416789 | 165499 |

V2 numbers are the previously documented profiles; the V3 CMP suite
also runs the previous GCC V2 image on the identical input (17477
samples, one fewer than the earlier invocation). The CAT profile
repeats the previous GCC raw image and obtains the same3567 samples.
KCC V2 measurements and the V2 formatted CAT numbers are from the
prior fixture runs. Instruction counts exclude kernel/device time;
do not infer elapsed-time improvement directly. Final GCC CMP also
beats the original pre-enhancement GCC15364-sample comparison path.

Source-linked host CMP38/38; CAT26 command/edge cases plus112 packed
alignment cases. New coverage includes grouped options spanning
multiple words, unknown options after silent flags, decimal prefix
widths across word boundaries, nonzero input padding, numbering and
record-length overflow. V1814 original streaming tests and V369 sink
lifetime tests pass. All four source-built DXRs pass DXRCHECK; CAT
and CMP SIXMD manuals pass. Other ordinary builds ECHO/HEAD pass
link and DXRCHECK smoke tests under both compilers.

Final native suites: CMP44/44 (19 probes per compiler plus baseline
and fixture checks); CAT26/26 each compiler (21 CAT-specific); CAT
profile19/19 (seven copies, seven exact comparisons/cleanup and five
fixture checks). All shut down CLEAN. The existing read-only V28
observer binds plain DXR2 immutable word pairs. Compared both sets
against111 plain fixture/candidate images; only expected images match.
39 observed CMP launches, seven CAT profile launches. The old GCC
CMP image serves as the exact-output comparison reference in its suite.
Host fault injection exercises C reference paths; native tests execute
the actual assembly implementations in the guest. Full hardware and
release acceptance remain separate.

### Reproducibility

Use the existing daimos-testkit host/native drivers in
tests/host/{cmp,cat} and tests/validation/{cmp,cat}.
Run the CMP native driver with the previous GCC V2 as CMP_BASE_DXR
and final candidates as CMP_GCC_DXR/CMP_KCC_DXR. Run CAT native per
compiler and CAT profile with the previous GCC CAT as CAT_BASE_DXR.
Reuse V28 plain-DXR observer with corresponding linked maps and
symbols u_cmp_v1 and cmd_program_CAT; select the matched fixture
manifest and distinct DCS/GE ports. No production installation.

Evidence HOME/tmp/stream-opt-v20261212-3.eJ573U:
gcc/kcc userland/program/{CMP,CAT}.dxr and maps, cmp-native-v3.log,
cat-native-gcc-v3.log, cat-native-kcc-v3.log, cat-profile-v3.log,
cmp-observer-v3 and cat-observer-v3. Guest evidence roots under HOME/tmp:
edcore-dsh-live-v4-gcc-off.zaUulv (CMP), .F7ucMn (CAT GCC), .bHuScS
(CAT KCC), .H0mYmI (CAT profile).

Final SHA256 (confirmed after rebuild):

* CMP GCC: 2b2b7a9443a9384e5e71f68604a87a04ac2f6987a55123e24a76bdd018695f18
* CMP KCC: 5387996cb228fcdda96b75dce2edbb88ad014b44ea6b5ef9384fbbf58d629fc2
* CAT GCC: 35406607c54c742dc36a417839d7ce710b15a51f71b018b3256f984f9ad1e220
* CAT KCC: f358f8185af52787d4a2df622ac6c86bd007e1193a7e57eb459c4f061f7a302b

Both per-utility optimization tasks complete on the tested fixture.
No production install, commit or integrated release qualification.

## CAT stream implementation and qualification

Historical record: CAT native stream implementation and measured costs (2026-12-12 V2).

Resource measurements superseded by the compact shared stream implementation section;
the interface and V2 evidence below remain historical.

CAT V20261212-1 is the native word-stream and S6REC implementation.
The command manual is owned by DAIMOS/userland/manual/CAT.SIXMD.
Raw word copying is the file/pipe default; terminal output defaults to
S6REC decoding. Formatting is streaming, using 16-word input and output
buffers. There is no utility heap allocation or line-sized buffer.
The shared short-option scanner, decimal formatter and complete-word
write helper are reused. No new kernel interface or Policy mechanism.

### Native acceptance

Source-built GCC and KCC executables each passed 21 CAT-specific SIMH
probes (26 including fixture checks) on a qualified 96KW PDP-6 GCC
kernel/V385 DSH fixture, with CLEAN D6FS shutdown. The 21 source-linked
host command cases, three V1814 streaming groups and SIXMD check passed.
These are not full 0.9 or 32KW system acceptance tests.

### Matched native resource profile V2

Reuse the V28 read-only instruction/VM observer, extended to bind two
unrelocated immutable words in an ordinary DXR2 to the matching image.
The three signatures were compared against 104 plain fixture/candidate
images; only the expected old CAT (including its duplicate), GCC CAT
and KCC CAT matched. The seven observed launches matched the test order.
No production simulator, guest kernel or executable was modified for
the measurement. The testkit owns the profile driver and observer.

Input: 65 S6REC records, one 1000-character line and 64 100-character
lines, totaling 1320 words. Numbered/marked output totals 1385 words.
Read from D6FS and write to MEMFS, compare every output word against the
fixture and remove the result before the next test. All 19 probes pass
(seven CAT invocations, seven compare/cleanup probes, five fixture
checks). The initial profile filled the 4096-word /TEMP MEMFS by
retaining results; it is not acceptance evidence. The corrected test
passes and shuts down CLEAN.

All sizes below are decimal native 36-bit words.

| Build | TEXT | DATA | BSS | Peak logical VM |
| --- | ---: | ---: | ---: | ---: |
| Previous GCC CAT | 1563 | 1 | 45 | 3072 |
| GCC V1 | 1763 | 1 | 45 | 3072 |
| KCC V1 | 2325 | 1 | 45 | 4096 |

| Build / mode | Observed stack occupancy | User instruction samples |
| --- | ---: | ---: |
| Previous GCC, plain S6REC | 85 | 12387 |
| GCC, raw | 98 | 3567 |
| GCC, -6 | 106 | 14243 |
| GCC, -NE | 135 | 302973 |
| KCC, raw | 100 | 4684 |
| KCC, -6 | 110 | 18958 |
| KCC, -NE | 143 | 416789 |

Stack occupancy is the largest sampled SP minus (initial VM - 1025),
including startup arguments. It is an observed workload maximum, not a
formal stack bound. All seven runs retained their initial logical VM
and BRK floor, with zero observed heap growth and no invalid BRK/stack
diagnostics. The 1024-word stack reserve is unchanged. The configured
U-area is 328 words, separate from the user VM. The observer's peak sum
of owner-matching MM extents was 7496 words for the GCC images and 8520
for KCC; each contains another 4096 words beyond VM plus U-area. That
additional ownership/transition cost is not attributed to private CAT
storage by this measurement. Do not equate it with steady-state CAT RAM.

Raw GCC copying uses 71.2 percent fewer sampled user instructions than
the old S6REC-copy path for identical output words. Explicit -6 uses
15.0 percent more; it no longer performs a terminal query per record.
Instruction counts are a speed proxy, excluding kernel and device time,
not elapsed time or PDP-6 hardware timing. The new image costs 200 more
TEXT words but does not cross a GCC logical VM allocation boundary.
Formatted copying is substantially more expensive than raw copying;
its extra work is not required on the default path. No new optimization
or implementation change is made by this profile.

### Reproducibility

Tests: daimos-testkit/tests/host/cat and
tests/validation/cat, including run-profile.sh.
Observer: tests/validation/daimos-dsh-vm-observer-20261207-v28.py,
plain DXR binding V20261212-2.

Evidence roots under HOME/tmp:
daimos-cat-v20261212-1.xaHicu (images and functional evidence),
cat-profile-v20261212-2.MoAI70 (observer, signatures, profile logs),
cat-profile-media-v20261212-2.TR7amS (input and reference outputs),
edcore-dsh-live-v4-gcc-off.q6LVkU (accepted profile and CLEAN check).

GCC candidate SHA256:
65b174bee77cbafe8e642d8dbf5d38508f9a386a8b0e8f91f244d91f12dd1bb9.
KCC candidate SHA256:
f905b42087d4cb3483b684711373006f29c64c6d45ca3533182f52a1b855def5.
Previous GCC CAT SHA256:
e91c0a87321e80deb99afdac645d28098a7b2ea5b5d3723cdc75b61ba2ca9180.

Individual CAT functionality and bounded-resource review complete on
this fixture. No production installation or commit; integrated release
acceptance remains separate.

## CMP word comparison and qualification

Historical record: CMP native word comparison and resource profile (2026-12-12 V2).

Resource measurements superseded by the compact shared stream implementation section;
the interface and V2 evidence below remain historical.

CMP compares raw 36-bit words without interpreting S6REC headers or
padding. The authoritative command manual is DAIMOS/userland/manual/
CMP.SIXMD. V1 implements first-difference reporting, all differences
(-L), silent status (-S), either input from stdin and independent
unsigned decimal word skips. The two stdin operands and combined
-L/-S are rejected. Positions are zero-based relative to the remaining
streams. EOF before a requested skip is a difference. Equal streams
return 0, differences 1, invalid usage and I/O failures 2.

### Implementation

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

### Acceptance and measured resources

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

### Evidence

Tests are owned by daimos-testkit:
tests/host/cmp and tests/validation/cmp.
Make targets test-cmp and test-cmp-native.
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

## Current host regression qualification

2026-12-14: The canonical CAT host fixture passes 26 command and edge
cases plus 112 packed alignment cases. CMP passes 38 command cases;
the runner previously referred to the canonical test-cmp.c while the
source still had its revision suffix. Renaming resolves that path
error without changing any assertions. Native/profile shell syntax
and Make target dry-runs pass. No fresh native boot or resource
measurement was made in this naming pass.

## GREP

GREP compiles a counted SIXBIT pattern once into caller-owned REGSiX
storage and searches packed S6REC records without character conversion.
BRE is the default; ERE and fixed-string modes are selectable. The
capture-free executor is linked from the shared archive. Named input
files use the buffered text reader; inherited standard input uses the
shared exact-record reader to avoid consuming subsequent records on
quiet exit. Current record capacity is 258 SIXBIT characters; larger
records are rejected rather than silently truncated. Exit status is
0 for selection, 1 for no selection and 2 for errors, with quiet-match
precedence. See the native GREP manual for option syntax.

## HEAD and REALPATH shared parsing

HEAD accepts record counts (-N), full-width native logical SIXBIT
character counts (-C), the existing leading positional record count,
standard input and multiple named inputs. The general packed short option
parser borrows its argument view; the numeric helper handles both counted
arguments and packed slices without conversion or allocation. The exact
record-prefix helper reads a header and bounded 16-word chunks without
read-ahead. Logical character mode counts one boundary per complete
record, zero-pads partial payload words, and emits valid S6REC records for
file and pipe output. Terminal output emits the selected characters.
REALPATH shares the flag-only parser for -Q and --.

## SED

SED operates on bounded packed pattern space with the shared REGSiX
compiler, executor and capture support. A positive numeric substitution
flag skips preceding matches without editing the record, then replaces
only the selected occurrence; it cannot be combined with G. The =
command emits the current input record number, including under -N.
The native manuals define the interfaces and status codes.

On 2027-01-01 GCC and KCC PDP-6 native SED, HEAD and REALPATH command
probes passed 80/80, 18/18 and 24/24 respectively. Each session also
passed 14 shell/system probes and final D6FS checks were CLEAN. SED used
a fresh GCC PDP-6 96KW kernel and minimal DSH; HEAD and REALPATH reused
that validated fixture with private repacked media. No KA10, full release
or calibrated timing qualification is claimed. Evidence:
`$HOME/tmp/dsh-consolidation.1zKEgofH` on DevSpace2.

On 2027-01-02 REALPATH also passed 24/24 GCC/KCC command probes
on KA10 64KW, plus 14 shell/system probes and CLEAN D6FS checks.
Evidence: `$HOME/tmp/realpath-ka10.Utbfj5` on DevSpace2. Six further
checks per platform passed in the target file-walk fixture using
production walker, formatter and credential policy with mock VFS
callbacks. These cover distinct mount identities, parent traversal,
and search permissions, not full guest mount or login integration.

On 2027-01-02 HEAD passed 18/18 GCC/KCC command probes on KA10
64KW with a GCC kernel, plus 16 shell/system probes. D6FS preflight
and postflight were CLEAN. The previously built HEAD executables were
reused. Evidence: `$HOME/tmp/head-ka10.gCbC2K` on DevSpace2.

On 2027-01-02 SED passed 80/80 GCC/KCC command probes on KA10
64KW with a GCC kernel, plus 16 shell/system probes. D6FS preflight
and postflight were CLEAN. Previously built SED executables were reused.
Evidence: `$HOME/tmp/sed-ka10.IMBcBn` on DevSpace2.
