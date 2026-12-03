# PDP-6 compiler pricing: operand-dependent samples v1

Date: 2026-12-03. Testkit commit 20f04ecd.

## Configuration and scope

The test-aap-price-operands-v1.c harness reuses the direct control
probe's noninterleaved Type 161C core and Type 162 fast accumulator
configuration, IT0-to-IT0 interval and independent result/next-PC
checks. No production CPU code or compiler cost table changed.
The measurements are nominal logical ticks, not hardware calibration.

| Family | Rows |
| --- | ---: |
| ADD/SUB carry propagation | 3920 |
| Signed multiply/divide | 4344 |
| Byte pointer addressing and position | 7944 |
| Total | 16208 |

The new registered regression reproduces the 16208-row baseline
and generates the 56-row ADD/SUB cost component manifest. With the
two preceding structured manifests there are 20120 direct samples;
the distinct opcode set remains 332, including every one of the
136 opcodes executed in the previous 720-cell compiler sweep.

## ADD/SUB model

The carry timing implementation in the AAP APR is documented in
P10PERF-PDP6-CARRY-CALIBRATION-20261202-V1.MD. The independent
test oracle scans the generate/propagate chain of the two operands,
using the complement of the first operand for subtraction. If n
is the longest chain, the extra arithmetic cost relative to the
65-tick zero-carry completion baseline is max(0,20*n-15).
A full 36-bit chain adds 705 ticks.

All 56 opcode/address configurations have 70 measurements: carry
chains of lengths 0 through 35, sign-bit input, full-width carry,
and 32 deterministic pseudo-random operand pairs. Immediate right
operands are restricted to 18 bits. Arithmetic result words and
the modeled interval are checked; full flag semantics are not
a separate claim of this test.

An indexed immediate EA also executes a carry-producing addition.
For the tested direct unit-indexed immediate form, Y=(E-1) mod
2^18 and X=1. The extra EA cost follows the same carry rule, with
at most 18 stages (345 ticks). Other sampled address configurations
use fixed AC/core/indirect addresses. In particular, the zero
EA-extra entries in the derived manifest do NOT establish zero
carry cost for arbitrary index register values or addresses.

The manifest PDP6-PRICE-ADDSUB-MODEL-20261203-V1.tsv stores
opcode, operand class, addressing, base ticks, arithmetic extra
maximum, EA extra maximum and the resulting nominal upper value
for the tested configuration. The extractor verifies the full
chain measurement and all sample envelopes. The C probe checks
the actual formula for every arithmetic case, not just the envelope.
These components are not yet a complete compiler cost interface.

## Other operand samples

Signed IMUL/MUL/IDIV/DIV: direct and immediate result modes,
AC/core operands, all four outer addressing configurations
(direct, unit-indexed, one core indirection, unit-indexed core
indirection). Operands come from the explicit signed integer set
in the C fixture; the two-word results and DIV dividends use
35 low magnitude bits plus redundant sign. Quotient/remainder
oracles use exact signed host arithmetic without overflow.
Nonrepresentable IMUL products and divide-by-zero cases are
excluded; memory-result multiply/divide modes are not included.
The initial overflow case demonstrated why a wrapped host
integer result is not a suitable oracle for overflowing IMUL.

Byte operations: sizes 6,7,8,9,18,36. For LDB/DPB every valid
direct P from 0 to 36-S is measured; for IBP/ILDB/IDPB the input
P runs from 0 to 36. Outer and inner indexing/indirection vary
independently at representative positions (endpoints and midpoint).
Pointer and data locations may be AC or core, with IBP avoiding
the unnecessary data-residency dimension. Normal increment and
rollover are checked, including indirect Y increment before data
dereference. Index ACs are deliberately distinct from pointer
and data locations. Tests do not establish aliasing behavior,
arbitrary index values, multiple-level indirection or all byte
sizes outside the selected compiler-relevant widths.

## Reproducibility

Evidence: HOME/tmp/p10perf-pdp6-operands-v1.NZEbeYKy.
Final sample TSV: operands-v1-5.tsv. Registered regression:
operands-regression-v1.log.

SHA256:
- PDP6-PRICE-OPERANDS-20261203-V1.tsv:
  abd3cc094e51d40903ff01b61b198cb41c51fbedc88e9561f832ffd605588c98
- PDP6-PRICE-ADDSUB-MODEL-20261203-V1.tsv:
  9a8a944a8335c2307a67e01c938235bf31b7f189c12072ee6c750352b8d8019d

All 16208 unique samples and both manifests reproduce. Ownership
audit: 653 scripts, zero issues.

## Remaining

Need arbitrary-index and indirect-address timing, other arithmetic
result forms, floating operand classes and scaling/rounding,
additional stack/BLT paths and source-complete compiler reachability.
Build and validate the scalar compiler selection policy only after
the required instruction-form inventory is established. PDP-6
remains active before KA10, KS10, KI10 and KL10.
