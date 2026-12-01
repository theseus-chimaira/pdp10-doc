# GCC dynamic scalar member arrays (v1)

Status: verified and installed, 2026-11-30.

## Root cause and repair

The final failing operation in mixed_nested_fields_func.c used a
variable index into the native halfword member array p->more.
Generic inner-reference expansion mixed word offsets with the
member byte-pointer units. The resulting access could address
incorrect storage and emit unnecessary logical-bit-pointer code.

Extend pdp10_native_subword_mem in gcc/expr.c to recognize a
dynamic scalar ARRAY_REF of an ordinary indirect record member.
Accept native 9/18-bit elements with aligned declared field
positions; do not redirect packed records or fields, noncanonical
positions or exact16 accesses. Build the actual address through
the target ADDR_EXPR expander, which establishes the first
element's selector before applying the index. Use the existing
native LDB/DPB patterns for loads and stores, including signed
extension and assignment-value handling. Preserve volatility.

## Verification

- Original mixed_nested_fields_func.c unchanged: 0/44 before,
  44/44 staged and installed. All four expected aggregate sums
  now agree, including the final sum of 333.
- New GCC-only gcc-dynamic-scalar-member-v1.c: 0/44 before,
  44/44 staged and installed. Checks halfword and character
  members, word-addressed and byte-addressed records, multiple
  element positions, volatile accesses, compound assignment
  values, single post-increment evaluation and adjacent storage.
- 736 existing guards: all pass and retain byte-identical
  assembly. Reuse the preceding increment's completed baseline
  with verified compiler identity and guard source hashes.
- Original image word savings: 144-149 per profile. New
  regression image savings: 297-313 per profile. All 88 BSS
  extents unchanged. Measured using dxrcheck; no general speed
  or whole-system RAM benchmark. No new runtime dependency.

## Remaining addressing defect

All 124 B02 cells reproduce before the correction. The final
staged binary resolves 44 and retains 80 failures. The
base_switch_byteptr_live.c fixture fails its first assertion
because initialization of gi[i].data[j] loses the outer record
coordinate. Independent PDP6 O0/O2 probes confirm that address
taking produces the wrong pointer, reading record 1 returns
record 0's value, and storing to record 1 instead changes
record 0. The initialization fault precedes switch execution;
whether further defects remain after fixing it is not known.
The packed qimem case also remains unresolved.

Only cc1 was installed. SHA256:
49149eecf0d86f66acdb6380ea9c4bbf95dbca55229dd7cf4144e5a4fe6de896.
Evidence: $HOME/tmp/gcc-member-array-v1.H3mJJgsR/.

Testkit manifests:

- PDP10-GCC-SCALAR-MEMBER-REPLAY-20261130-v1.tsv
- PDP10-GCC-SCALAR-MEMBER-GUARDS-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v10.tsv

Historical queue: 1271 cells across 38 sources, including 80
B02 cells across two sources. 1009 of 2280 historical failures
resolved. Residual evidence is from the byte-identical staged
binary; 88 repaired and regression cells were replayed after
installation. No KCC replay, DAIMOS modification, extended-section
execution or full-matrix sweep claimed.
