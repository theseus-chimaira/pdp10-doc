# GCC C99 native array row stride

Date: 2026-12-01. Compiler 41fad5df; testkit 31431a1c.

## Defect and repair

The constant-subscript MD_ARRAY_OFFSET path treated array-valued
elements smaller than one word as scalar native bytes. For a
three-character row, the declared 27-bit extent was incorrectly
increased to 36 bits. Direct stores selected a different byte
from the one reached through a pointer to the row.

Array-valued elements now retain the declared layout extent
without the extra scalar word-tail calculation. Scalar and record
padding policies are unchanged. No target runtime helper or ABI
change was introduced.

## Acceptance

- Shared c99-address-array-function-v1.c: baseline 36 run_fail
  and eight timeout, staged and installed 44 pass.
- New gcc-c99-native-row-stride-v1.c: 44 run_fail -> 44 pass.
  Covers static relocations, automatic and global arrays,
  indirect dynamic indexing, character and halfword rows,
  three-dimensional arrays and neighboring-field preservation.
- All 88 installed assemblies match the staged candidate.
- All 428 adjacent guard cells pass before and after with
  byte-identical assembly.
- Measured paired target image deltas: -5..0 words. Guard image
  sizes and all measured paired BSS sizes are unchanged.
- Inventory and script ownership audits pass.

## Failure reconciliation

Distinct GCC matrix failure keys in dated 20261201 C99
candidate/after/status manifests and GCC staged failure manifests
with test/machine/compiler/profile/kind columns total 1317.
Earlier successful installed evidence matches the current source
hash for 1273 keys. The remaining 44 keys are the original
address/array/function fixture, now verified on the installed
compiler. The new 44-cell regression is separate.

This cumulative reconciliation is not a simultaneous replay of
all 1317 cells, all manifests, or the complete current matrix.
Separate-translation-unit acceptance retains its own evidence.
Historical observations remain intact.

No full sweep, extended-section execution, arbitrary nonnative
row layout, complete C99 conformance, peak RAM or speed claim.

Installed cc1 SHA256:
dca9a70f8b3b2f80e140792c17f62f23e27fcf2d9af64568c88d01c858265b17.

Evidence: pdp10-testkit/manifests/
PDP10-GCC-C99-NATIVE-ROW-STRIDE-20261201-v1.tsv and
PDP10-GCC-FAILURE-RECONCILIATION-20261201-v1.tsv.

Raw evidence and pre-installation backup:
$HOME/tmp/gcc-residual-v1.9URC66.
