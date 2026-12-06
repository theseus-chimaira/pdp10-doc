# GCC PDP-6 scalar field insert repair (G5a3b1, v175a)

## Defect and repair

MEM_SCALAR_P describes a nonaggregate object; it does not
establish that only the low nine bits of a 36-bit word matter.
The old MD rule for a masked nine-bit insert into SI memory
selected MOVEM, destroying the remaining 27 bits. New fixture
gcc-pdp6-scalar-fields-v175a.c reproduces this on both PDP-6
models. AAP reports observed 0, expected 01000, fail_id 1;
both models confirm the old failure exit and the repaired
successful exit. The old direct qmask assembly is MOVEM;
the new assembly is DPB 1,[POINT 9,word,35].

The new pdp10_scalar_qi_word_slot_p predicate requires SI MEM,
the existing scalar predicate, actual VAR/PARM/RESULT declaration
metadata, known zero offset and integer precision nine.
Two explicit nine-bit insert patterns use MOVEM only with that
proof; otherwise their output uses the existing insert emitter.
The signed extract assignment pattern now also requires this
narrow-slot predicate. The general scalar predicate is unchanged.
The three affected source files are pdp10.c, pdp10.md and
pdp10-protos.h. No assembler or runtime implementation changes.

## Qualification

120 configurations (104 previous guards and 16 new field
preservation cases); all independently reconstructed image/map
links and 240 AAP/SIMH guest results pass. The new fixture checks
64 input pairs, nonvolatile and volatile low-nine/low-18-bit
updates, stack word and union bit-field preservation. Both ABI
and architecture selections, O0/O1/O2/Os. Four separate focused
old/new guest controls retained. All 104 previous semantic
object identities unchanged; assembly/image/map identity
counts: {'object_sha256': 104, 'assembly_sha256': 104, 'image_sha256': 104, 'map_sha256': 104}. Two audit-only revalidations match.

Rebuild all 20 runtime archives and all 263 member instances
byte-identically (150 distinct identities). Recompile all 72
G3 objects byte-identically. Actual cc1 MD inventory preserves
568 definitions, 563 generated rows, 64 profile states; three
changed source definitions (zero-based positions 11,17,18),
one new context atom, no unresolved profile conditions.
Six generated tables independently regenerated and compared
to the candidate build. Two audit-only rebase passes match.
An initial rebase checker expected pdp10-protos.h in the MD
inventory's narrower source list; corrected to that list while
retaining the separate full source identity check. No compiler
defect inferred from that audit error.

This is a bounded local PDP-6 repair qualification, not proof
of the general scalar predicate, all metadata combinations,
extended address outputs, or the costs of every insert path.
No all-CPU sweep or speed/RAM measurement. G5a3b stays open for
frame fallback and remaining standalone-store pricing; G2
parent, G5-G7 remain open. No install or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-scalar-metadata-v175.FZ2Z5ozH/prefix-v175a
Evidence root contains saved pre-change sources and compiler build.
Final manifest: PDP6-GCC-SCALAR-FIELDS-FINAL-20261205-V175A.json.
SHA256: 59c61f031017f3a01a9a838e735eaafe68685fa5e4aa54e2b393e636577e24b8.
