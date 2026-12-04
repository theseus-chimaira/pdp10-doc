# PDP-6 raw 72-bit floating conversion runtime v37

GCC 793ef684; testkit 4883c0ca. Continues the separate raw-72
runtime after the v36 division member. The native archive is unchanged.

## Runtime implementation

Four separately extractable assembly members implement signed and
unsigned integer-to-SF, integer-to-DF, SF-to-integer and DF-to-integer.
Only the integer representation changes: raw pairs have two 36-bit
limbs; SF still uses a 27-bit fraction and D-format a 62-bit fraction
with the native floating low-word sign copy. All code uses base ISA.

The integer-to-floating members adapt the existing native conversion
algorithms: take the unsigned magnitude modulo 2^72, normalize with
LSHC until the high sign-position bit is set, and retain all source
bits for nearest-even rounding. The initial bit count is 72 rather
than 71. SF keeps the top 27 bits, with guard and sticky information
from both words; DF retains 62 bits and tests the ten discarded bits.
Rounding carry can increment the exponent. The final negative
floating result is encoded using the original SF or DF convention.
No native integer sign-copy normalization or intermediate rounded
floating conversion is used.

The reverse conversions decode the canonical floating magnitude,
align its fraction into a raw pair and shift by the exponent-derived
count. Values with magnitude below one truncate to zero. Signed
results use raw radix-2^36 negation; unsigned negative inputs return
zero as a deterministic outside-domain policy. No general overflow
behavior for out-of-range C casts or noncanonical floating inputs
is certified. No floating arithmetic is needed by these helpers.

| Member | Exported entry points | Text words |
| --- | --- | ---: |
| pdp10-raw72-floatsf-v37.s | __floatdisf, __floatundisf | 53 |
| pdp10-raw72-floatdf-v37.s | __floatdidf, __floatundidf | 74 |
| pdp10-raw72-fixsf-v37.s | __fixsfdi, __fixunssfdi | 28 |
| pdp10-raw72-fixdf-v37.s | __fixdfdi, __fixunsdfdi | 38 |
| Total | Eight entries | 193 |

All four have zero initialized data and BSS, no program entry,
and no dependencies on other conversion helpers. Splitting by
format and direction avoids extracting unrelated code. The forward
conversions preserve AC3..6 using four stack words. Reverse
conversions need only call-clobbered scratch. No timing optimization
or raw-72 conversion pricing is claimed here.

## Compiler integration

The local raw-72 unsigned DI-to-SF/DF expanders directly call the
corresponding unsigned helper rather than the generic sign test,
shift/sticky adjustment, signed conversion and floating rescale.
The GCC 3.2 optab generator requires the names floatunsdisf2 and
floatunsdidf2. An initial build used floatundi names and did not
register them; the final build uses the correct convention, and
the generated insn-opinit.c contains both optab assignments.
The expanders are disabled under TARGET_71BIT and TARGET_EXTENDED;
the DF expander also excludes G-format. Native lowering is unchanged.

## Validation

tools/test-gcc-raw72-float-v37.py reuses the established exact
floating integer-rounding oracle and independent raw-pair word
encoding. Floating-input cases use exact host Fraction arithmetic
with canonical words, not round trips through the new helper.
The forward input set includes all relevant precision transitions,
half-ULP ties and both neighboring values, sign boundaries, random
full-width integers, and negative counterparts. The reverse set
includes exponents -4..72, four normalized fractions per exponent,
both signs where defined, and zero. Out-of-range C casts are excluded.

| Direct helper | Calls per backend |
| --- | ---: |
| Each of four integer-to-floating entries | 1648 |
| Each of two signed floating-to-integer entries | 610 |
| Each of two unsigned floating-to-integer entries | 309 |
| Total | 8430 |

All 272 batches pass (68 per backend), totaling 33720 direct calls:
PDP-6 AAP, PDP-6 SIMH, KA10 SIMH and KI10 SIMH. Each call checks
the exact result words, callee-saved AC10..16 and SP. The compiled
fixture checks 96 cases per conversion, 768 per configuration.
All 20 configurations pass (base/PDP-6 AAP, PDP-6 AAP, PDP-6 SIMH,
KA10 SIMH, KI10 SIMH; O0/O1/O2/Os). Total 15360 compiled checks.
The generated assembly must reference all eight helpers, and
each run verifies archive extraction, archive path, exact link
map and relocated image, and CRT entry. No libc member is extracted.

The native 71-bit AAP regression sweep also passes 928/928 cells.
Against v35 every paired assembly and measured metric is identical:
1068707 resident words, 537635 object words, 32660098081 ticks,
4570348 intervals, 150 observed opcodes, zero unpriced intervals.

## Evidence and remaining work

HOME/tmp/gcc-pdp6-raw72-float-v37.FfaHOSXV: private objects,
archive, compiler builds, and regression logs. Direct oracle:
HOME/tmp/gcc-raw72-float-v37.yrrb8p2b. Compiled oracle:
HOME/tmp/gcc-raw72-float-v37.yjn_uy0f.
Final private cc1 SHA256:
089c81f5348f877a2a794aa3d7b80ec0948d3679afd03fdbbd28448ad7e1b3c9
Private six-member raw-72 archive SHA256:
362f314f5e32a9924d65b05fa343a2cdfaa575e9ca01f488cd9122660c80c2e8
Unchanged native libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c

Registered manual test gcc-raw72-float-v37; script ownership 713
scripts, zero issues. The private raw archive contains the four
conversion members, v36 division and ABI-independent __main only.
It is not the final production archive. Next validate raw checked
arithmetic and remaining ABI-dependent generic helpers, then
integrate the build, archive selection, compiler/runner ABI
propagation, compatible libc selection and final runtime costs.
Native pending subtraction/division changes remain untouched.
No installed-tool or DAIMOS source changes, no clean rebuild or
push. Deployment remains NOT READY.
