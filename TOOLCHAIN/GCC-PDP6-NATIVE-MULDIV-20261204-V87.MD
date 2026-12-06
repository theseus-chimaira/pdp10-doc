# PDP-6 native double multiplication and division (F5.1, v87)

2026-12-04. F5.1 completed for normalized finite D-format magnitudes
and zero. Retain the F1/F2 canonical 62-bit packed ABI. Actual runtime
members, not copies of test-only feasibility prototypes.

## Implementation

`pdp10-gcc/gcc/config/pdp10/pdp10-166-df-muldiv-v86.s` is included by
libgcc1.s with exactly one of L_166_muldf3/L_166_divdf3. It exports the
ordinary __muldf3 or __divdf3 symbol. Shared assembly source, separate
objects and archive extraction. The regular portable member list has
not been changed; F6 will implement architecture-aware selection and
standard build/install rules. Both private ABI archives replace only
these two members, all other members identical to v85.

Decode the signed 71-bit packed value; strip the redundant continuation
sign, test zero before saving registers. AC1:2 and AC3:4 input, AC1:2
return. Preserve AC10-15 by six pushes; AC16 is not touched. Exponent
wrap and zero-divisor zero result retain existing softdf policy.

MUL uses four exact positive 35-by-35-bit hardware MULs, propagating
carries in radix 2^35. The product is normalized to 70 bits plus
sticky; the one final rounding retains 62 bits, ties to even. Inline
the product and rounding sequences rather than nested subroutine calls.
DIV normalizes both magnitudes to bit 69, halves numerator if necessary
(exact because eight padding bits are zero), and obtains two digits
via hardware DIV estimates and exact MUL correction. The normalized
high-limb estimate is clamped at B-1 if high limbs are equal and exceeds
the true digit by at most two. Final remainder supplies sticky. Shared
rounding/packing source handles rounding carry, sign and exponent.

Both members have zero static data/BSS and no external dependencies.
No alternate precision, ABI, user option, or portable wrapper. Arbitrary
unnormalized fractions are not qualified; F5.3 must resolve the policy.
Native long-result FP instructions are not assumed to implement a
canonical two-double operation. ADD/SUB and NEG optimization is F5.2.

## Resident memory and matched timing

Actual DOBJ text, including literals, same for native71/raw72:

| Member | Portable v85 | F1 prototype | Native v86 |
| --- | ---: | ---: | ---: |
| MUL | 277 | 121 | 112 |
| DIV | 216 | 122 | 116 |
| Combined | 493 | 243 | 228 |

265 words saved (53.8%) when both members are resident. Six saved ACs,
outer return word and at most one nested return word give an eight-word
native stack bound including the call. Zero returns before pushes.
Sentinel stack scans on the matched 12-input v70 sample, without guest
instrumentation in the timed interval: highest changed word 38 -> 8
for MUL, 22 -> 8 for DIV. These are sample lower bounds on actual high
water, since a write equal to the sentinel would be invisible.

| Member | Portable total ticks | Native total ticks | Mean portable/native |
| --- | ---: | ---: | --- |
| MUL | 42253519 | 6667353 | 3521126 / 555612 |
| DIV | 93196359 | 7962717 | 7766363 / 663559 |

Both ABIs have identical measured model totals. Call-inclusive matched
control subtraction as in v70. AAP V2 model SHA256
33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.
12 inputs per member/ABI, about 6.34x/11.70x speedup on that sample;
not a physical measurement or a general worst-case bound. Stack scan
uses 128-word sentinel-filled guest test stack (not routine allocation).

## Qualification

Actual private archive direct tests: 4236 physical operand patterns
per operation per ABI/backend, 33888 calls, 272/272 guest executions.
All 136 paired AAP/SIMH DXRs identical. Each call checks exact raw
result, AC10-16 and SP. Includes F1 v69 signed/edge/wrapped-exponent
cases, 512 extra random normalized pairs per operation, independent
F3 directed midpoint cases, and all four redundant continuation sign
variants. Independent DOBJ archive resolution verifies exactly the
expected member extracted and reconstructs the complete linked DXR.
Existing F3 compiler-generated DF operation matrix: 28/28 guest
configurations, 336 distinct directed cases (including portable ADD/SUB
controls); both ABIs O2. Profile: 12/12 native/portable/control runs.

Registered manual pdp10-testkit tests:
- tools/test-gcc-pdp6-native-muldiv-v86.py
- tools/test-gcc-pdp6-native-profile-v87.py (explicit --baseline-prefix)

Ownership 749 scripts; 2698 matrix sources, 603 special entries,
zero audit errors. No standard clean build/install qualification yet.

## Evidence

Private prefix HOME/tmp/pdp6-task-f5-v86.82VWyWCM/prefix-v86,
portable baseline HOME/tmp/pdp6-task-f4-v79.y97ADECY/prefix-v85.
Same v83 cc1, new private archives only. Archive SHA256:
- native71 0c6fc0baa023a20565d1ace45ae420ad6f6001ebc082d0c9d5de2cabd0cbb632
- raw72 ad2296c59047d1abc7235aa7da4643db63b25b4da849df037094916c1eb4287c

Evidence directories under HOME/tmp:
- gcc-pdp6-native-muldiv-v86.ldaewxa0
- gcc-pdp6-fold-exec-v77.w0p4v0kl
- gcc-pdp6-native-profile-v87.822xy7p4

Set SIMH_PDP6 to private qualified v67 for the direct/runtime tests.
F5.2 ADD/SUB/NEG next; F5.3 domain and mixed-operation qualification,
F6-F9 and G still open. No production installation, commit or push.

## Final F5 follow-up (v94)

See GCC-PDP6-ARITHMETIC-DOMAIN-20261204-V94.MD for final normalized-input
handling, corrected portable controls, current footprints and qualification.
The historical measurements above describe their respective candidates.
