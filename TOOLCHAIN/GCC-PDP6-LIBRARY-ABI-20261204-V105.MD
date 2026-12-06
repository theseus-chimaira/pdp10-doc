# PDP-6 GCC floating library ABI and public headers (F7.2, v105)

2026-12-04. F7.2 complete. F7.3 remains open. Preserve the canonical
62-bit D-format and the F6 static architecture/integer-ABI selection.
No runtime dispatch or new floating ABI, no new long-double support.

## Cross-translation-unit qualification

The new pdp10-testkit test-gcc-pdp6-library-abi-v103.py builds caller
and variadic bridge independently, with both base and PDP6 architecture
choices in both directions. Each of the 32 combinations (two integer
ABIs, four architecture pairs, four optimization levels) links the
actual installed portable optional formatter v3 and math archive with
the caller-selected libgcc. Independent DARC extraction and relocation
replay verifies the complete linked image and symbol map. Both AAP and
SIMH execute the identical image. All 64 final corrected-header runs
pass, with 45 canonical finite SF/DF input pairs each (2880 rows).

Coverage includes narrow integer promotion, default SF-to-DF promotion
with exact physical words, interleaved full-width unsigned long long and
pointer arguments, va_list forwarding into real vsnprintf, exact host
Decimal g/e formatting with mixed integer arguments, return lengths and
truncated buffer termination and bounds. Inputs cover both signs, zero,
precision seams, exponent extrema and deterministic random fractions.
Exact rational floor checks include large and tiny finite values. Pow
checks include minimum finite result, domain errors and range errors
with the actual optional errno member. Public float.h, math.h, stdarg.h,
stdio.h and errno.h are used in both translation units. F7.1 retains
the broader v59v decimal formatter and finite math suite, including
fractional pow tolerance. This is not a guarantee of universally
correctly rounded pow or a noncanonical math-input contract.

## Header correction

For binary precision p, guaranteed decimal-to-binary-to-decimal
significant digits are floor((p-1)*log10(2)); binary-to-decimal-to-binary
round-trip digits are ceil(1+p*log10(2)). Correct GCC FLT_DIG from 8 to
7 for p=27. DBL_DIG remains 18. D-format DECIMAL_DIG changes from 18 to
20 for p=62. G-format DECIMAL_DIG changes from 17 to 19 for its declared
p=59; G-format execution is not qualified here. The corresponding
libstdc++ single-precision digits10 declaration changes from 8 to 7;
no C++ library build is claimed. KCC already declares 7 and 20.

Explicit regression witnesses: 9.9999997f is physically 204477777775
and formats at eight digits as 9.9999996. Seven-digit 9.999997 survives.
The canonical double 201400000000:000000000001 (1+2^-61) prints as 1
at nineteen significant digits, and 1.0000000000000000004 at twenty;
that decimal literal parses back to the original pair. Verify FLT_MIN,
FLT_MAX, FLT_EPSILON, DBL_MIN, DBL_MAX, DBL_EPSILON and HUGE_VAL as
exact physical words, not just numerical equality. Preserve existing
disabled LDBL header declarations.

GCC Makefile.in stmp-int-hdrs now depends on the configured float
header source, except the sentinel Makefile.in selection. Normal header
build regenerated the corrected include/float.h byte-identically.
No cc1, libgcc, optional library or shared KCC library body changes.

## Conversion archive ownership

| Member | Exported KCC-private entries | TEXT words |
| --- | --- | ---: |
| kcc-libc-fp36-pdp6-v1 | 6 | 168 |
| kcc-libc-fp36-signed-df-pdp6-v1 | 2 | 32 |
| kcc-libc-dimode-float-pdp6-v1 | 2 | 116 |

All three members have zero DATA/BSS and untagged DOBJ ABI metadata.
The signed-DF member depends on the two unsigned DF conversion entries
in FP36. The common native71 KCC/GCC archive copies are byte-identical.
The DI member lives in common libp10c-v2.a; raw72 excludes that member.
The two optional KCC-private FP36 archives are not installed into the
raw72 view. None of the four libgcc archives exports KCC-private names.
Untagged object compatibility is not evidence that native71 DI code
can operate on raw72 arguments; never retag or substitute these helpers.
The GCC-owned conversion entries were separately qualified during F4.

New test-gcc-pdp6-conversion-archives-v104.py exercises all ten entries
from their actual archives, using the native71 convention, with either
static GCC runtime selection and both emulators. Independent rational
oracle, 1417 canonical in-range operand vectors, 56 actual links and
112/112 guest executions, 5668 exact conversion calls. Check physical
return words, all callee-saved AC10..AC16 and SP. No shared conversion
source change was needed.

## Evidence and scope

HOME/tmp/pdp6-task-f72-v105.XFlCniYq/prefix-v105 is private, derived from
v100 with only the target float header changed. Header SHA256:

dd4e243cf4164aee8e22149e74da72ea132426f6b8f6fdde9cb3e17f3a814da4

Normal header build log in parent build-header-v105.log. All four
libgcc archives and all installed freestanding archive files compare
byte-identically against v100.

Evidence under HOME/tmp:
- gcc-pdp6-library-abi-v103.yt8lznvu (initial 64 runs before precision-header correction)
- gcc-pdp6-library-abi-v103.83k86r24 (final 64 runs, header witnesses)
- gcc-pdp6-conversion-archives-v104.u1onpolr (112 runs)

Both regressions registered in SPECIAL_TESTS.tsv; ownership/inventory
755 scripts, 2700 matrix sources, 609 special entries, zero issues.
F7.3 remains: DAIMOS-specific formatter and console interfaces, KCC
compatibility and migration/rebuild qualification. No BC change, no
production installation, commits or pushes. F7, F8-F9 and G remain open.
