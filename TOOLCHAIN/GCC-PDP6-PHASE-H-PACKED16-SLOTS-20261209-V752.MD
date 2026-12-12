# PDP-6 GCC Phase H: KCC-inspired packed 16-bit slots V752

2026-12-09. KCC packed-record-byte-position change uses two native
9-bit byte slots rather than dynamic word masks. The second slot has
seven owned high bits and two unowned low bits. Preserve those two
bits explicitly; KCC's full byte deposit does not preserve them.
Use existing typed pointer adjustment, byte MEM and conversion RTL.
For stores, shift source right seven for first byte; load second byte,
retain low two bits, OR source shifted left two and deposit. For reads,
shift first byte left seven, second right two, OR and sign extend when
required. Restrict to nonvolatile byte-aligned 16-bit fields in the
native packed pointer path. Volatile access contract remains unchanged.

V739 Os only saves 37 words, 458152 ticks and 3 stack words per profile.
It makes Os faster than O2 in four previously strict O2 cases. V743
uses the same lowering for all optimized modes, restores strict ranks.

| PDP6 ABI71 | V738 words | V743 words | V738 ticks | V743 ticks | Stack delta |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| O1 | 914 | 874 | 6711238 | 6294597 | -1 |
| O2 | 887 | 854 | 6175863 | 5823971 | -3 |
| Os | 875 | 838 | 6316704 | 5858552 | -3 |

V743 full H 1012 exact, 8 fresh passes, 4 reused exact passes;
12 smaller/faster/lower stack, -440 words summed across profiles.
O0 unchanged. Zero resident/time/stack regressions. H ranks unchanged
O1 256/0/0, O2 92/12/152, Os 198/32/26. 32 ties and 54 small wins.
KCC 902 words, 18405085 ticks, stack13; GCC smaller in all three
optimized modes for this family. Across 80 native71 candidates GCC O1
still faster in all, KCC smaller 14 (was16), lower stack19. V725 O1
label counts stale for changed family; no updated inventory claim.

V740 independent byte oracle covers all four positions, four low-two-bit
patterns, eight signed and unsigned values, assignment results and
volatile controls. V740/V744/V749 each 32 AAP/SIMH guest passes.
V742/V746 extra 462 objects exact. V741 earlier Os-only build not promoted.
V745 clean runtime and 11 generated files exact. V747 1024 H and V748
462 extra G exact. V750 cc1 promoted with V738 backup, 16 postinstall
objects exact, freestanding selector PASS. V751 test registered and
8 regular SIMH passes. Original host tools and KCC unchanged.
Commit 8d01277522569b0e289a7fcef858d0ad621b5bbf, not pushed. No non-PDP6 qualification or new
physical wraparound test; existing pointer helper retained.

Next examine shared byte-pointer arithmetic and mixed-grid partial byte
masks; refresh KCC section inventory. Phase H remains open.

Manifest PDP6-GCC-PHASE-H-PACKED16-SLOTS-20261209-V752.json
SHA256 fe38b8ef18dfd5b9ec1b5e53ee5549932c2fad4e7cf989cfb4f27909ab0e96bc.
