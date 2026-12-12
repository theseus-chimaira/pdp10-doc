# PDP-6 GCC Phase H: full pointer halfword SET V765

2026-12-09. V754 expresses restored pointer left half as a full RTL SET
of (old & RIGHT_HALF) | (carrier & LEFT_HALF). The new pattern emits
one HLL, retaining the old address and restored P/S/I/X. Existing CSE
can now identify repeated pointer computations. No global policy change;
Type166 optimized modes only, O0 and other targets unchanged.

| packed-record-byte-position PDP6 ABI71 | V752 words | V754 words | Saved ticks |
| --- | ---: | ---: | ---: |
| O1 | 874 | 869 | 96151 |
| O2 | 854 | 849 | 97176 |
| Os | 838 | 833 | 97736 |

V754 1012 exact and 12 reused independently qualified passes, all
smaller/faster, -60 summed words, stack unchanged, no regressions.
V755 332 exact assemblies and 130 object identical. V756 existing
selector proof 4094/4094; V757 and V762 32 guest passes each on V740.
V758 clean build runtime byte-identical and all 11 generated files
candidate-exact (8 changed vs V752). V760 1024 H and V761 462 G exact
objects. V763 installed cc1 only, 16 postinstall exact and freestanding
selector PASS. Commit 468901dc5c0394bb6fe90146816f39b81da12dc9, not pushed.

V753 refreshed inventory for V752; V759 for V754. Both 814 matched
labels, 682 GCC shorter, 22 ties, 110 KCC shorter. change O1 now 125
instructions vs previous 130 and KCC83. Textual triage only. KCC remains
unchanged: all 80 comparable O1 cases faster in GCC. KCC smaller 14,
lower stack19. H ranks unchanged O1 256/0/0, O2 92/12/152,
Os 198/32/26. 32 ties and 54 small wins open. No new isolated physical
rollover guest test or non-PDP6 qualification. Continue physical
byte coordinates and partial byte masks. Phase H open.

Manifest PDP6-GCC-PHASE-H-POINTER-FULLSET-20261209-V765.json
SHA256 362e2384406d1c04e2020b7dd9f20241e2e6b547e7c6af92054d1e085485b164.
