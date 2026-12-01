# GCC native scalar array-field initialization (v1)

Status: verified and installed, 2026-11-30.

## Root cause and repair

The ordinary record in global_packed_init_copy_more.c contains
five characters, three halfwords, four unsigned characters and
one integer. Its declared layout is five physical words. The
legacy constructor emitted the first four initialized words,
then .space 1 and the final integer. DAS reserves another word
for that directive, so direct loads found zero instead of 10.
The first assertion failed before aggregate copying.

Extend the shared pdp10_native_scalar_record_p predicate in
gcc/config/pdp10/pdp10.c to accept arrays of native integer
elements (9, 18 or 36 bits) with constant declared positions
aligned to the element width and field extents divisible by that
width. The existing declared-position constructor and address
paths can now agree for these records. The specialized paths
for explicitly packed records, bitfields, non-native widths and
nested record fields remain in place. No new runtime routine or
ABI change is required.

## Verification

- Original unchanged fixture: 0/44 before, 44/44 staged and
  installed. Each assembly differs only by removing .space 1.
- New GCC-only gcc-native-array-field-init-v1.c: 0/44 before,
  44/44 staged and installed. Tests sparse array initialization,
  high nine-bit values, signed halfwords, raw-byte readback,
  pointer equality and aggregate copying.
- Independent testkit checker checks physical initialized words
  and complete final image extents using host integer arithmetic.
  All 88 original and new layouts pass staged and installed:

      python3 tools/check-gcc-native-array-field-init-v1.py RUN_DIR...

- Original fixture saves one linked image word, new fixture two
  words per profile. All 255 original and regression BSS extents
  remain unchanged. No general execution-speed benchmark.
- Existing 936 guards: 900 runtime PASS, 36 compile_only; every
  assembly byte-identical. Additional complete 322-cell B02
  replay: 322 PASS, byte-identical assembly. The cohorts overlap.
  Baseline compiler identity and guard source hashes verified.

## B03 reconciliation and remaining symptoms

Fresh baseline replay of the 211 historical B03 cells found 80
previously recovered cells: 44 byte_short_global_init_copy_more.c
and 36 runtime-reduce-struct-blt-mixed-store.c. Only the 44 new
global_packed_init_copy_more.c recoveries are attributed to this
patch. The full installed B03 replay yields 124 PASS, 87 run_fail.
Three remaining sources: packed_struct_return_array_arg_deeper.c
(44), runtime-reduce-struct-assign-small.c (27), and 20010518-2.c
(16).

Independent diagnostic copies on PDP6 O0/O2 show the first nested
aggregate's sum is already octal 67441 before copying and remains
the same afterward, rather than expected decimal 1713. Nested
tiny sums are octal 32161, 55, 0 instead of decimal 27, 87, 147.
The outer lead, marker, halfwords and tail endpoints are correct.
This narrows the next investigation to nested construction and
addressing; no further repair or proven copy root cause is claimed.

Installed cc1 SHA256:
04ba7fad4736bd9ce5fec123e5daaee22a02b98a7bd297f4fd5abb036cc75635.
Evidence: $HOME/tmp/gcc-aggregate-init-v1.ELGKdZc3/.

Testkit manifests:

- PDP10-GCC-ARRAY-FIELD-INIT-REPLAY-20261130-v1.tsv
- PDP10-GCC-ARRAY-FIELD-INIT-GUARDS-20261130-v1.tsv
- PDP10-GCC-ARRAY-FIELD-INIT-B02-GUARDS-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v13.tsv

Historical queue: 1067 cells across 33 sources; 1213 of 2280
resolved. B03: 87 remaining cells across three sources. The
separate 22 narrow-comparison guard failures remain outside the
historical count. No KCC replay, DAIMOS modification,
extended-section execution or full-matrix sweep.
