# DSH direct compact parser emission: V57 experiment

Isolated parser feasibility result. V54 remains the accepted shell.
The user-defined chained minimal initial target is 10240 words,
including stack and load origin. Open work: DAIMOS TODO_USERSPACE.MD.

## Representation and implementation

V57 specializes the existing V54 grammar's output operations, not
its parsing decisions. Reserve one header word at the original node
allocation point and append actual-length argument records directly.
No intermediate eight-word node array or argv index is produced.
Early nodes (FOR/DEF/CASE/CASE_ARM/SIMPLE) precede their operands
and children; completed binary/unary/IF nodes follow their children.
The node's header is its root location. Word zero records the total
body length; the root offset is returned separately.

Unlike V55's body-absolute offsets, child links are nonzero relative
displacements modulo 1024. The body is bounded to 1023 words.
Adding the encoded displacement to a valid header offset and masking
to ten bits gives the referenced header. Zero denotes an absent
child. This accommodates both forward and backward references without
requiring an extra direction bit. The header otherwise retains the
V55 type/count/flags layout. A contiguous subtree may be relocated
with its new length and root offset, without rewriting child links.

The input token arena stays immutable. SIMPLE collects the final
input/output path references while emitting arguments, and appends
these two records in path order. This preserves existing repeated
redirection behavior, including the sticky append flag. Substitution
joins only the existing allowed words and packs directly into the
checked output extent. Original allocation/diagnostic ordering and
node/argument limits remain intact.

The first version used an extra 16-word substitution staging record
and computed link shifts dynamically. The final variant receives the
known field shift and packs substitution directly. The resulting
native local simple-parser frame decreases from 44 to 30 words
(V54: 26). Its TEXT grows by two words relative to the first trial.

The caller supplies a separate output extent. For trusted lexer
records, input payload words + maximum nodes + one length word
is a sufficient reserve: each emitted record is copied from a
consumed token (last redirection only), the joined substitution
cannot exceed the space of its original operator/words/delimiter,
and each allocated node adds one word. The maximum token/node
limits give an upper bound of 32*16+16+1 = 529 words on this
reserve. Each write is also checked against the supplied capacity.
This is not a validator for untrusted binary input.

## Measured results

Matched private GCC v260, -Os, PDP-6, DAS, standalone objects.
The V57 parser borrows the existing dsh_parse_diag_clear helper
from the control parser in the fixture; it is not an independently
linkable replacement for the complete overlay yet.

| Component | V54 | V57 final |
|---|---:|---:|
| Standalone parser object TEXT | 1468 | 1564 |
| Object DATA/BSS | 0/0 | 0/0 |
| Local simple-parser frame | 26 | 30 |
| Reachable payload aggregate across successful cases | 708756 | 261921 |

V57 first trial TEXT 1562; final TEXT 1564. The aggregate payload
reduction is 446835 words (approximately 63 percent). These are
separate test bodies, not simultaneous RAM or process savings.
Removing V56's 318-word trusted lowering span is a prospective
benefit; the standalone parser delta is not a full linked delta.

Host differential: 165183 input/limit combinations, 31770 successful
parses, identical status and diagnostics, used nodes/argument counts,
reachable node types, child links, flags and complete packed records.
The original input records and token indices remain unchanged on
success and failure. Exact output extent, guards and undersized
capacity refusal pass. All 58710 reachable subtrees from successful
cases are separately copied into new bodies with adjusted root
offsets and compared again; no link rebasing. This tests contiguous
subtree slices, not just relocation of an entire body. Native GCC
curated grammar and long multiline fixture pass on SIMH and AAP.

## Transient allocation analysis

For the common input arena, V54 additionally allocates eight words
per reserved node; V57 additionally reserves the input payload
length plus one word per reserved node and one length word. The
node reserve follows the existing min(2*token_count, node_limit)
formula (empty input excluded). Across successful nonempty host
cases, V57's additional allocation is smaller in 23253, equal in
93, and larger in 306. Largest observed decrease 99 words,
largest increase 83 words. These are allocation-size calculations,
not measured process high-water.

A source-collector-shaped multiline case has BEGIN, seven ECHO
lines containing two 64-character arguments each, and END, using
the real lexer and inter-line separators: 31 tokens, 194 input
payload words. V54 reserves 128 node words, V57 reserves 211 output
words while parsing (+83); after parsing the reachable representation
shrinks from 315 to 197 words. Keeping a full separate output
allocation may therefore erase some runtime savings under pressure.
Input/output lifetime reuse must be established, including delayed
redirection references, before accepting a new memory bound.
Do not blindly overwrite consumed token payload: a redirect may be
borrowed until the end of the SIMPLE node.

No full DSH link, direct V57 execution, worker transport, KCC shell
qualification, guest conformance suite or runtime VM/BRK result in
this slice. V54 remains 12025 initial words and 13312 measured VM.
The 1785-word initial deficit remains unchanged. This completed
experiment establishes direct emission and subtree relocation,
not the final architecture or a new net RAM saving.

## Evidence

    daimos-testkit/tests/experiments/daimos-dsh-ir-parser-20261207-v57.h
    daimos-testkit/tests/experiments/daimos-dsh-ir-parser-build-20261207-v57.py
    daimos-testkit/tests/experiments/daimos-dsh-ir-parser-test-20261207-v57.c
    daimos-testkit/tests/experiments/daimos-dsh-ir-parser-20261207-v57.sh

    HOME/tmp/dsh-ir-parser-v57.H0C4pd
    HOME/tmp/dsh-ir-parser-tests-v57.bsPuiS (first subtree test)
    HOME/tmp/dsh-ir-parser-tests-v57.oOoZp4 (direct substitution)
    HOME/tmp/dsh-ir-parser-tests-v57.iSNJ0M (final multiline matrix)

Final object SHA256:

    V54 ca50d38bfe5c84f2f6f7846f39c463f8633e2803adb123f9529d8450011998a1
    V57 24f4972889fef52c9b70bf07ce20fdfa9907756f2f4e84ff4b129e896934aacc

An initial test-fixture refactoring failed host -Werror for an
unused parameter; the corrected fixture checks both input sizes
and the entire matrix passes. No compiler defect established.
No production shell, kernel, compiler, installation or commit
change.
