# GCC PDP-6 G3c2c2: forward assignment identity (v153)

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

## Qualification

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

## Native images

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
