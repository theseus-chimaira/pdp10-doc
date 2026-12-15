# PDP-6 GCC Phase G: qualification

Historical Phase G research and finite qualification, 2026-12-08 to 2026-12-09. Reported source identities, measurements and acceptance scope are retained as historical evidence. See GCC-CLEANUP.MD and the later Phase H, O2 and Os documents for subsequent compiler status. No fresh qualification is implied.

<a id="consolidation"></a>

## PDP-6 GCC Phase G consolidation v330

2026-12-08. Installed v322, release v325, compiler source e18fc827.
GCC HEAD 6a0dc378 changes only stdio build/source consolidation since
that compiler release. No compiler backend or installed file changed.

### Completed checks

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

<a id="clean-delta"></a>

## PDP-6 GCC Phase G clean candidate and incremental delta v354/v355

2026-12-08. Clean isolated HEAD 6a0dc378 with the exact v353 pointer
optimization. The first build lacked intentionally untracked generated
configure scripts; the second failed with the default modern host
C dialect. The third uses canonical regenerated configure files and
existing build.sh host flags. Full all-gcc succeeds without modifying
host or target source to suppress those failures. Stage only cc1 in
the private prefix. No installed files changed.

All eleven generated pattern files match v322 exactly, as do the
four newly built libgcc archives (220 members). All fourteen rebuilt
runtime archives are byte-identical to the private v353 experiment.
The 924 natural C assemblies from the clean compiler and v353 match
exactly. Compare each current root with v348. Preserve 304 exact
root/image/map/model results (608 outcomes). Independently link and
execute the remaining 620 images on both models (1240 PASS). The
classified pattern definitions remain unchanged.

Aggregate resident words decrease from 3466813 to 3447743, AAP steps
from 194506488 to 193185829. Four O2 stack-pointer-insert cells grow by
two words and eight steps each; the source pointer is a literal and
changed allocation produces one extra register move in each of two
functions. 28 individual cells have increased step counts, including
those four. Record these as cost tradeoffs, not semantic failures.
These aggregate counts are not a single program's footprint or
elapsed time. The eight optional heap/stdio archives retain v353's
196-word aggregate reduction relative to corrected v322.

All 96 historical packed/SC request images changed and were replayed
with the original independent address-relative oracles and exact
observer binaries. All 1536 marked intervals and 4464 ordered target
requests pass; 96 injected extra-read controls reject. Ordinary guest
outcomes are already included in v354, not new ordinary runs here.

At consolidation verify 9528 artifact checks, including root source,
both assemblies, two assembler objects, trace, model image/map/logs,
and request artifacts. Extract 59 previously unjoined normalized
form keys from actual linked code: 578 distinct exact words in 6039
occurrences. Preserve classification; these are delta timing/context
obligations, not newly defined machine patterns. Some forms use a
previously unobserved emitted opcode in the natural corpus (HLLM),
whose generic halfword semantics already exist. Full affected context,
price, deployment and acceptance remain open. No source merge or
installation yet. 1398 testkit scripts, zero ownership issues.

Manifest PDP6-GCC-PHASE-G-CLEAN-DELTA-20261208-V355.json.
SHA256 f6bf5922340d892625e555ca6cec2b533ff3897409fd1c834c50682305149d1f.
Evidence HOME/tmp/gcc-phase-g-clean-v354-r3.jcIErC48;
HOME/tmp/gcc-phase-g-request-delta-v355.NhdXhkiG.

<a id="clean-context"></a>

## PDP-6 GCC Phase G frozen clean build and context delta v361-v364

2026-12-08. Freeze the v359 backend; build from clean HEAD 6a0dc378
and exact candidate source using the canonical host flags and configure
regeneration. Host linker temporarily waited for I/O, then completed.
Stage only the clean cc1 in the private prefix. No installation changes.
All 11 generated pattern files and four rebuilt libgcc archives exact
v354, all 14 separately rebuilt runtime archives exact v359.

All 924 natural assemblies and root objects match v359, preserving
1848 previously qualified model outcomes with identical tool and
library identities. All 300 floating-point translation units in 126
cells match their anchored v226/v306 assembly references. This is
assembly evidence, not fresh execution or a complete FP runtime image
join for all historical hooks.

The initial v362 lowering harness used -F -C -O instead of the original
p10run assembler invocation -c. This caused spurious object differences
and unnecessarily ran changed images. v364 restores the exact original
assembler command and verifies the historical root, startup objects,
model reports and selected libc identity. Independently link and compare
current DXR/map. Preserve the original expected markers (exit-only or
exit and fail_id). 118 objects/images/maps are identical; 12 changed
images (six indexed-bitfield and six short16 pointer-scaling cells)
pass on AAP and SIMH. 236 retained and 24 fresh model results. All 130
lowering cells pass. 4306 artifact checks at consolidation.

This is incremental evidence under frozen classification, not new
pattern classification or complete proof of every lowering root.
No target defect observed. Internal producer/length/context joins,
remaining cost acceptance and deployment are separate open tasks.
No live source merge or installation. The v363 length batch is not
part of this completed report.

Manifest PDP6-GCC-PHASE-G-CLEAN-CONTEXT-20261208-V364.json.
SHA256 32337c783672fbc4c05d3fdf545520fd2c59f9c73eaeb9de27b2f7e1d40d41e5.
Evidence HOME/tmp/gcc-phase-g-clean-v361.qpFFtRxa.

<a id="corpus-cost"></a>

## PDP-6 GCC Phase G measured corpus cost ledger v366

2026-12-08. Frozen clean v361 compiler, compare all 924 natural C
configurations with v348 installed reference. Check exact image/map
and both model logs, decode resident TEXT/DATA/BSS from actual DXR
headers, obtain AAP step counts from verified result logs. No new
guest execution or target changes. Initial serialization failed
because an archive-size list shadowed the argument object; corrected
and reran all checks. No target defect.

| Optimization | Resident word delta | AAP step delta |
|---|---:|---:|
| O0 | -9262 | -552244 |
| O1 | -2784 | -204766 |
| O2 | -4220 | -389049 |
| Os | -3402 | -246716 |
| Total | -19668 | -1392775 |

Totals: 3466813 -> 3447145 resident words; 194506488 -> 193113713
steps. 588 smaller, zero larger; 572 fewer steps, 16 more. All
16 slower profiles also save RAM: aggregate -220 words, +35940
steps, three packed fixture families. Record every row separately.
RAM-first preference favors these tradeoffs but does not automatically
constitute G6 acceptance. Step counts are not elapsed runtime or
complete nominal IT0 timing. Corpus sums are not one application.

Eight corrected heap/stdio archives save 196 words against corrected
v322, but are 482 words larger than historical installed archives.
Do not confuse those two baselines. Deployment and full cost/context
acceptance remain open. No classification or installation changes.

Manifest PDP6-GCC-PHASE-G-CORPUS-COST-20261208-V366.json.
SHA256 eef4b8ba1532b3774b495be7cf8e3ea0584d70e7451855a2324a3099163a71a4.
Evidence HOME/tmp/gcc-phase-g-clean-v361.qpFFtRxa/cost-v366.json.

<a id="acceptance-index"></a>

## PDP-6 GCC Phase G acceptance evidence index v369

2026-12-08. Index, not a completed G6 acceptance ledger. Anchor
all 508 original obligations to current exact MD definitions and
frozen v361 generated artifacts. All 283 semantic original IDs match
bounded v341/v343 groups, with exact current code/alternative mapping.
Dynamic and lowering domain evidence labels do not imply per-root
oracle identity. Preserve all 450 static-path dispositions separately.

| Original group | Total | Final annotation | Length sample | Both |
|---|---:|---:|---:|---:|
| Semantic | 283 | 2 | 10 | 1 |
| Dynamic | 121 | 49 | 49 | 42 |
| Lowering | 104 | 0 | 0 | 0 |

Semantic counts require exact alternative identity, not merely an
observed code with a different alternative. Dynamic/lowering counts
are code-level joins. Final-output absence is not evidence that a
path is unreachable: lowering includes 82 expands, 21 peephole2
and one insn_and_split. Static and bounded machine result evidence
remains valid in its documented domains. All 508 full acceptance
flags remain false; this does not mean 508 separate new tests.
Remaining guard/operand/metadata, intermediate producer, observable
request and timing joins must be supported or explicitly disposed.
Preflight rejected an incorrectly transcribed v336 digest; corrected
against the existing report. No new target defect, classification,
source merge or installation. G6/G7 remain open.

Manifest PDP6-GCC-PHASE-G-ACCEPTANCE-INDEX-20261208-V369.json.
SHA256 6619e9e2310ccd4574f358f9495b5bef1b65d1d6815268bf4571d503d3d10dbf.
Evidence HOME/tmp/gcc-phase-g-clean-v361.qpFFtRxa/acceptance-index-v369.json.

<a id="system-clean-corpus"></a>

## PDP-6 GCC installed v382 clean build and corpus rebind v391

2026-12-08. Independently build consolidated source commit
550d35f51cec0c9ff89e09794f8cf0064893a6db from git archive, using the
canonical build script and an isolated copy of the live prefix. No
installed compiler, library or tool changes.

All eleven generated backend files and all four libgcc archives are
byte-identical. Of 48 installation files in the v389 manifest, 44 are
exact; the four host executable differences are gcc, cc1, collect2,
and tradcpp0. The independent clean cc1 and installed cc1 have
different hashes. Loadable cc1 sections have identical sizes and
addresses. All 31 changed text bytes are in 29 RIP-relative LEA
instructions referencing identical strings or absolute source paths
with the same basename. The build-id and rodata also differ; do not
claim a byte-identical host binary or exhaustive rodata attribution.
All six architecture/ABI selector checks pass.

Reconstruct the original v382 backend link exactly before substituting
the generated-emitter observer. Recompile all 924 natural, 130 lowering,
300 floating-point and 32 residual translation units through the live
driver, the independent clean driver and the observer. All 1386 cells
pass. 1374 assemblies are exact; the 12 known host floating-point debug
annotation differences are object-identical after independent assembly.
There are no changed target objects. 963845 observer events are recorded.
The 87 historical nonnull generator witnesses are now rebound to the
installed compiler. The remaining 17 codes are 496, 497, 503, 534, 560,
577, 597, 598, 599, 601, 602, 604, 612, 617, 619, 620, 623.

This is a current-compiler equivalence and bounded reachability result,
not exhaustive operand/context qualification. The producer/context/price
joins and residual supported-domain dispositions remain open. No new
guest runs were needed for the identical-object corpus.

Manifest PDP6-GCC-PHASE-G-SYSTEM-CLEAN-CORPUS-20261208-V391.json.
SHA256 dd3eae5751a4d8416282ebbeaa3dc9eec79984c9b57628f91f747b6ee8d14991.
Evidence HOME/tmp/gcc-phase-g-clean-v390.JdS98zgT.

<a id="abi-corpus"></a>

## PDP-6 GCC private v403 untyped ABI and corpus qualification v408

2026-12-08. Continue from v400/v401. The installed v382 compiler and
all production files remain unchanged.

### Extended ABI evidence

The v402 fixture tests indirect integer and DF returns, GNU untyped
void wrappers, register-returned structures, legacy varargs forwarding,
and nested VLA/alloca scopes. v400 passes indirect integer/DF/void
checks, legacy forwarding and stack-save checks in all 16 profiles.
The three-word aggregate fails in all 16 profiles, on both models.
Ordinary direct calls pass. The ABI permits four return accumulators,
but apply_result_size previously stopped before TImode, allocating only
two words for AC1/AC2.

v403 uses word_mode for each physical result register from AC1 through
pdp10_retregs, preserving arbitrary representation bits, and handles a
BLKmode register result using the integer-mode selection from ordinary
returns. No change to the ABI, no restriction on aggregate calls.
v403 passes the 48-cell v402 matrix. v404 adds four-word register
returns and five-word caller-memory returns with a stack argument.
The original 48-cell and expanded 64-cell matrices both pass, 224
fresh AAP/SIMH runs. The 64-cell matrix also passes with the v405
generator observer, 128 additional model runs. All 48 untyped-call
profiles reach 577 (two, four or one invocation per fixture); the
16 stack-save-only profiles do not invoke it. Observer and plain
assembly identities agree in every cell.

### Rebinding the corpus

Build an observer from the exact v403 backend archive and v400
generated emitter, not from stale instrumented v382 output. Prove the
unmodified link reproduces the v403 cc1 hash. The initial replay
preflight had a Path/string concatenation error and then incorrectly
required the separately rebuilt host driver to have the installed
driver hash. Correct both checks; retain exact target file and tool
identities and verify compiler selection. Replay succeeds.

All 1386 translation units pass. Against installed v382:
1354 assemblies exact, 24 differing assemblies with identical objects,
eight changed objects, all nested VLA profiles. Observer/plain:
1374 exact, 12 debug-only object-identical. All eight changed VLA
objects independently run on both models (16 fresh checks), and the
executed objects match the replay objects byte-for-byte.
All 87 former generator observations remain; repaired 597 now
occurs naturally, yielding 88 nonnull codes in the corpus.
963893 observer events. All unchanged object evidence may be retained
subject to the original link/dependency identities. No blanket
performance equality is claimed for changed VLA objects.

### Directed residual reach

v407 rebuilds the directed RTL observer on the exact v403 archive,
proving its unmodified relink. All positive inputs/outputs recognize
and constrain, the 503 split explicitly addresses word +1, all
targeted negative controls pass, and the 534 optab is invoked.
15 PDP-6-applicable residual codes observed in the host probe;
612 remains native166-speed-only. Four DFSC rejection controls
and two KI10 compile-only positive controls pass.

Union of 88 corpus codes, 577, and 16 residual codes (597 overlaps)
is 104/104, now all bound to the same v403 compiler. 103 apply to
the PDP-6. The synthetic matcher windows have not yet been executed
as generated target programs; host recognition is not guest semantic
qualification. Further operand/context/price joins and G6/G7 open.
The 368 runs above count the final original/expanded/observer and
changed VLA matrices; the earlier 96-run v403 matrix is additional
development evidence, not included in that count.

### Source and build identity

v403 replaces only builtins.o in the v400 clean backend build.
The canonical clean rebuild of the entire v403 source is still pending.
Git-generated source-v408.patch applies to archived 550d35f5 and
reconstructs all five tested source files exactly. No source commit
or system promotion yet.

Candidate cc1 SHA256
6ecc96ef636724c34aed99ef949ac54f8f69dc6fedb89068d438ca075095937e.
Patch HOME/tmp/gcc-phase-g-repair-v403.e2gmCESX/source-v408.patch
SHA256 f9fe7aa8a47b6a3f15a20824c0513cddf8b3e7dcd52002e5ceedb444c07eb076.
Manifest PDP6-GCC-PHASE-G-ABI-CORPUS-20261208-V408.json
SHA256 4d4703abd8874ddd879fcf4892afda4348e3ff84a0ac0b851b7258e29d0d2424.
Evidence HOME/tmp/gcc-phase-g-repair-v403.e2gmCESX.
1437 testkit scripts; zero ownership issues.

<a id="current-evidence"></a>

## PDP-6 GCC Phase G current bounded evidence, V457

System compiler remains installed v429, source commit
f268c7a277750d5d088bd3b58afc1484a530913b, cc1 SHA256
a29a058cd279d1f4922ec9b9fb6bfb11fcd248238c0552dcaebc0ed65bf6656f.
All 48 installed deployment files and GCC replay tools match V444.
The independently updated KCC executable is excluded from this
GCC-only rebind; no current KCC qualification is implied.

### Completed evidence

- V448: 924 natural producer profiles, 704380 annotations, 182 final
  code/alternative pairs, 13628 derived, 1404 scalar and 297704 late
  observations. 23 source sites mapped. After code 187 alternative
  renumbering and generated-label normalization, all observed
  annotation, derived, scalar, split and late contexts match.
- V455: 56 final printer profiles, 119955 boundaries, 170 pairs,
  zero length under/overestimates. Exact unmodified compiler relink
  before private instrumentation; enabled/disabled objects match.
  35 independently captured GDB boundary files match exactly.
  The known VLA stack repair explains the one historical object change.
- V450: all 924 natural root objects, independently reconstructed
  linked images and maps identical to the selected qualified results.
  Retain 1848 model outcomes. Aggregate resident words 3447145,
  versus 3466813 historical; AAP steps 193113713 versus 194506488.
  Deltas -19668 words, -1392775 steps. These are corpus sums, not
  peak process RAM or physical elapsed-time measurements.
- V452: 96 current packed/SC images, 1536 marked intervals and 4464
  ordered requests. All independently predicted request sequences
  match; 192 extra/missing-request negative controls rejected.
- V453/V454: 803698 natural-root instruction instances in 1673
  normalized forms. Initially 12 exact words (60 occurrences in
  28 cells) lacked bounded price joins. All now joined: 9 indexed
  MOVEI words and 3 HRLI words, 1161 isolated timing samples and
  identical repeats, 2322 positive guest checks, 32 model outcomes
  including expected negatives, five negative controls. The scan
  concerns natural roots, not all selected archive instructions.
- V456: preserve all 508 original obligations and 450 historical
  static paths (449 current, one retired). Exact current source,
  object, image, report and artifact identities checked. Current
  final annotation/length observations by obligation: dynamic
  49/50 (43 both), semantic 2/10 (1 both). Lowering generators
  are not final printers; their 104 reached roots (103 PDP-6)
  retain separate evidence. Static paths: 95 annotation, 82 length.
  Cell-level co-occurrence with cost/request evidence is not an
  exact instruction-level join.

### Qualification boundary

No new compiler defect, source change or installation in this
checkpoint. Early producer mapping attempts V445-V447 rejected
renumbered generated labels before replay; V448 normalizes labels
and retains source identity. V451 incorrectly parsed fixed-parameter
case names; V452 corrected the harness. V449 GDB replay was stopped
after 34 completed profiles and a 35th boundary file, superseded
by V455. V456 consolidation corrected optional scalar deltas and
distinguished implicit alternatives from the retired DIV path.

All acceptance flags remain open: remaining individual operand,
effective-address, alias, result-preservation, producer, request
and timing/context joins require explicit evidence or justified
supported-domain exclusion. This is not G5 closure, G6 acceptance
or G7 release. No new full PDP-6 sweep; no KA10 work yet.

Manifest: pdp10-testkit/manifests/PDP6-GCC-PHASE-G-CURRENT-EVIDENCE-20261209-V457.json
SHA256 65f46933251d3bd965f43c499a1117f846dc8793d7d4033dffd4fd8b524571ce.
Evidence in HOME/tmp/gcc-phase-g-coeff-v429.qjdCU8Vz.

<a id="final"></a>

## PDP-6 GCC Phase G final finite acceptance (V586)

2026-12-09. Phase G is complete in the supported finite V54
PDP6/base domain. V570 remains installed, source commit
db4f7b080241dfd96e2092cfef2bece3116a1eb9.
No further whole compiler/guest sweep. KA10 has not been started.
The final cross-processor release remains separate.

| V54 criterion | Disposition |
| --- | --- |
| Source inventory | 630 definitions: 533 supported candidates, 91 excluded, six metadata; 508 original root references |
| Emitted forms and applicable bounded policies | 553 dynamic forms, 450 static dispositions, V580 residual timing policies, zero unresolved enumerated reference rows |
| Shipped runtime and host DAS | 263 members; V218 host requalification, V345/V347 inventory, V582/V583 delta for eight changed members |
| Identities and omission controls | V572 installed/source/tool hashes, V531-to-V570 object identity, nine retained V567 negative controls including stale definition, omitted form and unsupported opcode |
| Finite unresolved domain | Zero; V586 computes the current bounded gate instead of the historical always-false exhaustive flag |

V584 remains the bounded family/reference acceptance, not a proof of
arbitrary numeric states or universal exact timing. Historical G1-G4
family evidence is retained; no new individual G1-G4 roadmap fixture
sweep. G5 and G6 each have nine requirements and 16 complete matrix
profiles, 64 AAP/SIMH outcomes in total. V586 rechecks their artifact
identities. Earlier pre-KA10 tasks A-E are closed by V55-V59; native
floating Task F is closed in its F9 domain by V120, with the V73
architecture selector and current V568/V572 narrow floating rebind.
Native DAS overlay execution and final all-CPU acceptance are not
included in this compiler-facing gate.

### G7

The focused matrix spans base/pdp6, 71/72, O0/O1/O2/Os. The current
natural image corpus has 924 successful retained configurations:
236 O0, 176 O1, 256 O2, 256 Os. All four levels occur in every
CPU/ABI profile. Of 256 source/ABI/CPU groups, 176 have all four
levels, 60 have three, and 20 have two. This is the documented
focused matrix, not a claim that every possible cell was run.

The V571 raw status field compares to the older V429 corpus.
Its 16 OBJECT_CHANGED entries are already accepted V493 repairs,
not new V570 changes. V586 compares all 1386 cells directly with the
V531 V534 corpus and the V542 observer binding: 1374 assemblies
identical, twelve differing assemblies independently reassembled
to identical objects. All 924 natural assembly identities match.
V450 plus the 16 V493 changed links reproduce the current V531
producer object hashes, 3446021 resident words and 193085149
retained AAP steps. No new guest execution is implied.

V586 initial harness run incorrectly expected ten rather than nine
negative controls; corrected to the actual bound set. The final
gate passes. No GCC, DAS or AAP production change, installation
change or commit. V586 explicitly separates Phase G completion
from final release readiness.

### Next phase

Phase H optimization quality is a separate user-defined stage.
G7 correctness has no inter-optimization-level performance ordering
requirement. See GCC-CLEANUP.MD and the V587 baseline.

Manifest: PDP6-GCC-PHASE-G-FINAL-20261209-V586.json
SHA256 d58018db75a135b61a335ed7a10a847b3f508fedc3c2f31fd9f8b8c6b0a8f2fc.
