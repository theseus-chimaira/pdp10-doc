# PDP-6 raw 72-bit division runtime v36

GCC 2410bb5c; testkit 5418907d. Continues the raw-72 ABI work
after the v35 inline arithmetic corrections. Native 71-bit runtime
and compiler templates are unchanged.

## Runtime member

gcc/config/pdp10/pdp10-raw72-div-v36.s implements __udivdi3,
__umoddi3, __divdi3 and __moddi3 as a shared member for the raw
72-bit ABI. Each input and result is a pair of full 36-bit words.
AC1:2 holds the numerator and eventual quotient, AC3:4 the divisor
and eventual remainder. AC5:6 holds the partial remainder, AC7
the iteration count, AC10:11 comparison scratch and AC12 the
wrapper mode and result sign. The callee-saved AC10..12 are saved;
the other callee-saved accumulators are not modified.

Unsigned restoring division uses 72 iterations, shifting the next
numerator bit into the remainder and the quotient bit into the
vacated low position. The partial remainder before a trial
subtraction is bounded by the current numerator prefix, which
fits in 72 bits. No extra overflow limb or static storage is
needed. Both limbs are compared as unsigned words using sign-bit
biasing. On subtraction, complement the low minuend, ADD the low
subtrahend and complement the result. CRY0 gives borrow with the
same polarity on Type 166 and later PDP-10 CPUs; the high word
subtracts the borrow and the divisor high word.

Signed wrappers take unsigned magnitudes modulo 2^72, so the
minimum signed numerator and denominator remain representable.
The quotient sign is the XOR of operand signs; remainder sign
follows the numerator. The direct-call zero-divisor behavior is
zero, matching the native runtime's policy. This is not a C
language guarantee. Signed MIN/-1 and C zero division are
undefined and are excluded from compiler-expression tests.
Division by magnitude one bypasses the restoring loop.

The assembled member occupies 83 text words, no initialized data,
no BSS, and has no program entry declaration. This is a bounded
RAM-first implementation; the fixed-iteration general division
loop has not been optimized for particular divisor distributions.

## Independent result and link validation

tools/test-gcc-raw72-div-v36.py checks raw result words against
host integer arithmetic. The direct assembly callers check AC10
through AC16 and the stack pointer after each call, using the
existing v30 ABI oracle assembly generator. There are 417 cases
for each unsigned helper and 416 for each signed helper, including
boundary pairs, randomized wide and narrow divisors, all sign
combinations and direct zero-denominator calls. The signed
MIN/-1 pair is excluded. Four backends pass all four helpers:
PDP-6 AAP, PDP-6 SIMH, KA10 SIMH and KI10 SIMH. Total: 16/16
configurations, 1666 calls per backend, 6664 calls overall.

The compiler-expression test generates 96 defined operand pairs
and checks all four division/remainder results for each. The
compiler must emit references to all four helpers. Base/PDP-6 AAP,
native PDP-6 AAP, PDP-6 SIMH, KA10 SIMH and KI10 SIMH each pass
at O0/O1/O2/Os. Total: 20/20 configurations, 384 checks per
configuration, 7680 checks overall.

Both test modes use real archive extraction rather than explicitly
linking the helper object. They check the reported archive path,
the extracted member, independent symbol-map and relocated-image
replay, and startup entry 01000. The compiler tests also verify
that no libc member is extracted. Only the CRT and test are
explicit inputs. The isolated test archive contains the raw-72
division member and the ABI-independent one-word __main no-op.
It deliberately omits all unvalidated wide runtime members.

## Evidence and integration limits

HOME/tmp/gcc-pdp6-raw72-div-v36.SzRVwFBI: source object, archive,
private driver prefix and logs. Direct oracle evidence:
HOME/tmp/gcc-raw72-div-v36.1sl9gksq.
Compiler-expression evidence:
HOME/tmp/gcc-raw72-div-v36.uyv4n6vs.
Private two-member archive SHA256:
760ff242e5e24298fe31251ad12296b9fd79b565c67a859fe012aa6720be9596
Unchanged native libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c

The private prefix uses the existing v35 compiler with an explicit
private -B search directory. This is a test setup, not the production
ABI selector. The new source is not included in the default native
archive build. The registered test is manual until a complete raw-72
archive and ABI-dependent selection are available. Script ownership:
712 scripts, zero issues.

Next implement and validate raw-72 integer/FP conversion and
checked-arithmetic members, then integrate the separate archive
build and compiler/runner ABI selection. No raw-72 full runtime,
performance pricing, new native matrix sweep or clean rebuild is
claimed. The native pending arithmetic changes remain untouched.
No installed-tool or DAIMOS source changes; no push.
Deployment remains NOT READY.
