# DAIMOS native counted decimal formatter and DSH expansion (V80)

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

Testkit tests/validation/daimos-libc-uint-s6-20261207-v80.c/.sh;
tests/experiments/daimos-dsh-{decimal,decimal-link,decimal-speed,
expand-decimal,put-uint}-20261207-v80.py/.c/.sh/.s as applicable.
Evidence HOME/tmp/dsh-decimal-v80.TCxYYR, dsh-decimal-link-v80.0ocuvxxm,
dlink-strip-dsh-v76.pjud5bk2, libc-uint-s6-v80.9TZIv5,
dsh-expand-decimal-v80.Pz0ch2, dsh-decimal-speed-v80.XhjGPv,
edcore-dsh-live-v4-gcc-off.n6UMWO, edcore-dsh-live-v4-kcc-off.5jh6UC.

No production u_put_uint/DSH call-site changes, native KCC shell,
standard/full pressure tests, tool installation or commit. V54 remains
accepted production shell. V80 is the private experimental basis for V81.
