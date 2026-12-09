# DSH smaller pinned lexer/parser window (V51)

V51 is a source-matched incremental shell qualification. Current
state: DSH.MD. All remaining DSH work: DAIMOS TODO_USERSPACE.MD.

## Implementation

The lexer uses a common operator classifier at word boundaries and
when emitting operator records. It uses the existing bounded
dsh_line_get directly. Two-character operators retain the original
first-character diagnostic position on overflow. Quote and escape
masks, token limits, count-only and fill semantics are unchanged.

The parser shares the unary/binary node allocation and link sequence,
at the same grammar points as before, preserving the node numbering,
allocation limits and error reporting. The simple-command AND/OR test
looks up a keyword once. An empty stop set needs no keyword lookup.
The AST stride, token representation and in-place ownership are
unchanged.

The selected parser overlay contains 1893 words, down from 1977.
The window shrinks from 1980 to 1896 (3 spare in each case); the
one-shot initializer still fits. The primary bundle shrinks from
2394 to 2310 words, the optional interactive segment remains 434
file words / 426 resident words. Both manifest relinks and final
bundle verification pass. No change to overlay load frequency,
loader contract, stack reservation, kernel or toolchain.

## Matched build and measurements

Private GCC v260, same system and profiles as V50.

| Component | V50 | V51 |
|---|---:|---:|
| Chained minimal image (octal) | 021637 | 021637 |
| Chained minimal BSS (octal) | 004235 | 004111 |
| Initial chained minimal words | 12364 | 12280 |
| Rounded initial minimal extent | 13312 | 12288 |
| Initial standard-111 words | 13958 | 13874 |
| Pinned parser window | 1980 | 1896 |
| Actual parser image | 1977 | 1893 |

The minimal resident code is unchanged in size. Both profiles save
84 initial words; the minimal build is eight words below 12K.
The first two trials used the original window and reduced primary
bundle size to 2334 and then 2310 words. The final window reduction
crosses one APR page boundary.

The source-linked host differential fixture compares retained V50
lexer/parser sources to V51: 156186 inputs/limit combinations, 83860
parsed cases. It compares count-only and filled lexer output, word
payload, token offsets, in-place AST and diagnostic fields, including
malformed syntax and resource limits. Existing grammar, compact AST,
RUN (4225 environment-length pairs per profile), expansion and
job-control host fixtures pass. No new compiler defect found.

| Guest suite | Probes |
|---|---:|
| V42 KCC kernel, chained minimal | 120/120 |
| V42 GCC kernel, chained minimal | 120/120 |
| V44 system, standard-111 | 139/139 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE/functions | 25/25 |
| Total | 414/414 |

Separate matched V50 wide control 10/10. All six sessions orderly
HALT, D6FS CLEAN and no DCS stalls/drops. TX bytes 27397 each full
minimal, 28212 standard, 985 each wide and 1772 nested. V51 shells
use GCC; no fresh KCC-shell or kernel build. V50 actual-terminal and
FG-specific tests were not repeated as separate suites in V51.

| Observed parent metric | V50 | V51 |
|---|---:|---:|
| Wide BRK peak | 14088 | 13064 |
| Wide VM peak | 14336 | 13312 |
| Wide SP max | 12624 | 11600 |
| Nested BRK peak | 14040 | 13016 |
| Nested VM peak | 14336 | 13312 |
| Nested SP max | 13112 | 12088 |

Nested V50 comparison uses the retained V50 run. Remaining stack
reserve 200 words. The rounded initial extent and observed runtime
peak each fall by 1024 words; wide dynamic demand remains 776 words.
The matched wide two-worker user-instruction sum is 131449 -> 124401
(-7048, approximately 5.36 percent); this is not elapsed wall time.
Exact v34 no-reload oracle passes all three observed sessions:
V51 parent 2744 words / 28 READ, workers 2310 words / 22 READ.
No additional loads.

Evidence HOME/tmp/dsh-parser-v51.RAVx8q: retained V50 source,
lex/parser/final/standard builds, host tests, guest logs and
observer-v51. Guest directories under HOME/tmp:

    edcore-dsh-live-v4-kcc-off.IJCXNR
    edcore-dsh-live-v4-gcc-off.n3wmIG
    edcore-dsh-live-v4-gcc-on.fP61ZB
    edcore-dsh-live-v4-gcc-off.8TFJD3 (V50 wide control)
    edcore-dsh-live-v4-gcc-off.jgsNoh
    edcore-dsh-live-v4-gcc-off.Mkv035

    minimal DXR 785f22e4c17de90ee365f9ec286754a5c350c066adb51a31d27fe33bfb5efa52
    DSHOVL02    9fbd62d2dde2dfaa15b176a6b2877fea67745865f2e99fe285ee0da39d3b28bc
    standard    e94a4d063bd0d270407463d33abcb3ea15eee8f52d542a00035ad184739ea1d3

V51 accepted incremental candidate, not full release qualification.
No installation or commit. Actual DTFS/TSFS integration, full RAM
pressure and remaining job-control gates are outside this run.
