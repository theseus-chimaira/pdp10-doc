# GCC aggregate varargs and narrow-register repair (v1)

Status: verified and installed, 2026-12-01.

## Root causes and repair

Three independent defects accounted for B09:

- pdp10.c: materialize frame-relative effective addresses before
  block-copy byte-pointer conversion. A local pushdown pointer's left
  half is a stack count, not a byte selector. Canonicalize local
  BLKmode stack va_arg addresses.
- builtins.c: preserve word alignment for word-sized or variable-sized
  aggregate argument slots.
- calls.c, expr.c and function.c: include both constant and variable
  argument-size components; convert runtime descending argument
  offsets from target address units to word offsets, reserve the
  rounded dynamic outgoing area from its high boundary, and convert
  source/destination pointers for the dynamic memcpy interface.
  Both scalar and aggregate arguments following a variable-sized
  argument use the corrected word offsets.
- combine.c: narrow integer operations may leave significant bits
  above their logical mode width in a physical accumulator. Do not
  infer that those bits are zero when analyzing a wider view of a
  narrow register expression. Retain the distinct zero-extending
  memory-load behavior.

External calling convention and one-word va_list representation
remain unchanged. No new runtime helper or library dependency.

## Verification

Unchanged historical sources (previous compiler -> final):
- tmp.c: 11/44 -> 44/44.
- va-arg-22.c: 11/44 -> 44/44.
- 20020412-1.c: 0/16 -> 16/16.

Two new GCC-only testkit regressions:
- gcc-narrow-register-truncation-v1.c: 11/44 -> 44/44; 128 input
  combinations checking 9- and 18-bit results and comparisons.
- gcc-variable-aggregate-varargs-v1.c: 44 compiler_ice -> 44 pass;
  GNU variable-sized aggregate extension, 17 lengths, repeated calls,
  mixed scalar and variable-sized stack arguments, independent
  va_list copies.

All 192 installed replay cells pass and match staged assembly.
7002 unique accumulated cells recompiled using 3947 distinct
original commands. 6652 assembly-identical (6074 pass, 314
compile_only, 264 existing B10 run_fail); their prior evidence
remains applicable, not a fresh execution. All 350 changed cells
replayed (258 previous pass, 82 B09 recoveries, 10 compile_only).
No regressions. Reconciliation checks source and assembly hashes
and exact cell keys. The guard manifest excludes 104 overlapping
historical-source cells also recorded in the replay manifest.

## Memory impact

BSS unchanged across all 340 freshly executed runtime guard cells
and all replay cells with a previous linked image. Historical
image deltas in 36-bit words:
- tmp.c: -19..-11.
- va-arg-22.c: -253..-112.
- 20020412-1.c: +10..+94.
- narrow-register regression: 0..+2.
- variable-sized regression: no baseline image (compiler ICE).

Other guard changes include legacy-varargs cursor -29..-16,
packed mixed alignment -4..0, and wide rotation -3..0 words.
Peak stack and execution speed not measured.

## Queue and limits

B09 closed; 1975/2280 historical failures resolved, 305 remain
across 12 sources: B10 264, B11 8, B12 33.
No full-matrix sweep, separate raw-72-bit or extended-section
validation, KCC replay, or DAIMOS modification. GNU variable-sized
aggregate tests exercise ANSI variadic callees; variable-sized
legacy cursor traversal has not been separately validated.

Installed cc1 SHA256:
d7e5942ad7c807ab39254f40d659bb95a3e98c79885766f32bef0bfdb93f0fa5.
Previous cc1 SHA256:
d825a30bca1bc8a7708e6c5c5f42e017dedc71f098acb4a7396c56456836f40f.

Evidence: $HOME/tmp/gcc-aggregate-varargs-v1.0Z4o1g1i/.
Testkit manifests:
- PDP10-GCC-AGGREGATE-VARARGS-REPLAY-20261201-v1.tsv
- PDP10-GCC-AGGREGATE-VARARGS-GUARDS-20261201-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261201-v23.tsv
