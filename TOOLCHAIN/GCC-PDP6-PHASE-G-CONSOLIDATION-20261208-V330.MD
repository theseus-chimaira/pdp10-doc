# PDP-6 GCC Phase G consolidation v330

2026-12-08. Installed v322, release v325, compiler source e18fc827.
GCC HEAD 6a0dc378 changes only stdio build/source consolidation since
that compiler release. No compiler backend or installed file changed.

## Completed checks

- All ten installed compiler files match the v325 installation manifest.
  The actual cc1 SHA256 is
  de3b1fa515fba2cb970c81f70f114146caff54d8be6756fab378f320f58d7403.
  Base, pdp6 and 166 driver selectors resolve the expected four
  architecture/integer-ABI libgcc archives.
- Fresh 24 TLZN branch configurations and six strict natural eight-bit
  field-copy configurations pass on AAP and SIMH (60 model runs).
- The historical combined v322 dispatch still invoked the v319 test's
  expected-failure gate. New versioned v330 natural and combined
  runners require successful execution and the complete six-cell set.
  The strict test reuses the historical source/word oracle without
  suppressing guest exceptions. The new natural dispatch exits zero.
  Existing v319/v322/v323 scripts remain immutable evidence.
- G4: rebuild 74 core and 102 optional historical caller configurations
  using exact historical fixture bytes and the installed compiler/tools.
  All 176 independently reconstructed images/maps and required provider
  references pass on both models (352 fresh guest runs). 172 caller
  objects match the original; four O0 stdio3-float callers change and
  pass (both architectures and integer ABIs). Nine distinct recorded
  historical header hashes match; 18 archive identities are bound.
  This is not a reconstruction of every historical transitive header.
- The first G4 invocation rejected a mistyped manifest hash before
  executing guests. The corrected fresh run completed all 176 cells,
  then failed to serialize its report because a hash helper expected
  Path rather than str. Fix the type error and independently audit all
  existing source/object/image/map/provider and model-log evidence.
  The corrected audit exits zero; it is not an additional guest run.
- Script ownership: 1352 scripts, zero issues.

412 fresh model runs in the final retained domains, excluding the
redundant initial six natural configurations. The full combined six
historical repair matrices were not rerun in this increment.

Manifest: pdp10-testkit/manifests/
PDP6-GCC-PHASE-G-CONSOLIDATION-20261208-V330.json
SHA256 d983c76e52e946aea927c0bdcf7128dfd9f000585e6fe43c1ad5ed128bd55d5e.
Raw evidence: HOME/tmp/gcc-phase-g-consolidation-v330.LmusuaUt.

The GCC TODO now separates the active Phase G queue from historical
checkpoints and marks Task F closed. The completed checks above do not
close G4 or Phase G. The original 387 semantic/lowering obligations,
producer and context/price rebind, live tool reconciliation, remaining
G4 caller domains, G6 acceptance and G7 release reconciliation remain.
The smaller installed stdio archives are retained as in v329; their
new compiler size regression is not yet resolved. No KA10 work, full
cross-CPU sweep or physical hardware calibration.
