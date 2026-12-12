# PDP-6 GCC Phase H: selector mask V832

2026-12-09. V808 identified a missing proof case in the existing
bounded local selector walk: an AND with a constant whose left half
is zero proves the old selector was cleared. Later constant ORs are
already accumulated. V819 isolates this proof improvement, retaining
all existing control-flow, register-definition and I/X guards.

| PDP6 ABI71 Os | V806 words | V819 words | Saved ticks |
| --- | ---: | ---: | ---: |
| packed-qi-array-v1 | 1076 | 1070 | 29606 |
| packed-param-array-v189 | 1230 | 1182 | 4142746 |
| scalar-domain-v172 | 2007 | 1977 | 34636088 |

V819 full H 1012 exact and 12 reused exact passes; all 12 smaller and
faster, stack unchanged, -336 summed words. No regression. Ranks
O1 256/0/0, O2 92/12/152, Os 198/34/24 unchanged. V822 462 extra G
exact. V821 extends V617 selector test with four masked positive and
negative checks; 4098/4098. V812 tests native/logical exact16 and
native18 pointers including merged and reloaded cases. V823/V829
32 guest passes each. V820 clean runtime and 11 generated files exact;
V824 1024 H, V825 462 G exact. V830 installed cc1 only, 12 postinstall
exact and freestanding selector PASS. V831 8 registered passes.
Commit 177dc9eb5c0931a2011f6dc29b5f5a8275e7121d, not pushed. V826 814 labels, 98 KCC shorter,
22 ties, 694 GCC shorter. O1 all 80 faster, KCC smaller12/stack19.

Separate V809 examines known native halfword stores before generated
movhi's private RTL sequence. V814 instead emits constant physical
slice from proven P/S and masked Y. Conservative whole-word MEM,
volatile preserved. V809 and V814 respectively -996 and -1020 words
vs V806 over 24 smaller/faster cells, no absolute regression. Each
8 changed additional objects independently requalified, 32 boundary
guest passes. copy_v60l 104 -> 33 -> 32 mnemonic lines vs KCC36.
V814 PDP6 ABI71 O1 625 words/3092854 ticks, O2 and Os both 624 words/
2846240 ticks, same exact objects. KCC650 words. Four new O2/Os rank
ties; no policy relaxation or artificial degradation. V817 removes
redundant stack address mask where proven zero, focused only; ties
remain. Store variants not promoted. Continue genuine size/speed
improvements and ac0-crossword/mixed-stride. No isolated physical
rollover or non-PDP6 requalification. Phase H open.

Manifest PDP6-GCC-PHASE-H-SELECTOR-MASK-20261209-V832.json
SHA256 f673ba297d5f0aaa0294dc48fb16dca7388a81fad68b9cbac98da487fc6dfa3b.
