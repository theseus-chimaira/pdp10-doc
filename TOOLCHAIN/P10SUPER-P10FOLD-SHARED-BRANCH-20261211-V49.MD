# Shared conditional suffix analysis V49

2026-12-11. Experimental host tools; no production installation.

The V47 same-object conditional suffix enumeration is now a common
header implementation in p10-branch-v49.h, using the existing V42
shape predicates and p10-range-v49.h. The latter factors out the
P10FOLD V42 exact halfword/word/range equality functions; immutable
views borrow existing object and relocation-index storage. Equality
uses the same object identity for noninternal local relocations.
No separate equivalence verifier or new Policy admission.

Both experimental tool variants accept --branch-report, a standalone
advisory mode, streaming one object at a time. Report fields match
V47: path, branch offset, donor offset, anchor offset, decimal word
count, opcode, old target; instruction offsets/opcodes are octal.
No change to the normal plan format, no source or DOBJ rewriting.
Source closure, computed entries, skip-return semantics and existing
Policy still govern whether a reported candidate may be transformed.
The report modes agree on the valid historical corpus; malformed DOBJ
handling is not exhaustively compared between the two existing loaders.

## Evidence

Strict host C99 builds with -Wall -Wextra -Werror both PASS. All29
V36 hash-bound corpus groups have byte-identical branch reports in
both tools, matching all20 V47 candidate pairs. All58 normal V49
P10FOLD plans (min1/min2) byte-identical to prior greedy plans; all29
normal P10SUPER outputs byte-identical to V42. Shared branch report
fixture checks two positive cases (including one-word tail), named
entry, skip predecessor, indexed transfer (three exclusions).
Native PDP-6/KA10 span V36 fixture, invalid truncated plan rejection
and V1277 fold-plan fields all PASS.

Research: daimos-tools/research/p10super-p10fold-20261211-v49/.
Versioned header/tool sources, report and plan hashes, regression
logs, and SQLite dsh-functions-super-fold-v49.sqlite3 (integrity ok).
New regression: daimos-testkit/tests/experiments/
daimos-p10super-branch-report-20261211-v49.sh.

No new size saving in V49. V46-V48 experimental 16-word TEXT saving
stands at object level only; integrated link/boot and automatic
source transformation remain unqualified. DSH-specific work remains
paused. No installation, production source changes or merge.
