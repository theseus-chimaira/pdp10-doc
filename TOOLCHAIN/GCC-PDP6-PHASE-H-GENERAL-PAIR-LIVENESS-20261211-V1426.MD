# PDP-6 GCC Phase H: general complete-pair liveness V1426

2026-12-11. V1418 corrects complete simultaneous two-word
integer pseudo definitions independently of the source operation.
The full pair is killed once for liveness; both explicit SETs
contribute to definition/reference counts. Scan actual source
uses independently. Unconditional PARALLEL only, distinct full
word subregs of the same two-word pseudo; optional independent
SCRATCH clobber. No auxiliary liveness storage, no inferred
coverage for partial or conditional writes.

Signed variable DIV retains a read/write DI pair with earlyclobber
against the divisor. A constant divisor only reads one SI dividend.
V1412 permits the SI operand to overlap either result AC; copy into
the quotient AC before destructive writes, omit unnecessary copies.
For divisor +1 copy the quotient if needed and clear remainder.
V1418 exposes the original SI dividend in typed local Type166
adjustment rather than preinitializing the result pair. Other CPU
and compact floor-DIV paths retain their existing initialization.

V1406 had 8 H1024 and 4 G462 absolute losses vs V1401; V1412 had
8 H and 2 G losses. Both functionally passed but were rejected.
V1418 H1024:248 exact/764 reused/12 fresh PASS;28 changed objects
vs V1401,-512 summed resident words,-10117728 model ticks,-140
stack words,zero absolute losses. G462:332 exact assembly,116
text-only changes,14 changed objects; all14 paired AAP/SIMH
programs PASS,-124 words/-2031114 ticks/-24 stack,zero new losses.
Short16: base/pdp6 O0 each -12 words/-40 ticks/-4 stack; O2 each
-15/-31224/-4; Os each -15/-43993/-4. All former movement losses
resolved. Signed/unsigned tests 64 paired model runs each
(62/121 vectors per run); V1425 32 model runs,23040 synthetic
narrow address checks, including signed count extremes and Y wrap.
These are lowering controls, not arbitrary out-of-object C access.

V1418 private compiler, total -22003 summed H resident words
vs V1038. General complete-pair correction qualified for tested
scope; no KCC/rank census. V1179,V1291,valid-domain proof and
fresh production build/legacy qualification remain open. Existing
Policy unchanged; no production installation or physical timing
claim.

Manifest PDP6-GCC-PHASE-H-GENERAL-PAIR-LIVENESS-20261211-V1426.json
SHA256 bf547be21ab6dc6d85961436bce2fb52c4c276d986c53e8f79bcfa4531c48290.
