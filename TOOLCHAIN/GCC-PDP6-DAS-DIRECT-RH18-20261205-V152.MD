# GCC PDP-6 G3c2c1: direct DXR RH18 range validation (v152)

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

## Qualification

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

## Native build and remaining work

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
