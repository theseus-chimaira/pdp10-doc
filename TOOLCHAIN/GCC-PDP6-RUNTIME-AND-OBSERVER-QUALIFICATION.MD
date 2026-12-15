# GCC PDP-6 runtime and observer qualification

Historical runtime archive, floating point, observer, synthetic injection and host tool evidence. The reported identities and gates apply to the particular candidate; do not compare unmatched profiles.

Historical record commands, symbols and evidence paths remain unchanged except for documentation cross-references. Current naming policy is in [GCC-CLEANUP.MD](GCC-CLEANUP.MD).

## Floating rebind

Historical record: PDP-6 GCC floating evidence rebind (G5, v219).

### Current-candidate binding

Use unchanged v205a with the v218 private host DAS. The four libgcc
variants match both clean F118/F119 builds. Verify current source/tool/
archive hashes, the v120 floating inventory, the v217 form ledger and
v165 runtime provenance. AAP and p10run binaries match the F builds.

Recompile all 156 retained F77 translation units; exact old assembly,
DOBJ, extraction and DXR/map replay for 78 paired configurations.
The 156 old guest results are reused, not counted as new executions.
Their actual SIMH executable hashes are recorded separately: some
historical F77 SIMH evidence used the v67 floating-model binary, not
the current SIMH. The retained AAP executable matches the current one.

Recompile the 144 F115 translation units. 72 differ from F119, so do
not reuse their previous guest results or costs unconditionally. Run
all 48 focused composed cases with current AAP and SIMH: 96/96 pass.
The F118 and F119 old cost reports match; current selected archive
members match them. Recompile current F115 assembly and compare the
fresh exact DOBJ, extraction, DXR/map and both guest reports. In total
126 paired images/maps, 426 root object instances and 300 TUs. Real
DAS plus the v218 trace binary separate instructions from inline data,
literals, padding and rewrites. All 16 v116 natural traces and 384
synthetic price/fallback outcomes are identical to the F120 inventory;
14 eligible PDP-6/base hook objects additionally traced. Two complete
final audit reports match byte for byte.

The first audit incorrectly used -B, which intentionally excludes
floating instructions in the historical DAIMOS integer profile (G3
v144 and DAS manual). The next attempt incorrectly added -F optimizer
instead of the actual p10run -c -o mode. Use the actual compiler-facing
assembler options and separately inspect all numeric instruction forms.
Neither failure indicates a newly established assembler defect. The
first exploratory file enumeration also matched non-directory paths;
corrected before compilation. No production source changes.

### Supplemental form inventory

| Classification | Forms |
| --- | ---: |
| Existing exact v217 normalized form | 575 |
| Additional nonfloating form | 83 |
| Rounded FP model candidate | 18 |
| FADRI 0 conversion sequence context | 2 |
| Total supplemental | 678 |

Union with v217 is 2252 unique normalized forms, not a fully qualified
ledger. The new 20 FP forms comprise FADR 6, FSBR 4, FMPR 4, FDVR 4
and FADRI 0 2. All nonfloating numeric opcodes are already in v217;
83 exact new shapes need model/policy joins. The 18 rounded FP shapes
have existing isolated sample references and actual linked register/EA
classes; exact AC/X, carry, alias, operands and address-model join is
pending. FADRI 0 is an immediate operation, not a memory fetch; two
unlinked forms are observed in the unsigned narrow conversion hook
source, with existing v113 matched sequence evidence, not an isolated
opcode price. Other supported source-emittable SF memory/both forms
remain to be reconciled. The 288 linked FP instruction instances and
56 unlinked FP hook instances are static, not dynamic executions.
The original 2149 v217 forms and their 464786 retained rows stay intact.
No extrapolation to unobserved emitters, arbitrary exponent/flags,
interrupts or general hardware timing.

### Optimization regression

| Metric | Unchanged | Increased | Max increase |
| --- | ---: | ---: | ---: |
| TEXT words | 12 | 36 | 33 |
| Observed written stack words | 4 | 44 | 12 |
| AAP model ticks | 4 | 44 | 7258701 |

DATA and BSS unchanged. Stack sentinel observations are lower bounds,
not worst-case stack requirements. The changes are compiler output
changes, not demonstrated arithmetic errors; the focused semantic
checks pass. No cost table changes. The maximum increases at O0/O1/O2/Os
are 33/7/5/2 TEXT words and 12/2/2/2 observed stack words. Preserve the
correctness fixes while investigating removable temporaries.

A small retained-compiler comparison of the unchanged F115
71-bit mixed-op-v115.c, -std=c99 -march=pdp6 -mtune=pdp6
-mlong-long-71bit -O0 -S, shows the prologue stack increment grows
from 12 words (v119) to 22 (v196a). v197b, v198b, v199b, v202a,
v203a, v204c and v205a are byte-identical to v196a for this TU.
The increase predates the recent packed-pair correction; exact
introducing source change remains unproven. The nine compiler and
assembly hashes are recorded in the cost-origin manifest. Prioritize
RAM regression investigation, not rollback of the qualified fixes.

### Remaining work

Exact model joins for 103 additional forms, remaining source families
and policy applicability, and the measured RAM/speed regression.
G2/G5, G6/G7 remain open. No full guest regression sweep, compiler
change, production installation or commit. Native DAS overlay remains
separate. source_complete=false, deployment_ready=false.

### Reproduction

Prefix: HOME/tmp/gcc-das-host-v218.qWzTNH9h/prefix-v218.
Work: HOME/tmp/gcc-fp-rebind-v219.XAOkN456.
Retained F77: HOME/tmp/gcc-pdp6-fold-exec-v77.8ypu37me.
Old F115: HOME/tmp/gcc-pdp6-composed-cost-v115._6_hk1d8.
New F115: HOME/tmp/gcc-pdp6-composed-cost-v115.ikfzzci3.
New v116: HOME/tmp/gcc-pdp6-floating-price-hooks-v116.a72nv04v.
Run test-gcc-pdp6-composed-cost-v115.py and
test-gcc-pdp6-floating-price-hooks-v116.py with current private prefix.
Audit tools/audit-gcc-pdp6-floating-rebind-v219.py with --prefix,
--artifact-root HOME/tmp, --fold-root, --old-composed, --composed,
--hooks, --work (new directory), --output (new report). Manual test.
Manifests: PDP6-GCC-FLOATING-REBIND-20261206-V219.json, PDP6-GCC-FLOATING-COST-ORIGIN-20261206-V219.json, PDP6-GCC-FLOATING-REBIND-FINAL-20261206-V219.json.
Final SHA256: cbdd822048b01169bc8461d83a6e6db0158ff73f50e7b0a3a579024d073c67cd.

### Erratum (v225)

The historical FADRI 0 conversion is incorrect on Type 166: opcode
0145 is FADRL, reads AC0 and writes AC+1. Old compiled code fails
with nonzero AC0 on both models. See
GCC-PDP6-NARROW-FLOAT-REPAIR-20261206-V225.MD for the corrected
architecture-specific sequence and sampled costs. The original
evidence is retained, not an acceptance of the old conversion.

## Runtime archives and host DAS equivalence

Historical record: PDP-6 GCC runtime and current host DAS rebind (G5, v221).

### Runtime and G3

Unchanged v220b compiler. Two private V4 DAS/phase2 builds are
byte-identical. Rebuild all 20 archives using the original retained
recipes, generated-header and dependency identities. All 220 libgcc
member objects and four archives match exactly; the 16 optional
archives also match exactly (263 total member instances). Six
compiler generated tables and 72 actual G3 driver objects match v205a.
No changed G3 object requires guest execution. All four architecture/
ABI driver selections select the intended private tools and archive.
The V4 fast suite passes 16/16, including phase transport.

### Host provenance and image replay

During the first host audit, concurrent native DAS changes moved the
inherited stdin/stdout closes before acquiring the overlay descriptor.
The strict source check rejected the first run. Compare complete host
and phase2 preprocessed units from exact old/new source snapshots;
both identical. Rebuild both binaries from the new snapshot and match
both prior independent host builds exactly. This establishes host-only
neutrality; no new native acceptance is inferred. V4 scratch path
selection itself is a host-visible change already covered by the new
host build and existing fast suite. No host bypass of changed sources.

Reassemble all 263 runtime objects and compare exact v165 traces;
201 G3 fixture objects match. Reassemble and trace 669 distinct
natural assembly/object pairs (including startup). Independently
resolve and replay all 924 images/maps; the second audit binds each
to the exact selected archive members, image, map and both guest
result logs, using v220b artifacts for the 80 changed cells. Retain
156 F77 historical guest results and 96 v220b F115 results; reassemble
426 roots, independently replay 126 images/maps, both backends match.
Recompile 14 eligible v116 hook objects; same assembly/object/trace
as v219. Do not treat KA10-only hooks as PDP-6 code. Prior 16 natural
trace/384 synthetic hook outcomes unchanged. No new guest runs in v221.

### Current emitted-form inventory

| Classification | Forms |
| --- | ---: |
| Exact prior v217 normalized shape with bounded policy | 2141 |
| Pending v219 shape | 100 |
| New shape | 12 |
| Total | 2253 |

2247 linked/runtime forms plus six additional unlinked hook forms.
Eight former v217 shapes are absent; three of the v219 pending shapes
are absent; twelve shapes are new. Twenty floating and 92 other forms
still require exact price/policy joins. Do not count static linked
instances as executions or equate matching shapes with arbitrary
context timing. The 2141 retained entries preserve existing evidence,
selectors and policy, not new hardware or general-path qualification.
Two independent final join reports are byte-identical.

### Remaining work

Rebind 24 synthetic injection cases, current producer and transaction
observer provenance (especially changed packed transfers). Complete
112 pending shape joins and source-emittable/policy reconciliation.
Review residual code-size regressions; G2/G5, G6/G7 remain open.
Private prefix only; no production installation. Native DAS separate.
source_complete=false, deployment_ready=false.

### Reproduction

Work: HOME/tmp/gcc-runtime-v221.7VFGSCf8; private prefix prefix-v221.
Use das-v221, das-repeat-v221 and das-v221a exact source snapshots.
Frame evidence: HOME/tmp/gcc-frame-v220.5RpypukQ. Origin build:
HOME/tmp/gcc-task-pointer-wrap-v142d.cFmaKNjs/build-v142d/gcc.
Candidate build: frame-work/build-v220b/gcc. Run the three registered
manual scripts in order: recheck-gcc-pdp6-runtime-v221.py, audit-gcc-pdp6-host-rebind-v221.py, audit-gcc-pdp6-form-rebind-v221.py.
Runtime report runtime-v221.json, host report host-v221.json (host work
host-r2-v221), forms report forms-v221.json. The compressed host
manifest retains the exact uncompressed hash. Final manifest:
PDP6-GCC-RUNTIME-REBIND-FINAL-20261206-V221.json.
SHA256: 12354b44f05eb2544970f2e45576d3e5edfbd36d0e983f6b1ef36b317eb1ea5a.

### Static test ownership follow-up (v221a)

Pre-commit audits found 50 unregistered scripts and 12 unowned test
translation units from earlier G5 work. Register 44 actual manual
entrypoints, assign six GDB/generator helpers to their real callers,
and assign 12 companion sources to the original registered suites.
No test execution or source-bound compiler change. Both static audits
pass: 1003 scripts, zero ownership issues; 2706 matrix sources, 851
unique special entries, 101 companions, zero inventory errors.
Preserve the v221 original registry hash and record the new registry
and ownership hashes in PDP6-GCC-TEST-OWNERSHIP-20261206-V221A.json.
A source checkpoint is not a production release; parallel native DAS
and unrelated DAIMOS application work are excluded.

## Injection and marked memory requests

Historical record: PDP-6 GCC injection and transaction rebind (G5, v222).

### Qualified subject

Unchanged v220b compiler and retained v221 private host DAS, with all
20 exact rebuilt runtime archives. The v221 source snapshot is the
qualification subject, not the evolving current native DAS/DSH tree.
The first attempt correctly rejected live Makefile/source changes.
Recover the bound four source files from published commits
DAIMOS 21b1aea01695 and das 8b6bd4c71202, checking original SHA256.
Later DAS.SIXMD drift is also bound to the exact committed snapshot.
Record verification-time and publication-time live hashes separately;
no current V5 host or native acceptance is inferred. No concurrent
work was modified.

### Synthetic injection rebind

Re-run the original GDB injections, 12 split and 12 symbolic cells,
with the actual current cc1. 288 split and 576 symbol witnesses,
864 total. All probe and oracle assemblies and DOBJ objects are
byte-identical to the original qualified cells, including the
symbol storage object. Relink with current host tools and independently
replay exact extraction, DXR and map. Validate both retained guest
logs per configuration, 48 total. No new standard guest executions.

### Marked memory request contracts

| Domain | Cells | Fresh observer executions | Intervals |
| --- | ---: | ---: | ---: |
| Scalar and pair v202 | 16 | 4 | 256 |
| Wide fields v203 | 16 | 4 | 256 |
| SCmode v205 | 16 | 0 | 256 |
| Fixed/parameter/mixed SCmode v206 | 48 | 0 | 768 |
| Total | 96 | 8 | 1536 |

Bind every historical observer executable, generated source, model and
original input hashes. Retain 88 exact image/map/trace contracts; only
the eight changed O0 scalar/wide programs need new observations.
All 128 fresh marked intervals satisfy the existing exact read/write
sequence oracle. Revalidate 1408 retained intervals. Independently
compare all 96 images and maps to the v221 host replay. All 16 SCmode
negative traces remain rejected. The original v202 extra aligned
read remains reproducible in its retained trace and rejected by the
repaired contract; two v203 old negative cells (four guest results)
still have the expected failure code. No new negative guest runs.

The first independent verifier incorrectly split the fixed-parameter
variant name; recover the complete variant from the original v206
manifest, not a filename token. Both final verification runs are
byte-identical. The original observer and injection run is unchanged.
Raw GDB logs are retained with their actual hashes, not claimed
reproducible across separate host processes.

### Remaining work

Synthetic and transaction rebind closed for the finite existing grid.
Natural scalar/derived producer provenance and positive trace controls
still need current compiler binding. The 2253 current v221 forms retain
2141 existing policies and 112 pending exact joins; v222 does not
change that inventory. Current DAS V5 host changes require separate
requalification. G2/G5-G7 remain open. No compiler or assembler
change, production installation or whole regression sweep.
source_complete=false, deployment_ready=false.

### Reproduction

Work: HOME/tmp/gcc-observer-v222.oRYNEUoE. Prefix:
HOME/tmp/gcc-runtime-v221.7VFGSCf8/prefix-v221. Frame work:
HOME/tmp/gcc-frame-v220.5RpypukQ. Registered manual scripts:
audit-gcc-pdp6-observer-rebind-v222.py and verify-gcc-pdp6-observer-rebind-v222.py.
The first script verifies the exact run-time live drift and original
committed source snapshot; the verifier separately binds the later
manual drift. Original run-r2-v222, report-v222.json, verify-v222.json.
Final manifest: PDP6-GCC-OBSERVER-REBIND-FINAL-20261206-V222.json.
SHA256: 8053097de5d7373b3a8597aafc87474eda6ff3e27370aef52c971c69cdc19beb.

## Natural producers and host DAS equivalence

Historical record: PDP-6 GCC producer provenance and V5 host equivalence (G5, v223).

### Natural producer replay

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

### Positive controls

Repeat original v207 split and derived controls: 24 early splits,
48 associated final output calls, 42 derived reconstructions; exact
qualified assemblies. Repeat both v206 scalar frame-fallback controls
and all 5832 VAR/PARM/RESULT declaration probes across 12 profiles.
Every prior classifier contract matches. Positive controls prove
observer functionality, not natural production. No new guest runs.
Preserve raw GDB hashes; do not claim independent process log identity.

### DAS V5 host equivalence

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

### Remaining gates

Synthetic, transaction and existing producer provenance rebind
complete for the stated domains. Current 2253 encoded forms retain
2141 bounded policies and 112 pending joins. Close finite supported
source producers and out-of-fixture policies, then G2/G5, G6/G7.
Residual code-size issues remain open. No compiler modification,
production installation or cross-CPU regression sweep.
source_complete=false, deployment_ready=false.

### Reproduction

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

## Corrected runtime and emitted inventory

Historical record: PDP-6 GCC runtime and emitted inventory rebind (G5, v226).

### Current subject

Unchanged v225 cc1 with corrected Type 166 narrow unsigned FP
conversion. Use retained V5 host tools and original recipe/header
identities. Rebuild all 20 archives: 16 optional archives, 220
libgcc members and four libgcc archives are byte-identical to the
qualified v221 artifacts (263 member instances total). All 72
G3 compiler objects are identical. Four driver profiles select
the correct private tools and architecture/ABI archives.
No changed archive or G3 object requires a guest rerun.

### Natural and floating grids

Recompile all 924 main and supplementary natural configurations
with their original flags and include profiles. Every source and
assembly matches its v220b identity. Validate retained DOBJ, DXR,
map, extraction and both guest logs against the v221 replay.
Recompile 300 F77/F115 translation units across 126 cells; all
assemblies, retained root objects, images, maps and guest reports
match. All 2100 previous dual-model guest results remain bound;
no new guest execution is needed. No claim of fresh producer traces.
The first natural audit failed before compiling because a snapshot
path was a string rather than Path. The next stopped at the legacy
supplementary manifests without an expected field; use their original
explicit (0,0) oracle, confirmed in the three original harnesses.
The final complete 924-cell replay passes. No compiler defect implied.

### Revised emitted-form ledger

Recompile and independently assemble/trace all 14 eligible v116 hook
objects. All 14 assemblies change. The 56 former opcode 0145
instances are now FADR. Reject the old erroneous immediate forms.
Inspect actual instruction adjacency, register identity and SF
literal RH18 relocation to a zero noninstruction word; DF uses the
cleared low result AC. All 56 occurrences match the v225 sequence
contract. The linked/runtime inventory stays unchanged; the unlinked
hook domain changes. No generic normalized operand price is inferred
for the nonnormalized conversion sequence. The shared FADR AC1/AC
shape has 24 conversion occurrences and 36 linked/runtime occurrences;
only its conversion context is qualified by v225. Ordinary FP join
still pending. Three other forms are exclusively conversion shapes.

| State | Forms |
| --- | ---: |
| Retained v217 bounded policies | 2141 |
| v224 integer bounded policies | 92 |
| v225 conversion-only sequence policies | 3 |
| Pending ordinary FP forms | 18 |
| Total | 2254 |

Two erroneous 145 immediate forms removed, three new FADR forms added.
Two independent assembly/trace and ledger runs give bit-identical
reports. Current 2236/2254 have bounded policies within their respective
finite contexts; this is not full source/architectural acceptance.

### Remaining work

24 synthetic controls, 96 observer cells and current producer traces
need explicit v225 rebind. Additional tool operation for synthetic
controls was not executed (tool rejected request); no partial evidence
promoted. Complete the 18 ordinary FP forms and finite supported
source/policy coverage. G2/G5-G7 remain open. No new compiler changes,
production installation or full cross-CPU sweep. Concurrent DAS and
DSH source changes remain separate: retained exact V5 host snapshots,
not current-source acceptance. No native DAS qualification implied.
source_complete=false, deployment_ready=false.

### Reproduction

Work: HOME/tmp/gcc-runtime-v226.jozRGMB9; prefix:
HOME/tmp/gcc-floating-join-v225.zEfwlFQc/prefix-v225. Original build:
HOME/tmp/gcc-task-pointer-wrap-v142d.cFmaKNjs/build-v142d/gcc.
Candidate build: prefix parent/build-v225/gcc. Registered scripts:
tools/recheck-gcc-pdp6-runtime-v226.py
tools/audit-gcc-pdp6-natural-rebind-v226.py
tools/audit-gcc-pdp6-floating-grid-v226.py
tools/audit-gcc-pdp6-form-rebind-v226.py
Runtime: runtime-v226; natural: natural-r3-v226; floating:
floating-v226; inventory: forms-v226 and forms-repeat-v226.
Final manifest: PDP6-GCC-RUNTIME-REBIND-FINAL-20261206-V226.json.
SHA256: 651eee63167c01659740ec5328489636f93009b8fa61e3aa3af88277f184f032.

## Synthetic controls and transaction replay

Historical record: PDP-6 GCC synthetic and transaction rebind (G5, v228).

### Qualified subject

Unchanged corrected v225 cc1, exact rebuilt runtime archives and
retained V5 host tools. Bind v227 source and tool identities,
including the separately retained committed DSH Makefile and DAS
V5 snapshots. No new host or native DAS source qualification.

### Synthetic compiler controls

Repeat 12 split and 12 symbolic injection configurations with the
original GDB scripts on current cc1. All 288 split and 576 symbol
witnesses, 864 total, complete. All probe/oracle assemblies and
DOBJ objects match the original qualified cells, including the
symbol storage object. Relink and independently replay extraction,
image and map; verify 48 retained dual-model guest logs. No new
standard guest executions. Raw process log hashes are preserved,
not asserted identical across independent GDB runs.

### Transaction rebind

The complete v226 natural scan has proven the current 924 C cells
assembly-identical. Bind all 96 transaction images and maps to the
current v226 independent replay. Verify four observer executables,
generated source and adapter hashes, original input hashes and
trace contracts. Reparse all 1536 intervals: 16 scalar, 16 wide,
16 SCmode dynamic and 48 SCmode root cells. Eight formerly fresh
v222 observations and 88 older observations are now retained;
zero new guest observations. All 16 original negative SCmode
trace hashes match and their invalid request sequences are rejected.
The original scalar extra-read error is still recognized; the two
historical wide-field negative cells retain four expected failure
results. Two independent complete verifications are byte-identical.

### Remaining gates

Synthetic and transaction rebind closed for the existing finite
fixtures. Current 2254/2254 encoded forms have bounded policies;
no change to v227 timing evidence. Natural derived/scalar producer
provenance and positive metadata controls still need v225 binding.
Complete supported source-emittable paths and out-of-fixture policies,
residual size review, G2/G5 then G6/G7. Retain the current separate
DAS/DSH source freeze, no production install or cross-CPU sweep.
source_complete=false, deployment_ready=false.

### Reproduction

Work: HOME/tmp/gcc-observer-v228.vUSqJXbx. Prefix:
HOME/tmp/gcc-floating-join-v225.zEfwlFQc/prefix-v225. Artifact root:
HOME/tmp. Frame work: HOME/tmp/gcc-frame-v220.5RpypukQ.
Retained observer work: HOME/tmp/gcc-observer-v222.oRYNEoE/run-r2-v222.
Registered scripts: tools/audit-gcc-pdp6-injection-rebind-v228.py and tools/verify-gcc-pdp6-observer-rebind-v228.py.
Injection run: injections-v228, injections-v228.json. Independent
verification: verify-v228.json and verify-repeat-v228.json.
Final manifest: PDP6-GCC-OBSERVER-REBIND-FINAL-20261206-V228.json.
SHA256: 53235d24ed294341944ede26d172284ca461ecb5ea57bc84f613891103edea91.

## Corrected producer and staged DAS equivalence

Historical record: PDP-6 GCC producer provenance and V8 host equivalence (G5, v229).

### Natural producer replay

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

### Positive controls

Repeat 24 early splits (48 final output calls), 42 derived
reconstructions, two scalar frame-fallback controls and 5832
VAR/PARM/RESULT declaration probes across 12 profiles. All pass;
semantic trace and classifier results match v223, with exact
qualified split/derived assemblies. No new guest runs. Raw GDB log
hashes retained; do not claim independent process log identity.

### DAS V8 host equivalence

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

### Remaining gates

Synthetic, transaction and natural producer rebinds complete for
current fixtures. All 2254 current encoded forms have bounded
policies. Finite source-emittable producer inventory and unobserved
supported paths/out-of-fixture policies still require closure.
Review residual code size, G2/G5, G6/G7. No compiler modification,
production installation or full cross-CPU sweep.
source_complete=false, deployment_ready=false.

### Reproduction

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

## Producer floating runtime rebind

Historical record: GCC PDP-6 producer, floating and runtime word rebind v306-v307.

The private v301 compiler and its archives are unchanged. Re-run all
924 historical natural producer observers, including 376 scalar
observers, against the exact v305 source and command grid. Check
GDB and observer identities and regenerate the current recognizer.
All 924 traces pass with unchanged plain assembly, derived/scalar
event multisets, split and late alternative records. Counts:
13628 derived events, 1404 scalar events, zero early split events,
317183 late alternative events. These are bounded observations
only, not general producer reachability.

23 source-site mappings: eight backend output sites move by
69 lines, two backend scalar sites stay fixed, and 13 generated
recognizer/peephole sites are reconciled. The first mapping attempt
required byte-identical extended peephole context and rejected
renumbered generated labels. Verify the precise +1 label renaming
in the two affected local blocks, preserve predicates and
generator calls. One recognizer condition retains its return code
90 and condition despite relocated generated labels. All current
per-cell counters match after the explicit mapping.

Recompile all 300 historical FP translation units (126 cells);
all assembly hashes match. The initial invocation used an
incorrectly transcribed frame directory, corrected in r2. Reassemble
426 actual roots, including startup; retain the exact historical
assembler instruction/data traces. Independently resolve current
archive selections and reconstruct image, map, entry and normalized
forms. All 126 images/maps/forms match; verify 252 historical
AAP/SIMH reports. No FP workload selects the changed divider.
No fresh guest runs and no change to the tested FP object sizes.

Map all 263 historical archive members by member order and exported
symbol set, with exact prior trace and current body comparisons.
108 offsets move. 261 bodies are identical; two native71 divider
bodies changed. Preprocess the corrected libgcc1.s with the v301
driver flags and trace the resulting object using the retained
v221 assembler. The object hash matches both new divider members.
Runtime normalized form population changes: four additional
603 AC1 immediate TLNE forms and four additional 661 AC2 immediate
TLO forms. Both normalized forms exist in the historical price
ledger; no newly introduced normalized runtime form. This does
not qualify the exact new operand/sequence timing or all runtime
execution contexts. First FP link audit completed its per-cell
work but failed final report serialization because a hash helper
expected Path; corrected and replayed all cells in r2.

Work HOME/tmp/gcc-pdp6-producer-rebind-v306.HLQgf3GL.
Manifest PDP6-GCC-PRODUCER-FLOATING-RUNTIME-REBIND-20261207-V307.json.
SHA256 389b561518d15298077a2a04bd81bb677c8d91a29f429d97727179423cc0dc8b.
Three manual audit entries registered. Existing 36 ownership issues
unchanged. No compiler change, installation, commit or KA10
integration. Remaining strict dynamic/static contexts, FP hooks,
runtime execution and affected form/cost/ordered request joins
before resuming the incomplete v300 coverage queue.
source_complete=false, deployment_ready=false.
