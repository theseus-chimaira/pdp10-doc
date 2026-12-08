# DSH C-first parser, RUN and job optimization (V89)

Private V87-derived minimal candidate. User policy of 2026-12-08:
new C-to-hand-written-assembler conversion only for at least 50 percent
code-word savings against optimized equivalent C including helpers,
positive net linked saving and correctness/speed gates. Reuse existing
qualified routines. V89 adds no hand-written assembler. V88 native RUN
and job-field experiment is not selected. Its linked initial size was
also10582; the selected C-only V89 reaches that size without the new
native routines. Preserve V88 experimental source/test inputs, not a
production alternative.

## Implementation

RUN C encoders calculate the bounded end extent once, retain the
existing native packed copy/pack/join calls, and write the three fixed
fd maps at direct offsets. The redundant 102-character limit is covered
by the RUN wire limit; compile-time guard ensures it fits U_ARG_WORDS.
The guard was added after testing; exact executor DOBJ reproduced.
Job store searches existing process groups and first free slot in one
pass, preferring an existing group; uses the resolved pointer. Explicit
%slot selection restricts the scan to that slot. Serial/eligibility and
first match/tie order, failure, command-label and allocation semantics
unchanged. No metadata ABI changes. C XOR field update and simple
word-copy append variants not selected. The latter saved a few more
words but whole RUN fixture1418826->1493429 (+5.26%).

Parser shares DO/list/DONE and named-operand reservation, and the
FOR/WHEN operand scan while preserving their different overflow error
codes. Subtree count from bounded node-budget delta. Combined pipeline,
optional NOT over the whole pipeline, and left-associative AND/OR
parsing in one loop. Same reservation order, stop conditions, diagnostics
and postfix encoding. No new recursion or limits. Exact previous parser,
executor and dispatch objects reproduced before replacement.

| Measure | V87 | V89 |
|---|---:|---:|
| Executor TEXT | 5043 | 5017 |
| Executor DATA/BSS | 7/7 | 7/7 |
| Parser TEXT | 1678 | 1615 |
| Pinned parser window | 1681 | 1618 |
| Image octal | 017065 | 017033 |
| BSS octal | 003552 | 003453 |
| Initial VM words | 10671 | 10582 |

Net -89, deficit342 to10240. No language/limit/stack reserve change.
Both normal and STRIP manifest pairs valid, equal size but different
archive extraction order. No additional objects stripped.

## Qualification

Actual V87/V89 RUN C builder differential with GCC/KCC SIMH: seven
scenarios, every capacity through exact size, all partial writes and
guards, sparse and 16 export slots, 192/193-word and 102/103-character
boundaries. Matched independent GCC AAP whole RUN fixture1418826->1412005
(-0.48%). Job-store/find native GCC/KCC SIMH differential: full table,
holes and replacement preference, serial rollover, refusal, command
preservation, 96 iterations with 21 explicit arguments and all four
eligibility combinations, default selection and excessive argc. PASS.
Parser and actual V83 validator matrix166867 host cases,32955 parsed,
59909 relocated subtrees,362773 negatives, GCC SIMH/AAP PASS. Matched
whole parser fixture V87/V85=2087879,V89=2083530 (-0.21%). These are
instruction-count fixture measurements, not whole-shell elapsed time.
Normal/GCC and STRIP/KCC kernel minimal120/120 each, CLEAN; PS12288
not a peak bound. Exact layered replay from testkit verifies all four
original hashes without old scratch, matched tools required.

Normal DXR 8499ca13d21b29caffbbae517c25d612b50cd67aa2e0faccb33c06f479f0fea8
Normal bundle d40fb02d6175f1f7a55ac3a34738d5f9016a08f971c98c918908b7d24f5e97d0
STRIP DXR 95494237f7957a5b92d7331296ac626c145da511be099c945fa5bf28721be858
STRIP bundle 08978d1dcccaf231e6866fcadc0a17d60e03e8dfcb1111d6ae597417927a3e9d

Testkit daimos-dsh-executor-20261208-v89.c, daimos-dsh-parser-c-
20261208-v89.c, c-first-link, run-c-test and job-c-test files,
dsh-v89-replay-20261208. Reuse V83 validator differential.
Evidence HOME/tmp/dsh-c-first-v89.lGaKtj,dsh-parser-c-v89.idFHgp,
dsh-c-first-link-v89.amuxttsd,dlink-strip-dsh-v76.epkqamt5,
dsh-validator-test-v83.ad3WIq,dsh-run-c-test-v89.dCPGvp,
dsh-job-c-test-v89.PKNcRw,dsh-v89-replay.2bj200qy,
dlink-strip-dsh-v76.7i3bicd5,edcore-dsh-live-v4-gcc-off.TWSfyl,
edcore-dsh-live-v4-kcc-off.EiYwLT. V54 remains accepted. Full pressure,
native KCC shell, standard, no-reload observation and production
integration remain open. No install or commit.
