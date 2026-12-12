# DSH length-coded postfix execution (V62)

Completed private architecture experiment, not an accepted production
shell. V54 remains the accepted size baseline. The chained minimal
target is 10240 initial words including stack and load origin.

## Representation

Each subtree contains its own counted operands, children in grammar
order, and one trailing 36-bit header. From low to high the header
contains type (5 bits), subtree span (10), node count (5), argc (5),
flags (9), reserved (2). SIMPLE compresses the substitution index
into flag bits 4..8; IF and CASE_ARM use flag bit zero for optional
child presence. No explicit child links or body root header.
The root is the last word. Child roots are found backwards by
subtracting the preceding subtree spans. A stored subtree can be
copied directly and its node budget read in constant time.

The direct parser reserves node/header capacity at the original
grammar allocation points, but writes the header only when closing
the subtree. No AST or argv index is emitted. CASE arms are closed
recursively, bounded by the existing node/token limits. The
separate lexer/output allocation remains: for the long multiline
fixture 194 input payload words, 16 reserved nodes, 210 output
reserve words, versus 128 extra node words for V54. The 1-word
body length header in V57 is gone. This does not yet solve the
transient allocation problem.

The validator walks strictly smaller disjoint intervals backwards,
verifies their claimed lengths/counts and record partition, and
consumes the shared node and record budgets. It checks contextual
CASE_ARM type, operand counts, flags, record lengths/types, masks
and optional children. It requires the caller's exact frame length;
a truncated prefix can itself be a valid smaller postfix tree.
The private versioned -IR-V62 worker uses one length word plus
the body and requires EOF after exactly that body, then validates
before evaluation. No new kernel ABI or public binary language.

The pointer-only executor uses direct header pointers for structural
execution, pipelines, function storage and worker record dispatch.
Pipeline stage pointers remain one native word per stage. Function
storage copies the span and appends the name; the last body word
immediately precedes the name. Top-level worker LIST record budgets
remain separate as in V60. Existing expanded argv, expansion, RUN,
job control and source reading paths are retained.

## Size measurements

Matched private GCC v260 and DAS. Fresh V54 control DXR is
byte-identical to the accepted V54 image. Standalone code sizing:

| Component | V57/V60 | V62 |
|---|---:|---:|
| Standalone parser TEXT | 1564 | 1623 |
| Standalone validator/access object TEXT | 358 (V59 validator only) | 288 |
| Executor TEXT | 5838 | 5763 (index interfaces) |
| Executor TEXT | 5838 | 5659 (pointer interfaces) |

The validator comparison is not like-for-like: V62 includes child
access whereas V59 does not. V62 check frame 11 vs V59 16 words.
The direct SIMPLE parser frame is 31 vs V57 30. Recursive CASE
arm frame is 9 words; the largest seven-arm chain is tested,
not a whole-process worst-case bound.

| Linked component | V54 | V60 | V62 |
|---|---:|---:|---:|
| Executor TEXT | 6029 | 5838 | 5659 |
| Executor DATA/BSS | 4/15 | 7/15 | 7/15 |
| Pinned parser TEXT | 1872 | 1977 | 2036 |
| Parser window | 1875 | 1980 | 2039 |
| Initial chained minimal words | 12025 | 11954 | 11834 |

V62 DXR image 020522 octal, BSS 004330, origin and stack 02020.
Both overlay manifests verify. Initial size -120 vs V60, -191 vs
V54, still 1594 above target. Rounded initial extent stays 12288.
No further page reduction. The separate index-interface variant
was only assembled, not linked or executed.

## Tests

Direct emission compared with independently lowered V54 parser
output, using actual lexer records and identical grammar/diagnostic
ordering. Final host matrix: 165184 input/limit combinations,
31771 successful parses, 58725 independently relocated subtrees,
325509 negative checks. Word-exact direct/lowered bodies, guards,
exact capacity refusal, span/count/reserved mutations and all
shorter suffix extents retaining the original root. Native curated
matrix including 31-token multiline and maximum 32-token seven-arm
CASE passes SIMH/AAP. Aggregate reachable payload 708921 ->230196
words across separate bodies, not simultaneous RAM.

| Candidate guest suite | Probes |
|---|---:|
| Minimal, KCC kernel | 120/120 |
| Minimal, GCC kernel | 120/120 |
| Focused storage/redirection | 16/16 |
| Focused substitution | 17/17 |
| Worker framing and record budget | 20/20 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE/functions | 25/25 |
| Total | 328/328 |

All seven private guest disks CLEAN. Shells GCC-built. Wire
tests include two valid frames, ten malformed frames, and the
corrected thirteen-node LIST/five-node SOURCE case. The short
frame fixture contains a valid smaller executable prefix and must
not execute it; declared length and EOF enforce this.

| Observed parent metric | V54 | V60 | V62 |
|---|---:|---:|---:|
| Wide BRK peak | 13064 | 13106 | 13105 |
| Wide VM peak | 13312 | 13312 | 13312 |
| Wide SP max | 11595 | 11595 | 11595 |
| Nested BRK peak | 13016 | 12901 | 12897 |
| Nested VM peak | 13312 | 13312 | 13312 |
| Nested SP max | 12088 | 12090 | 12097 |
| Nested stack reserve | 200 | 198 | 191 |

V54/V60 comparison measurements retained; V62 fresh. Two wide
worker instruction counts sum 114891, versus V60 113936 (+955,
about 0.84 percent). No elapsed-time improvement claimed.
Exact v34 no-reload oracle passes both V62 observed sessions:
parent 2904 words/29 READ, workers 2470 words/23 READ; +59 words
vs V60, no additional reads or overlay reload.

No fresh standard profile, native KCC shell, actual-terminal FG,
full pressure or DTFS/TSFS tests in this slice. Previous root I/O
fail-stop from background SOURCE (also reproduced on V54) remains
undiagnosed and was not rerun. Old worker stdin, emitter line
limits, unusual quoting/record boundaries and complete contextual
validation remain open compatibility gates. No production source,
compiler/kernel, installation or commit changes.

## Evidence

    HOME/tmp/dsh-postfix-v62.YMaUA1
    HOME/tmp/dsh-postfix-tests-v62.A6CcQm
    HOME/tmp/dsh-postfix-link-v62.UlNHfG

Testkit tests/experiments/daimos-dsh-postfix-20261207-v62.h,
daimos-dsh-postfix-20261207-v62.c, daimos-dsh-postfix-lower-20261207-v62.c,
daimos-dsh-postfix-test-20261207-v62.c,
daimos-dsh-postfix-20261207-v62.sh,
daimos-dsh-postfix-parser-20261207-v62.py,
daimos-dsh-postfix-exec-size-20261207-v62.py,
daimos-dsh-postfix-pointer-size-20261207-v62.py,
daimos-dsh-postfix-link-20261207-v62.sh,
daimos-dsh-postfix-wire-files-20261207-v62.py,
and probes/daimos-dsh-postfix-wire-20261207-v62.txt.

    minimal DXR a8cb24821d6fbab4a7c04f475f7e217a6904a06bc25318cf49baa6564dc0b8ac
    DSHOVL02    fa5758bc1337d37b9e87703fefd9d411c3f2b67b73a1ff1dadfa3cc8e4ad2aca

    edcore-dsh-live-v4-kcc-off.tVu2e2
    edcore-dsh-live-v4-gcc-off.nZIqy2
    edcore-dsh-live-v4-gcc-off.Lmppxb
    edcore-dsh-live-v4-gcc-off.J8lQg0
    edcore-dsh-live-v4-gcc-off.SIzBLu
    edcore-dsh-live-v4-gcc-off.F7hWPR
    edcore-dsh-live-v4-gcc-off.CR3Cdf

The postfix candidate is smaller than the relative-link candidate,
but does not by itself establish the 10 KW target or production
acceptance. V54 remains accepted. Active work in DAIMOS TODO_USERSPACE.MD.
