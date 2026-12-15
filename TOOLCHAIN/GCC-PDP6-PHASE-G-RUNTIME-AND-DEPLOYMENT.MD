# PDP-6 GCC Phase G: runtime and deployment

Historical Phase G research and finite qualification, 2026-12-08 to 2026-12-09. Reported source identities, measurements and acceptance scope are retained as historical evidence. See GCC-CLEANUP.MD and the later Phase H, O2 and Os documents for subsequent compiler status. No fresh qualification is implied.

<a id="runtime"></a>

## PDP-6 GCC Phase G installed runtime rebind v331

2026-12-08. Installed v322/release v325 unchanged. The bounded G4
installed runtime execution, caller and dependency rebind is complete;
current runtime source/build rebind and G2/G5 prices remain open.

### Caller and execution evidence

Rebuild all 470 remaining historical configurations with installed GCC,
DAS and DLINK: 190 integer, 112 floating, 88 compatibility and 80
remaining helper configurations. Use the independent v310 canonical
unsigned native71 result oracle where applicable. All 470 linked images
and maps are byte-identical to their qualified v310/v311 references.
Retain 940 model outcomes only after verifying image/map identity,
original model binary identities, exact log hashes and expected result
markers. No new emulator execution is counted in this increment.
Eight unsigned division/modulo oracle objects differ from the original
v167 objects because of the already-corrected canonical result words.
The 176 fresh core/optional configurations from v330 remain separate.
The initial v331 audit misread four v311 terminal log hash field names;
correct the schema selection and rerun all 470. All pass, with no
new target defect.

Reconstruct complete driver-reported C header dependency sets with
both the retained v163 compiler/prefix (verified cc1 identity) and
installed v322. All 182 C configurations match: 70 core, 102 optional,
four compatibility, four remaining and two console. The nine originally
recorded header hashes match both prefixes. All ten distinct resolved
header paths have equal bytes; this reconstructs the historical prefix,
not retroactive proof of individual unrecorded file hashes on the
original execution date.

Rebuild both genuine DAIMOS console veneer links and both missing-veneer
negative controls. Client objects match the historical originals; the
current linked images/maps differ, but independent relocation and exact
WRITECHAR veneer instruction oracles pass. Genuine system call tests
remain link-only, not bare-emulator guest execution.

### Archive members and dependencies

Reconcile all 20 actual installed archives against v163 by full export
sets, not offsets. All 263 members map one-to-one (243 identical object
bytes, 20 changed). No added or removed exports or changed integer ABI.
All 362 export instances have dispositions: 326 callable exports have
current v330/v331 execution witnesses, 36 unchanged static/excluded
exports retain their historical classification. Rebuild all 306 member
and architecture profiles at relative base zero and fixed base 020
(octal); all 612 links match independently reconstructed DXR/map bytes.
Four missing external WRITECHAR dependency controls reject. These are
link tests, not additional guest executions. The 20 changed member
instances comprise ten memory/byte routines, two heaps, six stdio
formatters and two native71 divider members.

Script ownership: 1356 scripts, zero issues. Four versioned scripts
registered. All evidence files and scripts are hash-bound in
pdp10-testkit/manifests/PDP6-GCC-PHASE-G-RUNTIME-20261208-V331.json
SHA256 6dcee9956839c8467e38c5347652a1b188c9d7898c6cc3258df735867751833a.
Raw evidence: HOME/tmp/gcc-phase-g-runtime-v331.GkcNmOTE.

Remaining: current runtime source/build input reconciliation (including
intentionally retained older smaller stdio archives), G2/G5 changed
member instruction/data and price classification, live tool and other
semantic/lowering obligations, G6/G7. No compiler backend or installed
file changes, no KA10 work, no full cross-CPU sweep.

<a id="build"></a>

## PDP-6 GCC Phase G runtime build provenance v332

2026-12-08. Installed v322/release v325 unchanged. All 20 actual
installed archives reproduce byte-for-byte, with identified build
inputs for all 263 member instances. Current-source deployment is
not yet reconciled; do not confuse installed provenance with current
compiler output identity for every optional library.

### libgcc

Replay the 220 recorded member recipes against the current sources,
installed compiler and retained generated headers of the v322 build.
Independently assemble every member and archive the complete sets
in original order. All four archive hashes match the installation:
56 base/native71, 56 PDP-6/native71, 54 base/raw72 and 54 PDP-6/raw72
members. The retained old build directory's native71 archive copies
were stale (162-word divider instead of repaired 166-word divider).
Fresh replay includes the actual current repair and exactly reproduces
the installed archive. No target defect or make dependency defect
inferred merely from the stale retained build artifacts.

### Optional archives

Build all 16 freestanding archives with the canonical current GCC/KCC
recipes. Six are already byte-identical to their installed versions.
Reproduce the two older common libc archives with the pre-D/E memory
sources from KCC a4d8d2b29e1b434aad79fd960d6cb2b57329bd02 and current
unchanged members. Reproduce the two installed heap and six stdio
archives with the saved pre-v325 compiler (cc1 SHA256
58d7d66b6c749b31f87ebd2453e8f2d4f1c0f4735a30b360d3817fb8d21dd8e0).
Recover the historical v1/v2/v3 formatter sources from Git; all eight
C archive replays are byte-identical to the installed archives. The
current source/build inputs are hash-bound, as are historical sources
and the preserved compiler/driver. This accounts for every installed
archive without replacing the installation.

| Current candidate | Installed TEXT words | Rebuilt TEXT words |
| --- | ---: | ---: |
| Native71 libc | 886 | 857 |
| Raw72 libc | 770 | 741 |
| Native71 heap | 285 | 301 |
| Raw72 heap | 283 | 301 |
| STDIO v1 (each ABI) | 894 | 962 |
| STDIO v2 (each ABI) | 928 | 996 |
| STDIO v3 (each ABI) | 1786 | 1972 |

The 29-word libc improvement is the previously qualified D/E source
optimization, not a new compiler optimization. The installed GCC
and KCC common native libc archives are identical and still use the
older source. The current heap and stdio candidates grow; retain the
smaller installed archives pending G5 quality work.

### Current common libc candidate qualification

Relink all 74 v330 GCC core configurations using the same verified
caller objects, actual candidate native/raw72 archives and installed
other archives. Independently reconstruct both baseline and candidate
images/maps and verify providers. Run all 52 changed images on both
models; retain 22 identical-image results with verified baseline logs.
All pass. Linked resident words aggregate 87220 -> 86392; AAP steps
67417342 -> 67025746. In 36 cells both measures decrease; no cell grows
or needs more AAP steps. These aggregates are test-population totals,
not single-program RAM consumption or calibrated hardware timing.

Additionally compile the existing pdp6-libc-memory-v58.c test with
installed KCC, -S -v=nostats -x=pdp6 -m=gas and the installed KCC
include path, once with optimization and once with -n. Assemble with
DAS -F -C, link the historical verified CRT and current native libc
candidate with native71 libgcc available; independent link replay
confirms all four memory routines extracted from the candidate.
Both callers pass on both models. This is a focused ad hoc execution
of the existing testkit fixture, not a new full KCC sweep. Total new
model executions 108, retained outcomes 44.

Three versioned manual audit/test scripts registered, ownership
1359 scripts with zero issues. Manifest:
pdp10-testkit/manifests/PDP6-GCC-PHASE-G-BUILD-20261208-V332.json
SHA256 b5a22ca2654e30b120f2d209672e84f1a4de78f4c1a309bd7bf1347e7723ce9d.
Raw evidence HOME/tmp/gcc-phase-g-build-v332.ZVtKOxPq.

Next: reconcile deployment of the smaller shared libc across both
compiler views and raw72, update the installed identity ledger, then
continue G2/G5 instruction, operand, cost and size-quality work.
G6/G7 and KA10 remain gated. No target source, installed files, commit
or push in this increment.

<a id="deployment"></a>

## PDP-6 GCC Phase G shared libc deployment and source inventory v333

2026-12-08. Deploy the v332 qualified common libc, retaining the
installed v322 compiler and the separate DAIMOS OS libc unchanged.
The installed archive provenance, caller and dependency ledger now
bind the optimized common library bytes. This is not Phase G closure.

### Deployment

Verify the v332 candidate and all twenty prior installed archive
identities, the ten v325 compiler file hashes, the KCC native view
and the separate OS libc. Replace exactly three libp10c-v2.a files
(GCC native71, GCC raw72, KCC native) and the five changed assembly
listings in each native view. Same-directory atomic replacement,
original mode, verified independent backups and rollback on failure.
No rollback required. Backup: HOME/tmp/
gcc-phase-g-install-v333.1wHs0Pd0/install/backup.
The native archive hash is
26f580699b5daefbe50860a5ab82fdf9873f2a1e02d901ecec5aff51b504e0fa;
raw72 c17495e244ca670a7dd651c7b3a6cec4e2ee9629ea7787466f994357e49f8d5a.
The actual p10run compiler-specific selection test (GCC O2/Os, both
ABIs, KCC optimized/unoptimized) passes all twelve live model runs,
with exact selected archive identities and equal AAP/SIMH images.
No compiler, host tool or other library changes.

### Runtime rebind

Independently reconstruct baseline images using the backup and
current images using the installed archives for all 646 v330/v331
caller configurations. Verify the same exact caller objects and
model/log identities. 564 images/maps match prior qualified results;
52 match the qualified v332 candidate, and 30 optional-library
configurations change and run again on both models. All pass: 60
new model runs, 1232 retained outcomes (plus 12 live smoke runs).
All 263 installed members and 362 exports map by complete export set;
ten members change, 326 callable exports have current witnesses,
36 unchanged static/excluded exports retain their dispositions.
All 306 member profiles pass both relative/fixed-base links (612),
four missing external WRITECHAR controls reject. Both genuine
console links remain identical and both missing-veneer controls
reject. These six negative controls and links are not guest runs.

### Size regression diagnosis

The heap and stdio current builds reproduce the exact resident-size
increase already documented for the v142d typed local pointer wrap
repair (GCC-POINTER-SEMANTICS.MD#typed-pointer-wrap). In the v332
old/current assembly diffs, indexed char access introduces HRR for
word displacement and the HLLZ/IBP/ADD/HLL zero-Y carrier sequence.
This preserves the left half on address overflow and may increase
register pressure. The old compiler's shorter general arithmetic
was known incorrect on wrap cases; do not revert it. The bounded
heap/stdio valid-object execution tests pass with the smaller
installed binaries, but that is not proof of arbitrary wrap behavior.
Keep them pending a correct size improvement and reconcile new
current-source outputs before final release. No new optimization
claimed in this increment.

### G2/G5 source identity

Regenerate genoutput/gencodes and compare exact retained generated
files. Verify 64 actual cc1 profiles and 81 context atoms with no
unclassified profile atoms; three generator inventory negatives
reject. Compare v305/v301 to v322: 630 definitions, 625 code entries,
621 identical MD bodies, nine changed. Four changed repair definitions
(100,101,147,390); five length-only (89,93,94,241,430). The anonymous
code 430 changes source-derived ID but not generated code or operand
contract. Codes 56/57 have C printer fixes without changed MD text.
Map 508 original obligations (283 semantic, 121 dynamic, 104 lowering)
and all 450 original static paths without dropping any. Three queue
omission/duplicate/hash controls reject. Initial audit incorrectly
required operands on non-instruction definitions; correct the schema
handling and rerun successfully. This is source binding only; no
current context/semantic/cost or global acceptance closure inferred.

Four versioned testkit tools registered. Ownership audit 1363 scripts,
zero issues. Manifest:
pdp10-testkit/manifests/PDP6-GCC-PHASE-G-DEPLOYMENT-20261208-V333.json
SHA256 334b2edfee1483eac858ab8a68c75eed9af8fc0001b4be2eaed1c4eb5f9b5f03.
Raw evidence HOME/tmp/gcc-phase-g-install-v333.1wHs0Pd0.

Next rebind the actual static/semantic and lowering contexts and
ordered request/cost evidence, investigate safe size improvements,
reconcile live G3 tools, and compute G6/G7 acceptance. No KA10 work,
full cross-CPU sweep, backend change, commit or push.

<a id="host-link"></a>

## PDP-6 GCC Phase G host linker/archive deployment v338

2026-12-08. v335/v336 completed all eight bounded repair stages:
5104 historical dynamic observations, 80 rejects; six repair matrices
2914 printer cases, 2788 fresh model outcomes, and six natural C
configurations with 12 fresh model outcomes. 230 intentional negative
model outcomes, 27216 positive checks in the six matrices. The five
initial preflight failures were historical tool hash mismatches.

### Installed host tool defect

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

### Deployment and retained qualification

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

### Boundaries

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

<a id="host-halfword"></a>

## PDP-6 GCC Phase G host-tool and halfword evidence rebind v339

2026-12-08. Preserve previous classifications; rebind exact observations,
not a new instruction classification or a full processor regression.

### Host tools

DAS and DAS2 rebuild byte-identically from current DAS sources.
P10FOLD, OBJDUMP and P10SUPER rebuild byte-identically from DAIMOS
43d5d54e. Their direct-object sources are unchanged. The later shared
DOBJ changes concern archive read/write APIs unused by these three
tools. Current-source P10FOLD and OBJDUMP candidates also pass the
bounded regressions; no replacement required. Six host phase checks,
53 DOBJ1 and 58 DOBJ3 live checks, the corresponding candidate tests,
101 combined ABI commands and both local-section fold regressions pass.

The installed KCC exactly reproduces from e10e46f and fails the old
TLZ immediate negative control. Current 3f7bc1f contains c183018,
the correction to complement and extract only the target 18-bit LH.
No code workaround or new target rule. Old/new masks and caller DOBJ
bytes are identical (DAS previously truncated the oversized operand).
Install only the host KCC executable transactionally; backup retained,
no rollback. Both PDP-6 models pass 234 mask checks each, all 39 TLZ
immediate checks pass, the host personality test passes, and all 12
GCC/KCC memory integration model runs pass. All installed compiler
and archive identities except the host KCC executable are preserved.
KCC SHA256 05451a81eba0cb4ad11130a63604956be4339d436ef8a9034f27babf67ba03a4.

### Existing halfword proof and request evidence

All 30 historical v257 definition bodies and operand/RTL rows match
current v333 inventory. Retain 2814 independent bit truth checks.
Fresh GDB recognition, constraints, length and printer observations:
four profiles, 1096 cases, exact encoded probe objects. All 232
original no-library guest groups (224 semantic, eight requests)
relink with live DLINK v124 to identical complete image/map bytes.
Check historical model identity and result markers; retain 464
outcomes, 120 intentional negatives, 27072 positive checks in the
semantic domain. These are not new emulator runs.

Rebuild the AAP request observer from exact model inputs. Its binary
hash changes because the generated source path is embedded. Execute
eight fresh observer groups; all 688 marked intervals and all 4816
ordered request records plus HALT/result markers match the original.
Merged stdout/stderr order differs but neither record stream differs.
All eight injected extra-read controls reject. Initial preflight
caught concurrent DLINK change; initial observer binary equality
assumption was too strict. Both issues resolved, no target defect.

### Concurrent DLINK maintenance

The independent DAIMOS workstream installed v124 (MRES-only output)
and v126 (MRES extent checks) during this work. Both installations
retain the exact v338 2700-guest and dependency/console rebind report
hashes. The v126 source rebuild matches the live binary. Its recorded
matrix covers 378 DXR, 126 MRES-only, 126 paired and nine negative
cases. All 232 additional v339 halfword images/maps relink exactly
with v126, preserving the 464 outcomes and 688 observer intervals.
No source modification or replacement of DLINK by this task.
DLINK SHA256 89bf9d4e4e5acea3921642707c69a092f3717268061e0c77e24571aba310c302.

### Scope and evidence

Completed bounded host-tool provenance, KCC TLZ installation and
v257 halfword semantic/request evidence rebind. Other G2/G5 context,
ordered request and cost domains, remaining G3 generated-form evidence
and G6/G7 acceptance are open. No new GCC/backend or runtime archive
change, no KA10 work, no full cross-CPU sweep. 1379 testkit scripts,
zero ownership issues. No commits or pushes by this task.

Manifest PDP6-GCC-PHASE-G-HOST-HALFWORD-20261208-V339.json,
SHA256 92e0b10708bd682d667b3f0acebac0ff9e95c610d86d1f259d34cb8bacf2e152.
Evidence HOME/tmp/gcc-phase-g-tools-v339.W9BhqMhK; KCC backup
kcc-install/kcc-before-v339 under that directory. The manifest
records both external DLINK installation records and their evidence.

<a id="runtime-forms"></a>

## PDP-6 GCC Phase G runtime emitted forms v345

2026-12-08. Rebind the current installed runtime instruction/data word
provenance to the current DAS host source and exact archive identities.
Use the anchored v339 source rebuild recipe and existing v218 observer
instrumentation. The plain host binary is byte-identical to installed
DAS. For every member the live and instrumented object bytes agree;
independent DOBJ decoding and archive extraction confirm body identity.

### Installed runtime

20 archives, 263 member instances (220 libgcc, 43 optional).
TEXT contains 18359 instruction words, 369 literal words and 328 other
data words, total 19056 words. Separate DATA 680, BSS 24. The 935
unlinked normalized instruction forms include 22 not present in the
historical v261 normalized ledger. Unlinked residency is not a linked
operand or runtime address observation; no new timing policy is assigned
from this comparison. The exact linked forms and context/cost joins
remain required. No guest executions or new full G3/G5 closure.

### Eight uninstalled heap and stdio candidates

| Archive | Native 71 TEXT delta | Raw 72 TEXT delta | Native 71 instruction delta | Raw 72 instruction delta |
|---|---:|---:|---:|---:|
| heap | 16 | 18 | 16 | 18 |
| stdio v1 | 68 | 68 | 67 | 67 |
| stdio v2 | 68 | 68 | 67 | 67 |
| stdio v3 | 186 | 186 | 184 | 184 |

Aggregate increase 678 TEXT words, including 670 instructions and eight
literals. No DATA/BSS increase. These are aggregate archive member
counts, not the resident footprint of a single application. Keep the
smaller installed archives until the actual optimization and semantic
qualification of the new code is complete. Do not remove necessary
pointer-wrap preservation merely to reduce size.

The first execution reached all 263 installed and eight candidate
comparisons successfully; report serialization failed because the
inherited hash helper expects Path rather than str. Corrected the
serialization and added artifact audit mode, which revalidates the
original trace/object/source identities without claiming another run.
No compiler or assembler defect was observed. No installation changes.

Manifest PDP6-GCC-PHASE-G-RUNTIME-FORMS-20261208-V345.json.
SHA256 24cb346b968a3acdadb681fda9da79891c56e62c8803f292f778a9291301a085.
Raw report SHA256 57effc849c0e41e3bba71a5e5c99b845f98a384e68f9af577dbab5abb0f55c47.
Evidence HOME/tmp/gcc-phase-g-form-v345.pFTwLBn2.
1385 testkit scripts, zero ownership issues.

<a id="runtime-linked-price"></a>

## PDP-6 GCC Phase G runtime linked forms and timing v347

2026-12-08. Bind the v345 actual archive instruction provenance to
qualified live v126 DLINK images. Independently reconstruct archive
extraction, relocations and dependency links at base zero and octal
20, and all 646 runtime caller images at octal 1000. Verify original
root, image/map and tool identities. The relocatable base-zero image
is not an observation of runtime AC residency; classify only fixed-base
member TEXT, not arbitrary caller words or literal/data words.

### Result

612 dependency links cover all 263 installed archive members. The 646
qualified caller images select 235 distinct members. Both fixed-base
corpora contain the same 935 normalized linked form keys. All 22 prior
unlinked gaps join to linked forms; 62 linked keys absent from the v261
ledger cover 33 known opcodes. Of these 62, 41 are direct relocated core
forms and 21 other forms. This is not a new opcode classification.

Reuse hash-anchored independent v209/v210/v212a/v213/v215/v231 result
and timing model sources and fresh host AAP probes. The five bounded
families produce 12492 intervals (byte 426, control 5220, multiply/divide
2041, stack 1164, ordinary word 3641). All results agree with the
independent models; exact repeat and missing/duplicate/wrong-tick
negative controls pass. First preflight rejected a transcription error
in the v212a manifest hash; corrected against the original manifest.

The initial generators match a representative actual Y for 15 forms.
Additional exact representative-Y tests for the remaining 47 forms
produce 6433 intervals (byte 426, control 3534, multiply/divide 1513,
stack 960). Physical operand/index aliases are preserved; DIVI uses
an independently constructed canonical dividend for the actual divisor.
All additional intervals repeat exactly; 12 additional negative
controls pass. All 62 forms now have bounded result and timing evidence
including at least one actual linked representative word. Total 18925
intervals plus exact repeat, 27 negative controls. This does not claim
all linked addresses or arbitrary dynamic operand/alias contexts, exact
application timing, complete ordered memory requests, or G5 closure.
No fresh guest-model runs, compiler/assembler defect or installation
change. No new classification. Full context and natural emitted-form
joins and heap/stdio optimization remain open.

Manifest PDP6-GCC-PHASE-G-RUNTIME-LINKED-PRICE-20261208-V347.json.
SHA256 68494d03e71e11af80cf9e895ba58e832853ad341394992a0c47cb634e68eb09.
Evidence HOME/tmp/gcc-phase-g-linked-v347.mgfqYRCJ.
1388 testkit scripts, zero ownership issues.

<a id="floating-image"></a>

## PDP-6 GCC Phase G floating-point image rebind v367

2026-12-08. Bind 300 exact v362 floating-point translation units and
126 startup roots to v226/v307 historical FP images. Reassemble all
426 roots with the original DAS -c invocation; all match historical
objects. Actual current dlink plus independent replay of libgcc
selection and linked image/map: 126 exact images, 472 selected archive
member instances. Verify historical model reports and embedded output,
including original nonzero expected words. Retain all 252 historical
model results; no fresh guest runs required. 678 artifact checks at
consolidation. Current installed tools and private clean candidate
identities verified. No new classification or installation changes.
This is bounded FP guest image identity, not proof of every FP hook,
producer context, or nominal timing path.

Manifest PDP6-GCC-PHASE-G-FLOATING-IMAGE-20261208-V367.json.
SHA256 fff4c7371e716ab064737fb0ab8d1111a5d2ac57db1d3875cc834bb965675e54.
Evidence HOME/tmp/gcc-phase-g-clean-v361.qpFFtRxa/floating-v367.json.

<a id="system-compiler"></a>

## PDP-6 GCC v382 system compiler and current runtime v389

2026-12-08. User approved intermediate production promotion of the
exact v382 binary. Compiler SHA256
493a3f0bdc3204467e1d594b302378c05093097e729749a7f9d3e57e5c95e468.
Source commit 550d35f5 consolidates the exact v361 pointer optimization
and v382 three-source native71 arithmetic repair. Replace cc1
atomically under PDP10_PREFIX, preserve permissions and old bytes,
verify the six actual architecture/ABI driver selectors. All 48
signed/unsigned/residual configurations replay through the installed
driver without private -B: 96 model runs, 66144 positive word checks,
48 exact v382 assembly/object/image/map pairs.

The canonical runtime rebuild reproduces all 14 v361 archive hashes.
Install eight native71/raw72 GCC heap/stdio archives and listings;
install the shared native heap in the KCC view, as specified by
install-core-v3.sh. Preserve KCC-specific formatters, DAIMOS OS libc
and unrelated installed tools. Compared with corrected v322, eight
GCC archives save 196 TEXT words, DATA/BSS unchanged. They remain
482 words larger than historical installed archives; the historical
smaller code does not establish correct pointer-wrap behavior.

All 220 libgcc member recipes rebuilt using actual installed GCC and
verified generated headers. All four architecture/ABI archives
exactly match the installation. Recompile 102 optional callers and
independently reconstruct selected archive members and linked images.
98 exact v353 image/maps retain 196 prior model outcomes; four
changed console images pass both models. Initial replay completed
execution but failed report serialization on a str/Path mismatch.
The corrected existing-artifact audit verifies all 102 results and
does not rerun guests. Shared KCC allocator opt/noopt PDP-6 AAP/SIMH
4/4 PASS; archive extraction and missing-provider negative PASS.
1426 registered testkit scripts, zero ownership issues.

Manifest: PDP6-GCC-PHASE-G-SYSTEM-COMPILER-20261208-V389.json.
SHA256 a68d800885255d7333e58a525cb3fcc96b991fa394c9ce9ef6a8ac37c009db49.
Evidence: HOME/tmp/gcc-pdp6-system-v385.upxbrilb (old cc1 and runtime
backups, install-v385.json, runtime-v386.json, signed/unsigned.json,
libgcc-v387.json, optional-v387.json, kcc-heap-v388.log).
This is a qualified intermediate installation, not G6/G7 closure.
The independent clean build and full affected compiler-context
evidence rebind remain outside this completed promotion.
