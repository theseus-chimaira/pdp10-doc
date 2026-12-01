# GCC packed native QI member arrays (v1)

Status: verified and installed, 2026-11-30.

## Root cause and repair

The remaining B02 fixture runtime-qimem-corners.c failed its
first packed QI array assertion. Constant-index stores could
select the same byte, and reads could return a full word instead
of extracting the intended signed nine-bit value. The generic
memory lowering did not retain the incoming record byte selector.

In gcc/expr.c, extend pdp10_native_subword_mem's indirect scalar
member-array handling to packed native-nine-bit records that
already use the native nine-bit pointer representation. Accept
constant indices as well as variable indices. Require aligned
declared field coordinates. The existing target address expander
retains the pointer's P/S selector and advances by the correct
member offset and element index. The established native LDB/DPB
patterns perform the access and the shared load expansion
preserves signedness. Volatility is retained. Continuous packed
bit layouts and exact16 accesses retain their specialized paths.
The ordinary nonpacked dynamic member-array path is unchanged.

## Verification

- Original unchanged QI memory fixture: 0/36 before, 36/36 staged
  and installed.
- New GCC-only gcc-packed-qi-array-v1.c: 0/44 before, 44/44 staged
  and installed. Includes packed arrays of records at nonzero byte
  positions, signed/unsigned QI values, volatile reads and updates,
  raw byte readback, pointer stores and neighboring records.
- All 824 prior guard cells pass with byte-identical assembly;
  prior compiler identity and guard source hashes were verified.
- Additional 68 packed-memory guards retain 32 runtime passes
  and 36 compile_only results, with identical assembly.
- Linked image word increases: 46-112 in the original fixture,
  30-63 in the new regression; all 80 BSS extents unchanged.
  Correct distinct accesses replace incorrect collapsed accesses.
  No new runtime dependency or general execution-speed benchmark.

## B02 closure

The complete 322-cell original B02 cohort, selected from the v5
classified queue, was replayed on the installed compiler after
the repair. All 322 pass. All nine source hashes match the prior
queue. The independent new regression also passes all 44 installed
profiles. The historical queue now contains 1191 cells across
36 sources, with B02 empty; 1089 of 2280 historical failures have
been resolved. The 22 separately tracked narrow-comparison guard
failures remain outside that count. No full-matrix sweep, KCC
replay, DAIMOS change or extended-section execution claimed.

Only cc1 installed; SHA256:
f4ceac97e9f8d95d796a9872bb22fa6d87b35753759dc45e07a62c9cfa2aab07.
Evidence: $HOME/tmp/gcc-packed-qi-v1.TAIm19Di/.

Testkit manifests:

- PDP10-GCC-PACKED-QI-REPLAY-20261130-v1.tsv
- PDP10-GCC-PACKED-QI-GUARDS-20261130-v1.tsv
- PDP10-GCC-B02-CLOSURE-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v12.tsv
