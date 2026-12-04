# PDP-6 software D-format minimization v43

GCC 698c42a2; testkit cc82ae65. Continues execution-price adapter v42.
The changes apply to both 71-bit and 72-bit integer multilibs, without
changing the 62-bit D-format floating representation or calling ABI.

## Implementation

Previously __negdf2 delegated to __subdf3(0,a), extracting the complete
add/sub member even for a negation-only program. The independent C
implementation decodes the two's-complement 71-bit magnitude (35 payload
bits in the continuation word), handles zero, normalizes the fraction,
wraps the eight-bit exponent and constructs the opposite sign. It also
preserves the former normalization of noncanonical inputs, rather than
assuming that every argument can be negated by a plain two-word DMOVN.
Canonical normalized values skip the normalization loop. The standalone
member has no imported helper and no stack allocation.

Addition/subtraction keeps the original eight guard bits and sticky-bit
round-to-nearest-even contract. The 62-bit unsigned magnitude is packed
into two full physical words using hi=(mh<<7)|(lo>>28), lo=lo<<8; the
inverse uses mh=(hi>>7)&DF_FRAC27 and ml=((hi<<28)|(lo>>8))&DF_LOW35.
This eliminates eight individual shifts on each decode and encode.
Exponent alignment now splits at 36 and 72, with the discarded suffix
reduced to a sticky bit by shifts and XOR. A word is never shifted by
36 in C. Normalization and rounding operate on scalar words instead of
pointer-based pair-shift helpers. The sum has at most 71 bits, so one
carry normalization step suffices before rounding. A common result
selection path calls the encoder once. Noncanonical zero, continuation
sign mismatches and modulo-exponent behavior are retained.

The first independent negation prototype was 46 words, while guard
packing alone reduced add/sub from 430 to 415 words. That combination
would increase the combined footprint. Direct exponent alignment
produced a 424-word add/sub member; the final scalar encoder and shared
result path reduce it to 302. The larger intermediate combined variants
were not selected. No ABI adapter or new static storage is introduced.

## Size and stack

| Text footprint | v42 | v43 | Saved |
| --- | ---: | ---: | ---: |
| ADD/SUB member | 430 | 302 | 128 |
| NEG member alone | 4 | 46 | -42 |
| NEG including required archive members | 434 | 46 | 388 |
| All three operations | 434 | 348 | 86 |

Both integer multilibs have identical section sizes. Data and BSS are
zero for both changed members. Exactly two of 56 native and two of 54
raw archive members change; all other decoded member contents and
symbol sets match. The final recalibrated cc1 reproduces the four
changed tagged objects byte-for-byte. The existing private v42 archives
were used to construct candidate archives, replacing only those two
members in their original order; a fresh complete installation remains
part of the deployment gate.

Observed AAP V3 stack high-water, 32-call matched batches including CRT
and caller, 512-word reserved stack, same values for both ABIs:

| Operation | v42 | v43 |
| --- | ---: | ---: |
| NEG | 37 | 2 |
| ADD | 37 | 17 |
| SUB | 37 | 17 |

These are observed peak occupancies, not exhaustive stack bounds or a
change to the CRT's reserved stack capacity.

## Exact results and measured timing

The new tools/test-gcc-softdf-v43.py independently models the previous
software representation with host arbitrary-precision integers. It
also cross-checks canonical cancellation results against the v21
rational oracle. The cases cover every leading mantissa bit, both
signs, exponent endpoints, inconsistent continuation signs, arbitrary
seeded noncanonical words, all 256 exponent differences in both operand
orders, and cancellation at each of 61 low mantissa bit positions.
1124 negation, 1193 addition and 1193 subtraction cases per configuration.
Both v42 and v43 pass 232/232 batches (3510 calls per ABI/backend,
28080 calls per build) on PDP-6 AAP, PDP-6 SIMH, KA10 SIMH and KI10 SIMH,
both ABIs. The actual archive provider, callee-saved ACs, SP, physical
result words and independent linked image replay are checked. Candidate
negation must not extract the ADD/SUB member. This is sampled execution
coverage, not exhaustive enumeration of all D-format bit patterns.

The unchanged v42 matched-control sampling domain passes 514/514 pairs
per build, with equal results and equal timings across integer ABIs.
The final --price-version 43 --check verifies the new generated header.
The revised compiler cases pass 24/24 (257 exact values per cell).
The v43 price header supersedes the v42 sampled DF maxima; the latter
remains historical evidence. Costs include the same nominal call/copy
conventions as v42, not physical hardware times or universal bounds.

| Operation | Sample count per ABI | Aggregate old ticks | Aggregate new ticks | Reduction |
| --- | ---: | ---: | ---: | ---: |
| ADD | 56 | 404831420 | 67119628 | 83.42% |
| SUB | 56 | 409311407 | 69267032 | 83.08% |
| NEG | 34 | 94667625 | 5166587 | 94.54% |
| MUL | 56 | 193270133 | 193270133 | 0% |
| DIV | 55 | 451218949 | 451218949 | 0% |

Every sampled ADD/SUB/NEG call is cheaper; all MUL/DIV samples are
identical. Final per-call sample maxima: ADD 1353264, SUB 3587015,
NEG 154148, MUL 3726543, DIV 9109156 ticks. There is no new price model
for the exceptional/noncanonical inputs outside the v42 price domain.

## Full native/base semantic gate (bounded v34 matrix)

The final recalibrated compiler and changed archives pass 928/928 AAP
semantic configurations. The source/oracle, libc, timing model and all
test assembly are unchanged from v42. The first runtime-only candidate
also passes and has identical size/tick totals to the final build.

| Metric | v42 | Final v43 | Saved |
| --- | ---: | ---: | ---: |
| Resident words | 1068707 | 1064259 | 4448 |
| Test object words | 537635 | 537635 | 0 |
| Logical ticks | 32660098081 | 32071639293 | 588458788 |
| Instruction intervals | 4570348 | 4493020 | 77328 |

40 cells improve in both resident words and ticks; zero regressions.
888 linked images are byte-identical. 150 observed opcodes, zero
unpriced intervals. The totals aggregate distinct test programs, not a
simultaneous system RAM requirement. Testkit ownership: 719 scripts,
zero issues. No physical hardware test.

## Evidence and gate

HOME/tmp/gcc-pdp6-softdf-v43.przvchzk (private prefixes, source variants,
member images, final cc1, all test logs, final-v43-aap-v1 and
comparison-final-v43.txt). Expanded encoding evidence:
HOME/tmp/gcc-softdf-v43.ksnk3cx7 (v42),
HOME/tmp/gcc-softdf-v43.vb69b7fc (v43).
Final price sampling HOME/tmp/gcc-pdp6-df-cost-v42.zn87d8by,
df-price-samples-v42.json SHA256:
5de5ad06ee3ae85d64dc38783260fe405c7fa70d38d04cf9eabf1b09dce19787.
Final cc1 SHA256:
6325fef0c5c43196f328212717d651759549261833761e21cbb30d3d29f850ef.
Native libgcc SHA256:
00c927d7121ffdd964116bedf062541c13843b46666abd14c993451b93b1a95d.
Raw libgcc SHA256:
ae477671babad38424111a9a3ef0f20a9a11f9591ce89a46bc51fcfcbfc03112.

Remaining PDP-6 integration: pending native arithmetic corrections,
remaining composite/exceptional RTL classification and instruction
reachability audit, comprehensive clean-build validation and coordinated
installation. No production installation or push; unrelated pending
changes preserved. Deployment NOT READY.
