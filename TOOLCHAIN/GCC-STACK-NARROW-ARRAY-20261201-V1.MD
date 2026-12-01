# GCC native narrow-array member addressing and initialization

Date: 2026-12-01. Compiler 1a5f5a25; testkit 1fc06c65.

## Failure and repair

All 36 admitted cells of stackvar-pointers.c crashed in the
address expander. The reduced reproducer has an ordinary record
containing a nine-bit leading character, a seven-bit scalar,
a seven-bit array and a trailing scalar. GDB found that the
array field's computed offset (34 bits for b[1]) placed a
seven-bit byte across a 36-bit word boundary. The fallback
expanded the selected field to SUBREG(REG), then treated the
register's operand as an RTL expression and crashed.

The first candidate fixed the invalid SUBREG test and array
alignment, but assembly inspection showed mismatched scalar
member addresses. It was not installed. The final implementation
coordinates the ordinary narrow-array record layout, scalar
field address calculations, native array offsets, dynamic
subscript memory accesses and static constructor emission.

Native 6/7/8-bit member arrays remain compact where the full
array fits in its starting word. A noncanonical crossing array
moves to a word boundary as required by architectural byte
pointer stepping. A narrow scalar in such a record must not
straddle words. Native 7/8-bit array physical extents and
constant element offsets include the unused word-tail bits.
The shared predicate selects declared record coordinates
instead of the legacy scalar-byte-stream coordinates.

Dynamic narrow member-array accesses share the address path.
For a word-aligned record, a member pointer can be constructed
from the actual word coordinate without converting the incoming
record's byte selector. This also avoids the reload failure
exposed by the first runtime probe at O0.

Static integer constructors reuse the existing bit-stream
emitter with native array word-tail padding. The relocation
probe exposed a separate fallback to the legacy layout when an
ordinary record also contained an initialized pointer. Aligned
pointer and real constants now use the ordinary constant emitter
at the corresponding stream coordinate; relocations are not
split into nine-bit integer pieces.

## Acceptance

- Original unchanged compile-only fixture: 36 compiler_ice ->
  36 compile_only. No profile, source or oracle removed.
- New gcc-stack-narrow-array-v1.c: 44 compiler_ice -> 44 pass.
  Covers native 6/7/8-bit member arrays, scalar and array pointer
  identity, multiword stepping, constant and dynamic subscripts,
  sparse initialized values across the word boundary, pointer
  writes and preservation of surrounding fields.
- New gcc-stack-narrow-reloc-v1.c: 44 run_fail -> 44 pass.
  Covers initialized pointer fields, a native array, a static
  member relocation and neighboring-field preservation.
- All 124 targeted cells pass again after installation; their
  assembly matches the final staged candidate byte for byte.
- 596 adjacent guard cells: 524 runtime pass and 72 compile_only
  on both revisions. 560 assemblies are identical; the changed
  36 runtime-struct-subword cells all execute successfully.
- Inventory and script ownership audits pass. No full sweep.

Measured linked-image deltas for the 36 changed guards are
-22..-17 words; all other measured guard image sizes unchanged.
The new relocation regression changes image size by 0..+1 words.
All measured BSS sizes are unchanged. No general peak-stack/RAM
or execution-speed measurements.

## Compatibility and installation

This repair changes physical coordinates and potentially extent
of affected ordinary narrow-array records. Rebuild translation
units that exchange such records together. Do not mix previously
compiled affected objects and new objects on the assumption of
binary compatibility. The tested local CPU profiles and selected
packed/native guards pass; general packed-layout compatibility,
extended-section execution, other constructor forms and complete
compiler conformance are not established by this replay.

The incremental rebuild from the previous source-verified build
was installed with the normal helper. Installed cc1 is identical
to the tested staged binary, SHA256:

f91b03d1da362510988b7ee9d6d141e791b12c37e5d4d39c37c4c077f299c5d1

The original 36-cell crash cohort and the newly admitted 88
runtime cells are separate from the earlier 679-failure baseline.
The independent DAS long-identifier repair was installed during
this work; a fresh installed GCC identifier replay remains
separate. No DAIMOS source or runtime change was made.

Evidence:
pdp10-testkit/manifests/PDP10-GCC-STACK-NARROW-ARRAY-20261201-v1.tsv.
Raw stage, GDB logs, comparison, and previous installation backup:
$HOME/tmp/gcc-stack-aggregate-v1.sYqsF7.
