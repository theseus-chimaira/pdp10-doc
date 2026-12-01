# GCC misaligned packed native records (v1)

Status: verified and installed, 2026-11-30 audit series.

## Root cause and repair

The upstream fixture 20010518-2.c uses an explicitly packed
record containing halfwords, a word-sized integer at a non-word
offset, and a nested six-character record. Its total extent is
four physical words, but the word-sized field crosses a word
boundary. Its first halfword was already read incorrectly after
compound literal assignment, before either explicit memcpy call.

The old continuous-record classifier in gcc/config/pdp10/pdp10.c
did not recognize this layout. Recognize word-sized fields whose
declared offsets are not word-aligned, even if the complete
record has a word-multiple extent. This restores the continuous
native byte-pointer representation for the affected local record.

The first candidate corrected that classification but still
failed all 16 original cells. Volatile references were excluded
from the continuous scalar-access path in gcc/expr.c. The final
candidate admits volatile indirect continuous records through
pdp10_packed_access_ref and propagates volatility to the actual
physical MEM operations in pdp10_indirect_packed_scalar.
The established selector-preserving address and crossing-field
operations are reused. Other volatile layouts retain their
previous lowering. No aggregate-copy or memcpy implementation
change is required.

## Verification

- Original unchanged fixture: 0/16 before, 16/16 final staged
  and installed. The first candidate was never installed.
- GCC-only gcc-packed-mixed-align-v1.c: 0/44 before, 44/44
  final staged and installed. Checks nonzero incoming native
  byte position, volatile reads/stores, signed halfwords,
  crossing word fields, raw physical byte contents and adjacent
  storage. An initial raw-byte expectation was corrected from
  0377 to 0177; both compilers were replayed with the final
  source. The superseded runs are not acceptance evidence.
- Existing 1068 guards: 1032 runtime passes and 36 compile_only,
  all byte-identical assembly. The 195 previously recovered
  B03 cells likewise retain byte-identical assembly.
- Complete historical B03 selection from v12: 211/211 staged
  and installed. All six original source hashes match.
- Original linked image increases 29-71 words. New regression
  image changes -90 to +106 words. All 60 BSS extents unchanged.
  Measured using dxrcheck. No new runtime dependency or speed
  benchmark. The corrected pointer classification may differ
  from old incorrect code for the affected layout; compatibility
  of mixed old/new objects has not been established.

## B03 closure

The full installed replay closes all 211 B03 cells across six
sources. The historical queue contains 980 cells across 30
sources, with 1300 of 2280 resolved. The 22 separately tracked
narrow-comparison guard failures remain outside the historical
count. No KCC replay, DAIMOS change, extended-section execution
or full-matrix sweep claimed.

Installed cc1 SHA256:
4010f4c840ae7248baa7fe00f0d317ada757c3e37182f72027495b2aacff90fc.
Evidence: $HOME/tmp/gcc-packed-mixed-align-v1.89zqrTkf/.

Testkit manifests:

- PDP10-GCC-PACKED-MIXED-ALIGN-REPLAY-20261130-v1.tsv
- PDP10-GCC-PACKED-MIXED-ALIGN-GUARDS-20261130-v1.tsv
- PDP10-GCC-B03-CLOSURE-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v16.tsv
