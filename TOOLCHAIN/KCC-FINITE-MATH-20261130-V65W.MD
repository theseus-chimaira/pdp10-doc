# KCC v65w: finite D-format math and exponent-zero repair

KCC 0bbdb40; PDP10-testkit cbb7e900; parent 39c5f78.
Branch kcc-repair-20261130-v65s. Shared main branches and toolchain
installation remain unchanged.

## Implementation

Reuse the portable finite D-format algorithms from the concurrent
GCC math work, compiling with the KCC ABI. The source snapshot was
taken from pdp10-gcc working tree at HEAD a52f1321; see the verified
GCC-FINITE-MATH-20261130-V1.MD contract. Only include paths were adapted
to the KCC target headers. Original source SHA256 values are preserved
in the evidence source-sha256.txt.

The optional libp10math-v1.a has three separately selectable members:
floor, pow and errno. The existing libp10c-v2.a is unchanged.
KCC float.h defines the finite F/D limits and long double aliases;
math.h declares floor and pow, and errno.h adds EDOM and ERANGE.
floor works directly on fraction bits, including numbers outside
native integer range. pow uses bounded exponentiation or range-reduced
log2/exp2 series with the binary exponent kept separate. No heap or
writable tables. Errors use the finite target's established convention:
EDOM with zero; ERANGE with signed HUGE_VAL on overflow, zero on
underflow. A zero base with negative exponent returns HUGE_VAL/ERANGE.
Successful operations preserve errno. This is a finite subset, not
a full hosted libm or correctly rounded pow implementation.

The testkit selects the library members and their compiler-specific
dependencies. Existing KCC D-format arithmetic and signed/unsigned
conversion routines are reused, including when needed by a selected
library member rather than directly by the client.

## Compiler defect

The previous common FP packer incorrectly rejected biased exponent
zero, although a nonzero normalized significand at that exponent is
representable. The numerical companion originally failed its raw
DBL_MIN assertion on all 22 profiles. Correct the common packer and
host conversion paths to reject negative biased exponents instead.
The hexadecimal lexer admits exponent -1 long enough for rounding
carry into exponent zero, matching the decimal path. Existing flush
policy for negative exponents after rounding remains. This does not
claim a general runtime floating exception/status or out-of-range
arithmetic repair. No intermediate-record or symbol-layout change.

## Verification

- Original 980709-1.c and 990826-0.c: four PDP-6 opt/noopt cells PASS.
- All 22 KCC numerical companion profiles PASS; raw F/D/long-double
  limits, exact floor, integer powers, parity, near-unity fractional
  powers, domain/range/errno preservation. Shared independent
  fractional references use 85 decimal digits and 2^-51 relative
  tolerance, not an exhaustive error bound.
- 22740 independent exact constant cases: 1895 per configuration,
  six architecture profiles and both optimization modes. The oracle
  now includes exponent-zero and lower-bin rounding boundaries.
- 2048 simulated executions of the actual compiler FP evaluator.
- Eight genuine DARC extraction checks, including floor-only,
  pow/errno, errno-only and application-provided errno; both modes.
- Member selection controls and 82 standard phase identities PASS.
- All 392 policy guard keys/statuses unchanged (140 pass, 252 fail).

Historical transition:
pdp10-testkit/manifests/PDP10-KCC-MATH-REPLAY-20261130-v65w.tsv.
Configured actionable failures: 384 (0 compile, 0 link, 252 policy,
132 other runtime, 0 timeout), unsupported 2008 unchanged. The
historical compilation cohort is cleared; no full matrix rerun.
Policy failures span 76 source files; next phase is policy repair,
then runtime. Further size reduction remains suspended.

## Native footprint and optional library size

Decimal 36-bit words, same configuration as v65v:

| Phase | Image | BSS | Total | Delta v65v |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31851 | 3464 | 35315 | +1 |
| KPARSE | 58872 | 3301 | 62173 | 0 |
| KGEN | 59241 | 1400 | 60641 | 0 |
| KOPT | 26013 | 3785 | 29798 | 0 |

All native images link and pass DXR validation. Complete native
compiler execution and peak dynamic RAM remain unverified.

Optional archive members: floor 177 text words; pow 1424 text words;
errno one BSS word. These exclude shared arithmetic and conversion
helpers. No default compiler image or core libc archive growth
from the mathematical library.

## Staging and evidence

Evidence: $HOME/tmp/kcc-finite-math-v65w.OtEhBymy/.
Host package install-v65w/local.tar.gz SHA256:
9a92b115b33dfd0677db8e7bfce827cac8a3170118a48e34e800b19d8e35f673.
Compiler SHA256:
1ae23eb1833b7377888dad63fd89f95886ab0cd56fbeee1805c34e1759c7c0d2.
Optional archive SHA256:
1f264cb912f9b494883157dd5791af2be25d538357c3693b000aae75f0e0334f.
Only isolated prefix-v65w updated. Shared installation remains v65q.
