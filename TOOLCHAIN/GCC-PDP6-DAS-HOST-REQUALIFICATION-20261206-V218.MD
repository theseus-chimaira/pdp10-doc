# PDP-6 GCC current host DAS requalification (G5, v218)

## Source and build boundary

Bind v217 to the current DAS V3 overlay-development sources only for
host compiler-facing use. Freeze old and new das.c, native runtime
header and Makefile in private build directories. Exact old builds
reproduce the retained DAS and DAS2 hashes. Two new builds reproduce
each other. DAS2 remains byte-identical; DAS changes to SHA256
c257a7881e8357f9d6940e504fcd7f9f076fbb66a09800f718525b6a5bca83ea.
Review both preprocessed host variants: the effective source delta
extracts macro_prepare_found and macro_expand_body from the original
macro invocation routines, preserving parsing, lookup, expansion and
error order. Native stage guards and other native-only changes do not
become a blanket native acceptance. No production source changes to
DAS in this task.

## Exact replay

| Check | Result |
| --- | ---: |
| Compiler assembly/object pairs and startup objects | 669/669 |
| Runtime member instances | 263/263 |
| G3 relocation fixture objects | 201/201 |
| Instruction/data/literal trace logs | 932/932 |
| Actual current GCC old/new DAS object pairs | 72/72 |
| Actual driver CPU/ABI selections | 4/4 |
| Fast test groups | 16/16 |

Reassemble all 1133 retained objects with the real new host assembler.
For the 669 compiler/startup and 263 runtime objects also regenerate the
v165 instrumentation on the current source, preserving the added native
stage guard, and compare the complete original trace hashes and bytes.
This preserves the existing v208 instruction/noncode partitions and
v217 per-form timing membership. All 20 archives and other 11 tool
identities remain exact. Use a private prefix with the new DAS executable,
unchanged cc1, DAS2 and linker. Query actual GCC selections for base/pdp6
and 71/72 integer ABIs. Compile the 72 G3 C configurations on both v205a
prefixes and compare exact DOBJ bytes. 48 also match the older G3 compiler
objects; the 24 differences concern gcc-packed-pointer-continuous-v60c.c
and pdp10-byte-pointer-torture-v1.c (12 each), and are already identical
on both current v205a prefixes. Do not equate older compiler changes
with assembler regression or claim the old G3 compiler is requalified.
Two complete final replays give identical reports. No new full guest sweep.

## Corrected regression fixture

The full fast suite initially gave 15/16: native-relmap-spill-v1 returned
30. The original source-linked mock fails on both old and new source.
A diagnostic-only private split isolates the first WORD36 DATA parser
call (return 102). The direct calls failed to set eval_section, which
pass2_line normally sets. The fixture now sets DAS_SEC_DATA before its
DATA expression and DAS_SEC_TEXT before its TEXT expression. Preserve
all original exact DOBJ3 output, relocation order, addend, spill and
long-symbol assertions. Both old and new mock checks pass; the full
fast suite passes 16/16. This is correction of the test precondition,
not a workaround or change to assembler semantics. Host mock compilation
retains its existing strlen built-in declaration warning.

## Acceptance and remaining tasks

Host DAS requalified for the finite compiler-facing G3/G5 domain.
Preserve original v217 source/tool hashes in retained fields, bind
current host inputs and new DAS hash separately. Native DAS overlay
physical-memory and deployment acceptance remain independent; do not
promote this host result to native acceptance. Native floating and
other unobserved emitters, supported out-of-fixture policy applicability,
G2/G5 closure and G6/G7 remain open. No compiler change, installation
or commit. source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-das-host-v218.qWzTNH9h.
Old prefix: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
New private prefix: HOME/tmp/gcc-das-host-v218.qWzTNH9h/prefix-v218.
Run tools/audit-gcc-pdp6-das-host-v218.py with --prefix (old),
--candidate-prefix (new), --artifact-root HOME/tmp, --snapshot
HOME/tmp/das-segment-20261206-v1.rmPRLI, --build-root (work above),
--work (new directory), --output (new report). Retain the old/new
source/build snapshots and corrected fast-suite/native mock logs in the
build root. Testkit manual registration. Manifest: PDP6-GCC-DAS-HOST-REQUALIFICATION-20261206-V218.json.
Final manifest: PDP6-GCC-DAS-HOST-REQUALIFICATION-FINAL-20261206-V218.json.
SHA256: 4d8a988375a526e2f993c89d0ea97f6d9504196c14a8d86be3091d8069021193.
