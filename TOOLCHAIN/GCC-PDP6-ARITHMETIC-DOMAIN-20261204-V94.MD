# PDP-6 native double arithmetic domain and final F5 qualification (v94)

2026-12-04. F5 CLOSED for the software arithmetic result-bit contract.
Retain canonical 62-bit D-compatible storage, both integer ABIs, and
independently extractable native arithmetic members. No production
architecture selection until F6.

## Input normalization

The F5.1 MUL/DIV kernels require normalized positive magnitudes. The
v86 native and original portable routines assumed that invariant at
entry. They could produce noncanonical results for unnormalized input,
and the division digit estimate requires a normalized divisor.
Normalize the decoded fraction before arithmetic, treating a zero
fraction as zero independently of exponent and redundant sign. Keep a
signed exponent through normalization and arithmetic; wrap only when
packing. Native decode uses ASHC in the normalization loop, including
both 35-bit limbs, with no additional scratch memory. Zero results use
the common saved-register restore path. The native source remains
pdp10-166-df-muldiv-v86.s, revised v92; MUL/DIV each grow three words.
Both portable C MUL/DIV decoders now normalize as well.

Example: multiply 201000000000:000000000001 by
201400000000:000000000000. Both old runtimes return the first,
unnormalized operand; both revised runtimes return
104400000000:000000000000. Verified with both emulators.

Portable ADD/SUB also needs normalization before alignment. Aligning
unnormalized operands before subtraction can discard significant bits
of a nearly cancelling operand. Directed witness:

    A        201000000000 000000000001
    B        104400000000 000000000001
    old A-B  703400000000 400000000000
    exact    770400000000 400000000000

Both emulators reproduce the old portable result, and the unchanged
native ADD/SUB returns the exact result. Fix the shared portable
pdp10-softdf.c decoder to normalize before alignment. Retain the v91
carry/sticky repair. Native ADD/SUB and NEG, portable NEG unchanged.

The extended helper contract accepts noncanonical decoded fractions;
this is not a second C storage format or a promise that every compiler
comparison or conversion accepts noncanonical input. Arithmetic results
are normalized, including zero, and retain the established copied-sign
convention. Both states of the redundant input sign bit are accepted.
The tested domain is a directed and randomized sample, not exhaustive
verification of all physical 72-bit operand pairs.

## Exceptional results and flags

Preserve the previous software helper policies: round nearest-even,
wrap the final exponent field modulo eight bits, return zero for a zero
fraction or a zero divisor. These deterministic raw helper results
are tested even at exponent endpoints. The compiler constant folder's
out-of-range underflow/saturation behavior is not equated with runtime
wrapping, and no equivalence is promised for out-of-range C arithmetic.
The bare ABI has no floating-environment interface in the staged headers;
software helpers do not promise Type 166 hardware FP status flags.
Integer instructions may affect processor status as before. No new
flag ABI, trap policy or physical-hardware qualification is introduced.
The F3 exclusions for exceptional SF constant folding remain explicit.

## Long-result instructions

Compare the F1 independently qualified Type 166 instruction model with
exact rational SF-input operations encoded as canonical DF. The 258
unique F1 pairs are filtered to canonical SF inputs, finite representable
DF result, no exceptional instruction flags, and valid result storage.
Counts of exact physical-pair matches (ignoring the redundant sign
makes no difference to these counts):

| Opcode | Exact matches | Compared |
| --- | ---: | ---: |
| FADL | 214 | 230 |
| FSBL | 212 | 230 |
| FMPL | 93 | 192 |
| FDVL | 90 | 224 |

For example FMPL 1 * -1 returns 576400000000:400000000776, not
576400000000:400000000000. FDVL 201400000000 / 201400000001 returns
200777777776:000000000002 instead of 200777777776:000000002000.
FADL/FSBL also lose a low fraction bit for some large exponent gaps.
These are model comparisons, not new hardware tests. The long-result
instructions take single-word operands, not two complete doubles.
They cannot directly replace the general DF kernels. A specialized
subset would require guards and extra code; no unproven shortcut or
inline duplication is added. Independently extractable members minimize
resident footprint for programs needing only a subset of operations.

## Final memory and nominal timing

Actual text words including literals, same for native71/raw72:

| Member | Original portable | Corrected portable v94 | Native v92 |
| --- | ---: | ---: | ---: |
| ADD/SUB | 302 | 327 | 132 |
| NEG | 46 | 46 | 29 |
| MUL | 277 | 295 | 115 |
| DIV | 216 | 235 | 119 |
| Total | 841 | 903 | 395 |

All members have zero static data/BSS and no external helper
requirements. Native adds six words over the v88 total of 389;
508 words saved relative to corrected portable (56.3%), 446 relative
to original portable (53.0%).

Final matched AAP V2 twelve-input sample per operation and ABI,
call-inclusive, same control convention as v87/v91. Mean ticks and
observed highest changed stack word (including the call return):

| Operation | Portable ticks | Native ticks | Portable stack | Native stack |
| --- | ---: | ---: | ---: | ---: |
| ADD | 1616518 | 605693 | 16 | 4 |
| SUB | 1401017 | 513531 | 16 | 4 |
| NEG | 148344 | 108217 | 1 | 1 |
| MUL | 3589137 | 584787 | 38 | 8 |
| DIV | 7839492 | 692694 | 22 | 8 |

Native MUL/DIV include the normalization checks even on canonical
operands; the stack bound is unchanged. Native stack source bounds
are 4/4/1/8/8; sentinel observations are lower bounds on actual high
water. Both integer ABIs have identical measured model totals.
Nominal model SHA256
33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.
No physical timing or worst-case price claim. F8 reprices actual
operations and revisits composed code-size/speed costs.

## Verification

Actual private archive direct checks, exact rational or integer oracle,
callee-saved registers/SP, expected archive member and independent link
replay, all paired AAP/SIMH DXRs identical:

| Suite | Guest runs | Direct calls |
| --- | ---: | ---: |
| Native original MUL/DIV matrix | 272/272 | 33888 |
| Native noncanonical MUL/DIV | 376/376 | 47648 |
| Portable noncanonical MUL/DIV | 376/376 | 47648 |
| Native noncanonical cancellation | 280/280 | 35136 |
| Final portable ADD/SUB/NEG | 560/560 | 70864 |
| Final portable carry/sticky | 152/152 | 18880 |
| Total | 2016/2016 | 254064 |

Noncanonical MUL/DIV 5956 patterns per operation/ABI/backend, every
possible leading fraction bit, exponent endpoints, both orders/signs,
zero fractions/divisors and four redundant-sign variants. Cancellation
4392 pairs per operation/ABI/backend. Portable full matrix combines
8631 pairs each for ADD/SUB and 454 NEG values per ABI/backend.
Existing F5.1/F5.2 qualification remains applicable to unchanged
native ADD/SUB/NEG members. All paired direct images identical.

New mixed C suite: 192 distinct input tuples per ABI. Separate
translation units, 96/96 native and 96/96 final portable guests,
61440 intermediate results checked (ten per tuple): promoted SF,
DF ADD/SUB/MUL/DIV/NEG, narrowing and widening, native SF addition,
signed DI casts and comparison. Both integer ABIs, O0/O1/O2/Os,
AAP/SIMH; paired DXRs identical. Intermediate portable-v92 also passed
96/96 before the final ADD/SUB decoder fix. Compact direct-helper
semantic regression 48/48 on PDP6 native, base on PDP6 and KA10, and
KA10, both ABIs and four opt levels. Profiles 12/12 MUL/DIV and 18/18
ADD/SUB/NEG native/portable/control runs pass.

Registered testkit additions: tools/test-gcc-pdp6-mixed-arithmetic-v93.py
and tests/semantic/regression/gcc-df-noncanonical-v94.c. Existing
native-muldiv-v86 defaults include canonical and noncanonical matrices
(--canonical/--noncanonical select either; --portable permits portable
size). Native-addneg-v88 includes noncanonical cancellation by default
(--cancel-only or --carry-only selects directed subsets; --portable
permits portable size). Inventory 752 scripts, 2700 matrix sources,
606 special entries; zero issues. The compact test deliberately calls
runtime helpers directly, not C operators on noncanonical values.

## Evidence and staging

Private HOME/tmp/pdp6-task-f53-v92.F9PZiRVS, cc1 v83 unchanged:
- prefix-v92: native final candidate.
- portable-v94: corrected portable final candidate.

Archive SHA256 (native71/raw72):

    native 14db9922f64bfa555e7b9e32ccebc3cf18c4008a39342561872a90a2a25c0124
           9ecb85a137cffdf276825ea678bf210d1bc32d802c4c688314bf47309e614a06
    base   dad4ec551d720b6f44a17b7896baf97d99aff4a2a13238ee5f6cec938dcca107
           db128fd9e325830161809dbb416b517b972dfc86ea2802edd5ec4120f3ccbe32

Evidence directories under HOME/tmp:
- gcc-pdp6-native-muldiv-v86.8868bdsc (native noncanonical)
- gcc-pdp6-native-muldiv-v86.o37j5m4j (portable noncanonical)
- gcc-pdp6-native-muldiv-v86.vjs0_2sw (native canonical)
- gcc-pdp6-native-addneg-v88.bak0vy9r (native cancellation)
- gcc-pdp6-native-addneg-v88.y5z9zvlu (portable full)
- gcc-pdp6-native-addneg-v88.zvh29njz (portable carry)
- gcc-pdp6-mixed-arithmetic-v93.meut45pe (native), .5y_01_xc (final base)
- pdp6-df-noncanonical-smoke-v94.caRiSw87
- pdp6-df-noncanonical-witness-v93.SmqpJrRr
- pdp6-df-noncanonical-cancel-v94.Al3SarXU
- gcc-pdp6-native-profile-v87.aktn_lo2
- gcc-pdp6-addneg-profile-v89.a1moirgf

Private qualified SIMH v67 for PDP6 execution. No public install,
commit or push. F6-F9 and Task G remain open. F6 must implement real
architecture-aware multilib construction and selection, including test
fixture archive resolution, before these private combinations are
exposed to the user-facing compiler.
