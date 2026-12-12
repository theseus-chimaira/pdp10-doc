# PDP-6 GCC Phase G private pointer-size experiment v352

2026-12-08. Optimize the typed residual IBP merge in a private copy
of the backend. Replace the intermediate sum and final move with
an in-place ADD and restoration of the carrier's complete left half.
Preserve the zero-Y carrier and original pointer wrap correction.
Relink against the retained v322 objects, not a full fresh GCC build.

Eight candidate heap and stdio archives save 160 TEXT words relative
to the corrected v322 baseline, unchanged DATA/BSS. Per ABI: heap
-3, stdio v1/v2 -15 each, stdio v3 -47. Older installed archives
remain smaller; this is not justification for unsafe pointer wrap.

Full v142b: 116856 candidate synthetic checks, ten expected old
mismatches, 72 ordinary C cells with 144 model runs. All pass.
All 102 optional caller pairs independently linked with corrected
v322 and private v352 archives and executed on both models: 408
PASS runs. Resident words 262592 -> 259870 (-2722), AAP instruction
steps 16160508 -> 15925568 (-234940); 90 images shrink and 90 have
fewer steps, no increase in either measure. This is aggregate over
the test corpus, not the footprint of one program or elapsed time.

Verify 2180 output artifact hashes, oracle source and tool identities,
HALT and zero result markers. SIMH's HALT is recorded in its log,
not the AAP-specific report field. Consolidation corrected that
format assumption and a Python import path; neither was a target
failure. No source merge or installed changes. Full clean build and
broader current evidence rebind remain prerequisites to acceptance.

Manifest PDP6-GCC-PHASE-G-POINTER-SIZE-20261208-V352.json.
SHA256 1e6863ac24f1e421baf37f2611d7ff1b416caec615fa8883b7340156a96eb454.
Evidence HOME/tmp/gcc-phase-g-pointer-size-v352.kZLVhD3k.
