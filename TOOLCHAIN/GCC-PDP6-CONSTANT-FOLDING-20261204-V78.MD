# PDP-6 GCC constant encoding and folding (F3, v78)

2026-12-04. CLOSED for canonical finite operands and representable
arithmetic results. F1's native arithmetic qualification and F2's
D-compatible ABI are prerequisites; no additional floating format,
compiler option, runtime ABI or library member is introduced.

## Shared real arithmetic corrections

The minimum PDP-10 exponent is a normalized exponent, not an IEEE
denormal. Remove the denormal rounding shift for the 27- and 62-bit
formats. Initialize the five packed 16-bit output elements correctly;
canonicalize zero including negative zero. Out-of-range conversion
below minimum flushes to zero, above maximum saturates to the largest
finite magnitude. This deterministic non-IEEE conversion policy does
not assert equivalence to hardware exception flags or wrapped results.

Convert decimal SF/DF constants with exact decimal digits: 40 integer
places, 192 fractional places, and sticky for omitted nonzero digits.
The rounding boundaries of the representable dyadic values require at
most 191 fractional decimal places. Compare/subtract successive exact
powers of two and round once, nearest even. No host floating arithmetic
or approximate decimal power table participates in this conversion.
Hexadecimal conversion retains its existing path with the shared
minimum-exponent repair. The two decimal arrays are host-side storage,
not target runtime memory.

For software DF arithmetic, use 62-bit rounding precision directly
instead of rounding first to the wider intermediate format. Restrict
this to D-compatible software DF targets; preserve the existing KI10
DFDV truncation and later hardware arithmetic policy. The 62-bit value
of DBL_EPSILON is exactly 2^-61; the old decimal literal rounded two
low-word bits above it. Correct float.h and the corresponding disabled
LDBL declaration and libstdc++ target limits declaration. The C++
header has not been separately built.

## Native SF folding and identities

Under TARGET_166_NATIVE, real.c folds SF add/subtract/multiply/divide
using Type 166 FAT/FMT/FDT/EMNF signed fraction and rounding behavior,
including nonideal finite results. The combined signed fraction is
represented by explicitly masked unsigned 64-bit arithmetic on the
host, with explicit arithmetic right shifts. FDT constructs the shifted
quotient/remainder pair without requiring a 65-bit host signed value.
Use the independent F1 qualified model for expected words, not the
implementation of GCC real arithmetic.

Ordinary algebraic identities are not universally bit-equivalent on
Type 166. For example (octal words), FADR of 576000000001 and zero,
and FMPR of 576000000001 and 201400000000, both produce 576000000003.
FDVR of 201777777777 by 622400000000 produces 552000000001 whereas
the reciprocal multiply produces 552000000003. Accordingly restrict
native strict SF add/subtract-zero, multiply-one, multiply-two-to-add,
multiply-minus-one-to-negate and exact reciprocal substitutions at the
tree/RTL boundaries. The qualified x/1 and x*0 identities are retained.
Base and explicitly unsafe-math simplification policies are retained.
These are correctness restrictions: affected source can require more
instructions than the previously invalid identity optimization. No
target arithmetic helper is added. Reprice actual sequences in F8.

## Qualification

All final checks use the private v78 prefix. Both native71 and raw72
integer ABIs are covered. Exact-word expectations are independent
Python rational arithmetic and the qualified Type 166 instruction model.

| Test | Final result |
| --- | ---: |
| PDP6 exact assembled constants | 5988/5988 |
| Base exact assembled constants | 5988/5988 |
| KA10 exact assembled constants | 5988/5988 |
| Finite real-to-integer constant casts | 3016/3016 |
| SF operation guest configurations | 96/96 |
| Directed DF operation guest configurations | 28/28 |
| SF identity guest configurations | 16/16 |
| DF literal-return guest configurations | 16/16 |
| Unaffected architecture assembly controls | 162/162 identical |

1380 SF operations, 336 directed DF operations, 400 identity cases,
and 409 DF literal returns are the distinct vectors per group.
SF, identity and literal returns cover O0/O1/O2/Os; DF arithmetic
covers O2. All 78 AAP/SIMH pairs have identical linked DXRs. Across
both ABIs, applicable optimization levels and emulators, there are
29824 folded/runtime operation comparisons and 6544 additional DF
literal return checks. DF execution uses the existing shared software
runtime, not the F1 feasibility prototypes. The constant fixtures cover
signs, exponent boundaries, decimal and hexadecimal halfway cases,
sticky decimal tails, integer and floating casts, public C limits,
and directed arithmetic midpoint neighbors. The execution fixture
also checks actual generated literal return sequences rather than only
static data. Nine noncanonical SF operand pairs and 120 exceptional
operations are excluded from the canonical finite execution domain.

The initial 3976-vector fixture identified 122 mismatches (64 literal
conversion and 58 native SF arithmetic). Directed DF midpoint tests
then exposed 204 additional double-rounding mismatches. These errors
are corrected rather than accommodated in the oracle.

Permanent testkit scripts (registered manual):

- tools/test-gcc-pdp6-constants-v74.py (--arch pdp6/base/ka10)
- tools/test-gcc-pdp6-fold-exec-v77.py
- tools/test-gcc-pdp6-const-int-v78.py

Ownership audit: 744 scripts, zero issues. Inventory: 2697 matrix
sources, 598 special tests, zero issues. No new target runtime words
or data representation changes. No production install, commit or push.

## Evidence

Private prefix: HOME/tmp/pdp6-task-f3-v74.0AK0MWJT/prefix-v78.
Final cc1 SHA256:
887046ffe74d604295ca6379ac0739612fddd774ab52a7c583398a4c69fb6a24
Final float.h SHA256:
b7e9877325f5b5d7124d9008ceb196a66679e89eecc949747f1e79a01ebe4c57

Final evidence directories below HOME/tmp:

- gcc-pdp6-constants-v74.1094s156 (PDP6)
- gcc-pdp6-constants-v74.plucu_m5 (base)
- gcc-pdp6-constants-v74.pf4rplh5 (KA10)
- gcc-pdp6-const-int-v78.zuvmdb9x
- gcc-pdp6-fold-exec-v77.0upnrh13 (SF/DF operation pairs)
- gcc-pdp6-fold-exec-v77.fae_kop_ (identities)
- gcc-pdp6-fold-exec-v77.7vp8szuk (DF literal returns)
- gcc-pdp6-arch-v71.00kd4_8z (architecture controls)

## Remaining boundary

Exceptional hardware arithmetic and flags cannot in general be expressed
by REAL_CST; the native folder declines its special model for those
cases and the existing generic fallback remains. F3 does not qualify
noncanonical operands, exceptional flag equivalence or all later CPU
arithmetic. F4 must qualify native DF moves, comparisons and actual
runtime conversions (especially DF-to-SF rounding), both integer ABIs,
overlap, register and stack preservation, spills/reloads. F5-F9 and G
remain open. Physical-machine measurements are outside project acceptance.
