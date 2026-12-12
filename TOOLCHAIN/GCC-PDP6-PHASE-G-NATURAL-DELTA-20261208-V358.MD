# PDP-6 GCC Phase G symbolic pointer natural delta v358

2026-12-08. Compare v357 to clean v354 on 924 natural C cells.
792 root objects remain identical; 132 change. All 264 fresh guest
runs pass both models, with 1584 existing results retained. For all
changed roots independently reconstruct linked image/map at octal
20, 1000 and 20000 (396 links). Check each RH-only relocated root
word preserves LH (94782 checks). The fixed-base checks establish
the property within the selected objects, not arbitrary future
relocations or folded/extended images. Existing DOBJ1 RH18 relocation
updates only RH; the independent replay and actual linked images
agree. Initial harness used tuple/list equality; corrected to check
full DXR words and symbol maps. No target failure.

14 rebuilt optional/runtime archives are exact v354. The aggregate
natural corpus saves 586 resident words and 59820 AAP steps vs v354,
but eight O0 cells increase. HRLI register-only restoration requires
extra stack loads/stores compared with HLLM. Four original O2 size
regressions are removed. Preserve the observed regression rows.
Two additional normalized keys, three exact words, 20 occurrences
need bounded cost evidence. 7524 artifact checks verified. No
classification change, source merge, installation or full acceptance.

Manifest PDP6-GCC-PHASE-G-NATURAL-DELTA-20261208-V358.json.
SHA256 5289d020751b7daf60feab22db1b724cc5e970d96a24c10af0309054ce18e114.
Evidence HOME/tmp/gcc-phase-g-natural-delta-v358-r2.EwUZoN7H.
