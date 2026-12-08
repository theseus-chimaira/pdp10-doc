# DSH shared stdin and S6REC READ (V90)

P0 correctness repair in the regular DSH and libc sources, and in the
V89-derived private compact IR candidate. No new hand-written assembler,
kernel ABI, reader-structure layout, language limits or stack reserve.
The V64 READ regular-file failure is explained by READCHAR: regular
files reject character I/O, and pipe READCHAR transfers a full native
word rather than decoding S6REC. The old builtin also retried -2 EOF.

## Implementation

`u_text_getpacked_fd(fd,buf,words)` consumes exactly one S6REC record
on a shared nonterminal word-stream descriptor. It shares the header,
length, overflow-discard and padding logic with `u_text_getpacked`.
Read the header alone, then request at most the remaining payload;
short positive transfers are repeated, EOF mid-record is an error.
Do not seek, close, or consume later records. Oversized records are
consumed before failure without overwriting the caller's buffer.
The existing buffered reader layout and API remain unchanged; SOURCE
owns a private file descriptor and retains read-ahead. For nonterminal
stdin the shell main loop selects the exact reader instead of borrowing
future records across evaluation. This also preserves input for children.
The tradeoff is additional READ_WORDS calls for shared stdin; SOURCE
retains buffered I/O. Whole-shell timing and tape motion not measured.

READ selects the actual current FD0 using ISATTY, not startup mode,
so redirection is honored. For files/pipes it reads into the existing
SIXBIT value object, rejects lengths above64, and assigns only after
success. Empty record sets the empty value; EOF, malformed/truncated
record, overlength or I/O error leaves the previous value untouched and
returns1. Terminal path retains character input, lowercase folding,
CR/LF termination; negative result (including explicit cooked EOF)
returns1 instead of spinning. Successful raw terminal path exercised;
interactive cooked partial-line EOF behavior not separately qualified.

## Measurements

| Private minimal candidate | V89 | V90 |
|---|---:|---:|
| Reader TEXT | 150 | 179 |
| Main TEXT | 199 | 197 |
| Executor TEXT | 5017 | 5030 |
| Image octal | 017033 | 017103 |
| BSS octal | 003453 | 003453 |
| Pinned parser window | 1618 | 1618 |
| Initial VM words | 10582 | 10622 |

Net +40 initial for correctness, remaining382 to10240. No BSS increase;
main stdin reader local object removed. Normal/STRIP manifests valid,
same size but distinct archive extraction order. Exact V89 controls
reproduced before replacement. V90 replay verifies all four original
hashes without old scratch directories, using matched tools.

## Qualification

Native GCC and KCC SIMH/AAP exact-reader fixture PASS (20 maximum
transfer sizes, buffered/shared paths, empty,64/65/100 characters,
short transfer, EOF, truncated or invalid header, invalid argument,
I/O failure, guards, exact position and oversized-record drain).
Original full120 probes pass on both V90 kernel variants. Three added
probe assertions initially failed because the test used pipe `|`
instead of `!`, a 208-character fixture command containing a 65-character
operand, then a prefix on a 64-character expansion. Corrected fixtures
use two bounded operands for the 65-character record, split commands,
and print the exact 64-character value without prefix. Original failed
evidence retained, not counted as successful full extended suites.
Corrected focused16 probes plus5 harness probes:21/21 each, normal/GCC
and STRIP/KCC kernels, both CLEAN. Covers redirected READ, multiple
records including empty, unchanged variable at EOF/overlength,
nonterminal script stdin from file and pipe, separate script with
inherited data pipe, raw terminal lowercase input. Current regular
monolithic minimal GCC and KCC source builds also pass21/21 each,
CLEAN. Regular GCC image025042/BSS000337, initial12049; KCC
image033477/BSS000337, initial15406; PS13312/17408 respectively.
Private V90 PS12288, not peak. No installation or commit.

Normal DXR a42c8089300dff1ec1d5ad86d6dfadbfec2190267020634b937f964552ca3501
Normal bundle 0a057313cbe974f87f6a8136ac6273f984afa9e2fa79215340bc9d555a088853
STRIP DXR 5157e4a5701d13d59d0d3453c3178726586f3c727c28af94f8a736d9e1763d58
STRIP bundle 7a62d6fe2ab0c14053a4127c161b91220efbe8fb9c33bcdbe1b12f8037f35c5d

Testkit daimos-text-shared-read-20261208-v90.c/.sh,
probes/daimos-dsh-read-20261208-v90.txt, daimos-dsh-read-link-
20261208-v90.py, private main/executor source and replay-v90.
Evidence HOME/tmp/dsh-read-v90.3Cw1U3, dsh-read-link-v90._ec86a4d,
dlink-strip-dsh-v76.lqb778sv, text-shared-read-v90.BhbWoW,
dsh-production-read-v90.KCBzJB, dsh-v90-replay.yd3gjhuf,
dlink-strip-dsh-v76.d1z4r3pj, edcore-dsh-live-v4-gcc-off.BQgdws,
edcore-dsh-live-v4-kcc-off.Rxgnpc, edcore-dsh-live-v4-gcc-off.G48MN1,
edcore-dsh-live-v4-kcc-off.gvhngw. Old probe diagnostics
edcore-dsh-live-v4-gcc-off.JfQjis and kcc-off.DtTxe4, intermediate
gcc-off.dGiSws and kcc-off.eLLgoo. Production compact IR integration,
full pressure, standard, native KCC compact shell, exact no-reload
observer, DTFS/TSFS and the remaining P0 kernel gates open.
