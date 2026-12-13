# Host object and storage source synchronization V1

2026-12-13. The existing independent bootstrap build remains supported; no dependency on an already installed DAIMOS toolchain was added to the shared object or storage sources.

## Object tools

DAIMOS/tools/host and daimos-tools now contain byte-identical DLINK, DOBJ, DARC, OBJDUMP, P10FOLD, P10OBJOPT, strip and stack-policy sources (nine files). Retain the bootstrap's local TEXT boundary-addend handling and mixed in/out fold-range guard in the shared linker, as well as detailed relocation overflow diagnostics. Retain the integrated linker's DOBJ2/3, archive framing, whole-word relocation, PURE checks, garbage collection and canonical DXR support. Named out-of-object folded addends remain rejected. The boundary fixture compares exact addresses at 020 and 01000. Both host linker binaries are identical. Active DOBJ2/3 tests and isolated optimizer test commands use p10objopt; historical test names and manifests remain unchanged.

DOBJ2 32 tool calls, DOBJ3 58 checks, strip 29 cases, canonical DXR 21 negative controls and stack policy fixtures pass. Four boundary tests and source parity pass. Installed DLINK SHA256 6554aaceb6315b297a8cde622cd116d24bea2a8e663103dfc0d881b87750cd12; installed stack-policy test repeats successfully.

## Storage tools

The bootstrap MKDSK, MKD6FS, D6FSCK and D6MAINT now match the integrated sources. Preserve explicit reserved-range descriptors, unique random 72-bit filesystem IDs, configurable FCB reserve and changed-block-only repair. TSFS producer, checker and format header match the integrated block LZ/RLE codec. Remove the unused standalone d6lz-codec.c/.h (the old TSFS codec); do not change unrelated compression executables. The corrected checker masks regular-file flags separately from mode. Existing eight-member empty TSFS test and new stored/packed regular-file corruption checks pass. Five D6FS test suites, layout V1192 and PATH checker lookup pass. New private-image test confirms distinct nonzero IDs and explicit FCB reserve option; source parity checks eleven storage files. The first test harness attempts needed source path and DECtape halfword-format corrections; reruns pass. All storage binaries match the existing installed ones, so no replacement was needed. No user media modified.

## Remaining work

Status update: the remaining P10RUN and SIXMD-CHECK source differences were resolved in HOST-TOOL-SOURCE-SYNC-20261213-V2.MD.

Corrected source inventory: of thirteen divergent same-named host sources, eleven have been synchronized. P10RUN (canonical batch runner owned by daimos-tools) and SIXMD-CHECK (integrated descriptor/bundle library) still differ. Resolve their dependencies before replacing the separate bootstrap implementation. Source mirrors remain intentionally independent; parity tests guard against renewed drift, not a physical single-source repository migration. P10FOLD unification, full fresh system and KA10 qualification remain separate. Existing D6FS legacy layout acceptance has not been removed in this synchronization step.

Tests: daimos-testkit/tests/host/host-object-sync-v20261213-1/run-v1.py and host-storage-sync-v20261213-1/run-v1.py. Evidence HOME/tmp/host-object-sync-v20261213-1.w0V6rR. No commits or pushes in this step.
