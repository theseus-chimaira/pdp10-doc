# Compact CAT and CMP stream utilities (2026-12-12 V3)

This optimization supersedes the resource measurements of the accepted
CAT and CMP V2 reports. Their command interfaces and manuals are unchanged.
The primary objective is to reduce resident initialized code/data and
cross a logical VM allocation boundary, then improve execution speed.

## Shared library design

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

## Linked size and observed logical VM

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

## Matched performance and functional acceptance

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

## Reproducibility

Use the existing daimos-testkit host/native drivers in
tests/host/{cmp,cat}-v20261212-1 and tests/validation/{cmp,cat}-v20261212-1.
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
