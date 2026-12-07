# Native bounded SIXBIT integer parser (V74)

Reusable libc integration; private DSH size/performance candidate.
Applications remain C; equality of hot-path speed is sufficient,
while RAM remains the primary optimization criterion.

`u_s6_uint(src,len,first,radix,max)` parses raw SIXBIT digits in
[first,len), radix 2..10, with max <= 077777777. Returns a
nonnegative value or -1 on empty input, invalid digit or exceeded
limit. Caller supplies valid source, indices and radix. Leading
zeroes are legal. No source access if first >= len. The bound
ensures multiplication and addition cannot overflow a 36-bit word.
Native implementation uses a primed byte pointer and ILDB, following
TENEX/FLECS pointer technique documented in the V66/V73 reports.
27 TEXT, DATA/BSS0, no stack frame, separate archive member.

Private V74 replaces both V70 numeric loops with C wrappers,
retaining the octal three-digit limit and decimal legacy prefix
bound (077777*10+9), including optional job-reference offset.

| Measurement | V70 | V74 |
|---|---:|---:|
| Executor TEXT | 5275 | 5226 |
| Added libc TEXT | 0 | 27 |
| Initial minimal VM words | 11480 | 11455 |
| AAP numeric fixture instructions | 23014 | 16063 |

Net -25 initial words (includes three additional words from linked
layout/folding), deficit 1215 to 10240. BSS unchanged (004265 octal),
parser window 2004 unchanged. Full DOVL02 pair and DXR validation
PASS. Fresh actual libc archive relink produces byte-identical image
and bundle to the private archive experiment. Initial relink attempt
rebuilt two private V70 objects from production source, resulting in
undefined pf63_lex; restored exact V70 inputs and froze private
objects for the link. No compiler/assembler defect demonstrated.

Native GCC/KCC full SIMH and curated AAP tests PASS twice, covering
radices 2..10, twelve offsets, empty ranges, max boundaries, invalid
digits, long leading zeroes, legacy decimal bound. Matched AAP
numeric fixture executes 96 wrapper calls (32 each octal, decimal,
invalid decimal), with identical caller/setup/checks, -30.2 percent
whole-fixture instructions. Not a hardware timing measurement.
Replayed C transformation using the public header generates the
identical executor object. Testkit:
- tests/validation/daimos-libc-s6-uint-20261207-v74.c/.sh
- tests/experiments/daimos-dsh-libc-uint-20261207-v74.py
- tests/experiments/daimos-dsh-libc-uint-speed-20261207-v74.c/.sh

Potential further consumers: LOGIN, DLINK, LOGDRAIN and other
utilities; each must preserve its own limit and overflow semantics.
V71/V72 comparison: executor -13/-45, environment 0/-11, new
libc TEXT +63, net +50/+7. Optimize caller interfaces before
rejecting the native range algorithms. Static libraries only save
resident RAM if they reduce linked code or prevent unused extraction.

Evidence: HOME/tmp/dsh-libc-uint-v74.rewKVU,
libc-s6-uint-tests-v74.f4O964, dsh-libc-uint-speed-v74.CxDCaA.
No standard profile link, full DSH guest or pressure qualification
in this slice. V54 remains accepted; V74 is a private size candidate
on V70. No install or commit. No production DSH source changed.
