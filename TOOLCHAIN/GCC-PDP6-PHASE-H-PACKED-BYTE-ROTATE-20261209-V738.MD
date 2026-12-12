# PDP-6 GCC Phase H: KCC-inspired byte rotate V738

2026-12-09. Start with KCC ac0-crossword write_1: four native byte
stores instead of two dynamically masked word stores. A policy flag
alone cannot expose this alternative lowering. Keep Type166 Os only,
nonvolatile full SI word at an architectural byte boundary in the
existing native packed byte-pointer path. V728 extracts each byte
separately and advances via existing pdp10_expand_addbp_elements.
Do not use raw IDPB at an unknown Y: existing typed pointer adjustment
preserves P/S and I/X when Y wraps. V728 saves 20 images but four
packed-param-array cells are slower and four SF parameter cells use
one more stack word. V729 uses one copy of the value, three ROT by
9 and the original low byte for the fourth deposit. Preserve the
original value for assignment results. Volatile accesses unchanged.

| PDP6 ABI71 Os | V727 words | V729 words | Saved ticks |
| --- | ---: | ---: | ---: |
| ac0-crossword-v186 | 1932 | 1863 | 4225689 |
| packed-mixed-stride-v193 | 1272 | 1265 | 923922 |
| packed-param-array-v189 | 1249 | 1230 | 76480 |
| packed-sf-param-v197 | 1530 | 1497 | 2006473 |
| packed-sf-v197 | 1158 | 1134 | 4425740 |

V729 full H 1004 exact, 20 smaller/faster, 4 lower stack; -608 words
summed over four profiles. No resident, time or stack regressions.
O0/O1/O2 unchanged. O1 vs KCC remains 80/80 faster, 16 smaller KCC
images, 19 lower KCC stack. Os ac0-crossword 1863 vs KCC1819, stride
1265 vs1210, param-array1230 vs1226. Native71 candidate equivalence
review remains open; packed SF KCC incompatibilities excluded.
Rank unchanged O1 256/0/0, O2 92/12/152, Os 198/32/26. 32 ties and
54 small size wins remain open; V725 O1 inventory unchanged.

V730 462 extra G objects exact. V732 new independent byte oracle:
7-byte record stride visits all four byte starts, nine value patterns,
neighbor bytes, returned assignment value, volatile store control.
32 candidate and V735 32 production AAP/SIMH passes. No separate
physical address wraparound guest test; reuse existing safe typed
pointer helper. V731 clean production runtime and 11 generated files
exact; V733 1024 H and V734 462 extra G exact. V736 promotes cc1 only,
20 postinstall objects exact, freestanding selector PASS. V737 fixture
registered and eight regular SIMH passes. Original host tools and KCC
unchanged. Commit 23f6f37465d88586cf41a7bb503a1ea476b64c5d, not pushed.

Next examine packed-record-byte-position 16-bit field in two native
9-bit slots. Establish exact layout and padding preservation before
reusing byte sequence; continue mixed-grid edge masks and shared
pointer arithmetic. H remains open; no non-PDP6 qualification.

Manifest PDP6-GCC-PHASE-H-PACKED-BYTE-ROTATE-20261209-V738.json
SHA256 b6c746945717bf7c7768ff8478940f73b123ae6f5245ca0b98b788a5b6b0e463.
