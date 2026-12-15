# GCC PDP6 PACKED ACCESS

Historical GCC/PDP-6 packed layout, field addressing and lowering research from 2026-12-05 to 2026-12-07. Original experiments, source identities, measurements and qualification limits are retained. These are historical results, not current compiler release acceptance.

<a id="packed-volatile-array"></a>

## GCC PDP-6 volatile packed array and parameter lowering (G5a3d5e, v188a)

### Defect and repair

The v187c volatile continuous-record guard recognized a named record
but not a named array of continuous records, nor the already proven
memory-home PARM_DECL. Thus scalar fields could return to generic
storage-unit lowering and the late split-store helper. For a 54-bit
record, a[1].word needs a 9/27-bit split rather than the 27/9-bit
split of a[0].word. The old compiler used the same split for both,
and reread the destination to return the assignment value.

Change only pdp10_packed_access_ref in expr.c: inspect the record
element type of a named array root, and admit local scalar VAR_DECL
and PARM_DECL roots already accepted by the coordinate walker.
Preserve existing indirect continuous-record and SCmode exceptions.
The coordinate walker supplies the constant bit origin, dynamic
byte strides and the parameter memory-home proof. No new volatile
pair, register aggregate or extended-address support.

### Qualification

Three new fixtures: gcc-pdp6-packed-volatile-array-v188.c,
gcc-pdp6-packed-volatile-param-v188.c and
gcc-pdp6-packed-volatile-grid-v188.c. Cover constant/dynamic array
indices, a postincremented index evaluated once, volatile by-value
parameters, two-dimensional automatic and static arrays, member-only
volatility, boundary values, assignment results and neighbor guards.
Five old control links reproduce failure markers 2 (array O0/O2/Os),
1 (parameter O2) and 2 (grid O2) on both models.

364 candidate exact independent image/map links and 728 AAP/SIMH
guest results pass. All 316 historical caller assembly hashes match.
48 new cells, both architectures/ABIs and O0/O1/O2/Os.
Actual old emitter traces: 74 calls in five profiles, 36 late split
calls including 18 AC0-source stores. Final new fixture traces:
416 calls in 48 profiles, no late split or reconstructed field
calls. Normal and traced assembly agree.
All 32 constant-index assignment functions use exactly two
expected DPBs and no destination reread. This verifies the actual
physical selector, not merely a guest read-after-write agreement.

All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce semantic and rebase manifests.
The audits revalidate existing execution records, not another full
guest run.

Natural nested split-store AC0-source collision and derived address
reachability still need qualification. Other metadata/fallback,
alias/interference, pair operands, exceptional RTL and G2/G5-G7
remain open. No full cross-CPU sweep, measured RAM/speed claim,
production install or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-volatile-array-v188.nLJBW3G3/prefix-v188a.
Original source: before-v188-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-VOLATILE-ARRAY-FINAL-20261205-V188A.json.
SHA256: eb1e17d9a49d821844ac8576ae18f08fdbef7f8b77111a2664e30795a1e95e4e.

<a id="packed-volatile-pair"></a>

## GCC PDP-6 volatile and memory-home D-format pairs (G5a3d5m, v196a)

### Defect and repair

The v195b mixed-stride D-format fix did not admit volatile named
or word-addressed indirect pair fields, or memory-home parameter
pairs. Two natural regressions reproduce failures in the original
compiler. gcc-pdp6-packed-volatile-pair-v196.c fails exit 1,
fail_id 3; gcc-pdp6-packed-param-pair-v196.c fails exit 1,
fail_id 2, at O0/O2/Os on both PDP-6 models.

Changes are confined to expr.c. Admit DFmode pairs to the existing
memory-home parameter and volatile continuous/word-addressed root
guards, retaining local-address, actual memory-home, physical
coordinate and stride checks. Preserve volatility on fresh MEM
copies at the static pair store and both static pair load consumers,
not just SCmode. Dynamic lowering already propagates the flag to
its physical slices. Other newly admitted pair modes remain
excluded. No new runtime helper, ABI, MD definition or late
scratch workaround.

An initial source edit assertion found two identical load consumers
rather than one and stopped before writing the source. Both consumers
are handled by the final change.

### Qualification

572 candidate exact independent image/map links and 1144 AAP/SIMH
guest results pass. All 540 historical assembly identities match.
32 new configurations, both architectures/ABIs and O0/O1/O2/Os.
Six old negative control links and twelve guest results reproduce
the original two failure markers.

The volatile fixture uses the existing 24-word representation
oracle with a volatile enclosing array and volatile indirect pointer.
It verifies the complete layout after each update, including adjacent
fields and unselected elements. The parameter fixture checks
nonvolatile and volatile by-value enclosing records, dynamic
indices, postincrement exactly once, five finite double values,
guard fields, assignment results and preservation of the caller.
All 16 volatile raw-word configurations pass.

Twenty static final RTL function checks across the four O2
architecture/ABI profiles bind MEM/v:SI occurrences: put eight,
get four, indirect eight, plain parameter zero, qualified parameter
twelve. These are counts of static RTL references, not dynamic bus
transactions or a proof of minimum memory accesses. The existing
pair helper processes two limbs separately: a crossing pair can
read or update its middle physical word twice. Optimization of this
path and exact volatile physical access semantics remain open.

Six old traces contain 24 field-emitter calls, and 32 new traces
contain 128. Neither cohort enters the late split helper or
derived/nested reconstruction. Normal and traced assembly agree.
The dynamic physical-slice lowering also emits ordinary word
operations outside the traced helper.

All 20 archives and all 263 member instances source-rebuilt
byte-identically; 72 G3 objects recompiled identically. Actual
MD inventory retains 568 definitions, 563 generated rows, 64
profile states and six unchanged generated tables. Two retained
audits reproduce semantic and rebase manifests byte-for-byte.
They do not rerun guest execution.

### Remaining scope

Mixed-stride SCmode, other pair layouts, shared middle-word
access minimization, natural nested-memory AC0 interference and
derived-address reachability remain open. Constant-coordinate
volatile propagation is changed consistently, but the new
fixtures focus on dynamic accesses; no exhaustive qualification
of all static volatile layouts is claimed. Remaining scalar
metadata, frame fallback, alias/interference, exceptional RTL
and G2/G5-G7 open. No full cross-CPU sweep, measured RAM/speed
claim, production install or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-volatile-pair-v196.RCR84OqQ/prefix-v196a.
Original source: before-v196-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-VOLATILE-PAIR-FINAL-20261206-V196A.json.
SHA256: 04f8eb4beb5fc46909ad7fcdbce5437fcc2748104cd652c369f27b89bcce1342.

<a id="packed-sf"></a>

## PDP-6 GCC packed SF fields and 36-bit RTL constants (v197b)

### Defects and repairs

The v196a packed-coordinate recognizer excluded SFmode. A 54-bit packed
record with a single-precision field and two nine-bit guards failed the
mixed-stride oracle at O0/O2/Os on both PDP-6 models (exit 1, fail_id 3).
In expr.c, admit only full-width nonextended SF fields and use the
existing physical word/byte-coordinate and scalar slice helpers. Convert
the assignment operand to SFmode before reinterpreting its bits. Preserve
volatile MEM attributes and return the stored representation without an
extra read. No new runtime helper or ABI change.

The first candidate v197a passed the mixed-stride controls but failed
optimized constant assignments in the broader root test. The generic
REAL_VALUE_TO_TARGET_SINGLE path discarded the low four target bits;
integer reinterpretation also assumed a 32-bit host chunk. The inverse
reader supplied only two 16-bit pieces to the PDP-10 decoder. In real.c,
pack and decode the entire 36-bit SF representation, clearing padding;
in emit-rtl.c, use the actual destination width for constant extraction
and require an exact round trip before representing an integer word as a
floating constant. This fixes the conversion rather than suppressing
optimization. The host long must hold 36 bits; the tested host is LP64.
Noncanonical arbitrary encodings are not newly qualified.

### Qualification

- Three new independent fixtures in pdp10-testkit, 48 configurations:
  base/PDP-6, 71/72-bit integer ABI, O0/O1/O2/Os. 96 fresh guest PASS
  results (AAP and SIMH). Three v196a negative controls, six expected
  guest failures. The tests include named and indirect roots, volatile
  storage, by-value parameters, local and continuous packed storage,
  postincrement, adjacent-field guards, known exact SF encodings and
  both constant reinterpretation directions.
- Recompiled all 572 v196a historical configurations; their assembly
  identities match exactly. Retained 1144 previous execution results
  after validating historical artifact hashes and unchanged driver,
  assembler, linker, emulator, library and recorded source identities.
  No claim of fresh execution for those 572 configurations.
- Source-rebuilt all 20 runtime archives (263 member instances), using
  the recorded recipes; identical bytes. Recompiled 72 G3 objects and
  checked six generated compiler table hashes; all identical.
- The bounded v196a source ledger did not include emit-rtl.c or real.c.
  Bind the old emit-rtl.c to the committed baseline and old real.c to
  the v120 floating manifest. Both current identities are recorded.

Candidate: HOME/tmp/gcc-packed-sf-v197.nauzWRgi/prefix-v197b.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-SF-FINAL-20261206-V197B.json.
SHA256: 287d3215f8eed03d9554e9595a04db383558e14dfcc71cfc7a905a5c412d8bec.

The repair is qualified within the tested domain. Mixed-stride SCmode,
other pair layouts, repeated middle-word accesses and exact volatile
transaction semantics, natural AC0 interference, derived-address
reachability and remaining G2/G5-G7 coverage are still open. No measured
RAM/speed improvement, production installation or commit; full
cross-CPU and final ledger qualification remain deferred.
source_complete=false, deployment_ready=false.

<a id="packed-pair-access"></a>

## PDP-6 GCC shared-word packed pair accesses (v198b)

### Repair

The previous implementation lowered a crossing 72-bit floating field
as two independent 36-bit slices. A volatile load therefore read its
middle physical word twice, and a store performed two preserving
updates to that word. This also generated unnecessary instructions.

The common expr.c pair helper now reads the first two physical words
once, reads a third only for a nonzero residual position, and assembles
both result limbs from the same middle word. Stores preserve only the
boundary words; they construct and overwrite the complete middle word.
Aligned pairs access exactly two words. Source limbs are captured
before any destination write. The original DFmode and SCmode admission
guards remain unchanged, and no new ABI or runtime helper is added.

### Qualification

The new gcc-pdp6-packed-pair-access-v198.c oracle covers all four byte
positions in a 99-bit record, constant and variable coordinates,
volatile direct and indirect roots, assignment results, postincrement,
self-assignment, neighboring-field copies and exact physical words.
It uses finite D-format values including a nonzero low limb.

- 16 new configurations and 76 changed historical configurations,
  all passing on AAP and SIMH. 544 historical assembly identities
  unchanged; 1088 previous guest results retained with verified
  source, tool, archive, assembly, object, image, map and log hashes.
- Four v197b O2 controls pass ordinary RAM semantics but reproduce
  duplicate fixed middle-word references. 32 old and 32 new fixed
  function checks confirm the exact addresses and volatile final RTL
  references. Crossing accessors now reference three words instead
  of four; aligned accessors still reference two.
- Two existing SCmode regression fixtures: 32 additional configurations,
  64 fresh guest PASS results. The SCmode admission domain is not
  extended and no new complex-type fixture is introduced.
- Total candidate coverage: 668 configurations, 248 fresh guest
  executions and 1088 retained results. Eight old-control guest
  executions additionally pass their expected RAM oracle.
- All 20 runtime archives (263 member instances) rebuilt identically.
  72 G3 objects and six generated tables remain byte-identical.

### Code size

In the same new O2 linked regression image, for both integer ABIs:

| Architecture | Old TEXT words | New TEXT words | Difference |
| --- | ---: | ---: | ---: |
| base | 1302 | 1248 | -54 |
| pdp6 | 1280 | 1219 | -61 |

DATA (12 words) and BSS (542 words) remain unchanged. AAP guest
instruction counts for PDP-6 decrease from 1788821 to 1785233.
These are whole-fixture results, not measured physical timings.
The static fixed-word checks are not a physical bus trace.

### Evidence and boundary

Candidate: HOME/tmp/gcc-packed-pair-v198.FRBL3kd1/prefix-v198b.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-PAIR-ACCESS-FINAL-20261206-V198B.json.
SHA256: a6fe77351739decf3aa9084091aaf4a3f9462d0eccd9fe35f9b7767ba18f7188.

Mixed-stride SCmode and other unqualified pair layouts, dynamic
volatile bus-level qualification, natural AC0 interference and
derived-address reachability remain open, together with G2/G5-G7.
No production installation, commit, physical timing claim or full
cross-CPU sweep. source_complete=false, deployment_ready=false.

<a id="packed-di"></a>

## PDP-6 GCC packed integer pairs (v199b)

### Defect and repair

The packed coordinate recognizer rejected full-width DImode fields.
Generic lowering treated the mixed-stride packed integer field as
ordinary word storage, corrupting surrounding fields. The v198b
negative controls reproduce exit 1 / fail_id 3 in both integer ABIs
at O0 and O2 on AAP and SIMH.

In expr.c admit full-width nonextended DImode fields, including
memory-home parameters, volatile roots and mixed byte strides.
Reuse the existing v198b physical pair access helper, keeping the
actual register mode instead of forcing DFmode. Assignment conversion
uses the source type's signedness before slicing the physical words.
Local packed constructors use the same pair helper. The native71
redundant sign bit and raw72 payload are copied without arithmetic
normalization. DFmode and SCmode behavior remains unchanged.

The initial v199a experiment corrected the mixed-stride test but
failed the by-value parameter test because the parameter admission
guard still excluded DImode. v199b corrects that guard and retains
the existing DFmode conversion behavior. No late scratch workaround,
new runtime helper, ABI change or machine-description change.

### Qualification

Two new testkit fixtures cover signed and unsigned pairs, native71
and raw72, base/PDP-6, O0/O1/O2/Os. The 99-bit record test checks all
four physical byte origins, volatile and indirect indexing,
assignment results, self-assignment, neighboring copies, guard
preservation, and independently reconstructed raw storage words.
Known positive and negative literal encodings distinguish the two
integer ABIs. The second fixture checks local construction, signed
and unsigned narrowing-source conversion, named and continuous
packed roots, indirect access, and ordinary/volatile memory-home
parameters without changing the caller.

- 32 new configurations, 64 fresh AAP/SIMH guest passes.
- Four v198b controls, eight expected guest failures.
- 32 fixed function checks confirm exact word offsets and volatile
  final RTL reference counts: three for crossing and two for aligned.
- All 668 historical assemblies byte-identical; retain 1336 verified
  earlier guest results, including the 32 existing SCmode cells.
  Resolve retained evidence through the v198b/v197b/v196a manifests
  and verify the corresponding source, assembly, object, image,
  map and emulator-log hashes.
- All 20 runtime archives / 263 members source-rebuilt identically.
  72 G3 objects and six generated tables remain byte-identical.

### Boundary

Candidate: HOME/tmp/gcc-packed-di-v199.XueslEgu/prefix-v199b.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-DI-FINAL-20261206-V199B.json.
SHA256: 9a92ff147599b42ffbaf2d0d6010d7270479e0344a0bdc6fab5977bebd01fadc.

Mixed-stride SCmode and other unqualified pair layouts, dynamic
volatile bus-level qualification, natural AC0 interference and
derived-address reachability remain open, together with the remaining
G2/G5-G7 coverage. No measured RAM/speed claim, production install,
commit or full cross-CPU sweep. DAS size deferred.
source_complete=false, deployment_ready=false.

<a id="packed-split"></a>

## PDP-6 GCC early packed word store splitting (v200b)

### Defect and repair

The old late movsi alternative 10 split an unaligned 36-bit packed
word after reload. It used AC0 for the shifted first fragment, then
output_bitfield_move reconstructed a memory-held byte pointer in AC0,
destroying that fragment. The v186 synthetic collision was not proof
of a natural C producer.

The local movsi expander now recognizes the established packed
FIELD_DECL metadata contract, requiring an actual full-word field,
and emits two physical ZERO_EXTRACT stores before optimization and
reload. Source and address use ordinary allocated pseudos. A
memory-held pointer is fetched once with HRRZ, with any local
displacement reduced modulo 2^18. Fresh physical word MEMs retain
volatility without the misleading original subobject attributes.
Encoded symbolic selectors are stripped before word slicing, matching
the old printer's word-coordinate convention. No stack spill
workaround, additional fixed register, ABI or runtime change.

The two ordinary movsi recognizers reject a remaining full-width
crossing local SET. The local late emitter and direct AC0-source
reconstruction have fail-loud guards: neither is a valid producer
of the repaired sequence. The extended-address path is retained.
Malformed narrow metadata and natural late producer reachability
are not claimed to be newly qualified.

### Actual producer injection and qualification

Inject real packed FIELD_DECL metadata using GDB at actual movsi
expansion of a volatile C store. The old negative control injects
the corresponding nested MEM at final output. It reproduces
exit 1 / fail_id 1 on AAP and SIMH, including the actual sequence
MOVE 0,2; LSH 0,-022; HRRZ 0,(1); TLO 0,02200; DPB 0,0.

Twelve candidate configurations: base/PDP-6, native71/raw72 and
O0/O2/Os. Each contains 24 injected functions: all three nonzero
byte positions, seven indirect displacements (0, +/-1, +/-262143,
+/-131072), plus three direct controls. Six source words per
function exercise masking, guard preservation and a pointer word
with nonzero left-half bits. 12 independently replayed DXR/map
links and 24 fresh candidate guest passes. Two additional old
control executions reproduce the expected failure. These are
synthetic producer tests, not 288 naturally reached C failures.

The first injection harness also intercepted O0 parameter spills
and requested non-byte positions that the C front end rounded.
It was corrected to intercept volatile stores only and to use
actual 9/18/27-bit FIELD_DECL positions.

All 700 previously qualified natural configurations recompiled
byte-identically; 1400 earlier guest results retained through
checked ancestor manifests and original artifact identities.
All 20 runtime archives / 263 members source-rebuilt identically,
and 72 G3 objects remain identical.

Three of 568 MD definitions change: movsi, *movsi_cache and
*movsi_nocache. No definition is added or removed. All six
generated tables reproduced using the unchanged generator binaries.
Three table hashes change (emit, output, recog); codes, opinit and
peep remain identical. Exact new hashes are in the recheck ledger.

### Boundary

Candidate: HOME/tmp/gcc-packed-split-v200.r7JJNpjJ/prefix-v200b.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-SPLIT-FINAL-20261206-V200B.json.
SHA256: 252e090339ae387c61de1eae13a7601404754a524688d0e5a4fb27f196c8f31f.

Natural late split and derived-address producer reachability remain
unproven. Direct symbolic selector normalization was reviewed but
not separately exercised by the injection grid. Exact price joining
for the explicit slices, remaining scalar metadata, other pair
layouts (including mixed-stride SCmode), dynamic volatile bus-level
qualification and G2/G5-G7 remain open. No RAM/speed claim, production
install, commit or full cross-CPU sweep. DAS size deferred.
source_complete=false, deployment_ready=false.

<a id="packed-scalar-transactions"></a>

## PDP-6 GCC dynamic packed scalar transactions (v202a)

### Defect and repair

The dynamic physical scalar store in expr.c always loaded the first
word for a preserving read-modify-write, even for a full 36-bit
field at residual zero. A volatile whole-word assignment therefore
issued an unnecessary read request. The aligned path now branches
before the preserving operations and emits a plain word store.
Nonzero residual full-word stores always cross; narrower fields
retain their existing preserving path. No new runtime or ABI change.

### Transaction evidence

The testkit fixture gcc-pdp6-packed-transactions-v202.c exercises
dynamic scalar and DI accesses through word-addressed enclosing
volatile unions with 63-bit and 99-bit record strides. Four
indices yield all four nine-bit residuals. An independent bit
insertion oracle checks the written value and all guard words.

The isolated testkit AAP observer logs core request pulses at
mc_rq_1 using the relocated word address and read/write signals.
It does not modify the CPU or memory state. Marker writes delimit
one source access at a time. The first observer attempt incorrectly
required a write-only marker request; SETZM can request a combined
read/write cycle. The final observer accepts writing marker cycles
but requires the exact target-word sequence within each interval.

- 16 configurations, native71/raw72, base/PDP-6, O0/O1/O2/Os.
- 256 marked intervals matched the exact request sequence.
- Aligned scalar: one write, no preceding read. Crossing scalar:
  two boundary reads and two writes.
- Aligned DI: two writes, no reads; crossing DI: read/write
  at each boundary, one middle write without a middle read.
  Loads read only the required physical words in order.
- v201a negative control passes the ordinary value oracle on
  both models but fails the new transaction contract (extra read).
- 16 candidate observer runs and one old observer run.
  This is modeled request-pulse evidence, not physical hardware
  timing or a proof for every volatile form.

### Regression and cost

716 natural configurations: 548 identical retained assemblies,
152 changed assemblies and 16 new configurations. 336 fresh
AAP/SIMH guest passes; 1096 earlier guest results retained.
All 24 prior split/symbol injection configurations recompiled
identically; 48 additional guest results retained.
20 runtime archives / 263 members source-rebuilt identically.
Of 72 G3 objects, 60 identical and 12 changed (continuous packed
pointer fixture); every changed object decoded against G3 ABI,
import/export and relocation domain, independently replayed and
executed on both models (24 passes). All six generated tables
unchanged.

Focused native71/PDP-6 O2 transaction fixture, v201a -> v202a:
TEXT 395 -> 398 words, DATA 3 -> 3, BSS 538 -> 538;
AAP executed instructions 12764 -> 12760. The three-word code
increase is accepted for correct volatile access; no general
RAM improvement, calibrated timing or whole-system speed claim.

### Boundary

Candidate: HOME/tmp/gcc-packed-scalar-v202.KLHQL5us/prefix-v202a.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-SCALAR-FINAL-20261206-V202A.json.
SHA256: 804aaa1838997321530a790d43a262f7e1d36d1fd4a64d2ec0efaa09fdb9ace3.

Remaining mixed-stride SCmode and other pair layouts, additional
volatile access families, natural late split/derived reachability,
exact cost joining and G2/G5-G7 remain open. No production install,
commit or full cross-CPU sweep. DAS size deferred.
source_complete=false, deployment_ready=false.

<a id="packed-price"></a>

## PDP-6 GCC packed store admission and SCmode transactions (v205a)

### SCmode transactions

The existing GNU-extension fixture and v202 transaction fixture
are mechanically combined by test-gcc-pdp6-sc-transactions-v205.py.
The independent word oracle checks raw floating encodings
0201400000001 and 0576377777777, assignment result and adjacent
storage. No new complex arithmetic implementation is introduced.

Sixteen base/PDP-6, native71/raw72, O0/O1/O2/Os configurations
pass 32 AAP/SIMH runs on v204c. The identical AAP observer model
checks 128 dynamic SCmode and 128 scalar control intervals.
Aligned pair stores write exactly two words; crossing stores
preserve boundary words and write the middle word without a read.
Loads access each required word once. Sixteen modified traces
with an extra aligned-pair read are rejected.

All sixteen assemblies recompile byte-identically on v205a.
The original images, maps, guest logs, observer model artifacts
and positive/negative traces are verified before retaining the
results. These tests do not establish static or by-value parameter
SCmode transaction coverage outside the dynamic named grid.

### Cost-admission defect

The v200 early packed-word-store expander splits a crossing
full-word store before instruction selection. movsi recognition
rejects the unsplit form, but pdp10_speed_cost_v6 and
pdp10_combine_pattern_ticks_v8 still assigned the ordinary MOVEM
price (5650 nominal ticks, six GCC units).

Both cost hooks now use the same packed-store position guard as
the movsi recognizer. An unsplit crossing destination returns
unknown instead of a misleading word-store estimate. Actual
expanded field slices retain their previous pricing. No MD,
runtime, ABI or general address change.

The synthetic recognition/cost grid uses real FIELD_DECL
metadata, aligned and three crossing byte positions, symbolic
and indexed addresses, plain MOVEM and field-slice controls.
288 records per compiler; 24 erroneous admissions corrected in
active PDP-6 speed profiles, 264 unchanged. Recognition results
are unchanged. The initial test expected an additive 645-tick
indexed MOVEM penalty; the existing modeled write schedule
overlaps the effective-address calculation. The corrected test
uses the actual ordinary MOVEM control and checks 5650 ticks.
This is synthetic admission evidence, not proof of natural
producer reachability or complete split-sequence pricing.

### Regression and boundaries

844 historical C configurations and 24 injected configurations
recompile identically (1688 + 48 retained guest results).
The 512 earlier scalar/DI/partial-wide transaction intervals
remain bound to their identical images and verified prior ledger.
All 20 archives / 263 members source-rebuilt identically.
All 72 G3 objects and six generated tables remain unchanged.
No code-size or speed change observed in this regression corpus.

Candidate: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-PRICE-FINAL-20261206-V205A.json.
SHA256: e4ee02b5fa0f05d6724baede3aa1f08aeb04096ff447aa1a019aa69c81f623b3.

Remaining static/parameter SCmode transactions, scalar metadata
and frame fallbacks, natural late-split and derived address
producer reachability, exact price joining and G2/G5-G7 remain
open. No full cross-CPU sweep, production install or commit.
source_complete=false, deployment_ready=false.
