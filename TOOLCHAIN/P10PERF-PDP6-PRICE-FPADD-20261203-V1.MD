# PDP-6 static floating ADD/SUB timing

Date: 2026-12-03. Testkit commit 65c1750c.
Extends P10PERF-PDP6-PRICE-FP166-20261203-V1.MD and
P10PERF-PDP6-PRICE-WORD-20261203-V1.MD.

## Model

The host C99 reference misc/compat/pdp6-fp-addsub-price-v1.h
uses the Type 166 FAT and normalize-return paths in AAP revision
8bb0fea. The existing independent carry, negation, combined
shift and normalization references are reused. The historical
normalize-return behavior discussed in the FP166 document is
retained; no ideal host or IEEE rounding rule is substituted.

The reference derives the arithmetic state from the two input
words without observed register values or measured times.
FSB negates the complete encoded E operand before exponent
alignment. Its additional preparation interval is 199 ticks
plus the established word negation cost.

The nine-bit shift adder compares the sign-dependent exponent
fields in one's complement arithmetic. The comparison determines
the operand order and a 100- or 300-tick branch, following the
600-tick exponent comparison. For an exponent difference d
of 0..63 the alignment interval is 200+75*d ticks, including
combined signed right shifts. Larger differences discard the
smaller operand without the alignment loop. Restoration of
the larger exponent costs 350 ticks. The fraction addition
uses 165 ticks plus carry propagation; the mandatory combined
right shift to the normalization entry costs 300 ticks.

The prior normalization reference then predicts the entry-to-
NRT6 interval and the result, including zero cancellation,
normalization shifts and historical round-return behavior.
The instruction fixture composes the arithmetic with the
existing nominal memory schedule (expressed in C for the four
fixed outer address forms). Floating memory-result operations
issue a separate write request rather than the integer RMW
second call. Core availability must be retained from the
operand read; an independent write can wait for that bank.
Ordinary AC writeback adds the 100-tick transition and
420-tick fast-memory write.

## Verification

The new test-aap-price-fpadd-v1.c compares the predicted
normalization-entry AR, MQ and exponent, fetch and arithmetic
stage times, normalization time, final result, operand
preservation, destination writes and complete IT0 interval
against AAP. The ordinary rounded/unrounded register, memory
and both-result forms of FAD and FSB are covered (12 opcodes).

The fixture uses 26 representative exponent separations,
nine fraction patterns, all four sign combinations, both
operand orders, fast/core operands and four fixed outer EA
paths. It additionally sweeps every separation 0..254 in the
four accumulator-result encodings, and every low fraction
bit position 0..25 in equal-exponent near-cancellation cases
across all 12 encodings. Exact cancellation is included.

| Matrix | Intervals |
| --- | ---: |
| Representative sign/fraction/address cases | 74880 |
| Exponent separation sweep | 8160 |
| Near-cancellation sweep | 2496 |
| Total | 85536 |

All 85536 results and timings agree exactly. The standalone
FPADD_PREDICT_ONLY build contains no emulator code and emits
the same complete manifest. The enabled regression
test-aap-price-fpadd-v1.sh rebuilds both executables and
compares the predictions, measurements and retained evidence
byte for byte. Wrong tick, missing row and duplicate row
negative checks are rejected. Script ownership: 684 scripts,
zero issues.

Manifest: PDP6-FPADD-PRICE-20261203-V1.tsv
SHA256: c9bc0d046e0057c79d0dc71f31ba0651e29e423791ed9e40b640199a0dbe85d0

Evidence: HOME/tmp/pdp6-fpadd-model-v1.oAAvYnib.

## Gate and limits

audit-pdp6-gcc-price-forms-v6.py builds the standalone model
and verifies the expected timing manifest and unique key set.
It includes the prior v5 evidence. Report-only passes; strict
deployment still returns 1. The cumulative direct sample
count is now 643935 including overlaps among suites.

The model admits normalized nonzero input words and
nonexceptional exponents. It does not claim complete zero-input,
unnormalized/exceptional operand, arithmetic flag, long or
immediate floating form coverage. Exponent separations were
swept over the admitted range, not all operand combinations.
The memory fixture is executive mode, core instructions, one
private noninterleaved Type 161C bank, Type 162 fast ACs and
four fixed outer address forms. These are nominal logical
ticks, not calibrated physical hardware times.

The principal ordinary instruction-family reference models
are now available. Focus next on actual GCC cost consumers,
remaining reachable instruction/form exceptions and source/
runtime reachability, followed by clean-build correctness and
optimization benchmarks and deployment. No production GCC,
KCC or AAP code or installed binary was changed. Existing
uncommitted correctness work remains untouched. Continue
PDP-6 before KA10.
