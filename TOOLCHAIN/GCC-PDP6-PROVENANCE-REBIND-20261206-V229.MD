# PDP-6 GCC producer provenance and V8 host equivalence (G5, v229)

## Natural producer replay

Use exact corrected v225 cc1 and retained v221/V5 host binaries.
Recompile all 844 main C cells with the unchanged v207 derived
observer and 296 scalar subgrid cells with the unchanged v206
observer in an isolated Python namespace. All input and assembly
hashes match the current v226 natural replay. Compare per-cell
semantic trace counts to v223 excluding source line numbers: all
844 derived and 296 scalar cells match; no additional guest run.
Main: 12560 ordinary, 672 nested bitfield calls; 64 actual nested
reconstructions, 1480 scalar flag acceptances, 303875 MOVSI calls
(65288 alternative 10). No natural derived PLUS(MEM,CONST_INT),
AC0 source conflict, early split or scalar frame fallback observed.

For the first time, additionally trace all 80 supplementary SCmode
and RH18 cells with both observers, preserving their original flags
without main-grid includes. All 80 exact to v226 assembly hashes.
64 SCmode and 16 RH18 cells; 304 ordinary, four nested bitfield
calls, 12 scalar flag acceptances; no reconstruction, early split,
AC0 conflict or scalar fallback. 13332 MOVSI calls, 2988 alternative
10. Thus all 924 natural derived cells and 376 scalar observer cells
are bound to v225, with 13540 bitfield calls (12864 ordinary and
676 nested), 64 reconstructions and 1492 scalar acceptances.
The 317207 MOVSI output calls are not static instruction counts;
ordinary alternative 10 does not prove execution of its crossing
branch. Separate audits of the raw traces give byte-identical
reports. Absence of witnesses is not a reachability proof.

## Positive controls

Repeat 24 early splits (48 final output calls), 42 derived
reconstructions, two scalar frame-fallback controls and 5832
VAR/PARM/RESULT declaration probes across 12 profiles. All pass;
semantic trace and classifier results match v223, with exact
qualified split/derived assemblies. No new guest runs. Raw GDB log
hashes retained; do not claim independent process log identity.

## DAS V8 host equivalence

Snapshot current V8 host sources and build recipes. Both complete
DAS/DAS2 preprocessed units are byte-identical to the qualified V5
snapshot. Independently build DAS, DAS2, DXRCHECK, DXRCONVERT,
S6FILTER and S6TEXT; all six binaries equal the qualified V5
identities. Verify assembler symlink and selected prefix hashes,
unchanged host recipe lines, and 16/16 fast checks. Two independent
identity reports match byte for byte. Rebind das.c, Makefile and
DAS.SIXMD to current V8 hashes, retain the exact DSH Makefile commit
snapshot. No tool binary or runtime archive changes. Native DAS
acceptance is separate; no edits to concurrent DAS/DSH work.
Existing host mock strlen warning is retained; not a new failure.

## Remaining gates

Synthetic, transaction and natural producer rebinds complete for
current fixtures. All 2254 current encoded forms have bounded
policies. Finite source-emittable producer inventory and unobserved
supported paths/out-of-fixture policies still require closure.
Review residual code size, G2/G5, G6/G7. No compiler modification,
production installation or full cross-CPU sweep.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-provenance-v229.3gdTz2aU. Prefix:
HOME/tmp/gcc-floating-join-v225.zEfwlFQc/prefix-v225. Compiler build:
prefix parent/build-v225/gcc. Registered scripts:
tools/audit-gcc-pdp6-provenance-v229.py
tools/audit-gcc-pdp6-supplementary-provenance-v229.py
tools/test-gcc-pdp6-provenance-controls-v229.py
tools/audit-gcc-pdp6-host-v8-equivalence-v229.py
Main run-v229/report-v229.json; supplement-v229/supplement-v229.json;
--audit reparses repeat-v229.json and supplement-repeat-v229.json.
Controls controls-v229/controls-v229.json. Host snapshot
 das-v8-preview-v229, build-host-v8-preview-v229.log,
 fast-host-v8-v229.log, host-equivalence-v229.json and repeat.
Host build targets: das das2 dxrcheck dxrconvert s6filter s6text
pdp10-dec-none-as. Fast suite: tools/run-misc-suites.py das-fast
with DAS_ROOT set to the V8 snapshot, PDP10_PREFIX to v225.
Final manifest: PDP6-GCC-PROVENANCE-REBIND-FINAL-20261206-V229.json.
SHA256: 6f3398a0644339a5b78038f4af1dd782456750799607e7b3621009129b0b5655.
