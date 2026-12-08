# DSH record normalization and bounded executor (V94)

Private V93-derived C-only optimization. Reuse qualified native record
copy; no new hand-written assembler. Regular production AST and source
remain unchanged. Exact V93 executor DOBJ reproduced before replacement.

## Implementation

Common dsh_plain_record uses dsh_record_copy for redirection paths and
worker substitution, then replaces the tagged header with the plain
count. Redirections may have all four mask lanes: a compile-time guard
proves the 18-word path scratch fits the maximum 16-word tagged record.
The smaller substitution scratch is admitted only after the existing
64-character and zero-mask checks. Trailing mask words are outside the
counted payload; the synchronous syscall reads only the counted extent.
Source and destination are disjoint. No new native helper or storage.

Bound script/CASE/pipeline counters by their existing trusted limits;
cache the current evaluator node type until the tail transition, retain
the resolved job pointer during label/mode update, and simplify CASE
arm iteration. Remove reader-open failure handling after successful
nonnegative open: u_text_open_fd only rejects null reader or negative
fd. Buffered SOURCE ownership and shared stdin semantics unchanged.

| Private minimal | V93 | V94 |
|---|---:|---:|
| Executor TEXT | 5026 | 4972 |
| Executor DATA/BSS | 7/7 | 7/7 |
| Image octal | 017077 | 017011 |
| BSS octal | 003453 | 003453 |
| Parser window | 1618 | 1618 |
| Initial VM words | 10618 | 10564 |

Net -54, deficit324 to10240. No language, ABI, stack reserve or limit
change. Both overlay manifest pairs valid; no additional STRIP objects.
FD sharing and assignment consolidation trials were larger than the
record-path-only stage. Reader-loop compaction trial smaller (179->171
TEXT) but not qualified and not selected. Do not equate its object
saving with a proven linked or timing improvement.

## Qualification

Actual V93/V94 normalization routines extracted into native fixture
with a destination parameter for the old path. All 65 lengths and
16 mask patterns (1040 cases), exact header and payload, untouched
source header and destination guards, no writes beyond original full
record. Initial fixture omitted dsh_lex.h; fixed test include before
running. GCC/KCC SIMH/AAP old/new PASS. Matched entire fixture AAP
instruction counts GCC397649->370967 (-6.71%), KCC542921->476959
(-12.15%); not whole-shell elapsed time or timing qualification of all
changed paths. Full V93 extended suite149/149 each on V91 GCC/KCC
kernels, both CLEAN. PS12288, not peak. Separate actual DCS terminal
sessions on both kernels: partial pipeline failure restores RAW;
CAT ! CAT processes input, Ctrl-Z preserves STOPPED label, FG resumes
input, Ctrl-C reaps and independent command succeeds. Both orderly
HALT, CLEAN and zero DCS stalls/drops. Exact layered replay reproduces
all four DXR/bundle hashes without original scratch directories.

Normal DXR c0f3b840a269c54bb36a86a7828f1b7e6d51a4deaa6169752e5a9b558f729b5e
Normal bundle 7d7fc3ed001b385f5580b81c86718f3ef5c94220e60e618a975c52388088ad6b
STRIP DXR 3c55f5a5c0a50b8e2718c8cb492c792b8b02c03af1be2734d5d0fb42006a85d9
STRIP bundle fb4739f6c1d5b6dbf00ee0cb901c800d624c9e5867a7bf044c3034fca56c5a94

Testkit tests/experiments/daimos-dsh-executor-20261208-v94.c,
daimos-dsh-compact-link-20261208-v94.py,
daimos-dsh-record-normalize-20261208-v94.c/.sh,
dsh-v94-replay-20261208, and tests/validation/
daimos-dsh-pipeline-stop-20261208-v94.py.
Evidence HOME/tmp/dsh-c-compact-v94.y8w530 (trial sources, native
terminal and live logs), dsh-compact-link-v94.pnhlrbx7,
dlink-strip-dsh-v76.qa14xyh5,dsh-record-normalize-v94.4zpA1W,
dsh-v94-replay.nr44l_uj,dlink-strip-dsh-v76.6gns833h,
edcore-dsh-live-v4-gcc-off.PO6kZq,kcc-off.e33iLD.
V93 checkpoint pushed before this experiment; V94 remains private
uncommitted source/fixtures. Compact production integration, full
standard/tape/pressure, maximum runtime RAM, and native KCC compact
shell qualification remain open. No install.
