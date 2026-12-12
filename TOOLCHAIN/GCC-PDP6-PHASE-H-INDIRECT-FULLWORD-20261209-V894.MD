# PDP-6 GCC Phase H: indirect fullword V894

2026-12-09. V884 uses the existing two-position physical coordinate
path for a word-addressed indirect integer record, even dynamic byte
stride and fullword field. Evaluate the original pointer once before
the dynamic index. Do not infer word origin from a native byte pointer.
V880 broader indirect scalar route added stack use to eight mixed-grid
cases; V884 retains native narrow-field paths.

PDP6 ABI71 mixed-stride: O1 1058 -> 1008 words; O2 1041 -> 991;
Os 1000 -> 946. V884 1012 exact, 12 reused independently qualified
passes; -630 summed words, all 12 smaller/faster/lower stack. V885
462 G exact; V887 once-only pointer/index, negative row and independent
byte oracle 32 guest passes. V886 clean runtime and 11 generated files
exact; V888 1024 H and V889 462 G exact. V891 32 production guest passes.
V892 installed cc1 only, 12 postinstall exact, freestanding selector PASS.
V893 8 regular SIMH passes. Commit 99225f441e87e65627461c765c8e1c3b31149cd5, not pushed.
H ranks O1 256/0/0, O2 92/12/152, Os 202/34/20. V890 inventory 814
labels, 719 GCC shorter, 22 ties, 73 KCC shorter. KCC smaller5/stack19,
GCC faster all 80 comparable. V814 ties and other KCC candidates open.
No isolated rollover or non-PDP6 requalification. Phase H not exhausted.

Manifest PDP6-GCC-PHASE-H-INDIRECT-FULLWORD-20261209-V894.json
SHA256 3514abf85a164bb435b454cf90119e1fafa5b5c90afa0038749d91aed2aff401.
