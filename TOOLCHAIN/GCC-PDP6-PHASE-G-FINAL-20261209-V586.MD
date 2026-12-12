# PDP-6 GCC Phase G final finite acceptance (V586)

2026-12-09. Phase G is complete in the supported finite V54
PDP6/base domain. V570 remains installed, source commit
db4f7b080241dfd96e2092cfef2bece3116a1eb9.
No further whole compiler/guest sweep. KA10 has not been started.
The final cross-processor release remains separate.

| V54 criterion | Disposition |
| --- | --- |
| Source inventory | 630 definitions: 533 supported candidates, 91 excluded, six metadata; 508 original root references |
| Emitted forms and applicable bounded policies | 553 dynamic forms, 450 static dispositions, V580 residual timing policies, zero unresolved enumerated reference rows |
| Shipped runtime and host DAS | 263 members; V218 host requalification, V345/V347 inventory, V582/V583 delta for eight changed members |
| Identities and omission controls | V572 installed/source/tool hashes, V531-to-V570 object identity, nine retained V567 negative controls including stale definition, omitted form and unsupported opcode |
| Finite unresolved domain | Zero; V586 computes the current bounded gate instead of the historical always-false exhaustive flag |

V584 remains the bounded family/reference acceptance, not a proof of
arbitrary numeric states or universal exact timing. Historical G1-G4
family evidence is retained; no new individual G1-G4 roadmap fixture
sweep. G5 and G6 each have nine requirements and 16 complete matrix
profiles, 64 AAP/SIMH outcomes in total. V586 rechecks their artifact
identities. Earlier pre-KA10 tasks A-E are closed by V55-V59; native
floating Task F is closed in its F9 domain by V120, with the V73
architecture selector and current V568/V572 narrow floating rebind.
Native DAS overlay execution and final all-CPU acceptance are not
included in this compiler-facing gate.

## G7

The focused matrix spans base/pdp6, 71/72, O0/O1/O2/Os. The current
natural image corpus has 924 successful retained configurations:
236 O0, 176 O1, 256 O2, 256 Os. All four levels occur in every
CPU/ABI profile. Of 256 source/ABI/CPU groups, 176 have all four
levels, 60 have three, and 20 have two. This is the documented
focused matrix, not a claim that every possible cell was run.

The V571 raw status field compares to the older V429 corpus.
Its 16 OBJECT_CHANGED entries are already accepted V493 repairs,
not new V570 changes. V586 compares all 1386 cells directly with the
V531 V534 corpus and the V542 observer binding: 1374 assemblies
identical, twelve differing assemblies independently reassembled
to identical objects. All 924 natural assembly identities match.
V450 plus the 16 V493 changed links reproduce the current V531
producer object hashes, 3446021 resident words and 193085149
retained AAP steps. No new guest execution is implied.

V586 initial harness run incorrectly expected ten rather than nine
negative controls; corrected to the actual bound set. The final
gate passes. No GCC, DAS or AAP production change, installation
change or commit. V586 explicitly separates Phase G completion
from final release readiness.

## Next phase

Phase H optimization quality is a separate user-defined stage.
G7 correctness has no inter-optimization-level performance ordering
requirement. See GCC-CLEANUP.MD and the V587 baseline.

Manifest: PDP6-GCC-PHASE-G-FINAL-20261209-V586.json
SHA256 d58018db75a135b61a335ed7a10a847b3f508fedc3c2f31fd9f8b8c6b0a8f2fc.
