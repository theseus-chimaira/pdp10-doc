# P10SUPER DSH instruction ordering census V292

## Scope and evidence

User requests verification before implementing transformations and a
canonical order of independent instructions to improve p10fold. KCORE
is explicitly excluded. V287 minimal DSH, unchanged compiler/tool
installation and DXR. Link input order recovered from Makefile; all31
objects reproduce byte-identically, including the selected syscall
source. Thirteen generated C modules. Full instruction markers inhibit
two existing DAS folds in dsh_interactive (354->356 TEXT); narrow
register-source markers restore exact object identity. No optimizer
code, application or kernel change. Existing V291 p10super and installed
p10fold used for reports only. Research projections are unlinked
private copies, not verified or deployable DOBJ output.

## Shortening candidates

V291 reports ADDI 1/JRST -> AOJA in dsh_exec (+012777 octal),
dsh_heap (+000252), existing dsh_s6_pdp6_v20 (+000063); the first
two are C-generated. SIMH PDP6 implementation sets special carry flags
for AOJ result -1, unlike ordinary ADDI in that case. Existing V245
control policy does not prove general flag-equivalent sequence rewrites.
No automatic transformation until target flags, liveness and entries
are established. The MOVE register / ADDI constant census has76 source
pairs (45 exec,15 lexer,6 heap,2 init,2 parser,2 s6,2 text,1 env,1 u).
V289 omitted u.c. MOVEI indexed computes an 18-bit EA, not a 36-bit sum;
for old source AC 1<<18 and offset1 the two results differ. Even an
18-bit source needs nonwrapping sum and relevant status proof. No
blanket shortening. The narrow register census found no additional
copy-back/dead-write pair to recommend for emission.

## Canonical scheduling census

Use existing V239/V257 movement/Boolean instruction semantics and
V291 entry discipline as bounded references. Research restricts to
explicit source-marked, direct, nonrelocated MOVE between ACs,
MOVEI/MOVSI, SETZ/SETO, with ACs1..14 decimal (no AC0 or SP). Only
adjacent source lines/word offsets; split at real labels and relocation
entries, conservatively freeze the first word after unknown predecessor.
Dependencies are read-after-write, write-after-read and write-after-write.
Pure register operations have no memory/arith flag side effects in the
admitted forms. This proves ordinary final AC-state commutation for
independent pairs, not all async observation, arbitrary entry or general
machine equivalence. No new verifier; audit/projection is analysis only.
Existing general p10super decode/independence still needs full flag,
skip-entry and dynamic memory alias review before code emission.

2733 source-bound candidate instructions,154 regions/374 words,
151 regions with independent pairs. Deterministic topological order
using stable AC ascending/descending or opcode key. Zero normalization
217 MOVEI AC,0 -> SETZ AC cases without reloc/entry. Results:

| Projection | Changed regions | Changed positions | Fold-plan words |
|---|---:|---:|---:|
| Baseline | 0 | 0 | 45 |
| AC ascending | 49 | 112 | 45 |
| AC descending | 121 | 252 | 45 |
| Opcode | 57 | 127 | 45 |
| Zero form | 0 | 0 | 45 |
| AC ascending + zero | 49 | 112 | 45 |
| AC descending + zero | 121 | 252 | 45 |

Changed positions here refer only to reordering, not zero conversions.
All plans21 FOLD rows, same word count as original. No linked/peak
savings; independent reproduction identical. Per-module existing
p10super full analysis completes12/13 within12s each; exec timeout.
libc/u.c u_s6_from_dirent has ADDI AC1/AC3 in reverse orders at offsets
0304/0311, existing analyzer reports one two-word match but zero fold
saving; no flag-equivalence qualification. No exhaustive global search.

## Next

Require deterministic topological ordering of proven independent
instructions, guided first by actual fold-eligible branch-entry tails.
Canonical operand identity must include relocation symbol/addend and
preserved ABI, flags, skip and memory dependencies. Only promote an
ordering or shortening with demonstrated benefit and existing Policy
qualification, then validate actual source reassembly, p10fold/DLINK
and full native DSH regressions. KCORE out. No arbitrary sorting or
handwritten application ASM. V287 peak14KW remains,2046 raw BRK words
to12KW. Testkit 255e1b8: source-binding and order-census scripts under
tests/experiments. Usage: binding DAIMOS_TREE USERLAND_BUILD NEW_WORK;
order-census NEW_WORK; p10fold -m 2 -P plan on each projection's
objects.list. Research projections must not be linked or installed.
Evidence HOME/tmp/p10super-dsh-kcore-20261210-v292.xb56hf and
HOME/tmp/p10super-v292-repro.SsTIAm.
