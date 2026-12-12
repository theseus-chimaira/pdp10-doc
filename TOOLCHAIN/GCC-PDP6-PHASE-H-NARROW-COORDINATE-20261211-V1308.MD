# PDP-6 GCC Phase H: preserve native narrow coordinate V1308

2026-12-11. V1304 captures the already proved LH of a native
6..8-bit pointer before the floor DIV expansion emits control
flow. Extract Y with the existing address mask, keep the word
coordinate through division, add the word quotient, restore LH
with HRLI. This removes redundant initial selector construction
without weakening the V613 no-carry or V1200 bounded carry-repair
proof. Other paths, DIV expansion and residual IBP are unchanged.
No runtime helper, memory access, ABI or policy change.

H1024:320 exact/692 reused/12 fresh PASS, all changed objects
from stack-narrow-array-v1; -100 summed resident words,
-1311236 ticks,unchanged stack,no absolute regression vs V1292.
G462 exact assembly. V1307 reuses V1213/V142b:16 exact emitted
function groups match H1024,32 model runs,23040 pointer checks
including signed count extremes and Y wrap PASS. Synthetic
arithmetic controls, not arbitrary out-of-object C accesses.

O1 at_char7 18->17,at_char8 12->10,at_uchar6 19->18.
KCC has15 instructions for each, including an ADJBPH library call
but excluding its shared body; this is a static local comparison,
not full resident or execution cost. V1304 does not reintroduce
V1207 all-level floor-pair change. General DIV allocation remains
open. KCC shorter28/814,Os22/256,O2 152/256. Total -20519
summed words vs V1038. V1291 remains blocked. V1304 private
candidate; production unchanged, clean/legacy/release gates open.

Manifest PDP6-GCC-PHASE-H-NARROW-COORDINATE-20261211-V1308.json
SHA256 1d59546c4d612a132f2c0b9659e62b042455df50e8046879fe864c8570b361d9.
