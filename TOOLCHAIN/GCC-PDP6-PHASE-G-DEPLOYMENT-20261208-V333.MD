# PDP-6 GCC Phase G shared libc deployment and source inventory v333

2026-12-08. Deploy the v332 qualified common libc, retaining the
installed v322 compiler and the separate DAIMOS OS libc unchanged.
The installed archive provenance, caller and dependency ledger now
bind the optimized common library bytes. This is not Phase G closure.

## Deployment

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

## Runtime rebind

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

## Size regression diagnosis

The heap and stdio current builds reproduce the exact resident-size
increase already documented for the v142d typed local pointer wrap
repair (GCC-PDP6-TYPED-POINTER-WRAP-20261205-V142D.MD). In the v332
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

## G2/G5 source identity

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
