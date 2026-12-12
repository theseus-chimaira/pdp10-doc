# GCC PDP-6 Phase H: V2002

## Qualified changes

- V1981 emits a direct POPJ for a recognized bare return that is also reachable by fallthrough. The original return and label remain intact. This removes a redundant jump without increasing the instruction count.
- V1990 folds a dead ordinary word load into a memory CAM comparison after reload, retaining the original comparison operand order. The address-update variant uses the original effective address through -1(AC). Volatile operands, special packed loads, fixed/global register clobbers and unsafe address changes are excluded. Existing recognition and liveness rules provide the legality checks.
- V375 corrects physical-to-storage-unit conversion of constant bitfield offsets in expmed.c. This independently installed production correction is retained in the private candidate.

## Qualification

Both H matrices (nofold and legacy) pass all 1024 cells each. Relative to V1977, the candidate saves 56 resident words summed across the matrix and 87,270,697 modeled ticks in nofold (87,719,488 in legacy). Stack usage is unchanged. No absolute regressions are admitted. O1 and Os satisfy all 256 relative comparisons; O2 has 137 remaining violations, 16 ties and 103 wins in each mode.

G qualification: 436 of 462 assemblies are identical to the V1971 reference. The 26 changed cells were replayed in both modes, including floating-point cases, against the control and candidate (104 profiles). Both modes save 35,644,800 modeled ticks without size or stack regressions. All 462 assemblies are unchanged by the final CAM and V375 rebase relative to the qualified return stage. The existing V1095 clean SIMH build is used for floating-point replay because the installed simulator reproduces the known control failure. Physical observation passes 16 profiles, covering 256 marked intervals and 792 ordered requests; scope remains V202/V203, not arbitrary H programs. The final candidate retains exact V202/V203 objects. V373 passes all eight corrected compiler cases across O0/O1/O2/Os and both simulators; the historical compiler reproduces the eight expected failures.

## Reproducibility and rejected alternatives

The broad equal-frequency diamond policy is rejected (60 absolute losses); disabling force-mem is rejected (14 losses). Reversed CAM operand folding caused two timing losses and is excluded. Selective ALU and comparison variants did not qualify. A hybrid return rebase unexpectedly changed eight G assemblies, consistent with mixed generated objects, and was rejected. The complete V2000 return rebuild restored exact G assembly identity. The final CAM candidate uses consistent generated objects and the exact V375 source overlay.

The V385 production integration installed V375 during the investigation. The historical V1454 harness therefore uses a private frozen prefix whose 48 manifest-bound files are verified. The installed V375 compiler produces identical objects in all 1024 nofold H cells relative to the V1454 production baseline. No live installation was changed by this optimization task.

The source and executable bindings, patches, matrix reports, simulator identities and regression evidence are recorded in the testkit manifest `PDP6-GCC-PHASE-H-O2-RETURN-CAM-BITFIELD-20261212-V2002.json` (SHA-256 `ad4316446625b094ddabee3a04c05fa476f473cb1aaecf5035fa980571c325bc`).

## Remaining work

O2 rank closure remains open. Concentrate on removing dynamic control-flow and MOVE costs without redistributing them to other paths. Absolute gates remain unchanged. Independent KCC comparison, broader physical observation and consolidated clean release remain open. V2002 is a private scoped candidate, not an installed release.
