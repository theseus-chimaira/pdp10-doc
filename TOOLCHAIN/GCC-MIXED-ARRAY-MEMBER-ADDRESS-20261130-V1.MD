# GCC mixed array member addressing (v1)

Status: verified and installed, 2026-11-30.

## Root cause and correction

Direct subword array field references use the declared field bit
coordinate. The separate backend record-coordinate walker used
when taking an address instead summed earlier scalar payload widths,
losing alignment padding between heterogeneous narrow fields.
For example, the char8 array in a record containing int6, uchar7,
char8[2] and char9 begins at bit 18, not bit 13. The old code
constructed a logical S=1 bit pointer from the incorrect offset;
incrementing it and depositing through it missed the intended byte.

In gcc/config/pdp10/pdp10.c, the shared
pdp10_initializer_record_field_bitpos helper now takes the declared
bit position for an array-valued field, retaining the existing
scalar-field and explicitly aligned native record paths. The
static and dynamic address helpers distinguish ordinary array
members from packed record members when selecting the logical
bit-pointer representation. A non-nine-bit coordinate alone is
not evidence that an ordinary native array uses S=1. In the
representative PDP-6 char8 fixture the emitted TLO selector changes
from 0260100 to 0121000, selecting the first eight-bit element at
bit 18. IBP then advances to the second element.

## Acceptance

- All 322 B02 cells reproduce against the old compiler. The staged
  compiler passes 108 and retains 214 failures. The 108 passing
  cells (three original 36-cell sources) pass again when installed.
  The original sources and assertions are unchanged.
- New GCC-only gcc-mixed-array-field-address-v1.c: 0/44 before,
  44/44 staged and 44/44 installed. Covers direct and indirect
  accesses, static pointer relocations, local and global records,
  variable subscripts, char8 and short18 stores and neighboring
  fields.
- 568 existing guards: 566 PASS and the same two known KS10
  runtime failures on both versions. All 568 assembly files
  are byte-identical across the two runs.
- All 108 repaired linked images have unchanged image and BSS
  word counts, measured using dxrcheck. No new runtime helper,
  library dependency or storage allocation. No general speed
  or whole-system RAM benchmark has been performed.

The remaining six B02 sources require separate investigation;
this repair is not a comprehensive packed-record or nested-array
layout correction. In particular, the KS10 O2/Os global short18
store still uses HRLM while its readback uses HRRE. The producing
RTL transformation has not yet been isolated. No KCC replay,
DAIMOS source change or full-matrix sweep.

Installed cc1 SHA256:
f6c1c8b6ef9244a6b9e89a87a27ed9532d7fbbf5e6c946df351751d7f63bc7ef.
Previous compiler retained in evidence root:
$HOME/tmp/gcc-subword-v1.NY9NuNDT/.

Testkit manifests:

- PDP10-GCC-SUBWORD-REPLAY-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v6.tsv

The new historical queue has 1405 cells across 42 sources,
including 214 B02 cells. Residual B02 reports describe the staged
binary that was installed byte-for-byte, not a second installed
replay. 875 of 2280 historical failures have been resolved.
