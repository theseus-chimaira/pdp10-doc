# PDP-6 GCC Phase G cost-aware local pointer selection v359/v360

2026-12-08. Restrict symbolic immediate LH restoration to optimized
code and valid canonical local P/S encoding with zero I/X. At O0,
retain the memory-capable existing expansion; HLLM can update a
spilled result without the extra load/store required by HRLI.
This is cost-based expansion selection, not a semantic exception.
Do not infer arbitrary encoded pointer metadata from the C type.

All 924 natural assemblies and root objects exactly match qualified
references: 236 O0 cells match v354; 688 optimized cells match v358.
All 1848 ordinary model outcomes retained; all 96 ordered-request
images and maps match v355 exactly. 14 rebuilt archives match v354.
6468 artifact checks. Aggregate -598 resident words and -72116 AAP
steps vs v354, no individual size or step increase vs v354. These
counts are corpus aggregates, not elapsed execution time. Prior
v354 step regressions against installed compiler remain a separate
cost review. The four original size regressions are eliminated in
this natural corpus. No new guest execution is needed for exact
identity. v360 covers the two additional keys and all three exact
words with 253 bounded independent result/timing intervals and an
identical repeat. Three negative controls reject. Classification
unchanged. Private candidate relink, not final clean build, no
source merge or installation. Affected other contexts, final clean
build, deployment and G6/G7 acceptance remain open.

Manifest PDP6-GCC-PHASE-G-POINTER-SELECTION-20261208-V360.json.
SHA256 0cf0c1b69599c60e23374669164f2f36763bb1fa445722f3c1062ad0eeb4f950.
Evidence HOME/tmp/gcc-phase-g-constant-pointer-v359.KRQjkpt1;
HOME/tmp/gcc-phase-g-pointer-price-v360.peqG80s7.
