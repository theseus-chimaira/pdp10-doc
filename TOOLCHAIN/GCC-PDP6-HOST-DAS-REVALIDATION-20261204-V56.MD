# PDP-6 Task B: host DAS and source-bound audit revalidation v56

Task B CLOSED. DAS c48ba8e, GCC implementation 798c968c, testkit
c95b8062, GCC task status 6a7e8f7b. The current review is
PDP6-GCC-REACHABILITY-20261204-V8.json, selected by the v8 auditor.

## Source changes and host behavior

Exactly two of the 66 V7 source hashes changed: das/das.c and
pdp10-gcc/gcc/config/pdp10/pdp10.c. DAS c48ba8e moves private phase
and scratch filename construction into a shared helper. Uppercase
.DXR uses .D2R, uppercase .DOBJ uses .O2R, and other suffixes retain
append behavior. The host object mode bypasses phase files. The
literal-record buffer repair and output section-size checks are
native-only. No host instruction encoder or folding transformation
changed. The GCC v55 Task A helper merely makes the register-divisor
price explicit; the focused v55 tests established equivalent prices.

The committed DAS tree was exported using git archive, and all six
host executables rebuilt. The current DAS source matches HEAD exactly.
DAS2 is byte-identical to the qualified v46 executable. The combined
private prefix uses the rebuilt DAS and Task A candidate cc1, with
explicit checks of the driver tool selection and unchanged installed
runtime archives. Production was not modified.

## Validation

| Check | Result |
| --- | ---: |
| Complete DAS suite, including GCC/KCC corpora | PASS |
| DOBJ relative-layout execution and DXR phase transport | 7/7 |
| Actual host phase filenames, cleanup and equivalent pipe output | 6/6 |
| Extended ABI/linker commands | 103/103 |
| Compiled multilib selection | 5/5 |
| Distinct retained assembler source/object pairs | 686/686 identical |
| Retained object references represented by those pairs | 3720/3720 |
| Source-bound review | 66 hashes |
| Exceptional RTL declarations | 32 reviewed |
| Ordinary fixed timing forms | 1324/1324 |
| Special formula cases | 32 |
| Retained AAP intervals | 4493020, zero unpriced |
| Retained numeric opcodes | 150 |
| Independent link map/image replay | 928/928 |
| Stale V7 review negative control | rejected, no report |
| Script ownership | 726 scripts, zero issues |

For retained object reassembly, the original p10run input list was
read from each cell log and paired with its numbered archived DOBJ.
Identical source-content and original-object hash pairs were deduplicated.
All 933 distinct input paths were checked for external include directives;
none were found. The 686 distinct pairs were assembled with the same
-c -o interface and compared to their original object hashes. This
is offline reassembly, not a new compiler or emulator sweep.

The initial extended ABI attempt exposed a stale reference prefix:
its supposed legacy darc was a symlink to the current production
reader. A genuine pre-tag darc/dlink pair was rebuilt from the parent
of daimos-tools b1de822. The combined candidate prefix was also
corrected to use local compiler executable-directory links rather
than an absolute symlink to the production lib tree. All 103 commands
then passed with the selected candidate DAS and cc1. The permanent
phase-path test records the actual filename passed to real DAS2 and
checks preservation of the other private-name family.

The V8 review uses current committed source hashes and the retained
original archive paths required by the historical link records. The
bounded audit succeeds. Task G remains OPEN; source_complete and the
broader coverage gate are not asserted by this Task B result. Tasks
C-F remain open. No full GCC/KCC sweep or physical hardware tests.

## Evidence

HOME/tmp/pdp6-task-b-v56.9qJa3d55 contains das-source-v56, prefix-v56,
build-das-v56.log, das-full-v56.log, layout-v56.log, phase-path-final-v56.log,
abi-final-v56.log, multilib-v56.log, object-replay-v56.tsv,
object-replay-v56/, audit-v56.json, audit-v56.log and stale-audit-v56.log.

Candidate DAS SHA256:
c68cb67429737fb7c995214f4f2e7b3ea5ed8d3db2bc6da184dd05021db9ab55
DAS2 SHA256:
3ed4d4fc17e543f1ac6aaa0ba16a625a4e0310e67bf9b3caef86d3992feaf83a
Task A cc1 SHA256:
8329bcd2ed3cecec23758e58ae6f1cb607ed746f8cdfaff333adeceb07dba938
V8 review SHA256:
20a3aabba70dbe055901deff454ceee816a6e6d508240cdfdd749b646d31b972
Audit SHA256:
e0cb73c06479964ba90723113b3f4d79931e3467afa4992939773f4b3bfbe862

Permanent regression: pdp10-testkit/tools/test-das-host-phase-path-v56.py.
