# KCC v62g: native byte-load zero extension across no-op casts

KCC f9de682, pdp10-testkit f33cb9fb. In guintwiden, inspect CAST_NONE
chains to a native byte-pointer dereference. The LDB result already has
zero upper bits. Eliminate the redundant mask only if the byte width is
within the requested width. Exclude packed, bit and polymorphic pointers:
their load paths do not provide the same guarantee. Preserve existing
narrowing/arithmetic masks and all previous bptrref conditions.

## Verification

Two new semantic fixtures, 22 cells each, pass on both baseline and
candidate. Ordinary fixture exhausts all 512 nine-bit values, exercises
volatile access, qualified and signed casts, pointer postincrement and
true sign extension. Packed fixture covers negative/high-bit signed
16-bit values, unsigned casts, neighboring fields and normal pointers.
Registered assembly check passes eight CPU/optimization profiles on the
candidate and rejects the baseline.

Differential compilation of 2438 cells (1356 distinct commands): 2289
identical assembly and diagnostics; 149 differences, comprising 22
assembly changes (only the new ordinary fixture) and 127 diagnostic-only
changes. Both sides have 2132 compile successes and 306 rejections
(including negative tests). Exact replay of the 149 differing cells on
each side: 83 pass, 21 compile_fail, 45 run_fail; all failure identities
unchanged. An initial broader baseline execution was stopped after 520
passes in favor of the differential approach. No new complete historical
runtime replay or full matrix execution. Diagnostic differences led to the
separate v62h uninitialized implicit-declaration flags fix.

Full host-built phase regression hits a pre-existing optimized ccpp.c
KGEN segmentation fault, reproduced independently on v62f, v62g and
v62h. Focused byte and packed fixtures compile through integrated,
KCPP/KCC1, and KCPP/KPARSE/KGEN/KOPT with byte-identical assembly at -O
and -n on all three versions. Final v62h split-phase assembly also passes
four corresponding PDP-6 execution checks. Native guest self-hosting
remains unverified.

## Size (PDP-6 optimized object text words)

- ccgen2: 26340 -> 26370; data=3, BSS=6 unchanged.
- Bootstrap runtime: 1937 -> 1935; data=18, BSS=708 unchanged.
- 18 compiler translation units, same candidate sources on both compilers:
  73410 -> 73402.
- 11 DAIMOS userland translation units: 23356 -> 23340.

Four implementations evaluated; selected the smallest compiler overhead
(+30 words instead of +48, +56, or +50). Measured generated-code savings
are 26 words across sampled objects, not a linked-image saving. The
compiler itself grows; the optimization benefits applications and avoids
executing redundant instructions. No peak RAM or timing measurement.

Evidence: HOME/tmp/kcc-byte-cast-v62g.WMLvUa and
HOME/tmp/kir-v62gh.cmrrEJ. Installation combined with v62h; see
KCC-IMPLICIT-FLAGS-20261128-V62H.MD. No DAIMOS source changes.
