# PDP-6 GCC Phase G: lowering and producers

Historical Phase G research and finite qualification, 2026-12-08 to 2026-12-09. Reported source identities, measurements and acceptance scope are retained as historical evidence. See GCC-CLEANUP.MD and the later Phase H, O2 and Os documents for subsequent compiler status. No fresh qualification is implied.

<a id="static"></a>

## PDP-6 GCC Phase G static observation and lowering replay v334

2026-12-08. Installed v322/release v325 compiler and v333 optimized
common libc unchanged. The bounded static observation domain is now
rebound to the actual compiler; this is not full G2/G5 qualification.

### Exact static replay

Replay the 64 strict, 14 static-tail and eight focused SUBREG profiles
from v309 using the installed cc1 and live DAS. Verify the frozen v279
artifact index, the original control code remaps and the historical
focused/tail reports; compare all marker streams, seed assemblies,
printer output and individual SUBREG sequences. Assemble actual current
payloads in the original wrappers. All 86 profiles match exactly.

| Domain | Profiles | Bounded records | Encoded probe objects |
| --- | ---: | ---: | ---: |
| Strict | 64 | 37952 | 58 |
| Tail | 14 | 976 | 14 |
| Focused | 8 | 1504 | 0 |
| Total | 86 | 40432 | 72 |

The 556 forced retired IMUL printer records are included in strict
counts but do not constitute reachable instructions; four literal-zero
MD guards remain excluded. Tail rejects: 104. Six strict profiles are
recognition-only. The focused profiles compare all 1504 sequences.

### Natural lowering and observation joins

Replay the complete bounded v129/v130/v132 lowering fixture matrices
with the original source/oracle bytes, both integer ABIs where specified
and the actual compiler-owned runtime selection. Compare final machine
RTL relations and stack/sibling-call markers where required. All images
agree across AAP and SIMH, all 260 new guest executions pass.

| Matrix | Configurations |
| --- | ---: |
| Compare | 16 |
| Movement | 30 |
| Remaining arithmetic/FP/block/frame | 68 |
| Stack | 16 |
| Total | 130 |

Select ten deterministic greedy-cover witnesses from the historical
natural-only observations. Recompile plain and annotated roots; all
match the exact v325 assembly/object evidence, and annotated objects
are identical to plain objects. All 34 required natural-only paths
observed. Initial witness lookup incorrectly assumed a uniform v325
cell naming convention; some cells retain the historical candidate
prefix. Correct lookup and verify source/object hashes on retry.
No target defect inferred from this test harness issue.

Join actual current strict/tail/focused markers and the 140 current
natural annotations to the exact v333 generated-code inventory. Total
64363 annotations, zero unresolved; all 450 original paths reconciled:
441 bounded current observations, four retired guards, five split-only
or zero-output dispositions. The full 924-cell natural annotation
matrix was not replayed; the ten witnesses are a deliberately bounded
cover of the missing static paths, not a global natural reachability
or allocation proof. The 130 lowering cells likewise do not prove all
104 lowering roots or all 283 original semantic obligations.

### Historical no-library guests

For the 448 tail and 138 focused guest groups verify frozen source,
objects, complete images/maps, model identities, log hashes and expected
result markers. Link the actual retained roots with live DLINK and
independently reconstruct both baseline and current images/maps.
All 586 links are byte-identical; retain 1172 historical model outcomes
including 104 intentional negative outcomes and 70392 positive
vector/model checks. These are not new guest runs. No archive selection
or installed runtime dependency in these guest images.

### Status

Five versioned testkit tools registered. Ownership audit: 1368 scripts,
zero issues. No new backend/assembler fault found in this domain.
No backend or installed file changes, no commit/push. The bytepointer
size-quality issue remains open; no optimization claimed. Actual
semantic/context qualification, dynamic rebind, ordered requests and
cost/timing, live G3 tool qualification and G6/G7 remain open.
No KA10 or full cross-CPU sweep.

Manifest: pdp10-testkit/manifests/
PDP6-GCC-PHASE-G-STATIC-20261208-V334.json.
SHA256 49d7eaa72011fd8f1144a2745a8f5f06b8eeded7e60ebaf1231bc82b0cd020a5.
Raw evidence HOME/tmp/gcc-phase-g-static-v334.57GnsGub.

<a id="natural-producer"></a>

## PDP-6 GCC Phase G natural producer rebind v346

2026-12-08. Consolidate the completed v344 detached observer batch.
The live driver selects the installed v322 compiler; all 23 historical
observer source sites are mapped by exact source context. All 924
natural C configurations and 376 scalar observer configurations pass.
The instrumented assembly and encoded annotated roots match the v325
reference. All 723985 final RTL annotations resolve against the current
generated definition table.

All 13628 derived events, 1404 scalar events and 317183 late events
match the mapped v306 observations. Both runs have zero split events.
The only normalized annotation delta is code 89 alternative zero:
72 occurrences across 12 cells change the declared length from three
to two words, reflecting the existing repair. No changed root, new
compiler defect or unresolved annotation was found.

All 924 per-cell result files and 5544 source/command/assembly/object/
annotation/trace hashes were reverified at consolidation. Current tool
and installation hashes match. No new guest execution is claimed.
Historical observer rebind is complete in the original bounded domain;
full operand/metadata, ordered request and cost joins are still open.
No new classification or installation changes.

Manifest PDP6-GCC-PHASE-G-NATURAL-PRODUCER-20261208-V346.json.
SHA256 f808b2ce33370a20db58fb7efcbb9c3775c4e92712a24793d09085f78632f2a4.
Raw report SHA256 852beee89df5ec2c6b4632126b4814b49c0e97e6f3244a7d873ecf24cb14935e.
Evidence HOME/tmp/gcc-phase-g-producer-v344.0xPaNWfV.
1385 testkit scripts, zero ownership issues. PID 30481 exited normally.

<a id="final-length"></a>

## PDP-6 GCC Phase G final printer lengths v349

2026-12-08. Reuse the historical v283 final-printer boundary observer
with the installed v322 compiler. Measure 24 historical profiles and
28 natural C cells selected by the 16 ABI/architecture/optimization
profiles and the twelve corrected annotation cells. The natural
assemblies and root objects match v346 exactly. Assemble every
observed output with the installed DAS. Check all source, assembly,
object, trace and boundary hashes at consolidation.

All 52 profiles pass. 120664 printer calls cover 168 observed code and
alternative pairs. Every final declared length equals the inline
instruction count; zero underestimates and zero overestimates. Literal
pool words are not inline words. This is a bounded sample, not proof
of every possible RTL alternative or dynamic operand. No new guest
runs, classification changes or installed file changes.

Manifest PDP6-GCC-PHASE-G-FINAL-LENGTH-20261208-V349.json.
SHA256 2ff4e5aea72810ae78f329a46a48fe517177085e7e47b21adee2489adb3859a5.
Raw report SHA256 50013e65211a97ac16e2e059cbe47a52cd1716eb5d1af3549d0172795179162f.
Evidence HOME/tmp/gcc-phase-g-length-v349.EE0W5znK.

<a id="producer-length"></a>

## PDP-6 GCC Phase G current producer and final length replay v368

2026-12-08. Frozen clean v361 compiler, rebind v349's 52 length
profiles plus four additional changed natural profiles. 119955
observed inline printer boundaries, 170 code/alternative pairs,
no under/overestimates. Exact traced vs uninstrumented assembly and
natural root object identities. The count excludes bracket literals
and is not a universal proof of encoded word lengths.

All 924 natural producer profiles observed using original derived
and source-remapped scalar observers. 704380 resolved annotations,
182 code/alternative pairs, 13628 derived events, 1404 scalar events
in 376 profiles, 297704 late events, 23 source site mappings. 620
changed roots, annotation and late-event delta cells; 226 derived
context delta cells; no scalar/split delta. Exact current annotated
objects and plain assembly verified. 6804 artifact checks, including
reparsed boundary and event records. No ordinary guest rerun.

Bounded producer/length evidence only. No classification change,
source merge, installation or full context acceptance.
Manifest PDP6-GCC-PHASE-G-PRODUCER-LENGTH-20261208-V368.json.
SHA256 7891d0b51fba5018e3dba92f9b45669dd27634f2bff86d8d93d859628d3b73e0.
Evidence HOME/tmp/gcc-phase-g-clean-v361.qpFFtRxa.

<a id="lowering-reach"></a>

## PDP-6 GCC Phase G intermediate lowering reachability v370/v371

2026-12-08. Frozen v361 source and generated definitions. Wrap the
104 existing lowering generators in a private generated-emitter
observer: original bodies and nested calls retained, return null or
nonnull logged. Reuse recorded canonical host build and link commands;
replace only the emitter object in a private backend archive. Check
actual driver selection. No production compiler or source changes.

All 1354 translation units replayed: 924 natural, 130 lowering, 300
floating. 1342 assembly files exactly identical. Twelve initially
rejected annotated assemblies differ in nondeterministic host fields
in CONST_DOUBLE comments. Normalize only the second decimal/hex field
of those comment records; require all other text identical. Independently
assemble both outputs with historical -c invocation; every affected
DOBJ equals its v364 qualified root. All executable output matches.
No target defect or new ordinary guest execution.

| Generator kind | Existing | Observed nonnull | Unobserved |
|---|---:|---:|---:|
| Expand | 82 | 60 | 22 |
| Peephole2 | 21 | 8 | 13 |
| Insn and split | 1 | 0 | 1 |
| Total | 104 | 68 | 36 |

938441 returned calls, nine null returns (null does not itself imply
failure). 4086 verified artifacts. Preserve exact per-generator counts,
source identities, existing profile guard states and unobserved IDs.
An observed return establishes bounded reachability, not all operand
contexts or correctness; unobserved does not establish unreachability.
No new classification or G6/G7 closure. Next review the residual 36
using targeted witnesses or source/guard dispositions.

Manifest PDP6-GCC-PHASE-G-LOWERING-REACH-20261208-V371.json.
SHA256 56a9964e40e528d0c8b318b6f4a18bc8716df7da40717f3e07178317e79d9fce.
Evidence HOME/tmp/gcc-phase-g-lowering-reach-v370.vt4uOghe.

<a id="lowering-residual"></a>

## PDP-6 GCC Phase G residual lowering reachability v372

2026-12-08. Frozen v361 source, private v370 generated-emitter
observer. The new C fixture tests relational, wide arithmetic,
rotation, floating conversions, narrowing, clearing, and computed
control transfer. Compile for base/PDP-6, native71/raw72 and
O0/O1/O2/Os. Observer and plain assembly match exactly in all 16
profiles. Linker images and maps are independently reconstructed;
AAP and SIMH both halt with zero test result and fail ID in all 32
runs. Revalidate source, assembly, object, trace, image, map and
both model logs.

10456 generator returns, 48 null returns (code 543, variable wide
division; ordinary fallback passes). Fourteen previously unobserved
generators return nonnull RTL: 513, 515, 516, 518, 520, 526, 538,
539, 561, 562, 565, 567, 568, 574. Combined with v371, 82/104 have
bounded successful generation evidence; 22 lack such evidence in
this completed replay. This does not establish full operand/context
coverage, final-path identity, or unreachability of the remainder.

Fixture tests/semantic/regression/gcc-pdp6-lowering-residual-v372.c;
runner tools/test-gcc-pdp6-lowering-residual-v372.py. The expanded
v373 fixture is a separate defect investigation, not part of this
successful replay. No production source/binary or classification
change. Independent verification and report identity in testkit
PDP6-GCC-PHASE-G-LOWERING-RESIDUAL-20261208-V372.json,
SHA256 676b0d918fee9edfedb9ef4eb8243101574b251d8a0903b7a165674f13b429b9.
Raw residual-r4.json SHA256
3db74b031aa2212d0623bcca7147d83b19dcd1f09dd5400251d3693c024e5e52.
Evidence HOME/tmp/gcc-phase-g-lowering-residual-v372.axyMFdkY.

<a id="system-lowering"></a>

## PDP-6 GCC v382 residual lowering replay v390

2026-12-08. Installed v382 (v389) remains unchanged. Reuse the
v370 instrumented generated-emitter source and exact host commands,
but replace its backend archive with the v382 archive before
inserting the emitter object. Verify the observer and plain-driver
selection and all installed archive/tool identities.

The original v372 and expanded v373 residual fixtures pass in all
32 architecture/ABI/optimization configurations. Observer and plain
assembly match exactly in every cell. Independent link replay and
exact qualified image/map identity permit retention of all 64
previous model outcomes, with zero new guest executions. All current
source, assembly, object, trace, image and map hashes verified.

The 14 v372 nonnull generators and five additional v373 generators
now have v382 successful witnesses. Combined with historical v371,
87/104 have bounded nonnull reachability evidence. The 17 residual
codes are 496, 497, 503, 534, 560, 577, 597, 598, 599, 601, 602, 604,
612, 617, 619, 620, 623. Earlier 1354-TU observations are historical
until rebound to v382; this is not full current-source context
acceptance, and unobserved generators are not presumed unreachable.

Manifest PDP6-GCC-PHASE-G-SYSTEM-LOWERING-20261208-V390.json.
SHA256 7bd112fda6f93330071b952607896887e5f0d5ed1e07d7be6705403c1b1d8b1d.
Evidence HOME/tmp/gcc-pdp6-system-v385.upxbrilb/lowering-v390.
No new compiler source, installed files, classification or G6/G7
acceptance changes. 1427 registered testkit scripts, zero issues.

<a id="residual-reach"></a>

## PDP-6 GCC residual generator reach and private repairs v400

2026-12-08. The user required all remaining 16 generator roots to be
reached, in addition to the defective untyped_call root 577. No CPU
integration boundary change or production installation.

### Untyped calls

Private v393 corrected byte/word save-block offsets and removed outgoing
argument alignment slack, but the original 32 cells still had failures.
v394 additionally corrected the incoming argument boundary and generic
stack-save representation (retain the complete pushdown word using the
existing representation-preserving move), and used the normal typed
return path for a declared scalar return instead of allowing an
undefined return pseudo to overwrite it at O0. Original 32 cells pass.

The dynamic fixture v395 then exposed the relocated incoming return
PC for a register/stack-split argument. The separate v396 correction
subtracts the relevant pretend argument homes, accounting for the
existing legacy-varargs adjustment. The expanded 48-cell matrix
(register-only, stack, variable sizes including zero, three stack
arguments and split wide argument/return) passes both models.

The v400 clean compiler independently passes all 48 cells, 96 fresh
AAP/SIMH runs. This is bounded evidence, not an exhaustive GNU untyped
ABI guarantee. In particular untyped returns without a declared scalar
return, indirect calls, aggregate returns, legacy varargs and other
generic stack-save users need review/targeted coverage before promotion.

### Residual generator reach

The first private host probe v397 crashed in the probe's output walker:
a single generator return is a pattern, not an instruction chain.
Corrected v398 invokes the real generated matcher with explicit
synthetic RTL windows, the pre-reload splitter and registered optab.
All 15 PDP-6-applicable residual codes reach their actual generators.
The remaining code 560 (DFSC) naturally reaches its generator on KI10;
the base/PDP-6 diagnostic must prevent such a call.

Three distinct machine-description issues were exposed:

* 503: the split of a DI memory nine-bit field used a displacement of
  UNITS_PER_WORD physical words instead of one. Use explicit word
  address arithmetic with the storage-unit metadata offset.
* 597: the peephole expected and returned a stale same-mode TRUNCATE
  expression. Match the existing equal-count UNSPEC_SHIFTRT/ASHIFT
  pattern and emit a recognized MOVE, preserving the existing pointer
  shift cancellation contract.
* 619/620: the input SKIP-and-move pattern omitted the mandatory
  scratch clobber introduced in the current move_and_skipsi definition.
  Match its scratch clobber; the replacement uses no scratch.

v399 corrected 503/597, and showed the invalid 619/620 input even
though their replacements recognized. v400 also corrects the two
scratch patterns. The actual generated recognizer and constraints
accept all positive input and output patterns in the final peephole
probe; all targeted negative controls prevent the selected generator.
The 503 split explicitly checks address +1. The 534 constructor is
reached through expand_twoval_binop and the registered unsigned optab.
Both base/native166 and both integer ABIs are tested. Code 612 is
Type166-speed-only. Four base/PDP-6 DFSC negative controls diagnose
the unsupported builtin; two KI10 compile-only positive controls
reach 560. No KI10 execution or integration claim.

The union of v391 (87), natural untyped_call (577) and v400 residual
probe (16) contains all 104 original generator codes. Of these, 103
are in the PDP-6 domain. The 15 direct witnesses are not natural-C
observations, and explicit test-window liveness is not a full dataflow
proof. No fresh guest execution of the residual synthetic sequences
is claimed. v400 needs affected source/producer/context/cost rebind
and targeted runtime qualification before promotion.

### Build and evidence

Canonical independent clean build of private source based on
550d35f51cec0c9ff89e09794f8cf0064893a6db succeeds. All 44 non-host
installation files from v389 are exact, including target archives.
Four host executables differ. Generated code/constant/flag/config
headers match v390. Installed v382 remains unchanged.

Candidate cc1 SHA256
00d61b914a70b8c5f2b60ae14ff1ef47aa971bbbe61f28875b77138958d018dc.
Patch HOME/tmp/gcc-phase-g-repair-v400.X0lexErC/source-v400.patch
SHA256 ca984645dd4aa51fb29d7ccd8dbf0c7b6ded242ff476e2ba4782c09b3ad46d01.
Manifest PDP6-GCC-PHASE-G-REPAIR-20261208-V400.json,
SHA256 6401f419e65eae6beeb97c13731337bfb5816d41582d365166a38b81e943dbea.
Evidence HOME/tmp/gcc-phase-g-repair-v400.X0lexErC.
1432 testkit scripts, zero ownership issues. G6/G7 not complete.

### Patch packaging correction v401

The first difflib patch failed git apply --check (malformed final-line
handling). Supersede that packaging artifact, not the tested sources or
binary, with the Git-generated source-v401.patch in the same directory.
SHA256 a8f885cb6d4ea23b94509e82d67947b11c4f8a3600c943b713f85dab31b4e344.
git apply --check passes; applying to a separate archived HEAD produces
all five tested sources byte-for-byte. Manifest
PDP6-GCC-PHASE-G-PATCH-CHECK-20261208-V401.json, SHA256
bb2cda45a541e040573ccb71957adc5c7b1e0f3497656b46a6b4738fa1cebf53.

<a id="current-family-producer"></a>

## PDP-6 GCC Phase G current family and producer rebind, V550

Installed V531 (091065d4) remains unchanged. V537 reproduces all 48
dynamic profiles, 5104 accepted observations and 80 rejections;
all sequence bytes agree with V500. V548 binds 4432 direct result
contexts, including 4306 ordered data request contexts and 126
no-data-core policy contexts, to the current compiler. The 672
elision observations retain their separate disposition. Retain
136 prior model runs from V537; the other direct-context evidence
is retained via the V535/V536 anchored reports, not counted as new
guest runs.

V538 observes 119955 final-printer boundaries in 56 profiles,
without under- or overestimates. V541 accepts 540 integer cases
and rejects 24 retired DIV cases. V542 observes all 1386 corpus
translation units; 963173 generator events match V489 per cell.
V543/V545/V546 supply the residual directed, untyped ABI and DIV
dispatch evidence: 176 fresh passing model outcomes. All 104
generator roots are accounted for (103 PDP-6, one KI10-only DFSC
with pre-KI10 negative controls).

V539/V549 replay and join all 924 producer profiles. Compare
V521 and V502 intermediate events after remapping their 23 sites
to the current source, not merely by final object identity.
All 703420 annotations, 13568 derived, 1404 scalar and 297224
late events match; no split events. Scalar observer scope remains
376 profiles. The natural-root cost ledger retains 1673 forms,
802618 instruction instances, no unmatched exact words/instances.
Resident words and AAP steps remain 3446021 and 193085149 across
the corpus; this is not physical hardware timing.

V547 regenerates the source inventory: 630 definitions, 625
codes, 64 target profiles, three inventory negative controls.
V548 preserves all 508 obligations and rejects omitted,
duplicate and stale-definition rows. The 121 dynamic roots now
have explicit historical V321/V322 family references: 21 have
current direct result contexts, 37 have current natural
annotations only, and 63 have historical family evidence only.
Historical evidence is not silently relabelled current or
accepted. All 283 semantic shared family references remain.

The broad static GDB replay V540 was intentionally stopped after
six exact profiles (count and logic); full static rebind remains
open. V544 failed on an obsolete private prefix pathname; V546
corrected the harness and passed. No compiler defect observed.
No new full guest sweep. The next work is review of applicable
shared EA/operand/cost policies, historical family and static
identity rebind, and completion of G6/G7. All qualification flags
remain false; no KA10 readiness claim.

Manifest PDP6-GCC-PHASE-G-CURRENT-FAMILY-PRODUCER-20261209-V550.json
SHA256 e0b6b32ccc10973ec564efc75164ac4586d7b1596b2efa6168944df37c27d837.
Evidence HOME/tmp/gcc-phase-g-rebind-v537.NOtKEhRf.
Testkit 1542 scripts, zero ownership issues. No active batches.
