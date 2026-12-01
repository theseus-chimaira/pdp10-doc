# GCC indexed CAI comparison relations (v1)

Status: verified and installed, 2026-12-01.

## Repair

The *CAI_reg and *CAI_const_plus_reg machine patterns compare an
18-bit masked index expression against a register in RTL. The
assembly places the register in the accumulator and the masked
expression in the effective address. The original patterns failed
to exchange the relational condition when exchanging operands.

Apply swap_condition before emitting the skip condition; negate
the exchanged condition for the two-word skip-over-JRST form.
Restrict the patterns to the target's signed comparison predicate
and use local copies of the recognized operands. The target's
existing unsigned comparison lowering remains unchanged.

## Verification

- Unchanged arith-rand.c: 0/33 before, 33/33 staged and installed,
  including Os. The existing source's potential undefined cases
  are not a general signed-overflow guarantee.
- Unchanged signed-short magnitude reducer: 22/44 before,
  44/44 staged and installed.
- New gcc-indexed-cai-relations-v1.c: 11/44 before, 44/44 staged
  and installed. Six relations, plain/displaced indices, 18-bit
  wrap, high-word bits, negative comparands and both skip lengths.
  Final RTL contains both CAI patterns. The original new-test
  oracle had an off-by-one wrap expectation, corrected and checked
  independently across all 12 table entries before final replay.
- All 121 replay images and BSS sizes are unchanged. No new runtime
  dependency or target instruction count increase. No speed benchmark.
- 2092 accumulated guards (2056 runtime, 36 compile_only) and
  568 comparison guards (496 runtime, 72 compile_only) preserve
  status and byte-identical assembly. Selections may overlap.
- Final staged and installed replay assembly is identical.

Installed cc1 SHA256:
5b7dd862bc6e4322118093b909bd4881a08ea21f7c4da3ad31599964ccb4b455.
Previous cc1 SHA256:
b8eef010d6dc7f1cd85ed0536518516dfbd7218c0f27e33673da867cec754b3e.

## Queue and limitations

B13 closed: 1437 of 2280 historical cells resolved; 843 remain
across 26 sources. The separate 22 failing magnitude reducer cells
also pass. No full matrix replay, extended-section verification,
KCC replay or DAIMOS modification claimed.

Testkit manifests:

- PDP10-GCC-INDEXED-CAI-REPLAY-20261201-v1.tsv
- PDP10-GCC-INDEXED-CAI-GUARDS-20261201-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261201-v19.tsv

Evidence: $HOME/tmp/gcc-indexed-cai-v1.C9zwgVz9/.
