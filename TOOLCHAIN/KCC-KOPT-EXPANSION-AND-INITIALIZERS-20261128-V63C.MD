# KCC v63b through v63c: backend phase redistribution

KCC v63b 635ed29, packed-string repair v63b1 9d0beeb,
v63c 8d41057. Parent v63a 4130d4e.
DAIMOS-testkit 728a620; PDP10-testkit 3288a28c.

## Completed design

KPCODE5 adds record 22 for 30 fixed physical-register assembly
operations, including full multiplication/division expansion,
signed and unsigned remainder, shifts, bitwise operations,
power-of-two arithmetic, ABI normalization, stores and increment/
decrement. The producer owns register allocation, spill accounting,
scratch preservation and label numbering. The consumer uses only
numeric operands and named, fixed templates, never format strings
or host pointers from the stream. The original flush boundaries
are retained. CCGEN2's kccfmt formatter and large temporary assembly
buffers (up to 4000 characters) are removed. Integrated KCC and
KOPT share the emitters in ccasemit-v63b.h.

KPCODE6 adds record 23 for complete word, byte, byte prefix and
zero-word-fill operations and record 24 for symbolic label differences.
Record 23 preserves the full producer INT through the existing
four 18-bit chunks. Record 24 retains symbol IDs and shift.
The consumer handles byte formatting, masking, zero-space output
and symbolic expression emission. KGEN retains initializer traversal,
type/layout decisions, locctr, bpos, bsiz, and alignment, because
moving these would require a substantially larger IR redesign.
The shared final emitter is ccinitout-v63c.h. KPCODE3/4/5/6 are
not interchangeable; install matching KGEN and KOPT together.

The packed-string repair is separate. The v63b baseline treated
a narrow string literal as a scalar inside a packed array initializer
and rejected valid C. The corrected walker initializes each character
with the original element width and padding, truncates only the
terminator when necessary, and zero-fills the remaining array slots.
Existing wide-string support is retained.

## Measured native static image plus BSS (36-bit words)

| Phase | v63a | v63b | v63b1 | v63c |
| --- | ---: | ---: | ---: | ---: |
| KCC | 6268 | 6268 | 6268 | 6268 |
| KCPP | 30466 | 30466 | 30466 | 30466 |
| KPARSE | 65431 | 65431 | 65431 | 65431 |
| KGEN | 78485 | 76373 | 76402 | 76343 |
| KOPT | 23008 | 25338 | 25338 | 25631 |
| Total | 203658 | 203876 | 203905 | 204139 |

KGEN saves 2142 words relative to v63a, or 2605 relative to
v62j. Total static footprint increases 481 words relative to v63a.
The allocation-heavy stages remain unchanged except KGEN. KGEN
still exceeds 64K by 10807 words before stack/heap/kernel costs.
No peak stack measurement yet. Do not install the candidate on the
existing native bootstrap solely on the strength of the hosted tests.

## Validation

- v63b: 136 baseline/candidate assembly identity pairs on PDP-6 and
  KI10, both optimization modes, plus five direct expansion cases.
  Corpus and direct replay cover all 30 record-22 operation kinds.
  All four signed/unsigned quotient/remainder combinations observed.
  Invalid record and incompatible stream rejection pass.
- Existing 40 optimized and 40 unoptimized phase identity suite
  passes for v63b and the v63c relocation before the packed-string
  repair. Final v63c differential includes the repair in both sides.
- v63b1: original KGEN rejects packed-string fixture; fixed generated
  assembly executes successfully on PDP-6 in both modes. Actual
  guest program execution, not execution of the native compiler.
- v63c: 132 baseline/candidate assembly identity pairs, both targets
  and optimization modes, all initializer forms and prefix states.
  Four explicit existing parser rejections for unsupported GNU
  flexible-array member initialization, not counted as backend pairs.
  Malformed and mixed-version records rejected. Total hosted KPCODE
  bytes 55477744 -> 54640739 (-837005, about 1.5%).
- KPCODE6 format roundtrip and exact double emission pass.
- All five final native DXRs build and link. No native compiler
  guest execution or native self-build; no installed bootstrap
  replacement. Existing DAIMOS checkout modifications untouched.

Evidence under HOME/tmp:
kcc-kopt-v63b.XvEYuV (native-final.log, phase.log, expand-test.log);
kcc-kopt-expand-v63b.kbmnevf8 (differential and direct records);
kcc-kopt-v63c.CuVmEM (native-final.log, native-base-fixed.log,
init-test-accepted.log, packed-guest-O/, packed-guest-n/, local.tar.gz).
Candidate bootstrap archive SHA256:
62c50919319aa2994dd54ef8c06dd1e4068b6df783d49644c5a0bb3c22139532.

The remaining semantic static initializer walker and packed load/store
allocation logic are not moved. Further work should focus on
eliminating duplicated tree analysis, packed operation expansion,
or late peepholes with a verified boundary contract.
