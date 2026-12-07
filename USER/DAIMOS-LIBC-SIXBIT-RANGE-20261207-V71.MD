# DAIMOS raw SIXBIT range primitives (V71/V72)

Completed reusable libc integration and private DSH size study.

u_s6_slice(dst,src,first,count) copies an exact raw SIXBIT
substring to disjoint storage, zero-padding its last word.
Caller supplies valid bounded source and destination; zero count
touches neither pointer. Aligned whole words use BLT, unaligned
words use LSHC, and the partial tail reads the next source word
only if needed. No counted header. TEXT41/DATA0/BSS0.

u_s6_find(src,len,first,digit) searches the half-open character
interval with a primed six-bit byte pointer and ILDB; returns
absolute index or -1. Digit is 0..63, not ASCII. No read when
first>=len. TEXT22/DATA0/BSS0. Separate native archive members
and declarations in u.h; no C duplicate.

Historical precedent: TENEX STCPY. copies complete words then
uses ILDB/IDPB; FLECS CON primes byte pointers once for range
operations (see DAIMOS-LIBC-SIXBIT-JOIN-20261207-V66.MD).
GCC and KCC full SIMH and curated AAP expected-digit fixtures
PASS, including all ranges of a 64-character string, each
search digit, dirty source padding, long ranges, output guards,
empty input. Unused archive extraction test PASS.
Testkit tests/validation/daimos-libc-s6-range-20261207-v71.c/.sh.

DSH V71 uses these routines for substring and separator search.
It is 50 initial words larger than V70. V72 removes redundant
checks where caller-established bounds suffice, and uses the
slice primitive for variable-name extraction in dsh_env.c.

| DSH candidate | Minimal initial | Standard initial |
|---|---:|---:|
| V70 | 11480 | 13081 |
| V71 | 11530 | 13131 |
| V72 | 11487 | 13088 |

Both private profiles link and DXR checks pass. No V71/V72 guest
qualification or performance result; neither supersedes V70.
Keep the generic libc modules independently available to other
callers; do not claim a DSH size saving.

Evidence:
    HOME/tmp/libc-s6-range-v71.YocYQo
    HOME/tmp/libc-s6-range-tests-v71.72qfIk
    HOME/tmp/dsh-libc-range-link-v71.fSUQbC
    HOME/tmp/dsh-libc-range-standard-v71.9aqHoV
    HOME/tmp/dsh-libc-range-link-v72.faYEKP
    HOME/tmp/dsh-libc-range-standard-v72.limPwj

Testkit tests/experiments/daimos-dsh-libc-range-20261207-v71.py
and v72.py, associated versioned link and standard build scripts.
No production DSH change, install or commit.
