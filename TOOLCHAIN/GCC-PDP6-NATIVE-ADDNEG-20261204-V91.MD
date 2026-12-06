# PDP-6 native double addition, subtraction and negation (F5.2, v91)

2026-12-04. F5.2 complete. Retain the canonical 62-bit D-compatible
representation and both integer ABIs. The actual separately extractable
native routines are qualified in private archives; F6 will implement
architecture-aware standard build and selection.

## Implementation

`pdp10-gcc/gcc/config/pdp10/pdp10-166-df-addneg-v88.s` is included by
libgcc1.s with L_166_adddf3 or L_166_negdf2. ADD/SUB share one member
and common body; the subtraction entry reverses the second operand's
sign logically rather than creating a second packed value. NEG is a
separate member so a negation alone does not pull addition into memory.

ADD/SUB uses AC1:2, AC3:4 operands and AC1:2 result. Save only AC10
and AC11. Decode the two's-complement 71-bit value independently of
the redundant continuation sign. Normalize the magnitude to 70 bits
including eight guards, retaining a signed exponent counter. Sort by
exponent and magnitude; select result sign from larger magnitude.
Align by ASHC, jamming discarded bits into a sticky bit. Exponent
separations of 70 or more reduce the smaller nonzero magnitude to
sticky only. The complementary left shift of a copy extracts the
discarded suffix. Same-sign addition propagates low-limb carry;
opposite-sign subtraction propagates borrow. Preserve sticky when a
carry requires an additional right shift; normalize cancellation by
combined left shifts. Round once to nearest even; repack the sign,
62-bit fraction and modulo-eight-bit exponent. For inexact alignment,
the exponent gap precludes cancellation by more than one left shift;
eight guards retain the distinction between tie and nonzero suffix.
Zero fractions return canonical zero. No memory scratch or dependent
helper calls; two saved ACs plus call and decode return words give a
four-word stack bound. ASHC and integer addition can affect processor
status flags; no native floating-exception equivalence claim.

NEG decodes, normalizes if needed, reverses sign and repacks. It uses
only call-clobbered ACs and no local stack allocation. Both routines
also cover selected noncanonical fractions, including zero and sign
bit variants. The full arithmetic domain remains F5.3.

## Resident memory

Actual DOBJ words including literals, identical native71/raw72 sizes:

| Member | Original portable | Corrected portable | Native |
| --- | ---: | ---: | ---: |
| ADD/SUB | 302 | 306 | 132 |
| NEG | 46 | 46 | 29 |
| MUL | 277 | 277 | 112 |
| DIV | 216 | 216 | 116 |
| Total | 841 | 845 | 389 |

Native ADD/SUB/NEG save 187 words versus original portable; combined
with F5.1, all four resident members save 452 words (53.7%). Against
the corrected portable suite, 456 words (54.0%). All members have zero
static data/BSS and no external dependencies. Sharing ADD/SUB avoids
duplication at a cost of two entry instructions for subtraction.
No reduction in precision, no new representation or ABI tag.

## Portable correctness repair

The existing pdp10-softdf.c right shift after carry normalization lost
bit zero of the extended low limb. This incorrectly turned an exact
above-halfway result into an apparent even tie. Minimal exact witness,
physical octal words:

    A        201777777777 377777777774
    B        170400000000 000000001003
    old A+B  202400177777 377777777776
    exact    202400177777 377777777777

Both AAP and SIMH reproduce the old one-ULP error. Native v88 returns
the exact result. Fix the shared portable encoder:

    lo = (lo >> 1) | (hi << 35) | (lo & 1U);

This is a numerical correction, not an architecture-specific workaround.
Rebuild both portable archives in private portable-v91 prefix (306
ADD/SUB words); all other members unchanged from v85. No full standard
build or production installation. Native v88 archive members remain
unchanged from their initial successful build.

## Modeled execution cost and stack

Call-inclusive matched 12-input sample per operation and ABI. Exact
result and saved register/SP checks, same AAP V2 model and matched
control subtraction as F5.1. Mean ticks:

| Operation | Original portable | Corrected portable | Native |
| --- | ---: | ---: | ---: |
| ADD | 1543781 | 1552059 | 605693 |
| SUB | 1330652 | 1336558 | 513531 |
| NEG | 148344 | 148344 | 108217 |

Identical timing totals for both integer ABIs. Native versus corrected
portable speedup 2.56x, 2.60x and 1.37x respectively. Native totals
7268321, 6162372, 1298612 ticks; corrected portable totals 18624716,
16038705, 1780129. Sentinel high-water writes 16 -> 4 stack words
for ADD/SUB, 1 -> 1 for NEG. Sample high-water writes are lower bounds
(a write equal to sentinel is invisible); source bounds for native
include return addresses. No physical measurement or worst-case price
claim. Model SHA256
33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.

## Qualification

- 4239 distinct physical operand pairs for ADD, 4239 for SUB, 454
  NEG inputs. Both integer ABIs and AAP/SIMH: 35728 direct calls,
  288/288 guest executions. Every possible stored exponent gap,
  both orders/signs, cancellation, rounding boundaries, selected
  noncanonical fractions, zeros and redundant sign variants.
- 2360 additional directed pairs per ADD/SUB operation, both ABIs
  and emulators: 18880 calls per archive combination. Native 152/152
  and repaired portable 152/152 guest runs. Carry-induced right shift,
  near-halfway neighbors, both rounding parities and signs.
- Direct suites check exact result words, callee-saved ACs and SP,
  independent DOBJ archive resolution and linked DXR reconstruction.
  All paired executable images identical.
- Native compiler-generated DF controls 28/28 and DF pair operations
  160/160. Repaired portable directed DF controls 28/28.
- Ordinary semantic regression 13 rows, actual ADD and SUB result
  words checked. 48/48 corrected runs on PDP6 native, base on PDP6
  and KA10, and KA10; both integer ABIs and O0/O1/O2/Os. Old portable
  baseline fails at intended first case in all 24 controls.
- Matched profile 18/18 runs against each portable baseline.

Registered manual tests in pdp10-testkit:
`tools/test-gcc-pdp6-native-addneg-v88.py` (default native suite;
`--carry-only` for native or repaired portable),
`tools/test-gcc-pdp6-addneg-profile-v89.py` (explicit --baseline-prefix).
The v87 profiling utility now accepts a fixture function; its original
MUL/DIV behavior is unchanged. Ordinary compiler matrix regression:
`tests/semantic/regression/gcc-df-add-sticky-v91.c`.
Inventory 751 scripts, 2699 matrix sources, 605 special entries,
zero audit errors.

## Evidence

Private staged roots under HOME/tmp/pdp6-task-f52-v88.WMH39KmI:
- prefix-v88: native arithmetic members, cc1 v83.
- portable-v91: repaired portable arithmetic, cc1 v83.

Archive SHA256 (native71/raw72 respectively):

    native 79d4b8f4d09b257631922293cd6d622cb0b9a04a5ad4a44a73edb407e2219a3c
           0406125593a3636054e660aef4df54e2d9c63dcbcff44c0b7005d8c1a49a1f1b
    base   d44c01e7ec8c5c06bb3430f520d7647eceedac0dcc15d92122d4f510fdf609bd
           0065e8c99af3a0c8a168a320f8749e859c7eb977c604a5c44fbf0f954feca19f

Evidence directories under HOME/tmp:
- gcc-pdp6-native-addneg-v88.q5z0q4u5 (native full matrix)
- gcc-pdp6-native-addneg-v88.0oz3i67w (native carry suite)
- gcc-pdp6-native-addneg-v88.uh862lr0 (portable carry suite)
- gcc-pdp6-fold-exec-v77.qgxi2pa_ (native), .z2g8af9z (portable)
- gcc-pdp6-df-pairs-v81.vunckg09
- pdp6-add-sticky-witness-v91.OZuUMGrw (old/native raw witness)
- pdp6-add-sticky-smoke-v91.FWOCp4wF (compact regression and old failures)
- gcc-pdp6-addneg-profile-v89._7k1c4nc (original baseline)
- gcc-pdp6-addneg-profile-v89.eduqaeu0 (corrected baseline)

Use the qualified private SIMH v67 for native execution tests.
F5.3 remaining noncanonical MUL/DIV and mixed-operation qualification;
F6-F9 and G open. No production installation, commits or pushes.

## Final F5 follow-up (v94)

See GCC-PDP6-ARITHMETIC-DOMAIN-20261204-V94.MD for final normalized-input
handling, corrected portable controls, current footprints and qualification.
The historical measurements above describe their respective candidates.
