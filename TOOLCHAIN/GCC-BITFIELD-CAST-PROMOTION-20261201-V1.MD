# GCC explicit bit-field cast promotion (v1)

Status: verified and installed, 2026-12-01.

## Root cause and repair

The upstream bitfld-1.c fixture distinguishes the signed remainder
of a negative integer and an uncast narrow unsigned bit-field
from the unsigned remainder after an explicit unsigned-int cast.
The C frontend discarded the same-type cast. default_conversion
then recognized the original COMPONENT_REF as a bit-field and
incorrectly promoted it to signed int. At O0 the final two
remainders used IDIV instead of the unsigned division sequence.

In gcc/c-typeck.c, build_c_cast retains a NON_LVALUE_EXPR for a
same-type bit-field cast. default_conversion retains the original
expression code when deciding whether bit-field-specific integer
promotion applies, before discarding no-op wrappers. The actual
field extraction and integer conversions remain unchanged.
This is a frontend semantic repair, not an arithmetic-helper or
target-specific workaround.

## Verification

- Unchanged upstream fixture: 0/44 before, 44/44 staged and installed.
- GCC-only gcc-bitfield-cast-promotion-v1.c: 0/44 before, 44/44
  staged and installed. Covers signed and unsigned remainder,
  explicit casts, 7/35/36-bit fields, unsigned-long fields,
  volatile references and a pointer increment evaluated once.
  The independent 36-bit unsigned remainder oracle is
  (2^36 - 13) modulo 61 = 45.
- All 1112 accumulated guard cells retain status and byte-identical
  assembly (1076 runtime PASS and 36 compile_only). All 596 dedicated
  bit-field guard cells pass before and after with identical assembly.
- Original fixture image grows by 42-79 words, new regression by
  61-65 words. BSS unchanged across all 88 cells. No speed benchmark.
- Original fixture source hash and exact historical cell keys match
  the v16 queue. Staged and installed regression assembly is identical.

Installed cc1 SHA256:
bf268435ebc18cf5950f4ba2876d0d2e1e7290fb427c13bfec6b33a7e25331bc.
Previous cc1 SHA256:
4010f4c840ae7248baa7fe00f0d317ada757c3e37182f72027495b2aacff90fc.

## Historical queue

B05 closed. 1344 of 2280 historical GCC failure cells resolved;
936 remain across 29 sources. The separate 22 narrow-comparison
guard failures are not included. No full-matrix sweep, extended
section execution, KCC replay or DAIMOS modification claimed.

Testkit manifests:

- PDP10-GCC-BITFIELD-CAST-REPLAY-20261201-v1.tsv
- PDP10-GCC-BITFIELD-CAST-GUARDS-20261201-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261201-v17.tsv

Evidence: $HOME/tmp/gcc-bitfield-promotion-v1.9MrY4C5v/.
