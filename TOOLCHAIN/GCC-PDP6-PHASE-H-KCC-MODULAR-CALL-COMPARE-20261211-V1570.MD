# PDP-6 GCC Phase H: modular call comparison V1570

2026-12-11. V1560 retains V1549. In optimized nonextended Type166
EQ/NE branch expansion, a disposable full unsigned word call
result X can compare against an immediate C after modular
addition/subtraction: X == C-Y iff X+Y == C; X == Y+C iff
X-Y == C. All operands must share the same full unsigned word
type. Y is a nonvolatile, nonaddressable automatic variable
or parameter of the current function. C is a positive 18-bit
constant. No signed overflow or ordering transform; no change
to call evaluation or pointer/ABI semantics.

V1562 uses the existing V142b guest runner. 64 model runs PASS
(32 per compiler), 14 boundary Y values and three adjacent X
values for each expression, EQ/NE, unsigned ordering and call
counts. No new ordered physical transaction measurement.
H1024 both DAS modes PASS,12 changed vs V1549, -24 resident
words/-354244 ticks/0 stack,zero absolute loss. G462 exact
assembly, V1569 rebinds previous dual-DAS evidence.
V1567 KCC2/814 from4, GCC782 shorter,30 equal. Bitfield
displacement main63->61 vs KCC62 in both O1 profiles.
Only at_uchar6 +1 remains (base and PDP6). Os4/256(strict32),
O2 160/256(strict172),O1 zero. Cumulative -1522 words/
-74581086 no-fold or -74589286 legacy ticks/-4 stack vs
production V1454. V1560 private incremental candidate;
clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-MODULAR-CALL-COMPARE-20261211-V1570.json
SHA256 f9eaf4ab645a2db6c87fc4c21aa484cea3f06c53f43ac0d428f564d8e62b2cd3.
