# DAIMOS LIBC SIXBIT

Historical DAIMOS libc implementation and qualification reports. Original measurements, source identities and experimental scope are retained. The historical DSH candidate sizes and archived source names are not current production claims.

## Bounded SIXBIT matching

Current libc interface (2026-12-31):

    int u_s6_match(const kword_t *src, unsigned int last,
        const kword_t *pattern, unsigned int first, unsigned int count);

Return 1 if the `count` raw SIXBIT digits beginning at `pattern[first]`
match at any source position from zero through `last` inclusive; return
0 otherwise. Positions and counts are character indices, not word
offsets. The caller admits `last+count` and `first+count` within the
respective payloads, with each extent at most 0777777 characters.
Zero count always matches and reads neither payload. The comparison
does not depend on zero-padding, allocate memory or modify inputs.
For prefix matching pass `last=0`.

The 24-word `userland/libc/s6_match.s` native leaf uses only volatile
accumulators. The first four arguments are in AC1..4 and `count` is
at -1(SP). It is separately archived; an unrelated GCC PDP-6 image
is byte-identical with and without the archive. GCC PDP-6 native
range tests cover unaligned starts, overlapping candidates, partial
matches and dirty tails on SIMH and AAP. The history-enabled DSH
wrapper retains its own bounds and null-pattern policy. See
DSH-IMPLEMENTATION-RESULTS.MD for linked DSH measurements and scope.

<a id="join"></a>

## DAIMOS libc SIXBIT join and DSH integration (V66)

The generic SIXBIT join is now in the DAIMOS hosted libc source
tree. DSH V66 is a private linked candidate based on V64; V54
remains the accepted production shell. User direction: keep DSH
in C where possible; use native assembly for reusable architecture
primitives rather than moving DSH-specific policy to assembly.

### Interface

    unsigned int u_s6_join(kword_t *dst, const kword_t *left,
        unsigned int left_len, unsigned int separator,
        const kword_t *right, unsigned int right_len);

Declared in userland/libc/u.h. Inputs are raw packed SIXBIT
payloads, not counted records. Lengths are characters, separator
is a SIXBIT digit 0..63, not ASCII. Canonical zero padding is
required in each partial input word. Empty input pointers may
be null. The caller provides a disjoint destination with
ceil((left_len+1+right_len)/6) words, total length <= 0777777
characters. Return the number of payload words written, with
zero-padded tail. No count header is written. This low-level
primitive does not validate caller lengths or capacity.

Native userland/libc/s6_join-v1.s copies whole left words,
inserts the separator into a pending word, and shifts right
words through the remaining bits. Partial right tail is written
only when necessary. Four preserved ACs are saved. Native
canonical ABI: first four arguments AC1..4; right pointer at
-1(SP), right length at -2(SP). Both GCC and KCC use this ABI.
Following user direction in V67, there is no portable duplicate
implementation. The native libc Makefile builds the assembly
member; the testkit derives expected digits directly from the
fixture inputs.
The object has TEXT59, DATA0, BSS0. A separate archive member
allows unused callers to avoid any RAM cost.

### DSH use

The V66 C wrapper retains metadata decoding, length checks,
192-word RUN limit, count-only operation, and record length
header. It calls u_s6_join only after validating output extent.
No assembly access to DSH variable descriptors or RUN ABI.
The ordinary counted/path append routines also remain C.
The private minimal and standard links extract u_s6_join from
the freshly built actual libc.a, not from a DSH assembly object.
Production V54 dsh_exec.c is deliberately unchanged, to retain
the accepted baseline and experimental reproduction source.

Matched GCC v260, DAS and fresh V54 controls (byte-identical).

| Measure | V64 | V65 env-only | V65 combined | V66 |
|---|---:|---:|---:|---:|
| Minimal initial words | 11706 | 11581 | 11534 | 11635 |
| Standard-111 initial words | 13307 | 13182 | 13135 | 13236 |
| Executor TEXT | 5560 | - | 5284 | 5430 |

V66 saves 130 executor words and includes the new 59-word libc
member: net 71 initial words in both profiles relative to V64.
V66 is 54 words larger than V65 env-only, 101 larger than the
fully native V65 combined build. This is the explicit C-oriented
tradeoff, not a new improvement over V65. Relative to accepted
V54 minimal12025, the candidate saves390; deficit1395 to10240.
Minimal image020256 BSS004265, standard image027264 BSS000360;
origin+stack02020 octal. Both overlay manifests verify. Initial
rounded minimal extent12288 unchanged.

### Qualification

The original V66 native differential passed using a C reference.
V67 removes that reference from libc and replaces it with direct
expected-digit checks in the testkit. GCC and KCC each pass 4624
full SIMH cases and 595 curated AAP cases. All 4225 length pairs
0..64, all 64 separator digits across six alignments, longer
130..144-character left and 144-character right inputs, empty
null sources, zero padding and whole-buffer guards are covered.
The AAP subset covers lengths0..13 plus the same separator
and longer-input cases. An unrelated two-word program linked
with the actual libc archive has a byte-identical image and no
u_s6_join symbol compared with linking without the archive.
The V67 archive is byte-identical to the V66 archive:
31c90277da16540c6b559f78c93dbc4986f87f2991c95ff0009c26a3cb66c5e4.
No changed executable code requires another DSH guest matrix.

Native V66 RUN differential against actual V64 C builders:
4225 name/value pairs times three modes (count-only, exact end,
overflow), corrupt metadata, seven complete RUN block cases
at every applicable capacity. Whole buffers, return values
and used counts match on SIMH. No additional compiler defect
established.

| Guest suite (GCC-built shell) | Probes |
|---|---:|
| Minimal KCC kernel | 120/120 |
| Minimal GCC kernel | 120/120 |
| Standard-111 GCC kernel | 139/139 |
| Total | 379/379 |

All three private D6FS disks CLEAN and orderly HALT. PS reports
minimal13312, standard14336 words. These are momentary values,
not measured process high-water. No new full-pressure/DTFS/TSFS,
instrumented wide/nested, actual-terminal FG, separate malformed
worker or native KCC shell tests in this slice. Existing root
fail-stop, READ regular file defect and worker compatibility
gates remain open. No installation, kernel/production shell
change or commit. V66 supersedes V65 as the C-oriented
experimental development basis; V54 remains accepted.

### Evidence

    HOME/tmp/libc-s6-join-v66.rZrXve
    HOME/tmp/libc-s6-join-tests-v66.oa20D4
    HOME/tmp/dsh-run-native-v66.7yGIYu
    HOME/tmp/dsh-libc-join-link-v66.PBJLXU
    HOME/tmp/dsh-libc-join-standard-v66.SXTaQk

    edcore-dsh-live-v4-kcc-off.XePHEz
    edcore-dsh-live-v4-gcc-off.UkWRrV
    edcore-dsh-live-v4-gcc-on.cto4OF

    minimal DXR d3191b4133a14b080eaf27cf4eb1724fd58fd73dc04b87f926752ec2ad885f0e
    DSHOVL02    c031e11d0be2e8053ecbabc010cf0fb58595743adea4a787f4d65871769b1976
    standard    d17a511673ebd6d5d87428889ac4f5a6b270668ffe453136bdbd7303a4de1273

Testkit tests/validation/daimos-libc-s6-join.c
and .sh (supersede the V66 reference-dependent fixture); tests/experiments/daimos-dsh-libc-join-20261207-v66.py,
daimos-dsh-libc-join-link-20261207-v66.sh,
daimos-dsh-libc-join-standard-20261207-v66.sh,
daimos-dsh-run-native-20261207-v66.c and .sh.
V67 cleanup/test evidence:
    HOME/tmp/libc-s6-history-v67.hyJDu5
    HOME/tmp/libc-s6-join-tests-v67.ESB9nY

### Historical comparison (V67)

Local historical source checkouts in
HOME/git/pdp10-assembler-reference-20261206-v1:

- ITS f036013, src/alan/balanc.179:1431-1441: SIXSUF
  appends a left-justified SIXBIT suffix within one word.
  It saves T, shifts T left and TT right by six bits until
  T becomes zero, restores T, ORs in TT and returns.
  Used at line397 to generate backup names. The suffix is
  truncated and trailing zero digits do not contribute to
  the inferred prefix length; not suitable for explicit
  length multiword data as-is.
- TENEX 07760e1, cusps/brtp.mac:1626-1694: BASIC CCT.
  concatenates two strings, checks matching byte widths,
  handles null strings, and allocates an appropriately sized
  string via SALOC. or BSLOC. STCPY. at 1226-1243 copies
  complete words and then remaining bytes. CCT. appends the
  second string using ILDB/IDPB. BSLOC. at1387 supports a
  caller-provided byte size, including six bits.
- TENEX deccusps/10s.mac:279-354: FLECS CATSTR/CATSUB
  share CON for copying a counted 7-bit substring to a
  destination byte pointer. This is a runtime library,
  not a SIXBIT monitor primitive.
- ITS doc/sysdoc/_calls.127:3786 onward: SOPEN may accept a
  vector of ASCIZ string pointers, logically concatenated for
  filename parsing. This avoids needing a materialized
  concatenation for that particular consumer, but is not
  the packed output operation required by RUN.

Targeted text search found no exact length-aware multiword
SIXBIT join with a separator in the examined ITS, ITS-138,
TENEX and WAITS trees. TOPS-10/TOPS-20AN local checkouts do
not contain unpacked assembly source files; no claim about
their entire historical tape contents is made. The found
routines demonstrate established packed word/byte-copy
techniques, not a drop-in replacement. No algorithm or ABI
change to u_s6_join was made in V67.

Active work: DAIMOS TODO_USERSPACE.MD.


<a id="range"></a>

## DAIMOS raw SIXBIT range primitives (V71/V72)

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
operations (see DAIMOS-LIBC-SIXBIT.MD#join).
GCC and KCC full SIMH and curated AAP expected-digit fixtures
PASS, including all ranges of a 64-character string, each
search digit, dirty source padding, long ranges, output guards,
empty input. Unused archive extraction test PASS.
Testkit tests/validation/daimos-libc-s6-range.c/.sh.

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


<a id="parse-unsigned"></a>

## Native bounded SIXBIT integer parser (V74)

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
- tests/validation/daimos-libc-s6-uint.c/.sh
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


<a id="format-unsigned"></a>

## DAIMOS native counted decimal formatter and DSH expansion (V80)

Completed native libc primitive; private V79-derived shell experiment.
The reusable `u_uint_s6(dst,value)` takes a full unsigned 36-bit word
and writes a three-word counted SIXBIT decimal record, including
zero. All three words are initialized and the payload is zero-padded.
No stack or static data. Divide a positive doubleword (explicitly
extract the input's high bit), shift the AC5/6 pair right and insert
the remainder digit at the high end. Maximum output length 11.
Native 18 TEXT, zero DATA/BSS. Independent archive member and public
u.h declaration; existing u_put_uint and production DSH source unchanged.

Private V80 uses it from dsh_append_uint and an experimental native
u_put_uint (24 TEXT), with the latter retaining u_putc, fd, order and
first-error propagation. The expansion uses the existing record append
so overflow still retains exactly the old fitting prefix. Character
positions are signed only where bounded by the record RH or 64 output
characters; public count/status/PID contracts unchanged. No second
variable representation or new syntax. Private emitted u_put_uint body
replacement is not a production source integration strategy.

| Measure | V79 | V80 |
|---|---:|---:|
| Expansion TEXT | 368 | 285 |
| Expansion frame | 15 | 13 |
| Decimal append frame | 8 | 5 |
| libc/u TEXT | 339 | 289 |
| Formatter archive member TEXT | 0 | 18 |
| Initial VM words | 11237 | 11122 |

Formatter-only expansion object 314 TEXT; bounded indices 285.
Exact V79 environment object reproduced. Fresh archive, fold, both
DOVL02 manifest builds verify; strip-on/off DXR/map/bundle identical.
Image 017650 -> 017465 octal; BSS 004055 unchanged. No change to parser
window, resource limits or stack reserve. Initial deficit 882 to 10240.

Native GCC and KCC SIMH/AAP: 365 independent numeric cases each,
including 0, all powers of 2 and adjacent values, decimal powers,
256 pseudorandom words and both sides of the sign bit. The additional
35 output cases check every injected failure position and success
for five numbers. Output buffer guards and final zero padding checked.
142396 host expansion comparisons of actual V79/V80 routines using
portable reference formatter, including quoted output, count-only
value path, all remaining output capacities, failure prefixes, both
argument views and host unsigned range. Native matched 96 pairs of
output/expansion operations include 36-bit boundary values and partial
overflow: AAP whole fixture 563193 -> 505404 instructions (-10.26%).
No whole-shell elapsed time claim. GCC-shell full minimal guest
regressions on GCC/KCC kernels 120/120 each, both media CLEAN;
PS logical VM 12288 in both, not high-water proof.

Testkit tests/validation/daimos-libc-uint-s6.c/.sh;
tests/experiments/daimos-dsh-{decimal,decimal-link,decimal-speed,
expand-decimal,put-uint}-20261207-v80.py/.c/.sh/.s as applicable.
Evidence HOME/tmp/dsh-decimal-v80.TCxYYR, dsh-decimal-link-v80.0ocuvxxm,
dlink-strip-dsh-v76.pjud5bk2, libc-uint-s6-v80.9TZIv5,
dsh-expand-decimal-v80.Pz0ch2, dsh-decimal-speed-v80.XhjGPv,
edcore-dsh-live-v4-gcc-off.n6UMWO, edcore-dsh-live-v4-kcc-off.5jh6UC.

No production u_put_uint/DSH call-site changes, native KCC shell,
standard/full pressure tests, tool installation or commit. V54 remains
accepted production shell. V80 is the private experimental basis for V81.


## Canonical SIXBIT regression names (2026-12-14)

The join, range, unsigned parse and unsigned decimal format runners
pass all 16 GCC/KCC and PDP-6 SIMH/AAP configurations after renaming.
Original C fixtures byte-identical. Both unused-archive controls
produce identical linked images. No production changes.
