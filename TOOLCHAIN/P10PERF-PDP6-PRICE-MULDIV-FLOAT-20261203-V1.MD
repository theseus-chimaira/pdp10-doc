# PDP-6 compiler pricing: multiply, divide and exact floating v1

Date: 2026-12-03. Testkit commit db23ec55.

## Configuration and validation

The probes reuse the existing noninterleaved Type 161C core and
Type 162 fast accumulator configuration, IT0-to-IT0 intervals,
independent result/operand preservation and next-PC oracles.
The timing is modeled logical ticks, not physical calibration.
Production APR, compiler and installed tools are unchanged.

| Family | Rows |
| --- | ---: |
| Integer multiply | 11112 |
| Successful integer division | 5232 |
| Exact floating arithmetic | 30864 |
| Total new rows | 47208 |

Together with the previous structured manifests, there are 67328
sample rows, including overlapping configurations between suites.
All 16 integer multiply/divide opcode variants and 24 floating
opcode variants are exercised. The source-complete inventory is
not established. The prior 720-cell sweep is unchanged.

## Multiply rule

The independent Booth oracle uses the E operand as the multiplier,
starting with an all-zero partial product and previous bit zero.
For 36 multiplier bits, a 0-to-1 transition subtracts the AC
operand from the partial product, and a 1-to-0 transition adds it.
Arithmetic right shifts advance the partial product. This computes
the intermediate AR values relevant to the carry-delay model
without running a second pulse scheduler.

The modeled cost is a fixed instruction/address path plus the
transition cost (165 ticks for add, 365 for subtract, plus the
carry extra from the independent generate/propagate oracle
documented in P10PERF-PDP6-PRICE-OPERANDS-20261203-V1.MD).
For the unit-indexed immediate case, the EA addition adds its
carry extra as well. The other sampled addresses have fixed EA
costs. The fixed path includes the multiplication shift sequence.

All 11112 multiplication samples match the formula. The tested
signed input set includes alternating-bit and near-limit words.
The independent product oracle uses 18-bit partial products
and the 71-bit signed pair representation, without host 128-bit
integers. Nonrepresentable IMUL products remain excluded.
MULM stores only the high result to E; MULB stores the high word
to E and the pair to AC/AC+1. The memory neighbor is preserved.
The earlier test oracle expecting a low word in memory was
corrected, not the CPU implementation.

Examples for direct operands (sample minimum and maximum):
IMUL AC 10482..45402 ticks; core 14122..49042; immediate
10102..13982. These are sample ranges, not exhaustive extrema.

## Division rule

All eight IDIV/DIV variants are checked with constructed valid
signed dividend/quotient/remainder combinations. Successful
execution takes 36 DST14A division steps. A read-only test trace
measures the elapsed AR subroutine intervals between entrance
and completion pulses. It adds no guest reads and changes no
production timing. The trace includes an indexed EA add when
present. After subtracting those intervals, the non-arithmetic
path has a fixed component, plus 50 ticks for DST19 and 400
additional ticks for a negative double-word DIV dividend.
This agrees with all 5232 division samples. The sign setup rule
was corrected during validation. Division overflow, zero divisor
and arbitrary full-width operand cases are outside this dataset.

The division component is an execution-path decomposition,
not yet a static operand-only price formula. GCC disables the
native PDP-6 direct IDIV and IDIVM patterns (TARGET_166), but
DIVM is available; retain the broader instruction samples for
runtime and KCC coverage. Do not equate sample extrema with bounds.

## Floating samples

The exact rational oracle encodes normalized 36-bit floating
values using integer arithmetic only. It admits exactly
representable results, testing positive/negative operands,
zero and cancellation. The 24 opcodes are FAD/FSB/FMP/FDV,
rounded and unrounded, with register, memory and both-result
modes. Outer addresses are direct, unit-indexed, one-level core
indirect or unit-indexed core indirect. Rounded-immediate and
long-result forms are not tested; neither are inexact rounding,
underflow/overflow or divide by zero. No claim is made for those
paths or full arithmetic flag semantics.

Direct AC sample ranges: FAD/FADR 6247..7657 ticks,
FSB/FSBR 7246..8526, FMP/FMPR 10382..12182,
FDV/FDVR 15767..27782. The equal ranges for rounded/unrounded
samples reflect exact results, not equivalence for all operands.

## Reproducibility

Testkit manifests (SHA256):
- PDP6-PRICE-MULDIV-20261203-V1.tsv:
  5ff4255f9c8398d0e6ace6ea43a064a5668e82b523db12391a442a22abefd742
- PDP6-PRICE-MULDIV-MODEL-20261203-V1.tsv:
  af6dd6df2cf9fd5401cc9ecff835420ce68b05ee0917d2bd4911a2ab68a0dda9
- PDP6-PRICE-FLOAT-20261203-V1.tsv:
  09e1e997cf1d90383f92a159a66770e6e44f5beee47e3b3681391eff50a47c01

The 112-row component table has 56 multiplication fixed paths
and 56 division residual paths. address_form 0 is direct, 1
unit-indexed, 2 core-indirect, 3 unit-indexed core-indirect.
For multiply the fixed component excludes the transition terms
and variable immediate EA carry. For divide it excludes the
observed AR intervals and sign overhead. They are distinct rules,
not interchangeable base prices.

The new registered shell regressions reproduce all three manifests.
The earlier forms, control and operands suites also reproduce.
Ownership audit: 655 scripts, zero issues.
Evidence: HOME/tmp/p10perf-pdp6-muldiv-v1.FG0Jq9qj.

## Remaining

Need static divide pricing, floating inexact rounding and other
reachable forms, arbitrary index timing, BLT/stack variants, and
source-complete compiler instruction inventory. Establish a
scalar selection policy only after the form coverage gate passes.
Continue PDP-6 before KA10, KS10, KI10, KL10. Stack profiling
remains deferred until all CPU timing is complete.
