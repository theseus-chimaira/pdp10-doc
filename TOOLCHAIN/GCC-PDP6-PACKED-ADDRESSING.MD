# GCC PDP6 PACKED ADDRESSING

Historical GCC/PDP-6 packed layout, field addressing and lowering research from 2026-12-05 to 2026-12-07. Original experiments, source identities, measurements and qualification limits are retained. These are historical results, not current compiler release acceptance.

<a id="packed-named"></a>

## GCC PDP-6 named packed scalar lowering (G5a3d5d, v187c)

### Reproduction and repair

The v186 synthetic AC0-source collision motivated a different
natural producer probe: a named volatile continuous packed record
and a by-value packed record parameter with a memory home.
The new unchanged gcc-pdp6-packed-named-v187.c exercises
9, 18 and 27-bit leading fields, an unaligned 36-bit word,
neighboring fields and nine boundary word values.

The v185a compiler reaches the late pdp10_output_movsi
alternative-10 split-store path. In the first global case,
constant zero assignment becomes SETZM of the containing word
and destroys its leading field. A subsequent read also uses
an incorrect coordinate (g_1 rather than g_1+1 for the tail).
Both PDP-6 models report fail_id 013 octal at O0/O2/Os.
These are natural C correctness failures, not evidence that
the nested-memory AC0 collision itself is naturally reachable.

The initial v187a correction admits named volatile continuous
records with constant scalar positions to pdp10_packed_access_ref.
It passes the global and local checks, then fails the by-value
parameter check (fail_id 015 octal). Parameter reads originally
used consecutive C storage-unit offsets as word displacements.
The final v187c additionally admits memory-resident continuous
PARM_DECL roots with a constant coordinate and width at most
36 bits. Register aggregates, pair fields, dynamic subscript
paths and extended target paths are not newly admitted.

Both repairs are in expr.c. Use the existing physical slice
load/store expansion before allocation. Propagate volatility to
fresh MEM copies; the assignment result is the stored value,
not a new volatile read. The candidate uses normal allocated
registers for its split fragments. No late scratch workaround,
new runtime helper, new ABI or MD/assembler change.

### Qualification

316 candidate exact independent image/map links (284 previous
caller configurations plus 32 new), 632 AAP/SIMH runs PASS.
All 284 previous assembly hashes unchanged. Two new sources
exercise both ABIs and base/PDP-6 at O0/O1/O2/Os.
Separate six old/intermediate control links and 12 guest
executions reproduce the expected failure markers.
In the three focused old compiler traces, 54 actual late split
calls include 27 AC0-source stores. Intermediate v187a has 18
late split calls and nine AC0-source stores. The 32 final new
fixture traces contain 1212 field output calls, none from the
late split helper. Normal and traced assembly agree.
The new volatile-result fixture also checks signed seven-bit,
unsigned eight-bit and full-word assignments. Across 16
profiles, all 48 assignment functions have exactly the expected
two/one/one DPB accesses, with no destination reread.

All 20 archives and all 263 member instances source-rebuilt
byte-identically, 72 G3 compiler objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables. Two
retained-evidence audits reproduce the semantic/rebase reports.

Natural nested split-store AC0 interference and derived address
reachability still need qualification; the original synthetic
collision is not globally repaired by this bounded producer
correction. Other metadata/fallback, pair operands, alias and
exceptional RTL, G2/G5-G7 open. No full cross-CPU sweep,
measured RAM/speed claim, production installation or commit.
DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-split-v187.2h2wI2TG/prefix-v187c.
Evidence: HOME/tmp/gcc-task-g5-split-v187.2h2wI2TG.
Original source saved as before-v187-expr.c.
Final manifest: PDP6-GCC-PACKED-NAMED-FINAL-20261205-V187C.json.
SHA256: 89168a42a186555c5145110fcddbc90fc8de57336bf5bf7928c923deae16e390.

<a id="packed-param-array"></a>

## GCC PDP-6 dynamic packed parameter subobjects (G5a3d5f, v189a)

### Defect and repair

The v188a packed coordinate walker excluded dynamic subscripts
of memory-home continuous-record parameters. Generic lowering
used a six-byte element stride as a six-word displacement, and
late output split the field using only the field-local position.
The new gcc-pdp6-packed-param-array-v189.c fails with exit 1,
fail_id 3, at PDP-6 O0/O2/Os on both AAP and SIMH.

Remove the constant-subscript restriction from the existing
PARM_DECL acceptance in pdp10_packed_decl_ref (expr.c).
The existing proof still requires local addressing, a memory
home, continuous-record layout and scalar width at most 36 bits.
The existing coordinate walker rejects unsupported dynamic strides;
the indirect packed scalar helper constructs the byte pointer and
applies byte displacement before splitting physical accesses.
No new pair, register aggregate or extended-address support.
No new runtime helper, ABI, MD definition or output workaround.

### Qualification

380 candidate exact independent image/map links and 760 guest
runs pass. 364 historical caller assembly hashes match. The
16 new cells exercise both architectures and integer ABIs at
O0/O1/O2/Os. The new fixture checks dynamic member-array
indices, volatile and nonvolatile by-value parameters, a
postincrement evaluated once, assignment results, neighbor fields
and preservation of the caller's original record.

Three old control links and six guest results reproduce the
original failure marker. The old three traced configurations
contain 38 emitter calls, 12 late split calls and six AC0-source
stores. The 16 new configurations contain 172 emitter calls,
zero late split calls and no reconstructed or derived addresses.
Normal and traced assembly match.

All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce semantic and rebase manifests.
These audits do not rerun guest execution.

Natural nested split-store AC0-source collision and derived address
reachability remain open; the synthetic collision is not globally
repaired by this change. Remaining metadata/fallback, alias,
pair operands, exceptional RTL and G2/G5-G7 open.
No full cross-CPU sweep, measured RAM/speed claim, production
installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-param-array-v189.cDz1WP8S/prefix-v189a.
Original source: before-v189-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-PARAM-ARRAY-FINAL-20261205-V189A.json.
SHA256: c60f4b95d118ec20aa730e31fa3a22bb0750a31dd729c8b6e979c358149560b3.

<a id="packed-nested-root"></a>

## GCC PDP-6 packed subobjects of named enclosing aggregates (G5a3d5g, v190a)

### Defect and repair

The v189a volatile packed access guard accepted continuous record
roots but excluded ordinary word-addressed enclosing records and
unions. The existing physical-coordinate walker can describe their
packed scalar subobjects, including word-stride array indices.
Generic lowering instead used inconsistent index coordinates for
the enclosing array, assigned a whole word for zero initialization,
and reread the containing word for a volatile assignment result.
The new gcc-pdp6-packed-nested-root-v190.c fails with exit 1,
fail_id 2, at PDP-6 O0/O2/Os on both AAP and SIMH. This failure
occurs in the enclosing-record checks before the union checks.

Extend pdp10_packed_access_ref (expr.c) to accept local named
VAR_DECL scalar roots of word-addressed record or union type
after the existing coordinate walk succeeds. The existing checks
for physical positions and dynamic word strides remain. Exclude
already register-resident declarations, widths above 36 bits and
extended addressing. This uses the existing physical slice paths;
no new runtime helper, ABI, MD definition or late scratch fix.
The candidate passes the enclosing record and union checks.

### Qualification

396 candidate exact independent image/map links and 792 guest
runs pass. All 380 historical caller assembly hashes match.
The 16 new configurations cover both architectures and ABIs
at O0/O1/O2/Os. Three old control links and six guest results
reproduce the old enclosing-record failure. The new fixture
checks both selected and unselected array elements, nine boundary
word values, outer and inner neighbors, and union assignment and
readback. Old traces: 33 emitter calls, 12 late split calls,
six AC0-source stores. New traces: 224 emitter calls, no late
split calls or derived/reconstructed addresses.
All 32 focused assignment functions contain two deposits with
the expected 27/9-bit selectors. The union symbol access check
also rejects a destination reread. Indexed targets may use either
a materialized base or an indexed POINT literal. An initial
supplementary inspection encountered an assembly file still being
generated; the completed static check and repeated audits pass.

All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce semantic and rebase manifests.
These audits do not rerun guest execution.

Natural nested split-store AC0-source collision and derived address
reachability remain open; the synthetic collision is not globally
repaired. Remaining metadata/fallback, alias, pair operands,
exceptional RTL and G2/G5-G7 open. No full cross-CPU sweep,
measured RAM/speed claim, production installation or commit.
DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-nested-root-v190.89o7BPl1/prefix-v190a.
Original source: before-v190-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-NESTED-ROOT-FINAL-20261205-V190A.json.
SHA256: 11ed037e17e9f8a7d22918fe66faea2699e250cac79e2184488746b2c2cf792f.

<a id="packed-indirect-root"></a>

## GCC PDP-6 packed subobjects of indirect and parameter roots (G5a3d5h, v191a)

### Defect and repair

V190a accepted named word-addressed enclosing aggregates, but
the packed coordinate walker still excluded scalar subobjects
of word-addressed indirect roots and ordinary memory-home record
parameters. The dynamic stride guard likewise excluded non-pair
indirect and parameter roots. Generic lowering could reach the
late split-store helper and reread the containing word instead
of returning the value of a volatile assignment.

Two natural regressions reproduce the problem on both PDP-6
models. gcc-pdp6-packed-indirect-root-v191.c fails with exit 1,
fail_id 1 at O0/O2/Os. gcc-pdp6-packed-word-stride-v191.c fails
with exit 1, fail_id 3 at O2. These failure markers respectively
identify the indirect assignment/readback and volatile by-value
parameter assignment checks.

Changes are confined to expr.c. Admit word-addressed record and
union indirect roots and scalar memory-home parameter roots in
pdp10_packed_decl_ref; retain the packed path, physical layout,
local-address and parameter memory-home checks. For noncontinuous
word-addressed roots, require word-multiple dynamic strides and
use word displacement rather than byte displacement. Admit the
corresponding scalar volatile access shapes in
pdp10_packed_access_ref. pdp10_indirect_packed_scalar now uses
physical word slices for word-addressed indirect roots and for
dynamic word-addressed parameter roots as well as named roots.
The indirect pointer is evaluated once per access. The existing
continuous-record byte-coordinate path remains distinct.
No new ABI, runtime helper, MD definition or late scratch fix.

### Qualification

428 candidate independently reconstructed exact image/map links,
856 AAP/SIMH guest executions pass. All 396 prior caller assembly
hashes match. The 32 new configurations cover both architectures
and integer ABIs, O0/O1/O2/Os. The two fixtures exercise a
stack-held enclosing pointer, indexed enclosing records, dynamic
member arrays, volatile and nonvolatile by-value parameters,
postincrement evaluated once, assignment results, boundary word
values, neighboring fields and preservation of the caller's
original record. Four old control links and eight guest results
reproduce the expected failure markers.

The four old traced configurations contain 51 field-emitter
calls, 22 late split-store calls and 11 AC0-source stores.
The 32 new traced configurations contain 368 field-emitter calls,
no late split-store calls and no derived or reconstructed field
addresses. Normal and traced assembly agree. These counts do not
establish that other legal RTL producers cannot reach the late
helper or collide with AC0.

All 20 archives and all 263 member instances source-rebuilt
byte-identically; all 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce each semantic and rebase
manifest byte-for-byte; these are not additional guest executions.

The original synthetic nested-memory AC0-source collision and
derived-address reachability remain open, as do remaining
metadata/fallback, general alias/interference, pair operands,
exceptional RTL and G2/G5-G7. New union-root acceptance has not
been independently exercised across every indirect/parameter
union layout; no blanket completeness claim. No full cross-CPU
sweep, measured RAM/speed claim, production install or commit.
DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-indirect-root-v191.xJho5gAd/prefix-v191a.
Original source: before-v191-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-INDIRECT-ROOT-FINAL-20261205-V191A.json.
SHA256: 0c8a9b71af336ef7cd0b0ba7e58e3150759442a00d67b6b38cc6a78ec8ec18e6.

<a id="packed-symbol"></a>

## PDP-6 GCC signed symbolic packed word addresses (v201a)

### Defect and repair

The v200b packed-word splitter discarded the byte selector but kept
the unsigned low 18-bit symbolic displacement. The common word
address printer likewise masked symbolic addends without restoring
their sign. For the valid local signed displacement -1 this
produced symbol+0777777, rejected by DLink's checked RH18 relocation.

Restore the signed 18-bit displacement in both the early packed
store normalization and the common word address printer, using
the existing signed local pointer initializer convention. The
extended-address path, linker overflow checks, instruction patterns,
ABI and runtime are unchanged.

### Qualification

Inject actual packed FIELD_DECL metadata and symbolic addresses at
the real movsi expander. The old v200b negative control produces
symbol+0777777 and fails with RH18 relocation overflow; no image
is executed. The new compiler emits symbol-1 and links correctly.

Twelve candidate configurations: base/PDP-6, native71/raw72 and
O0/O2/Os. Each contains 48 variants: three field residuals, plain
word symbols or three local byte selectors, and offsets -2, -1,
0, +1. Six source words per variant; independent physical word
oracle verifies both modified words and all surrounding words.
12 independently replayed DXR/map links, 24 fresh AAP/SIMH passes.
These are synthetic producer tests, not proven natural C producers.

All 700 historical C configurations and all 12 v200b synthetic
split configurations recompiled to identical assembly; retain
1424 guest results after checking actual historical artifacts.
20 runtime archives / 263 members source-rebuilt identically,
72 G3 objects and six generated tables remain identical.

### Boundary

Candidate: HOME/tmp/gcc-packed-symbol-v201.EWt3mEDi/prefix-v201a.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-SYMBOL-FINAL-20261206-V201A.json.
SHA256: d4d9aa8d3847900a6fda0c3ebbb6cbea9c942757c24a2f599db4484d9461e7fc.

The symbolic qualification covers small signed offsets, not every
large local displacement or later processor configuration. Exact
price joining was deferred in favor of correcting the reproduced
relocation defect. Natural late split/derived-address reachability,
remaining pair/volatile domains and G2/G5-G7 remain open.
No new RAM/speed claim, production install, commit or full cross-CPU
sweep. DAS size deferred. source_complete=false, deployment_ready=false.

<a id="packed-element-address"></a>

## PDP-6 GCC embedded packed element addresses and SCmode (v204c)

### Defect and repair

The existing packed SCmode fixture fails when its continuous packed
record array is placed in a word-addressed enclosing record.
There are two distinct defects. The packed coordinate walker in
expr.c excluded mixed-stride SCmode and memory-home SCmode
parameters. In addition, the dynamic ADDR_EXPR byte-pointer
producer in pdp10.c excluded packed records from element stride
scaling. Address-taking advanced by one byte instead of the
declared record extent.

The initial v204a admission-only change still failed the embedded
fixture (exit 2, fail_id 2). v204b restores stride scaling for
continuous packed records; the fixture passes. A separate
three-byte homogeneous packed record showed the same unscaled
address calculation. v204c uses declared extent for local packed
record elements whenever the existing stride divisibility check
succeeds; the extended-address path is unchanged.

Admit the existing SCmode pair transfer to local mixed-stride
and qualified memory-home parameter roots. Constant real/imaginary
component coordinates of memory-home parameters use physical
MEM slices, as for named roots. No new complex arithmetic
implementation, MD, ABI or runtime change.

### Qualification

The ordinary C regression gcc-pdp6-packed-element-address-v204.c
checks 3-, 7- and 11-byte packed records. Compare addresses with
independent char-pointer arithmetic and raw byte values; cover
named, local, indirect, by-value parameter and post-increment
indices, all four element positions.

The testkit derivation script derive-gcc-pdp6-packed-pair-v204.py
mechanically reuses the existing GNU-extension SCmode fixture.
One variation embeds the array in a word-addressed record.
The second also checks volatile by-value enclosing-record reads
with variable indices and fixed real/imaginary component reads.
The generated source is stored and hashed in each test work
directory; the original fixture and derivation script are bound
in the source ledger. No new manually written complex-type
implementation is added.

48 new configurations (three fixtures, base/PDP-6, native71/raw72,
O0/O1/O2/Os) independently linked and executed on AAP and SIMH:
96 passes. Four old v203a negative-control configurations (both
ABIs, PDP-6 O2, address and embedded SCmode fixtures) reproduce
eight expected guest failures. Ordinary address fixture exits 1,
fail_id 11 decimal; SCmode fixture exits 2, fail_id 2.

All 796 historical C configurations and all 24 prior synthetic
injection configurations recompiled identically; retain 1592 and
48 earlier guest results, respectively. All 512 previously
qualified scalar/DI/partial-wide transaction intervals retained
after exact image, log and observer source checks. This is not a
new SCmode-specific bus qualification.
All 20 archives / 263 members source-rebuilt identically.
All 72 G3 objects and six generated tables remain unchanged.

### Independent userland change

The EDCORE include dependency changed from edcore_packed_v1.inc
to edcore_packed_v3.inc in two Makefile locations. Reversing only
these changes recovers the exact v203a hash. All four actual
Makefile/driver archive selection queries and archive identities
match the qualified ledger. No userland Makefile edit was made
by this task. No complete EDCORE, userland or boot integration
qualification is claimed.

### Boundary

Candidate: HOME/tmp/gcc-packed-ctor-v204.pRbldIFR/prefix-v204c.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-ELEMENT-FINAL-20261206-V204C.json.
SHA256: 754bf005e362adedef5b57dad9c458f1674ab5a0249b0c13093b3518284662ca.

The specific mixed-stride and parameter regressions are closed.
Additional SCmode-specific volatile whole-pair store provenance
and transaction cases, scalar metadata/frame and derived address
coverage, exact instruction pricing and G2/G5-G7 remain open.
No fair RAM/speed comparison with the incorrect baseline,
production install, commit or full cross-CPU sweep.
source_complete=false, deployment_ready=false.
