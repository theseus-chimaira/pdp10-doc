# GCC PDP-6 relocation inventory (G3c3d1, v161)

## Structural result

The v160a candidate and v153 assembler ancestry are source-bound.
All seven public relocation numbers match the producer and consumer
headers. Kinds 1-4 are DOBJ1 halfwords; kind 7 is DOBJ3 WORD36;
kinds 5/6 are DOBJ2 ADDR30, outside the local PDP-6 domain.
Native readers accept untagged DOBJ1/DOBJ3; host tagged 71/72
objects are not a native raw72 OS promise.

The machine-readable inventory maps 15 source families to concrete
source anchors, 17 exact replay report digests and 11 suite log
digests, including 47 optimizer functions and 22 rewrite families
in the parent evidence. Fourteen mapped families and one explicit
extended-mode exclusion. The evidence includes encoding, symbol
identity, instruction and data fields, literal handling, object
records, direct DXR, optimizer rewrites, archive extraction,
halfword and WORD36 linking, DOBJ1 folding, absolute address maps,
UUO relaxation, MRES map production, and optional output policy.
It does not constitute a formal all-source or all-program proof.

DARC, P10FOLD, PDP10-OBJDUMP, DXRCHECK and DXRCONVERT rebuild
byte-identically to the selected private toolchain. Integrated
host tools are DAIMOS-owned; daimos-tools has a separate bootstrap
implementation. Its default shared install preserves the DAIMOS
owner marker, whereas explicit standalone install can select
different binaries. The private candidate does not carry an
installation owner marker; G7 must verify the actual installed
selection and prevent accidental replacement. The separate
P10SUPER rewriter is not selected by the GCC driver.

## Actual records

| Corpus | Instances | Distinct byte identities | Relocations |
|---|---:|---:|---:|
| Previous linker fixture objects | 201 | 87 | 181 |
| Actual GCC objects | 72 | 48 | 7068 |
| Shipped DARC member instances | 263 | 150 | 4667 |

Fixture relocations by kind 1/2/3/4: 46/48/39/48; 44 paired sites.
GCC objects: 6984 local RH18 and 84 symbolic RH18.
Runtime members: 4436 local RH18 and 231 symbolic RH18.
No LH18 or WORD36 in those GCC/runtime observations; the independent
format and link fixtures provide those additional bounded controls.
Distinct counts are per corpus, not cross-corpus deduplication.

All 20 archive hashes, member sizes, ABI tags, member byte hashes,
index-to-definition agreement, imports, exports and relocation
forms are recorded. The member-instance count is 263 (150 byte
identities), including all four libgcc and sixteen optional archives.
ABI counts: 32 untagged, 118 native71, 113 raw72. This is the initial
G4 structural inventory, not member-body/build-input/semantic closure.

## Confirmed remaining defect

A valid one-member DARC fixture and two malformed variants were
independently checked: header member count zero and member length
zero. Both malformed archives are rejected by the independent
structural oracle yet accepted by v160a DLINK, yielding the same
image as the valid archive. The host reader currently ignores the
declared count and selected member length. The inventory preserves
these as known incorrect acceptances, not passing rejection tests.
G3c3d2 must repair and qualify host/resident archive contracts.

## Qualification and scope

Two byte-identical inventory runs. No compiler, assembler or
linker implementation changes in v161. G3c3d1 structural inventory
complete in the stated scope; G3 remains open for the confirmed
archive defects and final reconciliation. The earlier full native
v158 reference matrix has not been rerun on v160a; native DAS
phase execution and booted-system acceptance are not implied.
G4 member-body, G5 pricing, G6 ledger and G7 deployment remain open.
DAS size optimization remains deferred. No production install or
commit. source_complete=false, deployment_ready=false.

Manifest: PDP6-GCC-RELOCATION-INVENTORY-20261205-V161.json.
SHA256: 5db46f28d733630dee88038fb9df7a4b4dda5f128d28184840a4772bdc3cd98f.
