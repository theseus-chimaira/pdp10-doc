# GCC PDP-6 stack-adjustment domain and obsolete repack removal (G2.3, v133)

2026-12-04. Private compiler candidate and bounded correctness review.

## Register-count ADJSP domain

Four actual calls to pdp10_gen_stack_adjust are present. Prologue and
epilogue use signed constants. The allocate_stack expander rounds a
valid allocation size to words. Variable outgoing argument reservation
uses the rounded argument area shifted right by two. The latter two
are nonnegative for valid allocations within the local stack capacity.
Generic stack restoration moves the saved SP value, not a negative
register-count ADJSP. No supported C producer of a negative register
count was identified. This is a bounded source-domain finding.

The raw MOVE/HRL/ADD sequence does not implement arbitrary signed
pushdown adjustments. Independent arithmetic control: SP
777000,,001000, count -1, actual 777000,,000777 instead of the correct
776777,,000777 within-stack decrement. Negative constant adjustment
uses SUB. Revisit this domain if additional dynamic producers appear.
Do not claim arbitrary signed raw ADJSP or stack-overflow behavior
qualified by the current positive-allocation tests.

## Repack removal

The v60s source-level repair in get_inner_reference retains BLKmode
for complete, word-aligned aggregate subobjects. It supersedes the
old late arithmetic-repack recognition workaround. The latter relied
on instruction shapes and adjacent word addresses without establishing
general equivalence of dataflow, dead values, volatile accesses and
overlap. Four machine-reorganization recognizers duplicated the risk
of the legacy MD peephole. Remove all five together, plus seven
associated helper functions and their declarations. Stable removed
MD ID: define_peephole2:a3dd9e4b51b925fc (v131 code 541).

Normal BLT expansion, physical word address handling, memory clobber,
and the v60s aggregate fix remain unchanged. No new supported C
miscompilation caused by the removed recognizers was reproduced;
this is removal of obsolete, inadequately constrained transformations,
not an independently demonstrated new runtime failure.

## Qualification

Fresh private v133 build. Seven fixtures: original v60s aggregate
subobject oracle, nested struct copy, local struct copy, struct array
call, native register record, PDP-6 BLT crossover, and a new volatile
two-word aggregate/self-copy/sentinel oracle. Both integer ABIs, base
and native166 profiles, O0/O2/Os. 84/84 compiler cells produce exactly
the same assembly as v131. 168/168 guest executions pass on AAP/SIMH.
502 BLT occurrences remain in the compiled fixtures. All 20 target
archives match the v131 archive bytes. No sampled target code-size,
storage or instruction-sequence regression. This is not exhaustive
proof of nonreachability of the removed recognizers.

The native71 private test prefix uses the existing freestanding
libp10c-v2.a under the runner's conventional libc.a alias, as in v132.
No change to the original prefix. Earlier execution evidence remains
historical where not replayed. No DAIMOS source change or production
installation.

## Source rebase

Exactly one MD definition removed; 570 surviving definitions, 565
generated rows. All 64 actual profile states unchanged. Actual genemit
regeneration matches; 132 dynamic output bodies, 122 lowering bodies
(including excluded roots), and 63 previously reviewed C helper
bodies unchanged. 391 static and 189 dynamic output paths remain
mapped; 103/103 surviving generated lowering roots mapped. Two rebase
generations byte-identical. Negative controls reject omission of a
surviving definition and retention of the removed repack rule.

Tools in pdp10-testkit/tools: rebase-gcc-pdp6-repack-v133.py and
test-gcc-pdp6-repack-removal-v133.py. Fixture in tests/semantic/regression:
gcc-pdp6-aggregate-copy-v133.c.

Manifests in pdp10-testkit/manifests:

* PDP6-GCC-MD-INVENTORY-20261204-V133.json
* PDP6-GCC-REPACK-REBASE-20261204-V133.json
* PDP6-GCC-REPACK-REPLAY-20261204-V133.json

MD SHA256: 7a000f45aa5dc36af68607aa8a0dd81b939ab80f5d7261cbbf90cc8386a9fe03.
Rebase SHA256: 38c64bf6352fa7d3e7c8f95a16ab895d336046dbe9bc70fadfaf93896d030e20.
Replay SHA256: 4c6cab21deff732bb0cdc262a7d5732169976565fb702c2f965356920d6f346e.
cc1 SHA256: 9ffa6382e50bd2a1310607fd605514139f98d420f2b4c95b075254e9928a68a5.
Evidence: HOME/tmp/gcc-task-repack-v133.GoyqeMvq.
Ownership audit: 784 scripts, zero issues.

G2.3 remains open for AOS/SOS copy interference, shift-mask host
undefined behavior, other semantic obligations, transitive generic
lowering and non-MD writer inventory. G3-G7 remain open.
source_complete=false, deployment_ready=false. No commit.
