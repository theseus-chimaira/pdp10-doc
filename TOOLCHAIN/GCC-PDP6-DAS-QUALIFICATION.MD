# PDP-6 GCC: DAS QUALIFICATION

Historical host assembler/linker research and qualification from 2026-12-05 to 2026-12-06. Original measurements, source identities and qualification scope are preserved. These are historical reports, not a current DAS or DLINK contract. See GCC-CLEANUP.MD, the current DAS documentation and later compiler qualification for subsequent changes.

<a id="optimizer"></a>

## GCC PDP-6 G3a: host DAS optimizer repair (v143)

### Source findings and repairs

The compiler baseline is v142d; its source and all 20 runtime archives
remain unchanged. Host DAS baseline c48ba8edc7f6c133ffa50587a97f9dec2c326341.

The immediate-value optimizer used parsed magnitude without applying the
unary sign. The normal encoder already interpreted the complete expression
and masked its Y field. The shared optimizer now performs that same
18-bit sign/mask conversion before value propagation, immediate folding,
non-skipping test elimination and redundant mask decisions. Signed shift
counts continue to use their separate signed-count helper. Positive
immediate operands outside the halfword are also normalized exactly as in
the instruction encoder.

Opaque emitted data can be executable on a PDP-6. A raw SKIPA or XCT
previously did not seed the next-word skip guard. The two passes now
conservatively protect successors of raw data directives and bare numeric
or symbolic data words, retaining pending guards across zero-width
directives. Standard I/O instructions also conservatively protect their
successor (BLKI, BLKO, CONSZ, CONSO may skip). This does not establish
arbitrary raw-word branch-target or self-modifying-code equivalence.

Exactly three host optimizer functions change: opt_ac_integer,
opt_instruction_may_skip, opt_begin_line. Native DAS omits the optimizer;
no native implementation or memory budget is changed.

### Qualification

The 23-result assembly fixture executes on both AAP and SIMH. Five modes
each for the old and new assemblers: plain DXR, folded file DXR, folded
pipe DXR, plain DOBJ linked by DLINK, and folded DOBJ linked by DLINK.
All 230 candidate result comparisons pass. Old plain modes pass; each
of the three old folded modes on each model yields the same 18 expected
wrong results (108 total). File and pipe output agree byte-for-byte.
For the direct DXR V1 path, an independent RH18 relocation replay is
compared word-for-word with DXRCONVERT deposits, then transported as
fixed DXR V2 to the AAP batch loader. The DOBJ path executes actual
DLINK output. I/O guard tests inspect encoding, not device execution.

Plain image: 140 words; correct folded image: 131 words; old defective
folded image: 118 words. Nine safe resident image words are saved.
No timing claim is made. Standard GCC -c uses no -F: 72 adjacent C
cells (base/pdp6, native71/raw72, O0/O2/Os) produce byte-identical DOBJ
objects, with actual driver assembler selection checked. All four
libgcc and sixteen optional archives retain v142d hashes.

Existing fast and full DAS suites, bounded-store streaming, DOBJ/DARC/
DLINK integration, six phase naming/transport cases, seven relative
layout cases, 53 DOBJ1 consumer checks and the SIXBIT/optimizer suite
pass. The latter initially exposed a stale zero-store oracle: both
old and new assemblers correctly retain all 11 words when an unknown
indexed current-location span protects the whole unit. The oracle
now checks that guard; the separate zero-store-fault fixture retains
the positive SETZB fold requirement. No optimizer barrier was weakened.
The inventory and script ownership audits pass.

### Source inventory and scope

48 optimizer helper functions, 22 rewrite families, pass 1/pass 2
decision sequences and mode-specific literal and store-forwarding
paths are enumerated, with source hashes. Two independent inventory/
object replay runs produce byte-identical ledgers. This is a bounded
G3a repair and inventory, not an exhaustive operand-domain proof.
Strict-base opcode/alias acceptance and encoding, raw data versus
instruction context, relocation arithmetic, linker transformations,
archive extraction and complete semantic/price closure remain G3b/G3c
and G4-G7 work. No production installation or commit; physical hardware
and later-CPU execution remain unqualified.

Evidence: HOME/tmp/gcc-task-g3-das-v143.MSDA7f52.
Manifests in pdp10-testkit/manifests:
PDP6-GCC-DAS-OPTIMIZER-REPLAY-20261205-V143.json
PDP6-GCC-DAS-OPTIMIZER-INVENTORY-20261205-V143.json

DAS source SHA256:
d5abe4a5e3c7197877face6f0d408dd386c7a3848c5d1e80bdf8fb14b5bf81c2
DAS SHA256:
c1f3937e445c81047829e58e9b0c07b8b57176c24dbb17244f3632d11ad7e298
DAS2 SHA256:
8b930260318843e59e4f1ebcb25248aee953e34bddc409dd22df3473ef093f0a
Inventory SHA256:
4943c3c530135d7720d809ac6cb1529e423eead4db8dda1b0bc494133e6c2a48

source_complete=false, deployment_ready=false.

<a id="host-requalification"></a>

## PDP-6 GCC current host DAS requalification (G5, v218)

### Source and build boundary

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

### Exact replay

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

### Corrected regression fixture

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

### Acceptance and remaining tasks

Host DAS requalified for the finite compiler-facing G3/G5 domain.
Preserve original v217 source/tool hashes in retained fields, bind
current host inputs and new DAS hash separately. Native DAS overlay
physical-memory and deployment acceptance remain independent; do not
promote this host result to native acceptance. Native floating and
other unobserved emitters, supported out-of-fixture policy applicability,
G2/G5 closure and G6/G7 remain open. No compiler change, installation
or commit. source_complete=false, deployment_ready=false.

### Reproduction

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
