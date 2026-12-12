# PDP-6 GCC Phase H: O2 symbolic native9 V1620

2026-12-11. V1609 retains V1587. First O2 investigation of
packed pair/DI showed proved native9 residual no-carry is
disabled at O2, despite existing V613 proof. V1601 enables it
for O2; V1603 also uses symbolic word coordinates. V1605
replaces the bounded IBP loop with P-field subtraction, V1607
uses a four-word selector table and HLL. All116 focused cases
pass semantically for each, but individual stack losses block
all four. Aggregate deltas vs V1587 (words/ticks/stack):
V1601 -2584/-650766308/+8 (8 losses), V1603
-2628/-778157064/+8 (8), V1605 -2914/-925440092/-78 (24),
V1607 -7318/-2822794331/-82 (22). Do not waive V1236.
V1601/V1603 extra stack comes from main register allocation;
V1605/V1607 also raise accessor stack. Investigate lifetime
and spill allocation rather than weaken bounds or select
fixture-specific heuristics. The table idea remains experimental.

V1609 isolates the existing Os symbolic word-coordinate sum
for exact first native9 symbolic P/S at O2. Replace ADD POINT
with indexed MOVEI, retain HRLI and original residual carry
path. No ABI or physical access rewrite. V1614 caller used
invalid octal .block 8; V1615 corrected to 010. V1615 V142b
relocated-symbol controls32 PASS,2112 pointer checks, both
compiler versions, ABI/arch, O2/Os. No synthetic dereference.
V202 base71 O2 fixture assembly exact; no new bus observer run.

Full H1024 both DAS modes PASS,32 changed exclusively O2,
-52 resident words/-124863926 ticks/0 stack,zero absolute loss.
G462 exact assembly, dual-DAS identities rebound V1617.
Os0/256 actual (28 ties), KCC0/814, O2 164/256 actual
(12 ties), aggregate no-fold gap4705375814->4580742534.
Cumulative -1666 words/-207259392 no-fold or -207267592
legacy ticks/-4 stack vs installed V1454. V1609 private
qualified incremental candidate; clean release still open.

Manifest PDP6-GCC-PHASE-H-O2-SYMBOLIC-NATIVE9-20261211-V1620.json
SHA256 46b4dc5935953a003f4e07591ab91359037a6243a8630fce2c53a1c1bb4da89d.
