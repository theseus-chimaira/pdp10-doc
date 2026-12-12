# PDP-6 GCC Phase H: integer record coordinates V883

2026-12-09. V872 recognizes word-origin single record allocations and
by-value parameter memory homes with even non-word byte displacement.
Reuse the two-position physical scalar path for integer-only records;
exclude mixed pointer, floating, pair and union representations.
V863 broad coordinate route grows packed-record-byte-position. V864
retains even strides but has 24 absolute regressions in full matrix;
V869 and V870 narrower trials retain stack regressions. V872 avoids
these by sharing homogeneous integer field coordinates.

| PDP6 ABI71 | O1 words | O2 words | Os words |
| --- | ---: | ---: | ---: |
| mixed-byte | 1103 | 1007 | 992 |
| mixed-stride | 1058 | 1041 | 1000 |
| param-array | 978 | 962 | 927 |

V872 988 exact, 36 reused independently qualified passes, all smaller,
faster and lower-stack; -9658 summed words. V873 462 extra G exact.
V874/V879 V867 byte oracle 32 guest passes each. V875 clean runtime and
11 generated files exact. V876 1024 H and V877 462 G exact. V881 installed
cc1 only, 12 postinstall exact, freestanding selector PASS. V882 8
registered passes. Commit c4baee45938bb1f473396da6944ae0205188210d, not pushed.
H ranks O1 256/0/0, O2 92/12/152, Os 202/34/20. V878 inventory 814
labels, 717 GCC shorter, 22 ties, 75 KCC shorter. GCC O1 faster in all
80 comparable cases, KCC smaller5/stack19. V814 ties and indirect
word origins remain open. No isolated rollover/non-PDP6 requalification.
Phase H open.

Manifest PDP6-GCC-PHASE-H-INTEGER-RECORD-COORDINATE-20261209-V883.json
SHA256 daf1618b2d0209ecb1cd7748ebf9bf4e2b968dda3200090e557320c7ffa54be5.
