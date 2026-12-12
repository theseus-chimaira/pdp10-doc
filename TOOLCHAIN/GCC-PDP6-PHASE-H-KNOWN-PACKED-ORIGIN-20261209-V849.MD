# PDP-6 GCC Phase H: known packed origin V849

2026-12-09. V833 obtains the native S=9 selector from the existing
bounded local pointer proof. Only P=0/9/18/27 and I/X=0 are accepted.
Constant field offsets, widths 10..36, use the existing physical
constant slice load/store implementation. Fresh word MEM preserves
volatility and avoids stale narrow attributes. Dynamic or unproven
origins retain existing lowering. No ABI or policy change.

| PDP6 ABI71 ac0-crossword | V832 words | V833 words | V833 ticks |
| --- | ---: | ---: | ---: |
| O1 | 2000 | 1925 | 137024423 |
| O2 | 1956 | 1883 | 136376119 |
| Os | 1863 | 1802 | 132126177 |

V833 1012 exact and 12 reused independently qualified passes, all
smaller/faster; -836 summed words, two lower-stack cells. No regression.
V834 450 exact assemblies, 12 object identical. V837 fixture tests all
four byte origins, constant positive/negative advances, unknown pointer,
neighbor preservation and independent byte oracle. Initial AAP O0 1M
step limit insufficient; V839 uses 4M, same fixture/assertions. 32 passes.
V840 clean runtime and 11 generated files exact. V841 1024 H and V842
462 G exact. V843 32 guest passes. V845 installed cc1 only, 12 postinstall
exact and freestanding selector PASS. V846 8 regular SIMH passes.
Commit 6684256da992dd6b2ac8d3ac5bf1cf4da5629b22, not pushed.

H ranks unchanged 256/0/0, 92/12/152, 198/34/24. V847 inventory 814
labels, 695 GCC shorter, 22 ties, 97 KCC shorter. check_2 383 vs KCC326.
All 80 comparable O1 cases faster in GCC; KCC smaller12/stack19.
V835/V838/V844 constant pointer advances are still experimental; one
extra saved AC in packed-qi-array, despite resident savings. V814 ties
still open. No isolated rollover or non-PDP6 requalification. Phase H open.

Manifest PDP6-GCC-PHASE-H-KNOWN-PACKED-ORIGIN-20261209-V849.json
SHA256 0d01f1e39ec299f04f567bf612a096f9e2646e1862db4fd058e3e7253192b8e9.
