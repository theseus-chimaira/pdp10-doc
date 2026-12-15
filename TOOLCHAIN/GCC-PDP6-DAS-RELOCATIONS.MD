# PDP-6 GCC: DAS RELOCATIONS

Historical host assembler/linker research and qualification from 2026-12-05 to 2026-12-06. Original measurements, source identities and qualification scope are preserved. These are historical reports, not a current DAS or DLINK contract. See GCC-CLEANUP.MD, the current DAS documentation and later compiler qualification for subsequent changes.

<a id="dot-section"></a>

## GCC PDP-6 G3c2a: DAS dot section identity (v150a)

The location counter is now associated with the actual current
section before evaluating expressions. This includes pass 1 and
pass 2 statements, conditional/repeat expressions, zero-width
assignments at section ends and TEXT literal-pool emission.

The former deferred dot section marker allowed relocation emission
to infer the target section from the displaced value. This is
incorrect when independently linked section bases change. The
relocation algebra now compares the explicit original identities.
The obsolete deferred-marker handling in ADDR30 and WORD36 is
removed. The existing flattened assignment fallback is not yet
fully repaired.

The expanded test also exposed an independent defect: raw data
words beginning with a dot lost that character before expression
evaluation. LONG and literal-pool expressions such as .-4 or .1
were therefore interpreted as absolute constants. v150a keeps
the original expression pointer separate from the operator parser.
The existing bare-dot full-word restriction is not extended.

The v149 multi-object reproduction now emits DATA with addend -1
and links to 01003 instead of 01000.

### Qualification

- 242 plain/folded object cases and 246 relocation records.
  186 old failures: 26 valid-input rejections, 160 incorrect
  objects. Tests include TEXT/DATA displacement, instruction and
  POINT operands, LH/RH fields, LONG, SET/EQU across TEXT/DATA/BSS,
  literal and nested literal references, conditionals, repetitions
  and numeric local labels.
- 1186 independently reconstructed linked images at bases 020
  and 01000, both object orders, plus eligible base-zero cases.
  Six cross-section cancellation controls rejected.
- Fifteen unaffected direct V1 mode controls byte-identical.
- Five output modes on AAP and SIMH, six result words each:
  60 candidate comparisons pass, 42 old result mismatches.
  Direct DXR replay agrees with DXRCONVERT.
- Prior G3a/G3b replays and existing fast/full, optimizer, link,
  phase, layout, DOBJ1 and DOBJ3 suites pass.
- All 201 v149 link fixture objects and 72 actual GCC -c objects
  byte-identical. All 20 runtime archives unchanged.
- Complete reviewed source delta reconciled. All 47 optimizer
  functions and the bounded operand scanner unchanged. Two
  source-bound rebase/object replays identical.
- Inventory and ownership audits pass: 821 scripts, 675 entries.

### Native resident storage

All three final native images validate. Sizes in 36-bit words.

| Image | v148c/v149 | v150 | v150a |
| --- | ---: | ---: | ---: |
| DAS | 378 | 378 | 378 |
| DAS1 | 15780 | 15735 | 15735 |
| DAS2 | 13864 | 13793 | 13799 |

The explicit expression section costs one BSS word per phase;
BSS is now 836/638. With the assumed 1024-word stack, process
sizes are 17595 and 15461, saving 44 and 64 words respectively
versus v148c. The raw expression-prefix repair adds six DAS2
image words relative to v150. DAS1 remains 1211 words over
the 16384-word gate. No gate relaxation or native guest execution.

### Remaining G3c2 work

G3c2a closes the bounded dot identity/prefix defect.
G3c2b addend representability remains open. Actual v150a probes:

- MOVE 1,start+01000000 and POINT 9,start+01000000,35
  serialize an RH18 addend of zero. Explicit RH halfword
  expressions also lose the higher bits.
- MOVE 1,start-0400001 and .word start-0400001,,0123
  serialize positive 0377777 instead of diagnosing the
  unrepresentable signed addend. Do not confuse these with
  intentional packed left-half metadata in a full data word.
- .equ X,external+1 followed by .word X emits LOCAL_RH18
  TEXT+1, losing external symbol identity. DAS_SEC_REL fallback
  must not be used to guess an object's relocation base.
  Review assignment metadata and phase replay separately.

Remaining G3c relocation/link transformations and G4-G7 open.
No production installation, commit, physical hardware qualification
or DAIMOS implementation change this step.

Evidence: HOME/tmp/gcc-task-g3-dot-v150.y0LcNrwW.
Manifests: PDP6-GCC-DAS-{DOT-REPLAY,DOT-REBASE,MIXED-REPLAY,
QUOTED-REPLAY,MNEMONIC-REPLAY,OPERAND-REPLAY,OPTIMIZER-REPLAY}
-20261205-V150A.json in pdp10-testkit/manifests.

DAS source SHA256:
f47f2db255c63550889d03c6de42ffd2e9c64d4e08c36207d273d5be07cfbdde
DAS SHA256:
85d1ff60ef7841d1c07d4f38c1977d87e17a9378dd3fda94a5771a2767e87cd8
DAS2 SHA256:
ff81fd995d9f2e43d86458f01fd92136a8a032fa5d02a40102a22664115013db
Rebase SHA256:
cd748e4944e87fbf6a98b9416e52bfb39aa588fcef06f1fff333897f4cd9714c
source_complete=false, deployment_ready=false.

<a id="reloc-addends"></a>

## GCC PDP-6 G3c2b: DOBJ addends and assignment identity (v151)

Both host and native DOBJ writers now accept only exact halfword
relocation addends in the inclusive octal range -0400000..0777777.
Local section bases are removed before validation. Explicit effective
addresses, POINT addresses, and explicit LH/RH fields no longer pass
through the legacy masking function. Full data-word expressions retain
the historical packed-LH-metadata/RH-relocation convention; this is
not general full-word arithmetic. Explicit WORD36 remains separate.
Empty explicit halves clear expression relocation state: previously
a missing RH could inherit the LH relocation and emit two records.

EQU and SET aliases of imported symbols retain an explicit external
identity, a full 36-bit addend, and a one-based object symbol ID.
A private hash domain in the existing spill-backed symbol store
retains the independent ID; SET snapshots use the same path.
Native phase export/import carries these symbol records without a
resident proportional array. The host-only SET relocation array is
removed, and section-relative local snapshots are evaluated against
the final section bases. Invalid local section identities are rejected
rather than inferred from the displaced value. Unresolved imported
aliases remain non-exportable as DOBJ definitions.

### Qualification

- 348 exact halfword/packed/empty-field object cells, 26 assignment
  and linked-image cells, 116 reproduced old failures. All candidate
  cells pass. Boundary addends, TEXT/DATA/BSS/imports, indexed EA,
  POINT, literals, packed words, alias chains and SET source-order
  snapshots are included.
- 242 prior dot objects, 1186 independently reconstructed images,
  60 candidate guest result comparisons, six negative and 15 direct
  controls pass.
- G3a optimizer, operand, mnemonic, quoted and mixed-literal replays
  pass. The standalone v144 inventory test expects the old fixed-AC
  alias-table syntax and fails on the later v146 representation.
  The v150a/v151 v144 collector outputs are identical (425 rows);
  the v146 exact 457-spelling matrix passes.
- Existing DAS fast/full, DOBJ/DARC/DLINK integration and WORD36
  emission suites pass. All 201 prior link fixtures and 72 actual
  GCC -c objects are byte-identical; all 20 archive hashes match.
  Current GCC driver selects the private candidate DAS.
- Two final rebase ledgers identical. Inventory audit: 677 special
  entries, no duplicate IDs, no unowned test sources, zero errors.

### Native images (RAM optimization deferred by project owner)

Native DAS, DAS1 and DAS2 build and pass DXR validation. These are
image/build checks, not native guest execution.

| Image | Image words | BSS | Process with 1024-word stack |
| --- | ---: | ---: | ---: |
| DAS | 378 | 0 | 1402 |
| DAS1 | 15849 | 837 | 17710 |
| DAS2 | 13888 | 639 | 15551 |

DAS1 is 1326 words over 16K. No size optimization or gate relaxation
in this step; size work is deferred explicitly. Native guest acceptance
is still outstanding.

### Remaining G3c

G3c2b is closed for the tested DOBJ halfword and imported-alias domain.
Direct DXR still accepts MOVE 1,start+01000000 and wraps the address:
separate representability review next (G3c2c). Forward EQU of a
later local label (X,later+1) is rejected by both v150a and v151;
classify/repair the supported forward-assignment domain without
mistaking a forward local for an import. Remaining relocation/link
review and G4-G7 stay open. No production installation or commit.
No physical hardware qualification.

Evidence: HOME/tmp/gcc-task-g3-addend-v151.g2qrlBKX.
PDP6-GCC-DAS-RELOC-REPLAY-20261205-V151.json and
PDP6-GCC-DAS-RELOC-REBASE-20261205-V151.json.
Rebase SHA256: 39b198a68f777621d0f3e230f6f3bcc941363fc1d1501a8a2600de3e69847617.
source_complete=false, deployment_ready=false.

<a id="direct-rh18"></a>

## GCC PDP-6 G3c2c1: direct DXR RH18 range validation (v152)

Direct DXR assembly previously masked a resolved relocatable effective
address to 18 bits without checking representability. In contrast with
DOBJ, direct DXR evaluates the final contiguous image-relative address,
not an independent section addend. Explicit relocatable effective addresses
and right-half fields now require -0400000..0777777 (octal) before masking.
Negative signed displacements retain 18-bit wrapping. The check is shared
by host and native phase 2, including instructions, POINT and nested
literal instruction operands. Absolute numeric operands and legacy packed
full-word expressions retain their previous semantics. No DOBJ format,
linker, GCC or runtime implementation changes.

### Qualification

- 315 direct DXR cells: TEXT/DATA/BSS, five operand forms, seven boundary
  values and three output modes (file, folded, pipe). Independent expected
  words and RH bitmap; 90 old failures, all candidate cells pass. Nine
  absolute/packed compatibility controls are byte-identical.
- Original overflowing MOVE rejected, no output file. Existing v151 348
  object and 26 assignment/link cells pass. v150a 242 object cells, 1186
  linked-image checks and 60 candidate guest comparisons pass.
- G3a optimizer, operand, mnemonic, quoted and mixed-literal replays pass.
  Existing fast/full host and DOBJ/DARC/DLINK integration suites pass.
  Full suite first invocation lacked private dxrcheck; completed retry
  passed with the complete private tool set.
- Current driver selects private candidate; all 201 prior linker fixture
  objects, 72 GCC-generated objects and 20 runtime archives byte-identical.
  Two source-bound rebase ledgers identical. Inventory: 679 unique special
  entries, zero unowned sources, zero errors.

### Native build and remaining work

Native images build and pass DXR format validation. Image/BSS/process
words (assumed 1024-word stack): DAS 378/0/1402; DAS1 15849/837/17710;
DAS2 13928/639/15591. DAS1 unchanged, DAS2 +40 words vs v151. Native DAS
size optimization remains deferred by project owner. No gate relaxation,
no native guest qualification.

G3c2c1 closed for explicit direct RH18 fields. Forward EQU of a later
local symbol still fails: `.equ X,later+1` in DOBJ is tentatively bound to
an import in pass 1 and rejected as a redefinition in pass 2. v152
reproduces this failure. G3c2c2 next: distinguish unresolved local symbols
from imports, preserve source-order assignment and literal snapshots;
classify layout-dependent forward references. Do not mask the defect by
suppressing duplicate-definition diagnostics. Remaining G3c and G4-G7 open.

Evidence: HOME/tmp/gcc-task-g3-dxr-v152.OV6nZrmC.
Manifests: PDP6-GCC-DAS-DIRECT-RH18-{REPLAY,REBASE}-20261205-V152.json.
Rebase SHA256: 839196e39a9afb45db8bb3fa6758aa23f6f6259d4603f5c63862855012c53a63.
DAS source SHA256: 2b104d144f23792d73c7b4c63939b15f5961d3c126c70e73615ebdab9b57eb9b.
No production installation, commit, physical hardware or DAIMOS
implementation change. source_complete=false, deployment_ready=false.

<a id="forward-assignment"></a>

## GCC PDP-6 G3c2c2: forward assignment identity (v153)

Pass 1 formerly classified an unknown EQU operand as an imported
symbol, even if a later definition made it a private local label.
Pass 2 then rejected the real local assignment as an EQU redefinition.
Implicit phantom globals also entered the object symbol table.

Unresolved single-base expressions now carry a private spill-backed
forward anchor, independently of any DOBJ symbol index. A bounded
iterative resolution of the completed symbol table finalizes EQU and
SET snapshot values before entry calculation and phase export.
Local TEXT/DATA/BSS definitions retain section-relative offsets;
a true missing external receives an object symbol ID only after
local definitions are known. Numeric local labels cannot create imports.
Direct DXR local assignments use section identity instead of a
premature flattened address, retaining correct final section placement.

Unresolved EQU definitions reserve their names during pass 1; genuine
duplicate EQU or label definitions are still rejected. Single-base
forward chains resolve before output, including use before the EQU
directive and exported aliases. A SET snapshot which originally used
a symbolic literal key retains that key even if its final value is
absolute. Later mutable SET values must not be used retrospectively.

Expressions which cannot reduce to one unresolved base are marked
deferred and evaluated at their source assignment in pass 2. They
cannot supply values for earlier emission or pass-1 layout. General
multi-base forward dependency resolution is not claimed; source-order
conditional visibility remains separate from final symbol resolution.
No additional proportional resident array or recursive chain walker.
No DOBJ format, GCC, linker or runtime source changes.

### Qualification

- 288 independent assignment cells, 212 independently reconstructed
  linked images at bases 0 and 01000, 174 old failures. All candidate
  cells pass. TEXT/DATA/BSS, declared and private targets, signed
  addends, forward and reverse EQU chains, absolute and imported aliases,
  exported entries, literal SET capture, numeric locals, source-order
  visibility and same-base cancellation.
- Seven invalid families: cycles, self-reference, duplicate EQU,
  duplicate label, future SET, unresolved layout, missing numeric local.
  All candidate configurations reject without retaining output files.
- Ten AAP/SIMH guest runs across five output modes, 30 independent
  result comparisons. Guest exercises forward local address, symbolic
  SET literal and a forward absolute chain.
- All eight earlier G3 replays pass, including 315 direct RH18 cases,
  374 DOBJ addend/assignment cells, 242 dot objects and 1186 dot linked
  images. Existing fast/full host and DOBJ/DARC/DLINK integration pass.
- All 201 linker fixtures, 72 actual GCC -c objects and 20 archive
  hashes unchanged. Driver selects private candidate; two identical
  source-bound rebases. Inventory: 681 unique special entries, no
  unowned sources, zero errors.

### Native images

All three native images build and pass DXR format validation.
Image/BSS/process words (assumed 1024-word stack):

| Image | Image | BSS | Process | Process delta vs v152 |
| --- | ---: | ---: | ---: | ---: |
| DAS | 378 | 0 | 1402 | 0 |
| DAS1 | 16333 | 839 | 18196 | +486 |
| DAS2 | 14177 | 641 | 15842 | +251 |

Native size optimization remains deferred by project owner. No gate
relaxation or native guest execution. DAS1 is 1812 words over 16K.

G3c2c2 closes the bounded single-base forward-assignment repair and
source-order deferred-expression scope. Remaining G3c: enumerate
relocation producer/consumer domains, exact DOBJ3 WORD36 arithmetic,
fold-plan remapping, DARC extraction and optional DXR/MRES output
modes; reuse existing evidence and repair any confirmed defect.
G4-G7 remain open. No production installation or commit.

Evidence: HOME/tmp/gcc-task-g3-forward-v153.Zg6vUqqr.
Manifests: PDP6-GCC-DAS-FORWARD-ASSIGNMENT-{REPLAY,REBASE}-20261205-V153.json.
Rebase SHA256: e8d30c9c4e7cc515e05dcebd158e7285f6b3a6fd08063ccf5dd905b7a9a34666.
DAS source SHA256: 2679ab2d71c740b4975e6e99213a4ffd50b671c2a1c26372209f100a764dcd5b.
source_complete=false, deployment_ready=false.
