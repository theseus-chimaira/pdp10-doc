# PDP-6 GCC Phase H: packed lowpart stores V1282

2026-12-10. V1273 isolates existing CSE-follow-jumps, rerun-CSE and
regmove options. Combined flags reduce change() O1 from89 to77
instructions; rerun-CSE/regmove alone84. V1274/V1275 all256 O1
profiles pass semantic checks, but56/32 absolute regressions;
no default flag change. V1276 retaining every residual leaves
change() unchanged. V1277 tree-level cast removal adds HRRE.
Both assembly-only, not retained.

V1278 uses an existing SI register below a HI lowpart SUBREG
when a discarded assignment to a nonvolatile byte-aligned 16-bit
indirect packed scalar consumes only the low16 bits. Require
optimized nonextended Type166, integral source precision >=16,
no dynamic displacement and explicit lowpart register origin.
The two native byte deposits (or known-origin slice stores)
consume exactly the field bits. Do not remove tree conversions,
widen memory accesses or change the value of an assignment.

H1024:548 exact/464 reused/12 fresh PASS; -20 summed resident
words,-392188 ticks,unchanged stack,no absolute regression.
G462 exact assembly. V1281 reuses V1261 fixture and V142b runner:
48 guest runs,82 input words per run,328 record calls and902
comparison calls; all24 change bodies match H1024 modulo labels.
Selected boundary controls, not exhaustive of all source types
or field layouts. change() O1 89->86 (KCC83), O2 73->72,
Os77->76. KCC shorter36/814,Os22/256,O2 152/256.
Total -11195 summed resident words vs V1038. V1278 private
candidate; no production installation or policy change.

Manifest PDP6-GCC-PHASE-H-PACKED-LOWPART-20261210-V1282.json
SHA256 41c8c352e4d709e5827101c8f6f39d5ba48db08d483222746209defd7a501d46.
