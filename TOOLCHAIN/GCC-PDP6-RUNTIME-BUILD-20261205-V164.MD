# GCC PDP-6 runtime build provenance (G4a, v164)

## Result

All 20 current runtime archives are reconstructed byte-for-byte
from source using the v163 private candidate. The original v142d
libgcc build log and generated libgcc.mk establish the actual
per-member command and archive order; no member selection is
inferred from exported names. The current cc1 is byte-identical
to the original compiler. The retained build directory supplies
the original generated headers. The replay uses the current
private driver, DAS and DARC, not historical assembler binaries.

- 220 libgcc instances: all compile to their original object
  bytes; independently emitted C assembly or preprocessed assembly
  input reassembles exactly. All four archives match in order
  and content (56/56/54/54 members).
- 43 optional member instances: seven canonical GCC/KCC scripts
  rebuild all sixteen archives. Each retained assembly input
  separately reassembles to the corresponding original object,
  including the raw72 common assembly view and the explicit
  native-only KCC DImode conversion exclusion.
- 263 member instances, 150 distinct object byte identities.
  All archive hashes, offsets, exports/imports, integer ABI tags,
  section lengths and relocation counts match the G3 inventory.

The manifest records 31 primary source paths, 26 distinct
libgcc dependency paths/roles (including generated tconfig.h),
142 current source hashes, actual driver/tool identities, and
original recipe-log/makefile identities. The optional libraries
bind their canonical source and build-script trees, including
shared headers. This is a source rebuild of the runtime members,
not a new clean compiler configure/bootstrap build.

## Stored-word inventory

19726 TEXT, 680 DATA, 24 BSS words and 4667 relocation records
across the 263 instances. Every TEXT word is decoded into a
candidate opcode and I/X/Y-address category, yielding 161
numeric opcode candidates and 239 candidate address classes.
These are bit-pattern inventories, not a claim that every
TEXT word is an instruction. Literal pools, data tables, embedded
constants and optimizer rewrites need separate classification.
An AC-range Y field alone does not establish operand residency.
Do not promote these counts directly into timing or semantic
coverage.

## Reproducibility and next coverage

Two complete rebuild runs produced byte-identical manifests.
No compiler, assembler, linker or runtime source changes.
G4a closes build-input provenance only. G4b must classify
actual executable instruction bodies versus embedded data,
map relocation dependencies and join exact object identities
to existing F/D/E and runtime semantic/extraction evidence,
then test uncovered supported domains. No fresh guest execution
is claimed by this checkpoint. G2/G5-G7 remain open.
DAS size work deferred. No production install or commit.
source_complete=false, deployment_ready=false.

Replay:
  tools/audit-gcc-pdp6-runtime-build-v164.py
  --git-root HOME/git
  --prefix HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6/prefix-v163
  --build-origin HOME/tmp/gcc-task-pointer-wrap-v142d.cFmaKNjs
  --work NEW_DIRECTORY --output NEW_MANIFEST

Evidence: HOME/tmp/gcc-task-g4-runtime-v164.eYyFQiu5.
Manifest: PDP6-GCC-RUNTIME-BUILD-20261205-V164.json.
SHA256: 2db86e106a2c25c400ad6b08ba470eaaaf381f9842a61b1fda77bfd35563a566.
