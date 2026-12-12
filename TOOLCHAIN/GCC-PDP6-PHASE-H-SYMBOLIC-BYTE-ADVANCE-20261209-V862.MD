# PDP-6 GCC Phase H: symbolic byte advance V862

2026-12-09. V851 extends the existing bounded selector walk with an
optional symbolic origin and encoded addend result. Copies and upper-half
constant ORs preserve symbolic identity. A relocatable native pointer
literal or MOVEI of a symbolic word origin can be reconstructed when
P/S and constant displacement are known and I/X=0. Reject low-half OR,
unknown masked origins, control-flow boundaries, partial definitions,
and computed bases for literal reconstruction. Reuse existing typed
advance for other bases. No new instruction pattern or ABI change.

V838/V844/V848 could materialize an additional computed stack pointer
across calls, adding one saved AC in eight packed-qi-array cases. V851
limits literal folding to genuinely symbolic origins, retaining the
full ac0 savings without the additional live register. No global policy
change or test-specific gate.

| PDP6 ABI71 ac0-crossword | V849 words | V851 words | V851 ticks | Stack |
| --- | ---: | ---: | ---: | ---: |
| O1 | 1925 | 1756 | 121624150 | 9 |
| O2 | 1883 | 1716 | 121135025 | 12 |
| Os | 1802 | 1675 | 119235272 | 12 |

V851 1012 exact and 12 reused independently qualified passes, all
smaller/faster; -1856 summed words, four lower-stack cells, no regression.
V852 462 extra G objects exact. V853 existing V837 byte oracle 32 guest
passes. V856 extends V821 proof, 4123/4123 checks. Initial V855 GDB
convenience-variable collision with host $sp fixed in test only.
V854 clean runtime and all 11 generated files exact. V857 1024 H and
V858 462 G exact; V859 32 production guest passes. V861 installed cc1
only, 12 postinstall exact, freestanding selector PASS. Commit 8c067c840aa9196629ba4b7dbca871a4f749e038,
not pushed. Existing V837 registered fixture unchanged.

H ranks unchanged 256/0/0, 92/12/152, 198/34/24. V860 inventory 814
labels, 698 GCC shorter, 22 ties, 94 KCC shorter. check_2 265 vs KCC326.
GCC O1 faster in all 80 comparable cases; KCC smaller10, lower stack19.
No isolated physical rollover or new non-PDP6 qualification. V814 ties
still open. Continue mixed-stride, packed-param-array, mixed-align.
Phase H open.

Manifest PDP6-GCC-PHASE-H-SYMBOLIC-BYTE-ADVANCE-20261209-V862.json
SHA256 7d9eb24e7b8096711fc7ef817953c63df0d0e30d71736e5b745eb3a317331cec.
