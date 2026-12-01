# GCC native nested record-array stride (v1)

Status: verified and installed, 2026-11-30.

## Root cause and repair

In packed_struct_return_array_arg_deeper.c, the dynamic
address expression &pp->t[i] advanced by one architectural
18-bit byte although each ordinary nested record occupies two
36-bit words. Its incorrect sum was already present before
aggregate copying. Later nested records overlapped earlier
ones. The pointer representation itself was not the defect.

In gcc/config/pdp10/pdp10.c, extend the dynamic array-member
branch of pdp10_dynamic_addr_expr_byte_pointer to calculate the
index scale for nonpacked record elements from their complete
declared bit extent divided by the pointer byte width. Reject
incompatible extents from that path. Reuse the existing
whole-word stride optimization to move the Y field without
changing the selector. Existing scalar and explicitly packed
record cases retain their handling. No change to aggregate
copying, structure returns, or the pointer ABI is required.

## Verification

- All 87 outstanding B03 failures reproduced before the fix.
- Original unchanged nested aggregate fixture: 0/44 before,
  44/44 staged and installed. All its copy and return assertions
  now pass without modifying those mechanisms.
- New GCC-only gcc-native-nested-record-stride-v1.c: 0/44
  before, 44/44 staged and installed. Checks static and automatic
  objects, indirect nested arrays, constant versus dynamic
  pointer equality, post-incrementing indices and preservation
  of surrounding fields.
- 980 existing guard cells retain identical assembly and
  status (944 runtime passes, 36 compile_only). All 124 previous
  B03 recoveries also pass with identical assembly. Source hashes
  and baseline compiler identity verified. The first B03 guard
  selection using pass statuses was rejected; the successful
  replay used the original historical failure keys.
- Original image changes: -22 to +2 words, 40 smaller,
  one unchanged, three larger. New regression: -26 to +1,
  40 smaller, four larger. All 131 BSS extents unchanged.
  Measured using dxrcheck. No new runtime dependency or
  execution-speed benchmark.

Installed compiler SHA256:
7c8b23f478b05d038ced36e628cd94b662a32a0fcc3641d60d8f3d4faf92d212.
Evidence: $HOME/tmp/gcc-nested-stride-v1.9Mc4rsX5/.

Testkit manifests:

- PDP10-GCC-NESTED-STRIDE-REPLAY-20261130-v1.tsv
- PDP10-GCC-NESTED-STRIDE-GUARDS-20261130-v1.tsv
- PDP10-GCC-NESTED-STRIDE-B03-GUARDS-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v14.tsv

The installed replay leaves 43 B03 cells across two sources.
Historical queue: 1023 cells across 32 sources, with 1257 of
2280 resolved. No full-matrix sweep, KCC replay, DAIMOS change
or extended-section execution claim.
