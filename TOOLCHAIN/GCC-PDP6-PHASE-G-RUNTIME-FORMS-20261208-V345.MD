# PDP-6 GCC Phase G runtime emitted forms v345

2026-12-08. Rebind the current installed runtime instruction/data word
provenance to the current DAS host source and exact archive identities.
Use the anchored v339 source rebuild recipe and existing v218 observer
instrumentation. The plain host binary is byte-identical to installed
DAS. For every member the live and instrumented object bytes agree;
independent DOBJ decoding and archive extraction confirm body identity.

## Installed runtime

20 archives, 263 member instances (220 libgcc, 43 optional).
TEXT contains 18359 instruction words, 369 literal words and 328 other
data words, total 19056 words. Separate DATA 680, BSS 24. The 935
unlinked normalized instruction forms include 22 not present in the
historical v261 normalized ledger. Unlinked residency is not a linked
operand or runtime address observation; no new timing policy is assigned
from this comparison. The exact linked forms and context/cost joins
remain required. No guest executions or new full G3/G5 closure.

## Eight uninstalled heap and stdio candidates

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
