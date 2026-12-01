# GCC two-index native member arrays (v1)

Status: verified and installed, 2026-11-30.

## Root cause and repair

Initialization of gi[i].data[j] in base_switch_byteptr_live.c
lost the outer record coordinate, causing later records to
overwrite the first record's data. The defect preceded switch
execution. An independent probe reproduced incorrect address-
taking, reads and stores.

The existing extended native subobject address walker in
gcc/config/pdp10/pdp10.c now also handles local native scalar
array members of dynamically indexed ordinary records with
whole-word strides. Rename it pdp10_native_ref_address and
share its declared-coordinate traversal. Keep whole-record
displacements in word units and member element offsets in
native byte units. Apply the local P/S selector to the base,
retain indirect pointer position, and adjust both coordinates.
The native subword MEM expander in gcc/expr.c uses the same
address for dynamic member-index loads/stores, preserving
volatility and single subscript evaluation. Existing packed,
exact16 and noncanonical layouts are not redirected.

The first candidate also redirected direct constant-column
loads/stores. Although all guards passed, 44 previously green
assemblies changed, with growth up to 45 image words. Retain the
efficient existing direct lowering for constant member indices
while using the corrected address walker for address-taking.
An independent constant-column PDP6 O0 address probe fails
before and passes afterward. The first candidate was not installed.

## Verification

- Original unchanged switch fixture: 0/44 before, 44/44 staged
  and installed. Every switch assertion now passes.
- GCC-only gcc-two-index-member-array-v1.c: 0/44 before,
  44/44 staged and installed. Covers global, automatic and
  indirect records, character and halfword arrays, pointer
  equality, volatile access, compound assignments, independent
  side-effecting indices and neighboring record preservation.
- 780 existing guard cells pass with byte-identical assembly
  on the final candidate. Baseline compiler identity and guard
  source hashes verified against the preceding increment.
- Linked image changes in original fixture: -4 to +2 words.
  New regression saves 138-157 words. All 88 BSS extents remain
  unchanged. Measured using dxrcheck; no general speed benchmark.
  No new runtime dependency.

## Remaining packed QI issue

The complete 80-cell outstanding B02 selection reproduced before
the fix. The final candidate passes 44 and retains 36 failures
in runtime-qimem-corners.c at octal assertion 0100. Independent
PDP6 O0/O2 packed Qint diagnostics show repeated constant-index
stores to the same byte and incorrect full-word reads. The
packed memory path is not repaired by this increment.

Only cc1 installed; SHA256:
ca3c7300c773f8e621a96977643121fdf6b110f17742b3ce2d953b16578d7215.
Evidence: $HOME/tmp/gcc-two-index-v1.3j4VcDrg/.

Testkit manifests:

- PDP10-GCC-TWO-INDEX-REPLAY-20261130-v1.tsv
- PDP10-GCC-TWO-INDEX-GUARDS-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v11.tsv

Historical queue: 1227 cells across 37 sources, including 36
B02 cells across one source. 1053 of 2280 historical failures
resolved. Residuals are from the byte-identical final staged
compiler; 88 repaired and regression cells were replayed after
installation. No KCC replay, DAIMOS changes, extended-section
execution or full-matrix sweep.
