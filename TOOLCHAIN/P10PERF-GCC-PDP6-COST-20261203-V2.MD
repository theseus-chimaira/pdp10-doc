# GCC PDP-6 execution-price adapter v2

Date: 2026-12-03. GCC commit ed374bbe; testkit commit 2e6dc7b4.

## Scope and implementation

GCC remains the sole compiler price consumer. The v1 adapter's
single-word addition, subtraction, logical and constant-shift
prices are retained. The v2 adapter adds estimates for simple
word-mode MULT and signed DIV/MOD expressions with a register
first operand and register or integer constant second operand.
It preserves the legacy unsigned division reciprocal-selection
guard, unsupported-expression handling, all other processors,
portable defaults without explicit PDP-6 tuning, and -Os.
No instruction templates or KCC code changed.

The new offline generator in pdp10-testkit,
tools/derive-gcc-pdp6-prices-v2.py, extracts unique measured
fixed-path components from the versioned CONTROL, ADDSUB-MODEL
and MULDIV-MODEL manifests. It generates
gcc/config/pdp10/pdp6-prices-v2.h. GCC does not need testkit or
Python to build. The generated header has an explicit make
dependency. To reproduce or check it from the testkit checkout:

    python3 tools/derive-gcc-pdp6-prices-v2.py --check \
        "$HOME/git/pdp10-gcc/gcc/config/pdp10/pdp6-prices-v2.h"

The adapter uses the existing ceil(4*ticks/4351) normalization.
All values are nominal Type 166 logical ticks, not hardware
calibration.

## Word multiplication

mulsi3 expands to MUL/MULI, the low-word sign correction
(TRNE, TLOA or TLZ), and up to two register copies. The estimate
includes both copies even when allocation can eliminate them.
The fixed MUL/MULI/core-literal base prices are 10502/10122/14142.
The sign correction costs 9780 and the copies 8702 ticks.

For a known 36-bit constant multiplier, count its transitions
from a previous bit of zero: 0-to-1 costs 365+705 ticks,
1-to-0 costs 165+705 ticks. The unknown multiplicand uses the
maximum carry allowance at each transition. An unknown register
multiplier uses the 18-pair maximum over the 36 transition
positions. These are conservative model-derived arithmetic
estimates, not expected latencies and not exact post-reload
costs. Unknown memory operands, spill costs and wider expansion
forms are not priced by this addition.

## Signed division

On Type 166 the backend uses the full signed dividend pair and
DIV rather than native IDIV, because of the IDIV minimum-value
corner. The estimate uses the appropriate DIV fixed component
and a conservative successful-path arithmetic allowance of
37*(365+705) + 4*870 + 450 = 43520 ticks, covering the division
arithmetic, possible restoration, negation and sign setup.
The full expansion estimate includes MOVE, ASH -35 and possible
register copies, with the SETZ/CAIN test for a register divisor.
The constant +1 case has a separate short-path estimate.
Division by zero is not priced. The unsigned reciprocal-division
guard is unchanged. The price is not a certified general bound
for exceptional operands or arbitrary instruction/address forms.

## Regression

Private same-source baseline and candidate builds include the
same unrelated preexisting native-subtraction changes. Both
pass the original 372-cell semantic selection with identical
assembly, 1213389 execution intervals and 8152406869 ticks.
The focused comparison adds two C fixtures, each with four
native and four portable base optimization profiles. All 16
cells pass in both builds. The native multiplication fixture
checks seven constants and eight full-width inputs, including
the signed-bit boundary and alternating-bit patterns. The
signed division fixture checks quotient and remainder for
variable divisors and constant three, including INT_MIN.

| Native multiply | Before ticks | After ticks | Before resident words | After resident words |
| --- | ---: | ---: | ---: | ---: |
| O0 | 14152279 | 10125679 | 880 | 833 |
| O1 | 5119124 | 4776229 | 736 | 730 |
| O2 | 4135331 | 3791276 | 713 | 707 |
| Os | 4398531 | 4398531 | 713 | 713 |

Resident counts are decoded DXR image words plus BSS reservation,
not file bytes. BSS is 514 words in all eight images. Peak stack
at O0 decreases from ten to eight words; at O1/O2/Os it is
unchanged. The focused signed division and portable-base cells
are unchanged. The separate multi-CPU compile comparison retains
identical code on base, KA10, KI10, KS10 and KL10, and at -Os.
A wider constant-multiplier compilation shows the new shift/add/
subtract choices for 13,19,23,29,37,42 and 123.

The focused speed and resident size improvements establish a
benefit for these tested programs, not a global optimization
claim. The generator check passes, and script ownership audit
reports 661 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-price-v2.26uHImjT.
Both compilers were built privately. The candidate is not
installed into PDP10_PREFIX. The source commit excludes the
unrelated native-subtraction edits; the validation snapshots
include them.

## Remaining

Complete source-derived instruction-form reachability, wider
and unsigned arithmetic expansions, memory/address, byte and
floating pricing. The conservative scalar policies remain
subject to broader correctness, size and timing validation.
Full deployment requires the processor coverage gate. Do not
change KCC's optimizer. Continue PDP-6 before KA10, KS10, KI10
and KL10.
