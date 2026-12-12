# PDP-6 GCC Phase H: record word selector diagnostics V1230

2026-12-10. GCC indirect halfword records use a native byte
pointer ABI; KCC uses a word address in the comparison fixture.
Do not replace an arbitrary incoming POINT 18 by a physical
halfword EA based on the source type. The actual dynamic member
address walker uses a plain word ADD after installing/restoring
LH. Its source comment assumes valid C array elements cannot
wrap the 18-bit Y address. V142b raw pointer oracle demonstrates
4512 expected mismatches in8640 synthetic mixed_address checks
in V1211. This is a machine-level contract discrepancy, not an
observed valid C memory-access failure.

V1216 targeted another walker (assembly-only). V1217 performs
whole-word displacement before restoring bounded IBP carrier LH,
and reuses V142 for remaining word displacements. V1221 changes
operand order to reduce O1 return transfer. V1225 installs the
known new selector once after the word sum with HRLI; unknown
incoming LH still needs preservation. All three corrected forms
pass8640 raw pointer checks across16 profiles, two emulators,
exact emitted mixed_address bodies. The independently compiled
V1228 replay replaces V1227's pre-execution read of incomplete
matrix assembly. H1024 all PASS and G462 assembly exact for all.
Compared with V1211: V1217 +80 words/+727748 ticks/16 absolute
losses; V1221 +76/+712788/16; V1225 +36/+284212/12. Stack unchanged.
V1225 per profile O1 0 words/-347 ticks, O2 +1/+4323,
Os +1/+4163, O0 +7/+62914. No corrected form retained under
current absolute gates. Need cheaper unknown-LH handling and
clarification whether modulo-Y record-member arithmetic is
required outside valid C objects. No policy waiver, no ABI change,
no install. V1211 remains private candidate.

Manifest PDP6-GCC-PHASE-H-RECORD-WORD-SELECTOR-20261210-V1230.json
SHA256 7c4a372daa4abf58b6e6dc255632e1758459149511500f84bcf6f386acc8b71e.
