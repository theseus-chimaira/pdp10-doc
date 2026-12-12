# PDP-6 GCC Phase H: signed halfword RTL V716

2026-12-09. Close V708 timing regressions before further KCC work.
V709 direct signed physical slice improves identifier but regresses
packed-named at all three optimized levels; not installed. V710 retains
physical extraction and expresses native 18-bit extension with existing
extendhisi2 and gen_lowpart rather than an opaque sign UNSPEC. Combine
recognizes HLRE directly, preserving register reuse and memory accesses.
Scope Type166 optimized modes, width exactly 18. O0 unchanged.

V710: 1004 exact, 16 new dual-emulator passes, 4 reused exact passes.
12 smaller/faster, 8 changed with equal words/time/stack. No regression.
Identifier saves 2 words per optimized cell; -9482/-9602/-9602 ticks
vs V708 at O1/O2/Os. Net vs V688 -9280/-9360/-9460 ticks: all 12 old
trade-offs closed. Sum -24 resident words. V712 additional G 446 asm
exact, 16 object exact. V711 clean build all runtime and generated
files exact to qualified state. V713 1024 H and V714 462 G exact.
V715 cc1 promoted with V708 backup, 16 postinstall exact, freestanding
selector PASS. Original host tools and KCC unchanged. Commit 884cde94cc587bf1fd58d94bd43fb946de5ce694, not pushed.

Ranks {'O1_time': {'better': 256}, 'O2_time': {'better': 92, 'worse': 152, 'equal': 12}, 'Os_words': {'better': 194, 'worse': 30, 'equal': 32}}. Weak cases {'small_win_review': 50, 'tie_unresolved': 32}.
Older volatile-grid Os V611 trade-off remains open (-30 words, +154320
ticks). KCC candidate comparison remains 80/80 GCC O1 faster. Phase H
not closed; no non-PDP6 CPU qualification. No new formal proof claimed.

Manifest PDP6-GCC-PHASE-H-SIGNED-HALFWORD-RTL-20261209-V716.json
SHA256 734686eeadb0765cf0d3e01d19a5caae1cb4ac78a72627e2fbd9f5636f7029da.
