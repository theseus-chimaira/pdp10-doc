# p10perf v7: integrated KA10/KI10 timing and KA10 floating subset

The previously separate KA10 v2 and KI10 v1 developments are
integrated into main. The analyzer is p10perf-v7.py; the runner
loads p10perf-ka10-v2.cjs and p10perf-ki10-v1.cjs. The KA10
backend also loads p10perf-ka10-float-v1.cjs. Activation switches
P10PERF_KA_V1=1 and P10PERF_KI_V1=1 remain unchanged. The KA10
protocol is V2; the KI10 protocol remains V1.

See P10PERF-KA10-DYNAMIC.MD#division-byte-and-block-transfer-timing for division, byte and BLT
timing, and P10PERF-KI10-DYNAMIC.MD#initial-nominal-timing-model for KI10 timing
ranges and initial/residual instruction-fetch overlap.

## Floating-point timing

Reference: DEC-10-HGAA-D (May 1968), pp. 2-34--2-41 and C5.
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/KA10/DEC-10-HGAA-D_PDP-10_System_Reference_Manual_196805.pdf

The model uses observed operand reads and result writes. It does
not add guest reads or change emulated instruction semantics.
The helper independently computes exact positive fractions with
temporary BigInt rational arithmetic and checks the result word
against the actual stored result. This runs only for floating
instructions when profiling is enabled.

FSC: 2750 ns plus 250 ns for each left normalization shift.
Positive nonzero fractions and canonical signed scale counts
-256..255, without exponent wrap, are supported.

FAD/FSB: positive normalized inputs and positive nonzero result;
exponent difference D <= 63. FAD base 4460 ns (immediate rounded
3700, memory/both 5430); FSB adds 180 ns. Add 150 ns per alignment
shift, 250 ns per left normalization shift, and 960 ns when
rounding changes the retained fraction. FSBR with nonzero left
normalization is unpriced: the printed chapter 2 formula gives
150 ns per shift, whereas C5 implies 250 ns.

FMP/FMPR: positive normalized operands, no product left
normalization; base 8470 ns (rounded immediate 7710,
memory/both 9440), 130 ns per multiplier-fraction transition
including implicit low zero and positive sign, 960 ns when
rounding changes the retained fraction. The baseline does not
separately establish the optional product normalization shift,
so this path remains unpriced.

FDV/FDVR: positive normalized operands, successful result;
base 14100 ns (rounded immediate 13300, memory/both 15100).
The published normalized-operand divide time includes rounding.
The fast-memory reductions are 340 ns for basic mode and 800
ns for memory/both modes; immediate is not a memory access.

Unpriced: signed/zero/non-normalized floating arithmetic,
failed divide, cancellation to zero, exponent wrap, long
floating formats, rounding overflow and other unsupported
paths. FSC has its separately documented unnormalized positive
input case. Physical hardware accuracy has not been measured.
The current nominal timing configuration is still one MA10
module with KM10 fast accumulators. No additional persistent
per-opcode arrays are required. Host overhead is unmeasured.

## Installed verification

All five suites pass against the shared installed tools:
KA10 v1, KA10 v2, KA10 floating, KI10 v1 and reference v1.
Ownership audit: zero issues. The updated KA10 v1 test uses
divide by zero rather than successful divide as an unpriced
control. Nine old KA10, fourteen PDP-6 and 43 KI10 archived
successful profiles produce identical JSON under v6/v7.

| Floating fixture instruction | Nominal ns |
| --- | ---: |
| FAD (D=2) | 4760 |
| FSB (D=0, N=2) | 5140 |
| FADR (D=27, rounding increment) | 9470 |
| FMP (two transitions, no left normalization) | 8730 |
| FDV (normalized) | 14100 |
| FSC (26 left shifts) | 9250 |
| FADRI (D=1) | 3850 |

The tests verify actual result words and reject ambiguous
FMPR normalization, FSBR normalization and FDV zero-divisor
costs. The KA10 helper is included in the model hash. The
runner source is also included in the KI10 identity, so new
KI10 runs have a different hash even though its timing
formulas are unchanged. Re-run baselines before comparing.

Evidence: HOME/tmp/p10perf-integrated-v7.johUwa7p.
Backup of previous installation:
HOME/tmp/p10perf-v7-install.PqmszXtM.

Installed hashes:
p10perf 7b5afda8390bbcccbc28bf20cee19b13fa7a511b9e1dc2d3c74c09b6c4715ebd
p10run-js-v1 7ebfd9dade095f9a9cbeead33f384dcab1b23d49938981c45e183e51c86a35f4
p10perf-ka10-v2.cjs f81ae1b1755d8c73d9dca7237afd2fe377050618c8e6457791be3f9794d70f01
p10perf-ka10-float-v1.cjs f269d5a71777ca05154165abf01a64d916ea58329d0783b32f817e394c42b63b

The previously installed runner already contained concurrent CTY
changes; they were retained in the installed runner but excluded
from this commit. No emulator core or guest code was changed.

Next: generalized KA10 memory topology, complete bus scheduling,
KI10 special instruction timings and dynamic KS10/KL10 calibration.
