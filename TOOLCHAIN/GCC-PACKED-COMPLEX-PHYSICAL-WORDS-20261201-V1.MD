# GCC packed complex physical-word access (v1)

Status: verified and installed, 2026-12-01.

## Root cause and repair

The upstream 20020227-1.c fixture stores a complex float at an
unaligned position inside a packed structure. The packed reference
recognizer excluded SCmode. Generic direct stores ignored the
intra-word position, while generic indirect loads interpreted byte
displacements as physical word offsets.

In gcc/expr.c, recognize SCmode alongside DFmode for the native
packed-reference coordinate walk. Transfer the two independent
SFmode components as raw 36-bit words using the existing physical
slice operations. Neither D-format conversion nor integer arithmetic
normalization is appropriate for complex floating-point storage.
Capture both source components before storing either, and preserve
the physical coordinate in runtime aggregate constructors.

The first candidate fixed both original fixtures but failed the
expanded component-lvalue regression. The final candidate recognizes
REALPART_EXPR and IMAGPART_EXPR of a packed SCmode reference,
transfers only the selected SF word, and preserves dynamic offsets
and volatile memory attributes. It does not read or overwrite the
other component merely to perform an assignment. The existing
DFmode transfer path is unchanged.

## Verification

- 20020227-1.c: 0/44 before, 44/44 staged and installed.
- pdp10-packed-unaligned-complex-v1.c: 0/16 before, 16/16 staged
  and installed. Both original source hashes match the frozen queue.
- gcc-packed-complex-words-v1.c: 0/44 before, 0/44 on the first
  candidate with the final source, 44/44 on the final staged and
  installed candidate. The earlier, narrower test is not acceptance
  evidence for component assignments.
- The new regression covers all four incoming byte positions,
  nonzero imaginary components, volatile whole and component stores,
  dynamic indexing, packed-to-packed copying, assignment values,
  runtime constructors, raw DEC SF encodings and neighboring bytes.
- All 1796 accumulated guards retain identical assembly and status
  (1760 runtime PASS and 36 compile_only). All 192 dedicated
  floating-point guards pass with byte-identical assembly, including
  packed D-format and ordinary complex operations.
- The 104 final installed replay cells have byte-identical assembly
  to the staged candidate. Original image delta +4 to +25 words;
  comprehensive regression delta +155 to +399 words. No BSS growth
  or runtime dependency. No execution-speed measurement.

Installed cc1 SHA256:
b8eef010d6dc7f1cd85ed0536518516dfbd7218c0f27e33673da867cec754b3e.
Previous cc1 SHA256:
bf268435ebc18cf5950f4ba2876d0d2e1e7290fb427c13bfec6b33a7e25331bc.

## Historical queue

B04 closed. 1404 of 2280 historical GCC failure cells resolved;
876 remain across 27 sources. The separate 22 narrow-comparison
guard failures are not included. No full-matrix sweep, extended
section execution, address-of-component coverage, KCC replay or
DAIMOS modification claimed.

Testkit manifests:

- PDP10-GCC-PACKED-COMPLEX-REPLAY-20261201-v1.tsv
- PDP10-GCC-PACKED-COMPLEX-GUARDS-20261201-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261201-v18.tsv

Evidence: $HOME/tmp/gcc-packed-complex-v1.5NiCIl79/.
