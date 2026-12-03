# PDP-6 compiler pricing: static division, transfer and rounding

Date: 2026-12-03. Testkit commit 02ff033f.

## Scope

All measurements use the existing noninterleaved Type 161C core
and Type 162 fast accumulators, core-resident instructions and
IT0-to-IT0 intervals. Logical ticks are nominal model costs, not
calibrated hardware latencies. Production APR and compiler code
are unchanged.

## Static division

The host C99 reference misc/compat/pdp6-divide-price-v1.h predicts
the arithmetic cost and quotient/remainder directly from signed
36-bit words. It models the non-restoring division sequence,
including conversion of a negative dividend, the initial
subtract/add, 36 shifts with conditional arithmetic, final
restoration and sign correction. Each add/subtract uses the
previously checked 165/365 tick base plus the generate/propagate
carry cost. Negation costs 100 + max(65,50+20*n) ticks, where n
is the trailing-zero count of the original word (36 for zero).
The fixed component comes from the previous 56 divide-pulse
rows, with 50 ticks for negative dividend and another 400 for
negative double-word dividend. The unit-indexed EA arithmetic
term is calculated separately, including its 165 tick base,
using the actual fixture Y and X=1. The previous pulse-derived
base excludes this term.

All 5232 existing division rows reproduce exactly. All 5376
additional wide-operand cases pass with the same base table.
The wide cases use deterministic full-width signed inputs,
near-limit values, and independently constructed 71-bit
dividends with quotient and remainder oracles. The static
prediction agrees with observed results and total ticks; pulse
observations are only a separate cross-check, not an input.
The header is a host reference, not yet integrated into the
compiler. It is not a general divide-error detector. Valid
successful ordinary division with canonical pair signs is the
validated domain; zero divisor, the Type 166 IDIV minimum-value
corner, and exceptional results are outside this claim.

## Stack and transfer

480 stack samples vary stack address, count, operand residence,
and outer addressing for PUSH, POP, PUSHJ and POPJ.
1006 BLT samples cover forward copying in fast/core residence
combinations, overlap, and direct, indexed, one-level indirect
and indexed-indirect final destinations. The independent copy
oracle performs ordered forward copies, rather than assuming
memmove behavior. Overlap with the probe's index or pointer
words is excluded; a fixture pointer collision was corrected
by placing the indirect word outside the tested transfer
windows. BLT's final AC contents are not asserted because the
PDP-6 does not specify them. PUSHJ checks the saved PC field,
not the complete flags word. These are sample tables, not yet
a universal transfer timing formula.

## Floating rounding

Subsequent investigation: P10PERF-PDP6-PRICE-FP166-20261203-V1.MD
explains the disputed multiply/divide results using the original
Type 166 flow and validates an independent price reference. The
following records the earlier mathematical diagnostic.

The integer rational oracle checks exactly representable inputs
and nearest results, excluding exact half-ULP ties. Binary
fraction extraction avoids host overflow. All 27456 ordinary
rounded FAD/FSB cases (six opcodes, AC/core and four outer
address configurations) pass. This adds non-tie rounded and
exact results to the earlier exact signed floating fixtures.

The full rounding probe remains a separately registered manual
diagnostic. It does not pass, and no failing row is included in
the verified timing dataset. Two reproducible discrepancies:

- FMPR: operands 622400000000 and 207777777777 (octal),
  mathematically exact result 614000000001, AAP 614000000003.
  The independent installed AAP runner reproduced the latter;
  the SIMH PDP-6 expectation of the exact result passed.
- FDVR: exact inputs representing a ratio of -1/7,
  nearest result 601333333333, AAP 601333333334.

These are not established AAP defects. The earlier unresolved
PDP-6 normalization discrepancy is documented in
KCC-TARGET-FLOAT-FOLDING-20261020-V1.MD. Review the original
166 normalization circuits and the historical SAIL 10TO6.TED
description before changing emulator or compiler arithmetic.
The full historical source was not retrievable during this
investigation. The FMPR failure is an exact-result discrepancy,
not a rounding tie. The FDVR result differs by one low bit.
Rounded multiplication/division, ties and exceptional paths
remain unverified. Separate enabled add/subtract regression
does not weaken the full manual diagnostic.

## Reproducibility

New verified sample rows:

| Dataset | Rows |
| --- | ---: |
| Wide division | 5376 |
| Stack and BLT | 1486 |
| Rounded add/subtract | 27456 |
| Total new | 34318 |

Cumulative structured sample rows: 101646, including overlapping
configurations across suites. All 136 observed compiler opcodes
already have direct samples. Source-complete coverage remains
unproven; there is no new compiler workload sweep.

Manifests and SHA256:

- PDP6-PRICE-DIVIDE-WIDE-20261203-V2.tsv:
  5a6b73b0ba3155851a8266f9f763bd38916374e7d850eba8f6807f075070e451
- PDP6-PRICE-ROUND-ADDSUB-20261203-V1.tsv:
  13e3e229d8b8c54821aec06d59e1a99a206bbe7483e0176cdbb621ed1440ae2e
- PDP6-PRICE-TRANSFER-20261203-V1.tsv:
  88bf24535bdd12f9accece6de135eab1e384477981840b83e82e72cd9fd5aef7

All three new enabled regressions reproduce the manifests.
The previous multiply/divide regression still passes. Script
ownership audit: 659 scripts, zero issues.
Evidence: HOME/tmp/p10perf-pdp6-static-div-v1.4bqp6Snl.
Independent FMPR check: HOME/tmp/p10run-backend-regression-v1.mg4yqfwu.

Remaining work includes complete source-derived reachability,
remaining addressing/operand paths, compiler scalar price
selection, and resolution of the floating diagnostics.
PDP-6 remains active before KA10, KS10, KI10, KL10.
