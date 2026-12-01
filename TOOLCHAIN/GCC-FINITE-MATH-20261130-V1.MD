# GCC finite D-format math subset (v1)

Status: verified optional GCC library, 2026-11-30.

The freestanding GCC build now installs `libp10math-v1.a`, its
three individually selectable assembly members, and the limited
math.h/errno.h declarations. It uses the native 62-bit D-format
representation and the existing base-CPU libgcc arithmetic. No
KCC or DAIMOS implementation changes. No default libgcc or core
C-library archive growth; linking floor alone does not pull pow
or errno. The optional errno object occupies one word.

## Implementation and scope

- floor truncates raw fraction bits and adjusts fractional negative
  inputs to the next lower integer. It does not convert through a
  36-bit integer and supports normalized finite D-format values
  across the full exponent range.
- pow separates the binary exponent from the significand during
  integral exponentiation. General powers use a range-reduced
  atanh series for log2 and a bounded exponential series, with
  prechecks preventing intermediate exponent overflow or underflow.
  Negative bases require integer exponents; parity is determined
  directly from fraction bits, including large integer exponents.
  There is no heap, writable table or global state except errno.
- Domain errors set EDOM and return zero. Overflow and zero to a
  negative exponent set ERANGE and return signed finite HUGE_VAL
  (DBL_MAX); underflow sets ERANGE and returns zero. Successful
  calls do not clear errno. The finite target has no IEEE infinities,
  NaNs or subnormals. No fenv or correctly rounded pow guarantee
  is provided; this is not a full hosted libm.

## GCC floating-limit header correction

The old DBL_MIN decimal literal rounded below 2^-129, producing
unnormalized words 000377777777,,377777777776. Corrected the
decimal literal in `gcc/config/float-pdp10.h` and the C++ limits
source to 1.469367938527859384961e-39. The installed C header
produces exactly 000400000000,,000000000000; DBL_MAX is
377777777777,,377777777777. The C++ source change is not a claim
of a separately built C++ toolchain. General out-of-range literal
conversion behavior was not changed.

## Acceptance

Both original math clients (980709-1.c and 990826-0.c) PASS all
eight registered GCC PDP-6 cells, unchanged source. New
gcc-math-finite-v1.c regression: 44/44 installed profiles PASS,
61 assertions per cell, covering raw limit words, exact floor,
integer and fractional powers, large parity, near-unity powers,
range/domain handling and errno preservation. Fractional reference
values were computed independently at 85 decimal digits; tested
relative tolerance is 2^-51, not an exhaustive error bound.
Genuine DARC extraction: four cases PASS, including floor-only,
pow/errno, errno-only and application-provided errno. Host member
selection controls PASS.

Installed SHA256:

- libp10math-v1.a: 67ad528d056e319d87a0039be67b13438244c4d914468929f0de95e6dc7b61a8
- float.h: d6ed16ed4f7c46b72b4fb791fac8cc5640fa35b452318f6d65f447243cc0adac

Evidence: `$HOME/tmp/gcc-math-v1.RGTD4L62/` (originals-installed-v1,
matrix-installed-v1, min-probe-v1, limits-v2, archive-check-v1.log).
The old installed float.h is retained there. Build integration
is in GCC build.sh and freestanding/build-math-archive-v1.sh.
Full matrix and exhaustive numerical validation remain outstanding.
