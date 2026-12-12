# PDP-6 GCC Phase H: narrow remainder V1585

2026-12-11. V1576 retains V1560 and closes the last two
KCC local instruction deficits. V1572 tried compact floor
DIV at O1 but added resident words and stack. V1574 removed
the redundant coordinate mask algebraically, but allocation
reintroduced selector installation and increased words/time.
Both rejected. V1576 keeps only the DIV remainder SI subreg
in the original pair when the narrow coordinate is proved
at O1. Quotient copy and visible normalization CFG remain.
No general pair-allocation or O2/Os change; no ABI, runtime,
pointer-wrap or policy change. Direct JUMPGE replaces SKIPL
and JRST in at_uchar6. V1581 reuses V1213/V142b, 16 exact
H source profiles,32 PASS,23040 checks including signed extremes
and Y wrap. Synthetic arithmetic controls, not arbitrary C
out-of-object accesses.

H1024 both DAS modes PASS,4 changed vs V1560,-28 words/
-715400 ticks/0 stack,zero absolute loss. G462 exact assembly,
V1582 rebinds previous dual-DAS evidence. V1583 KCC0/814,
GCC784 shorter,30 equal. All 26 original deficits resolved.
Local at_uchar6 16->15 equals KCC15, whose shared ADJBPH
body is excluded. Not a whole-program or execution comparison.
Os4/256(strict32),O2 160/256(strict172),O1 zero. Cumulative
-1550 words/-75296486 no-fold or -75304686 legacy ticks/
-4 stack vs installed V1454. V1576 private incremental
candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-NARROW-REMAINDER-20261211-V1585.json
SHA256 9f21c28bd55d59eda784762055fa0204c91a45a7308b4da52cb20fdb9beb8be8.
