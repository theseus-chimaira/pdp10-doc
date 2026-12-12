# PDP-6 GCC Phase H: constant unsigned DIV pair V1393

2026-12-11. V1388 extends V1378 complete simultaneous UDIV/UMOD
word definition recognition to CONST_INT divisor. Identical
sources, disjoint full-word coverage, and pre-reload pseudo
checks remain mandatory. Positive constant nonextended Type166
uses a separate read/write DI result pair pattern before the
more general constant pattern. The preallocation split moves
the dividend into the first AC, preserving CSE operand identity
before the split. No new pseudo. The DIV sequence copies that
AC into the second AC, shifts the high word, clears the low
word sign bit and issues DIVI or literal DIV. No change to
one/high-bit divisor handling or other complete pair analysis.

O1 q36 8->5,r36 8->6,qr36 9->8 static instructions. H1024:
248 exact/608 reused/168 fresh PASS,224 objects changed relative
to V1378,-484 summed resident words,-39171086396 model ticks,
-248 summed stack words,no absolute regressions. All32 V1369
H loss profiles improve vs V1378. G462:332 exact assembly,
126 text-changed object-identical,4 actual changed objects
(wide-carry-v60v);all4 paired programs PASS,-16 words/
-11313848 ticks/-8 stack,no new losses. The V1387 classified
residual-72-base-O2 placement loss retains byte-identical input
object and assembly; prior qualification applies, no fresh
placement claim. V1391 reuses V416/V546 vectors and V142b
runner,64 model runs,121 pairs/run,including paired constant
36 and literal octal1000003, both result orderings.

Total -21491 summed H words vs V1038. KCC shorter28/814,
Os18/256,O2 156/256 unchanged. Private V1388 candidate, not
installed. Generic non-DIV flow bookkeeping, unsigned cost
requalification, remaining release gates and untested target
architectures remain open. No physical hardware timing claim.

Manifest PDP6-GCC-PHASE-H-CONSTANT-DIV-PAIR-20261211-V1393.json
SHA256 2867ce89a835ebd6acd8fda5afd39302ac594e653672c408c2f01069debdc3db.
