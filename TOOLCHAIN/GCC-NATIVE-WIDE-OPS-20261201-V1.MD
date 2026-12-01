# GCC native wide arithmetic and rotation (v1)

Status: verified and installed, 2026-12-01.

## Representation and repair

Native DImode represents 71 value bits in two 36-bit words:
high36:low35, with the low word's sign position replicating the
high word's sign. Numeric truncation and physical word extraction
are distinct operations.

- fold-const.c and combine.c: generic contiguous-width rotation
  recognition is invalid for normalized DImode. Preserve the
  original shifts instead of replacing their expression by a
  raw-72-bit rotation. Raw-72-bit mode is not intentionally changed.
- pdp10.md: add native umulsidi3. For unsigned words a=a0+A*2^35
  and b=b0+B*2^35, multiply the nonnegative 35-bit payloads, then
  add A*b0+B*a to the high word modulo 2^36. Replicate the result
  sign in the low word. Eleven instructions and one scratch AC;
  no signed minimum-value MUL corner case or runtime helper.
- combine.c: retain full physical word extractions when the native
  redundant sign bit is significant; do not lower normalized
  extensions through generic contiguous-width subregs and masks.
- emit-rtl.c: do not replace the physical low word of an unsigned
  SI-to-DI extension with its original SI operand. Bit 35 belongs
  to the high word and the low sign copy must be cleared.
- pdp10.md: the single physical LSHC shortcut for logical right
  shift is valid at counts >=36, not 35. At 35 retain the packing
  and unpacking instructions.

The default native integer representation and ABI are unchanged.

## Verification

Unchanged historical sources:
- 20020226-1.c: 0/44 before, 44/44 staged and installed.
- pdp10-original-wide-karatsuba-v1.c: 0/16 before, 16/16 staged
  and installed.

New generated GCC-only oracles in pdp10-testkit:
- gcc-wide-shift-rotate-v1.c: 0/44 before, 44/44 final and installed.
  224 input/count combinations, constant and variable shifts and
  shift-OR expressions with complementary counts summing to 71
  or 72. Check both raw result words.
- gcc-wide-widen-mul-v1.c: 0/44 before, 44/44 final and installed.
  113 unsigned widening product vectors, 64 wide operand pairs for
  physical low-word add/subtract/multiply and zero-extension checks.
- tools/gen-gcc-wide-native-ops-v1.py independently calculates
  expected physical words using host unbounded integers.
  Generator reproduction and existing Karatsuba generator verified.

Intermediate candidates were rejected by these independent oracles:
the shift-by-35 boundary and optimized physical low-word extraction
after unsigned extension required additional repairs even after all
60 original cells passed.

All 148 final staged and installed cells pass; their assembly matches
byte for byte. All 3489 unique guards (3273 runtime, 216 compile_only)
retain status. Assembly is identical in 3383; 106 change across five
sources (shift boundaries, widening multiplication and bit-field
register allocation). BSS is unchanged throughout.

Image word deltas:
- historical rotation: -10 to +14; Karatsuba: +5 to +38.
- new shift oracle: +5 to +121; widening oracle: +3 to +24.
- runtime guards: 3219 unchanged, 6 decrease by one, 41 increase
  by two, 3 by three, 4 by five.
No new runtime dependencies. Peak stack and execution speed not
measured; an additional saved AC can occur in the widening path.

Installed cc1 SHA256:
af51b823ac1e66fa5fc188c1f78bdc5260a7ad884d635619b53812140218e512.
Previous cc1 SHA256:
5b7dd862bc6e4322118093b909bd4881a08ea21f7c4da3ad31599964ccb4b455.

## Queue and limitations

B06 closed: 1497 of 2280 historical GCC cells resolved, 783 remain
across 24 sources. B07 concerns wide-character literal construction.
No full matrix sweep, separate raw-72-bit runtime validation,
extended-section verification, KCC replay, or DAIMOS modification
claimed.

Testkit manifests:
- PDP10-GCC-NATIVE-WIDE-OPS-REPLAY-20261201-v1.tsv
- PDP10-GCC-NATIVE-WIDE-OPS-GUARDS-20261201-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261201-v20.tsv

Evidence: $HOME/tmp/gcc-wide-rotate-v1.byLsnWur/.
