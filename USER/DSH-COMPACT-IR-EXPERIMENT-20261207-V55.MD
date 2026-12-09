# DSH position-independent execution representation: V55 feasibility experiment

This report records an isolated format experiment, not an accepted
shell build. V54 remains the source-matched production candidate.
Current shell status: DSH.MD. Open work: DAIMOS TODO_USERSPACE.MD.

## Motivation

The prior fixed-width four-word AST attempts add permanent code
that offsets the heap savings on ordinary small commands. A useful
architectural change must eliminate redundant representations and
their consumers, rather than only reduce node stride.

V54 parses into eight-word nodes with separate argument indices
and packed records. Function storage clones these nodes and copies
the indices and records. Background groups serialize their AST to
shell source, which the worker lexes and parses again. This is a
candidate for a shared relocatable representation. Existing packed
SIXBIT record and mask semantics remain the starting point.

## Exact native code inventory

Reassemble the retained V54 executor assembly with DAS -F -C -L.
The resulting DOBJ is byte-identical to the retained V54 object.
The following are contiguous address spans between function
labels, including any inline data, but excluding any literal pool
outside the span. They are not independently measured link deltas.

| Existing span | Words |
|---|---:|
| Source emitter, dsh_emit_char through dsh_emit_node | 614 |
| Function clone traversal, dsh_walk_function_node | 135 |
| Live payload compaction, dsh_trim_records | 76 |
| Structural evaluator including status boundary | 170 |

The first three spans total 825 words. Replacing only the source
emitter is unlikely to realize the full potential. The structural
evaluator is already relatively small; it is not free space.

## Experimental format

A compact tree instruction stream, not native machine code.
Word zero contains the total length, root at offset one. Each
node has one 36-bit header, followed by its actual-length counted
argument/redirect records, followed by child subtrees in preorder.
The node type uses five bits; child references are ten-bit offsets
relative to the body base. Offset zero is absent. IF packs all
three child offsets; SIMPLE packs the existing redirect/substitution
flags instead. Other nodes pack argc and up to two child offsets.
There is no pointer table, absolute pointer or per-node padding.

The lowering pass consumes a trusted V54 AST. The bounded format
checker verifies preorder offsets, node/record counts, lengths,
header flags, required child slots and exact consumption. It
rejects cycles, backwards links, overlaps, gaps, truncated records
and trailing data. The prototype is not a full language validator:
in particular the checker does not establish all contextual node
type restrictions, payload canonicality or worker authorization.
No untrusted body is executed.

The standalone codec compiles with matched private GCC v260 to
513 TEXT, zero DATA and BSS words, with existing record-copy
primitive as a dependency. Two independent compilations yield
identical DOBJ bytes. The arithmetic 825 - 513 = 312 is a gross
comparison only, conditional on actually eliminating all three old
spans. Parser output changes, execution access, allocation, worker
transport/validation and complete linked image costs are not
included. No net resident saving has been demonstrated.

## Measurements

Actual V54 lexer/parser output was lowered and compared against
the source tree with a separate comparator. The old column counts
eight words per reachable node, one pointer per argument and all
referenced record words. The new column includes the length header,
node headers and inline records. Neither includes allocator headers,
fragmentation, parse scratch or simultaneous old/new bodies.

| Body | Old words | Compact words |
|---|---:|---:|
| TRUE | 11 | 4 |
| ECHO A B C | 20 | 10 |
| IF with ELSE | 47 | 15 |
| Eight-stage pipeline | 147 | 34 |
| Fifteen-node command list | 165 | 46 |
| All 29 test bodies (107 nodes) | 1198 | 371 |

The sample payload reduction is 827 words (69.03 percent),
aggregated over separate bodies, not simultaneously resident RAM.
The fixtures include empty input, literal/quote masks, redirect
flags, substitution, short-circuit conditions, loops, CASE,
function and group subtrees, pipelines and long counted records.
Count-only and exact-sized fill, record equivalence, all truncations,
guard words, capacity refusal and explicit malformed-header/link
controls pass on host, SIMH and AAP. No full guest shell suite
or runtime high-water measurement was performed; no production
shell source or build was changed.

Testkit:

    tests/experiments/daimos-dsh-ir-20261207-v55.h
    tests/experiments/daimos-dsh-ir-20261207-v55.c
    tests/experiments/daimos-dsh-ir-test-20261207-v55.c
    tests/experiments/daimos-dsh-ir-20261207-v55.sh

Evidence HOME/tmp/dsh-ir-study-v55.rkT3Ca and
HOME/tmp/dsh-ir-tests-v55.INZj8y. Native codec DOBJ SHA256:

    7f0d6efa51cc710f6a1d95409010b85725e13b54e64d4c273d8aa1fffbb86942

The first host fixture link omitted section GC and hit an unused
u_putc reference; the corrected host/native script passes.

The present V54 initial/runtime measurements remain 12025/13312.
No deployment, commit, compiler or kernel change. This experiment
establishes a data-format feasibility result, not a bytecode
interpreter, full semantic equivalence, or a new VM bound.
