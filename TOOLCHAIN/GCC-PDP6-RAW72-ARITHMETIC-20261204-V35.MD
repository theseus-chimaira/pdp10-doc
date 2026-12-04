# PDP-6 raw 72-bit inline integer arithmetic v35

GCC 60c99b95; testkit 551b011c. Continues the ABI validation
deferred in v34. The native 71-bit ABI is not changed.

## Correctness repairs

The original raw-72 subdi3 expander emitted a MINUS:DI with no
enabled matching instruction; the compiler failed in extract_insn.
The new subdi3_raw72 insn uses a radix-2^36 pair and ADD carry,
whose polarity is consistent across the tested processors. With
low limbs a and b, complement a, add b modulo 2^36, and complement
the result to obtain a-b. CRY0 of the addition is precisely b>a.
Subtract that borrow and the high subtrahend from the high limb.
The earlyclobber destination protects unread input words and their
addresses. Non-offsettable memory and constants are materialized
before the instruction; offsettable memory remains supported.
The untied raw negation alternative is also earlyclobber, protecting
the low source after the high destination is written. No separate
negation failure was isolated before that constraint correction.

The existing raw multiplication emitted JRST .+9, invalid in the
octal assembler syntax. Correcting it to .+11 allowed execution,
which then failed on the minimum-value low-limb case. A direct MUL
probe on the AAP Type 166 model showed AC=0400000000000, E=1
returning high=1, low=0; reversing operands returns high=-1,
low=0400000000000. PDP-6 SIMH returns the latter for both orders.
This establishes an emulator/model discrepancy, not an independent
physical hardware measurement. The compiler must produce correct
results under both tested models.

The replacement raw multiplication uses the direct unsigned product
b*2^35 when the primary low AC operand is the minimum signed word:
high=b>>1 and low=(b&1)<<35. Otherwise use the existing signed MUL
conversion to radix 2^36 and unsigned high-word corrections. For
the cross products, swap a minimum AC multiplicand into the E
position. When both cross operands are minimum the low 36 product
bits are zero, including after normalizing the observed overflow
result. The new sequence uses the same two-word scratch class, no
additional static storage, and has 40 instruction words instead of
the old invalid 29-word template. Correctness takes precedence over
that size increase. The native normalized multiply is unchanged.

## Inline arithmetic validation

tools/test-gcc-arith72-v35.py generates 425 operand pairs: all 169
combinations of 13 boundary patterns, 128 deterministic random
pairs, and 128 additional randomized minimum-limb witnesses. It
compares physical result words against independent host integers
for addition, subtraction, multiplication, negation, signed and
unsigned less-than, subtraction from volatile memory and negation
of a volatile memory value. Each execution checks 3400 results.
The test rejects generated references to the tested wide runtime
helpers. It uses the existing raw shift test's cross-CPU matrix.

All 20 configurations pass: base/PDP-6 AAP, native PDP-6 AAP,
native PDP-6 SIMH, KA10 SIMH and KI10 SIMH, each at O0/O1/O2/Os.
The registered generator reproduces the tested fixture byte-for-byte;
its independent rerun passes all 20 cells. This is bounded inline
integer arithmetic coverage, not raw-72 runtime certification.

All 928 native 71-bit semantic cells also pass; compared to v34,
all assembly and metrics are identical (resident words 1068707,
object words 537635, ticks 32660098081, intervals 4570348).
150 observed opcodes, zero unpriced intervals. Script ownership
711 scripts, zero issues.

## Raw-72 runtime blocker

The bare-target t-none sets -mlong-long-71bit in the libgcc build
flags. The driver reports only the default multilib and returns the
same archive path for -mlong-long-72bit. The p10run linker lookup
also invokes -print-libgcc-file-name without a wide-ABI option.
Raw division, modulo and floating/integer conversion probes compile
but emit __udivdi3, __umoddi3, __divdi3, __moddi3, __floatdisf,
__floatdidf, __cmpdi2, __fixdfdi and __fixunssfdi calls. These
cannot be certified using the current native 71-bit archive.
The wide division and conversion assembly members in libgcc1.s
implement native pairs. A second ABI needs compatible runtime
implementations, archive selection, and linker/runner propagation;
merely rebuilding the existing generic C helpers with a different
flag does not repair the native assembly helpers. Freestanding libc
ABI-dependent conversion entries also require review. Keep default
71-bit installations unchanged while developing the separate ABI.
No raw-72 division, FP conversion or checked-runtime pass is claimed.

## Evidence and gate

HOME/tmp/gcc-pdp6-raw72-v35.guPDXYvT: original probes, isolated MUL
observations, successive private builds, cross-CPU results and
native comparison. Registered raw test:
HOME/tmp/gcc-arith72-v35.rvhozyvy.
Final private cc1 SHA256:
f99212699ce9ec86bf9aad8c4189cf7f60a63df3db34817c5384f04b69868912
Unchanged native libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c

Next establish the separate raw-72 runtime ABI and validate it with
independent physical-word oracles. Outstanding native arithmetic
worktree changes remain outside this commit. No clean compiler
or runtime rebuild, installed-tool replacement, push or DAIMOS
source change. Deployment remains NOT READY.
