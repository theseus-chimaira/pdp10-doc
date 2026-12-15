# PDP-10 toolchain consolidation V2213

2026-12-12. Historical baseline for continuing PDP-6 Phase H.
The later O2/Os results in GCC-PDP6-O2-OPTIMIZATION.MD and
GCC-PDP6-OS-OPTIMIZATION.MD supersede the compiler identity and
relative ranks below. Read current source/installed identities and
the equal-size speed, peak-stack and absolute-regression rules in
GCC-PDP6-PHASE-H-ADDRESSING.MD; do not reopen old rank deficits as
independent acceptance requirements. The clean source
reconstruction uses the V2212 accepted candidate, not an experimental
superset. All 18 named overlays match their recorded hashes and the
entire tracked compiler tree is integrated. The normal regenerated
build succeeds with the canonical KCC runtime source.

## Installed and source baseline

- GCC source: 9d2148cd (V2212 source consolidation 5b835d95 plus
  superseded V375 release ancestry). Clean cc1 installed; SHA256
  dbcbb35ae746420dd52f788ecfeb2089f1bd730fef15c60c69362a49be624afb.
- DAS source: 6095562; optimizer removed, -F remains a no-op.
  Installed DAS SHA256 a87d510c4f4336f07c84fcd340a6513171ba2e11532143e2df9edc7a753687c0.
- Host tools: 6689ef7, P10FOLD V35, P10SUPER V291/V293 report-only
  analyzer; V294 experimental emitter retained in history, not adopted.
- KCC: 7ce790f, clean host rebuild exact to installed binary. The
  version-only native EXEC V2 trial is not adopted; existing V1 remains.
- Retain all 20 previously qualified installed GCC runtime archives
  byte-exact. The full clean build produced some different archive
  outputs; their promotion requires separate qualification. Retain the
  DAIMOS-owned shared host implementations, driver and runtime ABI.

## Qualification

Both H1024 modes reproduce every V2212 object hash, image size, model
tick and stack measurement. Each has 548 baseline-exact and 476
reused cells; not a new whole guest sweep. G462 assembly hashes equal
V2212. V373 eight corrected native passes and eight expected negative
controls reproduced. New DAS assembles all1024 nofold objects exactly;
fast input, DOBJ/DARC/DLINK integration, 264 unoptimized instruction
checks, SIXBIT filter pass. KCC ADD retargeting controls112 pass on
both tested ring sizes. P10FOLD selection and native PDP-6/KA10 pass.
P10SUPER V291 and V293 admission regressions pass.

O1 and Os rank zero losses; O2 remains80/256 losses and20 ties, with
positive timing deficit87275178 nofold/88999768 legacy. Fresh KCC
comparison, scalar physical observation, generic O2 shared store and
final cross-CPU release remain open. No new verification policy or
DAIMOS/emulator changes. Native DAS guest release is not implied.

The manifest is PDP10-TOOLCHAIN-CONSOLIDATION-20261212-V2213.json in
pdp10-testkit. Rollback binaries and pre-consolidation repository
bundles are retained in HOME/tmp/toolchain-consolidation-20261212-v2213.DCBRmqzm/backup.
