# GCC indirect indexed native record access (v1)

Status: verified and installed, 2026-11-30.

## Root cause and repair

In 20021127-1.c the address of p->a[i].r was correct, but the
corresponding value load lost the record stride during generic
inner-reference lowering. On PDP6 O0, bar divided the index and
adjusted a halfword pointer, then read the containing word. At
index one it returned 2 instead of 4. The array's physical
initializer and all three address comparisons were correct.

The shared native subword expansion in gcc/expr.c now handles
ordinary indirect word-stride record arrays with a dynamic index
and native 9/18-bit scalar members. Build the actual address using
the target ADDR_EXPR expander, retain the native selector in the
MEM, and use the explicit native LDB/DPB patterns for both read
and write. The load extension is shared with native scalar arrays.
Volatility and single subscript evaluation are preserved. The
new member path does not redirect packed or exact16 accesses, or
extended-section references.

An independent mixed char/short record probe found a separate
coordinate mismatch: address-taking placed the short at bit 9,
whereas the declared and initialized field is at bit 18. Both the
baseline and first candidate failed. Move the native scalar record
layout predicate introduced by GCC-NATIVE-RECORD-TAIL-PADDING-
20261130-V1.MD into the shared target code and use it in the
constructor, expression field-position helper and backend
address-position helper. The accepted layout is restricted to
ordinary nonpacked scalar integer records with exact aligned
native 9/18/36-bit fields. Non-native record layouts retain
their specialized paths. The first candidate was not installed;
its superseded guard replay was stopped.

## Verification

- 20021127-1.c unchanged: 0/44 before, 44/44 staged and installed.
- New GCC-only gcc-indirect-record-index-v1.c: 0/44 before,
  44/44 final staged and installed. Includes signed/unsigned
  halfwords and characters, volatile accesses, adjacent fields,
  post-incrementing indices, mixed field alignment and constant
  index reads. The earlier smaller candidate also passed its
  initial regression; only the expanded final version is used
  for acceptance.
- 692 existing guard cells: 692/692 before and after, all
  assembly byte-identical. No new guard failures.
- Original linked image word changes: -11 (10 profiles), -4 (10),
  -3 (20), +3 (3), +5 (1). The four increases occur on native
  KS10 profiles. All BSS extents unchanged. The expanded new
  regression saves 134-232 image words in every profile, with
  unchanged BSS. Measured using dxrcheck, not a whole-system RAM
  or speed benchmark. No new runtime dependency.

## Remaining member-array symptom

All 168 outstanding B02 cells were replayed on the final staged
compiler; 44 pass and 124 remain. In mixed_nested_fields_func.c,
every profile now passes assertions 1-3 and fails assertion 4.
The sums are 205, 345, 217 and 337 (last expected 333). Diagnostic
copies on PDP6 O0/O2 show the selected inner fields after the final
tweak have correct values, but more[0] remains 40 instead of 35;
more[1] remains -23. This localizes an outstanding dynamic scalar
member-array store symptom. The difference of five in that
field does not alone explain the difference of four in the sum;
additional corruption has not been excluded. No fix is claimed
for that path, the switch-byte-pointer fixture or qimem corners.

Installed cc1 SHA256:
9ca10cff84b6d1fe44966da8420f7afc82df48656435b3a5a22d2eec4882614b.
Evidence: $HOME/tmp/gcc-indexed-record-v1.itqBFswQ/.
Testkit manifests:

- PDP10-GCC-INDEXED-RECORD-REPLAY-20261130-v1.tsv
- PDP10-GCC-INDEXED-RECORD-GUARDS-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v9.tsv

Historical queue: 1315 cells across 39 sources; 965 of 2280
resolved. B02 has 124 cells across three sources. Residual reports
are from the byte-identical final staged binary, not a second
installed replay. No KCC replay, DAIMOS modification, full-matrix
sweep or extended-section execution claim.
