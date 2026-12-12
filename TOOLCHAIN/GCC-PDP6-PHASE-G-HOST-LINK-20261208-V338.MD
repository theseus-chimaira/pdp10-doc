# PDP-6 GCC Phase G host linker/archive deployment v338

2026-12-08. v335/v336 completed all eight bounded repair stages:
5104 historical dynamic observations, 80 rejects; six repair matrices
2914 printer cases, 2788 fresh model outcomes, and six natural C
configurations with 12 fresh model outcomes. 230 intentional negative
model outcomes, 27216 positive checks in the six matrices. The five
initial preflight failures were historical tool hash mismatches.

## Installed host tool defect

The installed December 4 DLINK silently accepted relative LH18 at
base zero, losing the required left-half load fixup. Current DAIMOS
source already contains the G3 repair: a DXR RH-only map cannot
represent relative LH18. A fixed-base or absolute-symbol LH18 remains
valid; the MRES companion may not bypass DXR representability.
All 201 historical relocation objects reproduce exactly with live DAS.
The current source-built DLINK passes all 378 historical relocation
cells, including 72 required rejections, both MRES companion cases,
and the fixed-base guest image identity. Current GCC compiles and
links 72 C configurations, 24 changed objects relative to v261, all
144 AAP/SIMH runs PASS. Original imports/exports/ABI and supported
relocation form domain preserved. No new classification is implied.

The installed old reader also gives 26 incorrect results in 48
historical DARC framing/index cells. Old DARC incorrectly accepts
both writer overflow controls. Source-built candidates pass all
48 reader and three writer cases. All 20 shipped GCC archives
rebuild byte-identically from their 263 original member instances.
A report hash typo and a Path/string serialization error in the
archive test harness were corrected; full final replay passes.

## Deployment and retained qualification

Build both host tools with the canonical -O2 -std=c99 -Wall -Wextra
-Werror recipes. Independent rebuilds match candidate bytes. Replace
only canonical bin/dlink and bin/darc atomically, retaining both
original executable bytes/modes in the transaction backup. GCC dlink
symlink and DARC alias resolve to those canonical files. All six
GCC architecture/ABI driver selections match; five targeted live
positive/negative controls pass. Existing memory integration test
passes all 12 GCC/KCC model executions. No rollback required.

New DLINK SHA256:
cf8d6c3736b538ced3cf7a4199d0f53b33bf0c1b9986dba47c221455d91f28ea.
New DARC SHA256:
8049fddabdba144e5612469f5d043dfd651eab6c4987b0bec02892973bd4d5ad.
No compiler, DAS, KCC or archive change. All 38 installed-file
identities retained, all unchanged tools verified. OS libc untouched.

Relink exact 646 runtime callers, 1400 repair/natural guests,
586 historical static and 68 historical dynamic guest groups.
All 2700 complete DXR images and maps match prior qualified bytes;
verify model identities and result markers, retain 5400 historical
model outcomes without rerunning emulators. All 612 dependency links
and two genuine console links identical, four external and two
missing-veneer controls still reject. No instruction/operand
reclassification. Existing source and context classifications retained.

## Boundaries

Completed host DLINK/DARC deployment and the stated evidence rebind.
G3 as a whole remains open for remaining live-tool evidence; G2/G5
semantic/context, ordered requests, costs and G6/G7 acceptance remain
open. No full processor sweep or KA10 work. Five testkit scripts
registered; 1376 scripts, zero ownership issues.

Manifest PDP6-GCC-PHASE-G-HOST-LINK-20261208-V338.json.
SHA256 dc50a1f3894578bd0e2ead0a2f202033f033afa1316b64b972930498b784a654.
Raw candidate evidence HOME/tmp/gcc-phase-g-reloc-v337.hFO4akFN.
Raw deployment evidence HOME/tmp/gcc-phase-g-tool-install-v338.gkrjXxhC.
Backup: install/backup under the deployment evidence directory.
