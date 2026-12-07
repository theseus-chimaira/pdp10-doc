# PDP-6 GCC producer provenance and V5 host equivalence (G5, v223)

## Natural producer replay

Use exact v220b cc1 and retained v221 tools. All 844 main C cells are
recompiled with the existing v207 derived observer. In the 296 scalar
subgrid cells the unchanged v206 observer is executed simultaneously
in a separate Python namespace, with a unique output prefix. This
avoids 296 redundant compiler runs, not a reduction in test coverage.
The original include profiles, current assembly hashes and source
identities are checked. All 844 assemblies match the v220b inventory
(764 retained unchanged assemblies, 80 previously requalified changed
assemblies). No additional guest execution is required.

13232 final bitfield calls: 12560 ordinary, 672 nested, no natural
derived PLUS(MEM,CONST_INT), 64 actual nested reconstructions (36
loads, 28 stores), exact same reconstruction domain as v207. No AC0
source collision or natural early crossing split observed. Scalar
1480 accepted flag calls, 16 caller/sites, no natural frame fallback.
All scalar per-cell semantic trace counts match v206 excluding source
line number changes. Fourteen derived cells have changed register
assignments; all are within the 80 changed assemblies already run on
both models. Remaining per-cell trace counts match ignoring source
line numbers. MOVSI output calls 304655->303875; alternative 10
65744->65288. Do not equate this alternative count with crossing
branch execution or static instruction counts. The local late guard
would abort for a non-extended crossing store. The 80 supplementary
SCmode/RH18 cells remain assembly/guest-bound but are not traced in
this audit. Absence of natural witnesses is not a reachability proof.
Independent reparse of all raw traces yields a byte-identical report.

## Positive controls

Repeat original v207 split and derived controls: 24 early splits,
48 associated final output calls, 42 derived reconstructions; exact
qualified assemblies. Repeat both v206 scalar frame-fallback controls
and all 5832 VAR/PARM/RESULT declaration probes across 12 profiles.
Every prior classifier contract matches. Positive controls prove
observer functionality, not natural production. No new guest runs.
Preserve raw GDB hashes; do not claim independent process log identity.

## DAS V5 host equivalence

The v222 retained v221 source freeze contains five parallel source
changes. Snapshot current DAS V5 sources and host build recipes.
Complete host preprocessing of both DAS and DAS2 is identical to
the qualified v221a source snapshot. Independently build all six
host executables; DAS, DAS2, DXRCHECK, DXRCONVERT, S6FILTER and
S6TEXT are byte-identical to both earlier V4 host builds. Exact
assembler symlink, selected prefix hashes, unchanged host recipe
lines and 16/16 fast suite results checked. Two independent host
identity audit reports match byte for byte. Current das.c, native
runtime header, Makefile and DAS.SIXMD hashes can now be recorded
for the host-qualified subject; no changed tool binary or runtime
archive. No native acceptance is inferred from host equivalence.
The independently developed DSH userland Makefile remains frozen
at the exact committed v221 source. No source changes to DAS or DSH
were made by this work. New native V5 acceptance is documented
separately, outside this GCC checkpoint.

## Remaining gates

Synthetic, transaction and existing producer provenance rebind
complete for the stated domains. Current 2253 encoded forms retain
2141 bounded policies and 112 pending joins. Close finite supported
source producers and out-of-fixture policies, then G2/G5, G6/G7.
Residual code-size issues remain open. No compiler modification,
production installation or cross-CPU regression sweep.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-provenance-v223.NnwpbMri. Prefix:
HOME/tmp/gcc-runtime-v221.7VFGSCf8/prefix-v221. Compiler build:
HOME/tmp/gcc-frame-v220.5RpypukQ/build-v220b/gcc. Registered scripts:
audit-gcc-pdp6-provenance-v223.py, test-gcc-pdp6-provenance-controls-v223.py, audit-gcc-pdp6-host-v5-equivalence-v223.py.
Main work run-v223, report-v223.json; --audit reparse repeat-v223.json.
Controls work controls-v223; controls-v223.json. Host snapshot
 das-v5-preview-v223, build-host-v5-preview-v223.log,
 fast-host-v5-v223.log; host-equivalence-v223.json and repeat.
Host build targets: das das2 dxrcheck dxrconvert s6filter s6text
pdp10-dec-none-as. Fast suite: tools/run-misc-suites.py das-fast
with DAS_ROOT set to the V5 snapshot, PDP10_PREFIX to v221.
Final manifest: PDP6-GCC-PROVENANCE-REBIND-FINAL-20261206-V223.json.
SHA256: edcfc6590685bfd496723532eff88b08d8249504260ae8ae695337cb62096c40.
