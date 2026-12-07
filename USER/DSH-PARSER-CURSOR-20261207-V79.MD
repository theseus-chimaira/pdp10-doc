# DSH remaining-token parser cursor (V79)

Private V78-derived minimal-profile experiment. Keep token count unsigned
at the public boundary and replace the internal monotonically increasing
position with a remaining-token count. Every pf_next consumes a present
record and decrements the count. EOF becomes a zero test; error token
position is the original token count minus remaining. No grammar,
record format, public limit, diagnostic semantics or kernel ABI change.
Use signed extent/node counters only after capacity <=528 and nodes <=16
have been established; reserved headers and emitted words fit capacity.

| Measure | V78 | V79 |
|---|---:|---:|
| Combined parser TEXT | 2001 | 1865 |
| Pinned parser window | 2004 | 1868 |
| Initial VM words | 11373 | 11237 |
| PS logical VM during live tests | 13312 | 12288 |

Remaining-counter-only trial: 1876 TEXT. Combined selected variant
1865. Byte-identical parser and dispatch controls from retained V63
sources. Fresh dispatch with smaller window; both DOVL02 manifest
builds verify; strip-on/off DXR/map/bundle identical. Stored image
017650 unchanged; BSS 004265 -> 004055 octal. Preserve three spare
words in pinned parser window. Initial deficit 997 to 10240; page-
rounded initial extent remains 12288. Live PS observation is not a
high-water proof, despite the 1024-word reduction on that observation.

Host V63 matrix PASS: 166867 cases, 32955 parsed; also 59909 subtree
relocations and 362773 negative checks. Exact status, diagnostic code,
token position, expected token, packed result, bounds and overlapping
arena equivalence. Native GCC PDP-6 SIMH and AAP PASS for control and
candidate. Matched whole-fixture AAP instructions 2124343 -> 2102252
(-1.04%); includes unchanged lexer, reference parser and checks, not
physical timing. Full live minimal 120/120 GCC kernel, 120/120 KCC
kernel. Both use the GCC DSH and retained kernel build fixtures.

Testkit tests/experiments/daimos-dsh-parser-cursor-20261207-v79.py,
daimos-dsh-parser-cursor-link-20261207-v79.py and
daimos-dsh-parser-cursor-test-20261207-v79.sh. Evidence HOME/tmp:
dsh-parser-cursor-v79.bETma5, dsh-parser-link-v79.26_mfzxy,
dlink-strip-dsh-v76.iiik_gun, dsh-parser-cursor-test-v79.h5Nx0i,
dsh-parser-cursor-test-v79.CjUxvu, edcore-dsh-live-v4-gcc-off.BWqWyW,
edcore-dsh-live-v4-kcc-off.jrADK0.
DXR SHA256 516f7094fa027047805853fbec3ba0aee98010ec3844300a83f98406037b9b46
Bundle SHA256 037b8b0bab94d23c08f9492263961ba9c511ccb4548fd1875e0111584ed95901

No standard profile, complete peak/pressure, physical timing or native
KCC shell qualification; no install or commit. V54 remains the accepted
production shell. V79 is the new private size candidate.
