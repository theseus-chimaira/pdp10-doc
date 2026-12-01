# GCC native static record tail padding (v1)

Status: verified and installed, 2026-11-30.

## Root cause

The ordinary two-character record in 20021127-2.c has a
word-rounded extent. The static constructor flushed its two
nine-bit fields to a complete physical word, then emitted
the remaining two storage units with .space 2. DAS reserves
another physical word for that directive. Each record occupied
two words in the linked image while indexed access used the
declared one-word stride. In the original two-record array the
actual words were 001000000000, 0, 000001000000, 0 (octal).

## Repair

In gcc/varasm.c, output_constructor uses the existing declared
native-layout padding path for ordinary nonpacked scalar integer
records with exact 9-, 18- or 36-bit native fields, matching
constant declared widths and aligned positions. Tail padding is
completed before the word buffer is flushed. This also accounts
for omitted fields by declared position rather than by a second
independent packing walk. Explicitly aligned records retain their
existing declared-layout path. Non-native widths, bitfields and
packed records are not redirected by the new predicate.

The first experimental candidate lost high character bits in a
nested record because the enclosing constructor had changed the
global packing-unit width. The final candidate saves that width,
sets it to BITS_PER_UNIT for declared native layouts, and restores
it on completion. The first candidate was not installed and its
superseded guard replay was stopped. Nested non-native layouts
and arbitrary indirect nested-record loads are not certified by
this correction.

## Verification

| Fixture | Baseline | Staged / installed | Image word change |
| --- | ---: | ---: | ---: |
| 20021127-2.c | 0/44 | 44/44 | -2 |
| gcc-native-record-tail-padding-v1.c | 0/44 | 44/44 | -14 |
| gcc-native-nested-static-padding-v1.c | 0/44 | 44/44 | -3 |

All image deltas are measured per cell using dxrcheck; BSS is
unchanged. The original source is unchanged and each assembly
pair differs only in the removal of two .space 2 directives.
The new tests cover one-, two- and three-character records,
mixed character/short fields, sparse designated initializers,
high nine-bit values, and nested static records with following
word-sized sentinels. Both regressions are registered GCC-only.

The independent testkit checker derives expected physical words
with host integers and checks each linked data word, consecutive
object extents, and the final image boundary. It passes 132/132
on both staged and installed images. Reproduce with:

    python3 tools/check-gcc-native-record-layout-v1.py RUN_DIR...

The supplied completed matrix directories must contain the three
44-profile cohorts exactly once. An initial direct raw-link probe
lacked __main; the checker instead uses genuine matrix-linked
images, which include the normal startup support.

636 existing guard cells retain byte-identical assembly: 600 PASS
and 36 compile_only. Including the two new fixtures gives 724
guard cells and 88 verified new passes. No new guard failure.
No additional runtime code, allocation or dependency.

The complete 212-cell B02 selection was replayed on the final
staged compiler: 44 pass and 168 retain run_fail. The installed
binary is byte-identical; only the 44 repaired original cells and
88 new regression cells were replayed after installation. No full
matrix, KCC or extended-section execution claim. DAIMOS is unchanged.

Installed cc1 SHA256:
73cafbe344e95e54d794bac1b5a13099e0c29cb3955134e25c2c6fdea64a0f10.
Evidence: $HOME/tmp/gcc-record-init-v1.ufoZpV1x/.

Testkit manifests:

- PDP10-GCC-RECORD-INIT-REPLAY-20261130-v1.tsv
- PDP10-GCC-RECORD-INIT-GUARDS-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v8.tsv

Historical queue: 1359 cells across 40 sources, including 168
B02 cells across four sources. 921 of 2280 historical failure
cells resolved. No B03 closure claimed.
