# PDP-6 raw 72-bit generic and checked runtime v38

GCC 85e36f9c; testkit c9d00c76. Continues the separate raw-72
runtime after v37. This is a bounded runtime validation and size
improvement, not production ABI integration.

## Implementation

The existing generic raw-72 libgcc2 arithmetic was first built
with the v37 compiler and validated against independent physical
word oracles. All 13 tested entry points returned correct results;
no new correctness failure was isolated in those implementations.
The existing precision-specific checked bounds also correctly
trapped the tested overflowing direct calls.

The raw negation, multiplication and three shift helpers now use
the target arithmetic expansions already validated in v23/v35.
Unsigned casts make modular negation, multiplication and left shift
well defined. Arithmetic right shift uses the signed expansion.
The compiled helpers contain no recursive calls. The old generic
split-word multiply used 16 stack words and multiple partial
products; the target expansion is much smaller. The shift helpers
need no stack storage.

For raw checked addition and subtraction, compute the result in
unsigned arithmetic modulo 2^72, convert back to the signed target
type and compare signs. Addition overflows exactly when both input
signs agree and the result sign differs; subtraction overflows
exactly when the input signs differ and the result sign differs
from the minuend. The overflow check cannot itself invoke signed
overflow. The native 71-bit checked bound implementation is left
unchanged. The existing checked multiplication, negation, absolute
value, comparison and first-set helpers are retained.

| Member | Old text words | New text words |
| --- | ---: | ---: |
| __addvdi3 | 88 | 53 |
| __subvdi3 | 83 | 47 |
| __muldi3 | 92 | 51 |
| __ashldi3 | 30 | 2 |
| __lshrdi3 | 30 | 3 |
| __ashrdi3 | 32 | 9 |
| __negdi2 | 9 | 5 |
| Total | 364 | 170 |

194 text words saved across the seven members (53.3 percent).
Actual linked savings depend on extraction. All seven affected
native 71-bit members were rebuilt from both old and new sources
with the same v37 compiler and flags: assembly and DOBJ files are
byte-for-byte identical. The previous native archive was not changed.

## Validation

The new tools/test-gcc-raw72-runtime-v38.py independently encodes
36+36-bit results and checks AC10..16 and SP after each direct
call. Cases include full-width sign boundaries, minimum low limbs,
deterministic random pairs, every first-set bit and shift counts
on both sides of the 36-bit seam. Checked calls with a representable
result use the exact host result; overflow guests check entry into
evaluation and fail if the checked call returns normally. Each
link checks archive providers, CRT entry 01000, exact map and
relocated image, and no libc extraction. The only HALT sites in
the overflow guests are the CRT and production abort.

| Validation | Baseline | Candidate |
| --- | ---: | ---: |
| Direct helper configurations (13 x 4 backends) | 52/52 | 52/52 |
| Direct calls (3455 per backend) | 13820 | 13820 |
| Direct overflow configurations (13 x 4 backends) | 52/52 | 52/52 |
| Compiled -ftrapv configurations | not run | 960/960 |

Direct backends: PDP-6 AAP and SIMH, KA10 SIMH, KI10 SIMH.
The compiled matrix uses the 48 existing v20 expression cases
adapted to 72 bits, in base/PDP-6 AAP, native PDP-6 AAP,
native PDP-6 SIMH, KA10 SIMH and KI10 SIMH at O0/O1/O2/Os.
580 expected overflow terminations and 380 normal results pass.
All five checked helpers are selected from the real archive in
that matrix. The older v20 generator now also supports 72 bits;
the v36 link verifier accepts a version-specific report basename
without changing its old default. Script ownership: 714 scripts,
zero issues. Tests remain manual until ABI-specific installation.

## Paired Type 166 execution metrics

The baseline and candidate direct-call assembly inputs are byte
identical. The AAP timing model hash is identical. These are
whole test-program ticks, including fixed oracle overhead, not
isolated instruction prices or actual hardware elapsed times.

| Helper | Baseline ticks | Candidate ticks | Reduction |
| --- | ---: | ---: | ---: |
| __addvdi3 | 145668033 | 130447563 | 10.45% |
| __subvdi3 | 146985506 | 104314515 | 29.03% |
| __muldi3 | 342475873 | 159958445 | 53.29% |
| __ashldi3 | 109600053 | 64150177 | 41.47% |
| __lshrdi3 | 109410069 | 66005251 | 39.67% |
| __ashrdi3 | 111745219 | 78211856 | 30.01% |
| __negdi2 | 7301830 | 6389492 | 12.49% |

The unchanged members' direct-call timing metrics are identical.
These measurements do not yet define the compiler's runtime call
costs or complete raw-72 price coverage.

## Evidence and remaining work

HOME/tmp/gcc-pdp6-raw72-runtime-v38.LCnCeQLN: member sources,
objects, private prefixes, build script, logs and native identity
comparison. Baseline direct test:
HOME/tmp/gcc-raw72-runtime-v38.9f4wrla9.
Baseline overflow: HOME/tmp/gcc-raw72-runtime-v38.ethj0vy6.
Candidate direct, overflow and compiler matrix:
HOME/tmp/gcc-raw72-runtime-v38.6z44ncph.

Baseline private archive SHA256:
8e1c3d0dc6bb48330083441baa7bce7f8bc9fbc75b50c309bc8b19e03eed4241
Candidate private archive SHA256:
720ebe3b8fc22663807b407b4a8417521f2726c6eb1445d06eed8ab07ae5bbf4
Unchanged v37 cc1 SHA256:
089c81f5348f877a2a794aa3d7b80ec0948d3679afd03fdbbd28448ad7e1b3c9
Unchanged native private libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c

The raw archive contains 20 members: the six v37 members, 13
generic/checked DI members and production abort. It is not a full
raw-72 production archive; it omits other ABI-independent and
ABI-dependent bare-runtime members. Next establish the complete
raw archive build, including the compatible libc conversion
entries, and explicit compiler/runner ABI selection. Final cost
consumers, native subtraction/division integration, clean builds
and comprehensive regression/deployment checks remain open.
No fresh native 928-cell matrix run, installed-tool replacement,
DAIMOS source change or push. Deployment remains NOT READY.
