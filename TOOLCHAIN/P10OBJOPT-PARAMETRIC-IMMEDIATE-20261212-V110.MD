# P10OBJOPT parametric immediate census V110

2026-12-12. Read-only search for profitable straight-line regions
whose instruction words and relocation identities agree except for
one direct immediate constant. Reuse V295 DOBJ reader, V296 exact
source markers and existing fold plans; exclude donor and anchor
ranges, literal pools and known interior entries. Length4..12,
nonindirect listed instructions. Require disjoint sites and at least
two distinct parameter values. V110 fixed AC6/7; V110b candidate
unmentioned AC2..7, including POPJ-ending regions. Cost model: two
words per site, one shared region, one extra return for nonterminal
regions. No boundary liveness, complete implicit-effect/flag/alias
analysis or skip admission. This is a census, not a transformation.

| Corpus/model | Objects | Pre-pool TEXT | Eligible positions | Positive groups |
| --- | ---: | ---: | ---: | ---: |
| V100 fixed |33|9093|3530|0|
| V100 flexible/POPJ |33|9093|4804|0|
| V385 flexible/POPJ |34|10384|5510|0|

V385 production layout recreated from frozen installed-build inputs,
with private scratch capture only. DXR and map byte-identical to
V385, SHA256 53c94a4c747573ebd984487bdd18aaa70d4ae114aa43a59a0108f5023e08e0f7.
All 34 objects rebound by exact assembler output. Counts are object
positions, not linked text or measured savings. Do not generalize
zero candidates to all parameterized folding. No proposed rewrite,
new verifier, changed Policy, guest test, installation or merge.
Research in daimos-tools/research/p10objopt-parametric-20261212-v110;
source, input hashes, results, logs and private replay path retained.
Next investigate register-role tails with existing ABI/frame contracts
and V80 scoring before considering general liveness machinery.
