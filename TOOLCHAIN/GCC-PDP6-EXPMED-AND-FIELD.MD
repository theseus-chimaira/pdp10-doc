# GCC PDP6 EXPMED AND FIELD

Historical GCC/PDP-6 packed layout, field addressing and lowering research from 2026-12-05 to 2026-12-07. Original experiments, source identities, measurements and qualification limits are retained. These are historical results, not current compiler release acceptance.

<a id="field-price"></a>

## GCC PDP-6 preserving field-store pricing (G5a3c, v178a)

### Bounded cost correction

The v175a compiler recognizes masked low-nine-bit insertion and
QI/HI subreg low-field insertions into SI memory, but both cost
hooks return unknown. Direct plain register ZERO_EXTRACT stores
already use the field-price helper. V178a adds a shared helper
pdp10_pdp6_field_store_ticks_v178 in pdp10.c, consumed by both
SET and combine-pattern costs. No MD or predicate change.

Require SI memory with ordinary direct SYMBOL_REF address,
a nonvolatile aligned word, scalar acceptance, actual
VAR/PARM/RESULT integer declaration of precision 36, and known
zero MEM offset. Match the precise existing masked AND 511 or
narrow SUBREG and explicit right-field width/position contracts.
The full-word declaration excludes the v175 destructive
narrow-slot shortcut. Reuse the existing literal-byte and
halfword-store constants; do not extend to other metadata
or address forms.

| Template | Nominal ticks | GCC units |
|---|---:|---:|
| Masked nine-bit insert / DPB | 13167 | 13 |
| QI subreg insert / DPB | 13167 | 13 |
| HI subreg insert / HRRM | 8216 | 8 |

Independent word timing oracle validates 62496 samples.
Byte model derivation validates its 266400 samples and 400
components; the direct core DPB with a nine-bit low field
uses max(12523+75*8,13167). HRRM uses the independent
ordinary halfword model. These are nominal Type 166 fast-AC
single-bank timing estimates, not physical measurements.

### Qualification

480 synthetic recognition and cost records per compiler:
ten metadata/address shapes, four RTL forms, twelve profiles
(base/PDP-6, native71/raw72, O0/O2/Os). Twelve previously
unpriced records gain the expected estimates (three forms
in four active profiles). Other 468 records unchanged,
including the plain insertion and narrow, missing, field,
offset, unaligned, indexed, volatile and unflagged controls.
Recognition identities unchanged; synthetic probes alone
do not establish general producer reachability.

120 exact image/map regression links, 240 AAP/SIMH runs PASS;
all 120 prior assembly/object/image/map hashes identical.
All 20 archives and all 263 member instances rebuilt from
source, matching previous bytes. All 72 G3 objects recompiled
identically. The 568 MD definitions, 563 generated rows, 64
profile states and six generated tables remain unchanged;
only backend source and cc1 identities differ in the MD
inventory. Two retained-evidence audits reproduce each of
the cost, semantic and G3-rebase manifests.

No measured RAM/speed improvement in this corpus. No new
guest matrix for the v176a frame suite or v177 provenance
trace on this compiler; those remain prior compiler evidence.
Uncertain-metadata and indexed/indirect field/store forms,
general predicate fallback reachability, alias/interference,
pair operands and exceptional RTL remain open. G2 parent
and G5-G7 open. No production installation or commit.
DAS size deferred. source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-field-price-v178.nPdMOz2l/prefix-v178a
Saved old backend: before-v178-pdp10.c in the same work root.
Final manifest: PDP6-GCC-FIELD-PRICE-FINAL-20261205-V178A.json.
SHA256: 0fcc446630efca79f6765a92aea8d4f60b3f3db89ac1f321d8211105d62d1100.

<a id="field-index"></a>

## GCC PDP-6 indexed preserving field-store pricing (G5a3d3, v181a)

### Cost correction

Extend pdp10_pdp6_field_store_ticks_v178 from direct symbols to
ordinary nonzero indexed register addresses with bounded integer Y.
The original full-word integer VAR/PARM/RESULT declaration, known
zero MEM offset, scalar acceptance, word alignment and side-effect
guards remain. The three masked/subreg low-field insertions use
the same preserving instructions as the explicit field output:
DPB for nine bits, HRRM for eighteen bits. The shared existing
pdp10_pdp6_field_ticks_v10 now supplies these costs for both hooks.
No new pricing table, MD definition, scalar predicate or output
template. Both local byte-pointer printing and halfword output
use the ordinary word address convention in this restricted case.

| Template | Direct ticks | Indexed ticks |
|---|---:|---:|
| Masked QI DPB | 13167 | 14578 |
| QI subreg DPB | 13167 | 14578 |
| HI subreg HRRM | 8216 | 8216-8296 |

The indexed DPB model uses the existing core-pointer/core-target
indexed component (13273), 75*8 width correction and 705 carry
allowance. This is a conservative nominal estimate, including
the allowance even for zero displacement. HRRM uses the existing
binary-read bank overlap schedule. 62496 independent word timing
samples, 266400 byte samples represented by 400 model components,
and 128 additional indexed halfword EA bounds checked.
Not a physical timing measurement or general address-chain proof.

### Qualification

1392 synthetic recognition/price records per compiler: 29
metadata/address combinations, four forms and twelve profiles.
Eight newly covered indexed addresses (including frame and
ordinary register, +1/+2/+4/+8/+16 and -1) times three templates
in four active profiles give 96 corrected records. Other 1296
records identical, including direct-symbol prices and ordinary
plain insertion. Alignment explicitly checked. Missing, narrow
or wrong metadata, nonzero or unknown offset, volatility,
unaligned, unflagged, AC0, symbolic-indexed, indirect and
absolute address cases receive no new prices. Recognition
unchanged. Synthetic RTL is not proof of natural reachability.

120 exact links and 240 AAP/SIMH executions PASS; all 120
assembly, object, image and map identities unchanged from v180a.
All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 bounded G3 compiler objects recompiled
identically. The 568 MD definitions, 563 generated rows, 64
profile states and six generated tables remain unchanged.
Two retained-evidence audits each reproduce the pricing,
semantic and G3-rebase manifests. No new dedicated guest
matrix for every synthetic address or v176a/v177 replay.

Remaining symbolic indexed addends, indirect reconstruction,
uncertain metadata and general scalar fallback reachability
remain open, alongside alias/interference, pair operands,
exceptional RTL and G2/G5-G7 reconciliation. No measured
speed/RAM improvement, installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-field-index-v181.a5tnl84O/prefix-v181a
Saved old backend: before-v181-pdp10.c in the same work root.
Final manifest: PDP6-GCC-FIELD-INDEX-FINAL-20261205-V181A.json.
SHA256: 38744a78d6fc3e261267d47d3326ffd9ca3af9e01bd7205e79acfb88caa447b6.

<a id="field-address-repair"></a>

### 2026-12-07: PDP-6 GCC bounded field address repair v268

Fix offset_address in emit-rtl.c: a canonical memory-field
SUBREG wraps ZERO_EXTRACT, not a memory address. Offset the
underlying SI address, retain field width and bit position.
Use physical word mode for field-address validation and
underlying MEM attribute mode. Update temporary-slot address
using actual MEM address in offset_address and replace_equiv_address.
Four late synthetic offset profiles previously ICE in
change_address_1; 192 other helper shape controls pass.
Early injected offset_address: 16 complete baseline cells fail
at first result on both models; generated LDB of field value
then ADDI/ADD used that value as address. Final correct direct
or indexed word address, no spurious field read. All 240 shape
cases and 768 injections / 9216 positive checks pass.
112 natural C cells pass, including seven fixtures; all 96
previous v267 C images identical and reused, 16 word-stride
cells fresh. Final slice 64 fresh and 192 retained model
outcomes. 625 compiled rows, 64 profiles and generated
instruction files identical. Two final audits identical;
21 manifests, 4 manual tools registered. No full historical
test restart, install or commit. v261 remains last integrated
qualified compiler; v268 bounded candidate. No natural C
reachability proof for the failing injected address shape.
Remaining expmed nested bitfield consumers and reload/final
cleanup review, temporary-slot/attribute semantics outside
tested shape domain, and affected producer/cost rebind open.
Manifest: pdp10-testkit/manifests/PDP6-GCC-FIELD-ADDRESS-BOUNDED-20261207-V268.json.
SHA256: 9d2c46d87b2a295d52f0fd19b9864322699d00a1e91fe95119b0e58c6b26403a.
source_complete=false, deployment_ready=false.

#### Mechanism and limits

offset_address formerly treated XEXP(memref,0) as an address
even when MEMREF was a canonical SUBREG of ZERO_EXTRACT.
The old injected output included LDB of field_words followed
by addition of the displacement and LDB through the resulting
numeric field value. The repaired code obtains the containing
MEM and adds the word displacement to its address. Constant
and dynamic displacements produce field_words+1 and indexed
field_words respectively, with original field position.
The related validation checks the physical SI address, not a
native QI/HI byte-pointer address; temporary-address updates
likewise use the underlying address. No new MD patterns.

The shape matrix covers change_address, adjust_address_1,
replace_equiv_address_nv, offset_address and
adjust_automodify_address_1, six canonical QI/HI fields with
volatile/nonvolatile flags, four target/ABI profiles. The
first four failed offset profiles aborted before completing
their cases; they are not counted as 48 distinct old failures.
The other 192 baseline shapes passed. The late synthetic ICE
does not by itself establish natural C reachability. The early
fixture independently demonstrates actual wrong output in
all 16 baseline cells. All 48 injections in each cell were
compiled, but the old guest stops at its first failing check.
The final fixture checks all 48 operations per cell, six
input pairs each, including reads, signed extensions, register
and constant stores, constant and register word offsets.
Both words and the separate input variables are checked.

The final audit reconstructs linked images, checks both model
logs including all original wrong-result cells, binds compiler
and source hashes, and verifies all previous reused C images.
It does not establish a general proof for every memory attribute,
mode-changing address helper, temporary-slot or highpart
wrapper. No request timing qualification or full historical
producer rebind is claimed. Next review the expmed nested-field
paths, remaining reload address and final cleanup paths.

Private work: HOME/tmp/gcc-field-address-v268.LXYILqhM.
Compiler SHA256: 347122f583de8ac55c4765caac3c3c469dafc4387b2b489fe06a8cb0fa596ae8.

<a id="expmed-subreg-repair"></a>

### 2026-12-07: PDP-6 GCC bounded expmed register SUBREG repair v269

Fix physical intra-word position loss in store_bit_field and
extract_bit_field for bounded QI/HI views of SI/DI registers.
Baseline unsigned extraction, signed extraction and insertion
matrices each complete all 16 cells before compiler changes;
all 48 fail on both models. Normalize relative bit number to
absolute position in the containing integer register before
generic SUBREG stripping. No new stack slots or MD patterns.
All 48 repaired main cells and 48 additional distinct-DI-word
cells pass: 2880 injected cases, 40320 positive result checks.
Additional DI tests distinguish both physical words and check
the unaffected word. All 112 natural C cells have exact
v268 image identity and reuse prior model results.
Final slice 192 fresh and 224 retained model outcomes.
625 compiled rows, 64 target profiles and generated instruction
files unchanged. Two final audits identical; 18 manifests,
4 manual tools registered. No full historical restart,
install or commit. v261 remains last integrated qualified
compiler; v269 bounded candidate. No natural C reachability
proof for failing injected RTL. Direct SI/DI integer views
only; HI->QI, nested SUBREG chains, memory-field consumers,
remaining reload/final cleanup and affected producer/cost
rebind remain open. No arithmetic DI qualification claim.
Manifest: pdp10-testkit/manifests/PDP6-GCC-EXPMED-SUBREG-BOUNDED-20261207-V269.json.
SHA256: f83c2b369814e88a72ca5f40170ae7871436b9557c341a69d86e812e112ae206.
source_complete=false, deployment_ready=false.

#### Mechanism and limits

The generic extraction loop added the big-endian lowpart
offset independently of SUBREG_BYTE. The generic insertion
loop retained only the containing word number and discarded
the intra-word offset. Both assumptions are wrong for a
physical non-lowpart QI/HI view. For example, an unsigned
three-bit extraction at bit zero of the upper QI field of
a register originally selected POINT 3 at position 29
rather than the field ending at position 2.

Normalize direct bounded QI/HI SUBREGs of SI/DI registers
at entry to both functions. The absolute bit number is the
relative field bit number plus SUBREG_BYTE times BITS_PER_UNIT.
Select the original register, recompute word offset and
intra-word position, and use the register's size when the
original size was known. The existing generic field expansion
then performs the required physical access. No new pseudos,
stack slots or machine patterns are introduced by this
normalization. The generated code may naturally use existing
extraction and insertion instructions or shifts.

The main matrix covers 18 aligned views, two bounded field
positions/widths (3 and 5 bits), unsigned and signed reads
and writes, seven input pairs, and all 16 target/ABI/optimization
configurations. Each original guest stops at its first
failure; the 48 failures do not imply that every original
injected operation fails. Both models reproduce fail_id 3
for read/sign and 15 for write. The original matrix uses
equal DI words; the separate final DI matrix uses different
words with the same sign bit and checks the untouched word.
This is physical field semantics, not arithmetic 71-bit
qualification. The repair does not cover arbitrary nested
SUBREG chains or memory operands. Seven existing natural C
fixtures are recompiled and exact images and prior guest
outcomes retained. The final audit checks source/assembly/
object/map/image hashes and both models' logs, including
the original failures; no blanket rebind is claimed.

Private work: HOME/tmp/gcc-expmed-v269.LLOsErGH.
Compiler SHA256: 742644a2546d6201617d669cac090527f8b88f42a0a32e5cb88e08387cd9ba59.

<a id="expmed-nested-repair"></a>

### 2026-12-07: PDP-6 GCC bounded nested expmed SUBREG repair v270

Extend v269 register-field normalization to HI->QI and bounded
nonparadoxical nested integer SUBREG chains. Replace the two
special blocks with one shared helper summing actual byte offsets
and checking each view's bounds/alignment. Preserve narrow-root
right justification in the existing generic expander. Baseline
96 complete wrong-result cells on both models before any change.
All 96 repaired cells and 24 distinct-DI-word O0/O2 controls pass:
2880 injected cases / 40320 positive checks. Rebind 48 direct
v269 cells / 1728 injections, all identical images; 112 natural
C cells also identical. Final slice 240 fresh and 320 retained
model outcomes. 625 compiled rows unchanged; of 170 compiler
objects only expmed.o changed. Retain 64 v269 target profile
states by dependency identity (not freshly executed).
Two final audits identical; 26 manifests, 5 manual tools.
No full historical restart, installation or commit.
v261 remains last integrated qualified compiler; v270 is a
bounded candidate. Failing inputs synthetic, natural C producer
reachability not established. Next review memory/extraction
SUBREG consumers, remaining reload/final cleanup and affected
producer/cost evidence. No arbitrary paradoxical-chain proof.
Manifest: pdp10-testkit/manifests/PDP6-GCC-EXPMED-NESTED-BOUNDED-20261207-V270.json.
SHA256: 174d86f452edf6c13053aa888fff1e8ee942d54be828621d9cc94209a7e79794.
source_complete=false, deployment_ready=false.

#### Mechanism and limits

pdp10_bitfield_register_view is shared by store_bit_field and
extract_bit_field. It accepts a bounded QI/HI outer view, walks
only nonparadoxical integer SUBREGs with aligned and in-range
byte offsets, accumulates the bit offset, and returns the
original register. Rejected chains retain their old input and
bit number. The generic expansion computes the physical word
number and right justification of the root. No new temporary,
stack slot or instruction pattern is introduced by this
normalization. A HI root has its defined 18 bits in the right
half of an accumulator; the first three-bit field of its upper
QI now selects POINT 3 at position 20 rather than 29.

The baseline and repaired grids separate direct HI->QI from
nested QI/HI/SI/DI views, and unsigned read, signed read and
insertion into independent cells. All 16 target/ABI/optimization
configurations run for each of the six groups. Both simulators
reproduce baseline fail_id 3 for read/sign and 15 for write.
Each failed guest stops at its first wrong result, so these
failures do not count all individual wrong operations.
The repaired baseline grid uses equal DI words; the added
O0/O2 matrix uses distinguishable physical DI words sharing
their sign bit and checks the untouched word. Seven input
pairs per case and complete intended result checks.
The direct v269 grid is recompiled, independently linked and
compared with its previous successful images; all 48 cells
reuse the exact prior outcomes. All 112 natural C cells from
seven fixtures likewise retain exact images and model logs.

The audit checks compiler, source, script, assembly, object,
link image and model-log evidence including the old failures.
All 625 compiled machine table rows and generated instruction
files are identical. The build comparison shows only expmed.o
changed among 170 objects. The previous 64 profile states are
retained, not executed again. This is a bounded physical
integer field qualification, not an arithmetic DI proof or
a complete proof of every nested RTL producer. Paradoxical
chains, memory and ZERO_EXTRACT roots remain separate cases.
The natural C fixtures do not establish reachability of the
specific failing injected RTL.

Private work: HOME/tmp/gcc-expmed-nested-v270.bRaYynwO.
Compiler SHA256: e701ce821acfd6d3715a5cbb3e11e9507a9e8d5a2e0e69b3f9e630ff7aacd0a7.

<a id="expmed-memory-repair"></a>

### 2026-12-07: PDP-6 GCC bounded memory extraction SUBREG repair v271

Extend the shared expmed view normalizer to nonparadoxical integer
SUBREG chains rooted at a constant SI ZERO_EXTRACT of an SI MEM.
Map only bounded views wholly within the right-justified extract's
defined value bits to the original word and physical bit position.
Old direct controls 24/24 pass; nested baseline 20 compiler ICE
cells plus four wrong-result cells on both models. All six started
O0/O2 matrices complete before compiler changes. Final 48/48
cells, 576 injections and 6912 positive checks pass. Both input
words and source values checked. All 24 direct control images
identical; their guest executions were repeated in the new
matrix. All 112 natural C cells exact image identity, prior
outcomes reused. Final slice 96 fresh and 224 retained model
outcomes. 625 compiled rows unchanged; only expmed.o changed
among 170 compiler objects. Retain 64 prior target profile states.
Two final audits identical after correcting a stale audit build
path; no simulator replay for audit correction. 20 manifests,
3 manual tools registered. No full historical restart,
installation or commit. v261 remains last integrated qualified
compiler; v271 bounded candidate. No natural C reachability proof
for the injected defects. Direct nonvolatile symbolic word memory
with canonical extraction views tested; arbitrary partial/padded
extractions, paradoxical chains, volatile/indexed access request
semantics, remaining reload/final consumers and historical
dependency-scoped rebind remain open.
Manifest: pdp10-testkit/manifests/PDP6-GCC-EXPMED-MEMORY-BOUNDED-20261207-V271.json.
SHA256: 8fcb8754b31ac121e4c34de2b7837d8f1ef4d1fe1e22c13166d2567bef99fb4a.
source_complete=false, deployment_ready=false.

#### Mechanism and limits

The v270 helper walked bounded nonparadoxical integer views but
accepted only register roots. A nested QI view of a canonical HI
memory extraction could reach the generic expansion as a nested
ZERO_EXTRACT, which is not recognized. In optimized insertion
cells the generated result instead corrupted the selected field.
All 20 failed compiler cells stopped at their first injected
function; they are not counted as complete injection executions.

The shared helper now recognizes a constant, in-range SI
ZERO_EXTRACT of an SI MEM after walking the SUBREG chain. It
subtracts the leading zero padding of the right-justified extract,
then adds the original extract position. Only requests entirely
within the defined extracted bits are normalized. The original
MEM is preserved, rather than constructing a new byte pointer.
Register roots follow the unchanged v270 branch. The caller
recomputes bitnum, bitpos and offset for the physical root.
No new pseudo, stack slot or machine pattern is introduced by
this normalization.

The baseline and final test grids separate direct canonical QI
views from nested QI views of canonical HI extractions. Four
physical byte positions, three relative width/position pairs
(3, 5, and 9 bits), unsigned and signed reads and register writes,
six distinct input pairs, four target/ABI profiles at O0/O2.
The actual simplify_subreg produces the initial memory view;
the nested view is injected into the real expmed functions.
All original and repaired guest evidence is independently
checked on both models. The direct final controls have identical
images to their baseline, but were executed as part of the
already-started final matrix. The 112 natural C cells were
recompiled and their exact prior images reused.

The final audit reconstructs images, validates original ICE
diagnostic artifacts, both models' logs, tool/archive hashes,
source changes and compiled table identity. A stale build path
in the first audit was corrected without changing the compiler
or restarting guest tests. The 64 target profile states retain
their earlier dependency-bound evidence. The test scope does
not prove arbitrary padding-overlapping or paradoxical views,
all volatile/indexed memory traffic, natural reachability of
the specific nested RTL, or full source closure.

Private work: HOME/tmp/gcc-expmed-memory-v271.syw3nQox.
Compiler SHA256: 181e7e382bfd9d757a4b1090350d2801b3f8526a1830b2aba1a5784fffa3e4f2.
