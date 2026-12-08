# DSH shared lexer paths and smaller parser window (V81)

Private V80-derived minimal shell, frozen grammar and resource limits.
A single token-limit check at the outer token boundary precedes either
one- or two-character operator consumption. Spaces and comment-only
suffixes still do not consume tokens. Reuse the same append path for
escaped and ordinary unquoted characters. Inside quotes, select the
literal flag once, set the quote mask once, then append once. Unknown
double-quote escapes preserve the backslash and do not consume the next
character. An empty quoted fragment is identified by the existing
quoted token flag; no separate fragment boolean. Preserve the empty
quote marker and the old error position on failed word/limit checks.
No code reloads introduced; startup and interactive windows unchanged.

| Measure | V80 | V81 |
|---|---:|---:|
| Combined parser/lexer TEXT | 1865 | 1806 |
| Pinned parser window | 1868 | 1809 |
| Initial VM words | 11122 | 11063 |
| PS logical VM | 12288 | 12288 |

Intermediate quotation-only build 1840 TEXT; shared append 1831;
common token boundary 1806. Exact V79 parser control and V80 dispatch
control reproduced. Image 017465 unchanged, BSS 004055 -> 003762
(octal); three spare parser words preserved. Both DOVL02 manifests
validate; strip/no-strip identical. Deficit 823 words to 10240.
Since V79: -174 words; vs V54: -962 words. No rounded initial-page gain.

103603 exact V79/V81 host lexer comparisons: count, fill, count-only,
all payload words and canaries, status and error position, all token
limits in fixed cases, short exhaustive sequences and random lines.
GCC/KCC native SIMH each PASS 989 comparisons. First native harness
link lacked __test_exit, corrected fixture and reran; no compiler or
lexer defect. The full V63 differential matrix on V81 passes 166867
cases, 32955 parsed, 59909 subtree relocations and 362773 negative
checks, plus native GCC SIMH/AAP. AAP same whole fixture as V79:
2102252 -> 2095996 instructions (-0.30%); includes unchanged reference
parser and checks, not wall time. Both live minimal GCC/KCC kernel
suites 120/120 each, both media CLEAN; PS 12288 not peak proof.

V81 exact replay fixture in daimos-testkit/tests/experiments/
dsh-v81-replay-20261207 freezes only four changed assembler inputs,
reuses sixteen unchanged V79 inputs, rebuilds host DLINK and actual
KCC libc archive and checks both original hashes. Fresh replay PASS
with and without STRIP, no original experiment scratch dependency.
Matched tools and sibling DAS packer still required.
DXR SHA256 e877ce6392256e5bce99cdb0003c435d74656985892c25feefc725bb9fd2ef85
Bundle SHA256 f07ccd5e3e2d5c62ef08a36d0171fd8ec2c9470fdf35a17d41493697fb70edc1
Testkit daimos-dsh-lexer-20261207-v81.c, daimos-dsh-lexer-link-
20261207-v81.py, daimos-dsh-lexer-test-20261207-v81.c/.sh;
reuse parser-cursor-test V79 for the full parser matrix.
Evidence HOME/tmp/dsh-lexer-v81.sPf9jm, dsh-lexer-link-v81.9uqd61g9,
dlink-strip-dsh-v76.wayacbb3, dsh-lexer-test-v81.hJf4Et,
dsh-parser-cursor-test-v79.DsGD2f, edcore-dsh-live-v4-gcc-off.B8lUiH,
edcore-dsh-live-v4-kcc-off.zarPNU, dsh-v81-replay.k1zavb5l,
dlink-strip-dsh-v76.v9q88few.

V54 remains accepted. Standard profile, native KCC shell, full pressure,
no-reload observation and production source integration remain open.
No install or commit.
