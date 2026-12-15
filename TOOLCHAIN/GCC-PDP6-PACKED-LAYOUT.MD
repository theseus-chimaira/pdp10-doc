# GCC PDP6 PACKED LAYOUT

Historical GCC/PDP-6 packed layout, field addressing and lowering research from 2026-12-05 to 2026-12-07. Original experiments, source identities, measurements and qualification limits are retained. These are historical results, not current compiler release acceptance.

<a id="packed-union"></a>

## GCC PDP-6 packed union root qualification (G5a3d5i, v192)

### Scope and results

Qualify the word-addressed union root acceptance introduced in
v191a without changing compiler sources or binaries. Two new
fixtures use only the active record union member.
gcc-pdp6-packed-union-root-v192.c exercises indirect and volatile
by-value union roots, dynamic member arrays, a postincremented
index, neighboring fields and preservation of the caller's copy.
gcc-pdp6-packed-union-width-v192.c exercises 9/18/27-bit leading
fields with a crossing 36-bit scalar, a three-word union,
and a one-word union with signed nine-bit field. Both volatile
and nonvolatile one-word parameter forms are exercised.

32 new exact independently reconstructed image/map links,
64 AAP/SIMH executions PASS. Both architectures and integer
ABIs, O0/O1/O2/Os. Normal and GDB-traced assembly identical.
700 post-reload field-emitter calls, no nested/derived
reconstruction, late split or AC0-source store. Twenty exact
O2 function output checks: three crossing field stores and
two one-word parameter stores across four profiles.
The crossing 27/9 and 9/27 fragments use DPB; the two 18-bit
fragments use HRRM/HRLM. Nonvolatile one-word union updates
use AC1 directly, while the volatile parameter has a stack
memory home. These are actual emitted paths, not assumptions
about all union argument layouts.

Two retained-evidence audits reproduce the semantic manifest.
The v191a source, compiler, host tools and archive identities
are verified unchanged. Retain the previous 428 candidate links
and 856 guest executions without rerunning them. The 32 new
cells are distinct from the inherited cells. The combined
bounded domain is 460 links and 920 guest executions, not a
fresh 460-cell matrix. No runtime rebuild or new MD inventory
is necessary for this unchanged-compiler checkpoint.
No new defect established; no source implementation change.

### Remaining scope

Other union layouts are not formally verified. The original
synthetic AC0 collision remains unresolved globally. Natural
nested split-store interference, derived-address reachability,
remaining metadata/fallback, general alias/interference, pair
operands, exceptional RTL and G2/G5-G7 remain open.
No full cross-CPU sweep, measured RAM/speed claim, production
installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-indirect-root-v191.xJho5gAd/prefix-v191a.
Evidence: HOME/tmp/gcc-task-g5-union-root-v192.wxtrpVHL.
Final manifest: PDP6-GCC-PACKED-UNION-FINAL-20261205-V192.json.
SHA256: fefc246890c827003c14b0ea4cc59ba773730ef286ed3ca709550d8babcf86f5.

<a id="packed-mixed-stride"></a>

## GCC PDP-6 packed byte-stride subobjects of word roots (G5a3d5j, v193a)

### Defect and repair

V191a recognizes a word-addressed enclosing aggregate only if every
variable array stride is a whole word multiple. A continuous packed
54-bit member-array element instead has a six-byte stride. The old
generic path treats that stride as six words and uses a fixed local
field split and a destination reread for the volatile assignment.
The new gcc-pdp6-packed-mixed-stride-v193.c fails with exit 1,
fail_id 1 at PDP-6 O0/O2/Os on both AAP and SIMH.

Changes are confined to expr.c. Carry a byte_stride flag through the
packed coordinate walker and its access consumers. For a proven
word-addressed root and a non-word dynamic stride, retain the byte
displacement and convert the root's word pointer to a nine-bit
pointer at byte zero, using the existing pdp10_convert_ptr helper.
Then use the existing dynamic packed scalar lowering. The ordinary
word-stride path retains word_delta and does not require the conversion.
The continuous byte-addressed root path is unchanged. The new
mixed-stride acceptance excludes pair fields and preserves the
existing local-address, memory-home and integral-byte stride guards.

The correct dynamic field code uses more instructions than the old
incorrect fixed-position store. No new runtime helper, ABI or MD
definition. No measured RAM or speed improvement is claimed.

### Qualification

476 candidate exact independent image/map links and 952 guest runs
PASS. All 460 historical assembly identities match, including all
32 union configurations from v192, freshly compiled and executed.
16 new configurations cover both architectures and integer ABIs,
O0/O1/O2/Os. Three old control links and six guest results reproduce
the original failure marker. The new fixture checks named, indirect
and volatile by-value enclosing records, four positions in a packed
member array, nine boundary values, an index evaluated once, assignment
results, adjacent fields and preservation of the caller's copy.

The three old traced configurations contain 45 field-emitter calls,
36 late split-store calls and 18 AC0-source stores. The 16 new traced
configurations contain 32 field-emitter calls, zero late split calls,
no derived or reconstructed addresses. Normal and traced assembly
match. The dynamic scalar path can emit other ordinary word operations
outside this traced helper, so the counts are not instruction totals.

All 20 archives and all 263 member instances source-rebuilt
byte-identically; 72 G3 compiler objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce each semantic and rebase
manifest byte-for-byte. These audits do not rerun guest execution.

### Remaining scope

The original synthetic nested-memory AC0 collision remains unresolved
globally. Natural derived-address and split-store interference have
not been demonstrated or excluded. Combined variable word/byte strides
and narrower fields in the newly accepted domain need additional
qualification; mixed-stride pair fields remain excluded. General
scalar metadata, frame fallback, alias/interference, pair operands,
exceptional RTL and G2/G5-G7 remain open.
No full cross-CPU sweep, production installation or commit.
DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-mixed-stride-v193.D4Kn96qw/prefix-v193a.
Original source: before-v193-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-MIXED-STRIDE-FINAL-20261205-V193A.json.
SHA256: b9306acca0ff762b36dd59bb387f8bc2754f30000ab19bf858c30430aaafa462.

<a id="packed-mixed-grid"></a>

## GCC PDP-6 combined packed word/byte strides (G5a3d5k, v194)

### Scope and results

Qualify the v193a mixed-stride scalar coordinate path without
changing compiler implementation. Two new fixtures:
gcc-pdp6-packed-mixed-grid-v194.c combines independent variable
word and byte strides through a word-addressed enclosing array.
Its 54-bit packed element contains signed nine-bit, unsigned
16-bit and unsigned 18-bit fields, with non-byte-aligned positions,
crossing and noncrossing fields. Test two postincremented subscripts,
assignment results, distinct neighboring field values and enclosing
word guards over eight element positions and fourteen input values.
gcc-pdp6-packed-mixed-byte-v194.c exercises byte-aligned signed and
unsigned nine-bit fields in a volatile by-value enclosing parameter
with two independent array indices. Check truncation, signed result,
single evaluation, neighboring fields and preservation of the
caller's original copy across eight positions and nine input values.

32 new exact independently reconstructed image/map links,
64 AAP/SIMH guest executions PASS. Both architectures and integer
ABIs, O0/O1/O2/Os. Normal and GDB-traced assembly identical.
The byte fixture has 116 actual post-reload field-emitter calls.
The unaligned grid has none because the dynamic physical scalar
path emits ordinary word operations instead. Neither fixture
has a nested/derived reconstruction, late split or AC0-source
field-emitter store. Sixteen O2 function checks bind exact static
opcode counts: three grid assignment functions and one byte
parameter update in four profiles. The grid uses word slicing;
the byte update emits LDB/DPB. Static instruction counts are
not dynamic memory access counts or timing measurements.

Two retained-evidence audits reproduce the semantic manifest.
The v193a source, compiler, host tools and archive identities
are verified unchanged. Retain the previous 476 candidate links
and 952 guest results without rerunning them. The 32 new cells
are distinct: combined bounded domain 508 links and 1016
guest executions, not a fresh 508-cell replay.

### Remaining scope

No new compiler defect established. Mixed-stride pair fields
remain excluded by the current coordinate walker. Other narrow
layouts are not exhaustively verified. The original synthetic
nested-memory AC0 collision remains unresolved globally; natural
reachability of that collision and derived addresses is open.
Remaining scalar metadata/frame fallback, alias/interference,
pair operands, exceptional RTL and G2/G5-G7 remain open.
No new compiler build, runtime rebuild, measured RAM/speed claim,
full cross-CPU sweep, production installation or commit.
DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-mixed-stride-v193.D4Kn96qw/prefix-v193a.
Evidence: HOME/tmp/gcc-task-g5-mixed-grid-v194.cHiCCilo.
Final manifest: PDP6-GCC-PACKED-MIXED-GRID-FINAL-20261205-V194.json.
SHA256: 43f5ef21c1883c73679f77eb0d81491eafefa54b6d48387e56f7fe9cd4df34d3.

<a id="packed-mixed-pair"></a>

## GCC PDP-6 mixed-stride D-format pair fields (G5a3d5l, v195b)

### Defect and repair

The v193a packed coordinate walker rejected non-word-multiple
dynamic strides for two-word floating values in word-addressed
roots. Generic lowering fails the guard and adjacent-field checks
in gcc-pdp6-packed-mixed-pair-v195.c. The record contains a 72-bit
double and two nine-bit guards, giving a 90-bit or ten-byte stride.
The three old PDP-6 O0/O2/Os control links fail with exit 1 and
fail_id 3 on both models.

An initial v195a experiment removed the pair exclusion and passed
the six focused runs. Restrict the final v195b change to DFmode,
leaving SCmode mixed-stride acceptance unchanged. The existing
byte-coordinate conversion and two-word physical slice helper
handle the D-format bits without numeric conversion. Only expr.c
changes. No new runtime helper, ABI, MD definition or late scratch
fix. Volatile and memory-home pair parameter acceptance is not
broadened by this change.

### Qualification

540 candidate exact independent image/map links and 1080 AAP/SIMH
guest results pass. All 508 historical assembly identities match.
The 32 new configurations cover both architectures and integer
ABIs at O0/O1/O2/Os. Three old control links and six guest results
reproduce the old failure. Test named and indirect enclosing arrays,
two dynamic indices, postincremented subscripts, five finite double
values, eight positions, assignment results and preservation of
neighbors. The additional gcc-pdp6-packed-mixed-pair-words-v195.c
oracle checks sizeof and independently reconstructs all 24 physical
words of the enclosing array using declared bit coordinates and
each value's native two-word representation, with 960 raw-word
comparisons per successful execution. It uses the target's existing
union representation contract. All 16 raw-word configurations and
32 guest executions pass. No exhaustive floating representation
or physical hardware proof is claimed.

The three old traces contain seven field-emitter calls. The 32 new
traces contain 64 such calls. Neither cohort enters the late split
helper, derived address or nested reconstruction branch. The
dynamic pair lowering emits ordinary word operations outside
that helper, so the trace counts are not instruction totals.

All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce semantic and rebase manifests
byte-for-byte; these are not additional guest executions.

### Remaining scope

Natural nested-memory AC0 interference and derived-address
reachability remain open. The mixed-stride SCmode and volatile
or memory-home pair paths are not newly qualified. Remaining
scalar metadata/frame fallback, alias/interference, pair operands,
exceptional RTL and G2/G5-G7 remain open.
No full cross-CPU sweep, measured RAM/speed claim, production
installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-mixed-pair-v195.ygrXOtFC/prefix-v195b.
Original source: before-v195-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-MIXED-PAIR-FINAL-20261206-V195B.json.
SHA256: 5de649ba98bc3b7738af310abdfd73ee4e3ee93cfbdca73ca40fb5b8e7da2136.

<a id="packed-wide-fields"></a>

## PDP-6 GCC dynamic packed wide bitfields (v203a)

### Defect and repair

The packed coordinate walker rejected DImode bitfields narrower
than 72 bits. Generic lowering lost the physical byte stride in
a word-addressed enclosing record. The 45-bit fixture on v202a
reproduces corrupted surrounding words (exit 1, fail_id 3).

Admit the existing supported 37..71-bit partial DImode field
domain on local-address targets. Represent the payload as two
left-aligned raw 36-bit words during physical access, independently
of native71's redundant low-word sign bit. Convert the extracted
payload to the appropriate signed/unsigned native71 or raw72
arithmetic pair; truncate assignment results to the field width
without rereading volatile storage. Handle constant coordinates,
dynamic byte strides, indirect roots, memory-home parameters
and unaligned constructor leaves. Full-width pairs retain their
existing path; no runtime, ABI or MD change.

A partial store preserves the two boundary words only where bits
outside the field must survive. Fully owned words are written
without first reading them. The third word is accessed only when
the actual interval crosses the second boundary.

### Qualification

Three new fixtures: focused 45-bit failure, independent generated
grid, and marked volatile transactions. The grid exercises signed
and unsigned 37, 45, 52, 53, 70 and 71-bit widths, including
non-byte origins, four residuals, truncation, canonical sign
replication, constructors, fixed/dynamic/indirect accesses and
volatile by-value parameters. Python computes physical payload
and arithmetic input/result words independently. No arbitrary
exhaustive numerical enumeration claimed.

80 newly qualified configurations across base/PDP-6, native71/
raw72 and O0/O1/O2/Os: 48 for the three new fixtures and 32 for
the existing v60b physical and static wide-field tests.
160 fresh AAP/SIMH guest passes. Two old 45-bit O2 controls
(71/72), four expected guest failures at fail_id 3.

The v202 AAP request observer is reused with identical CPU,
adapter, and model inputs. Sixteen new trace runs, 256 marked
intervals for unsigned 45-bit and signed 70-bit fields; exact
physical read/write sequence matches the independent extent oracle.
Includes partial and full middle words, a third word only when
needed, and boundary-preserving writes. The earlier 256 scalar/DI
intervals remain bound to identical images and verified logs.

All 716 historical C configurations and all 24 prior synthetic
injection configurations recompiled identically; retain 1432 and
48 earlier guest results respectively. All 20 archives / 263
members source-rebuilt identically. All 72 G3 objects identical
to the v202a ledger, six generated tables unchanged.

### Independent DAIMOS source drift

The ongoing EDCORE work changed userland/Makefile during this
qualification. Inverting only its five EDCORE additions recovers
the exact previous SHA256. The actual current Makefile and driver
select the four expected libgcc archives; hashes match the
qualified runtime ledger. New Makefile identity is recorded,
not substituted silently. No userland Makefile edit was made
by this task. No complete EDCORE, userland or boot integration
qualification is claimed.

### Boundary

Candidate: HOME/tmp/gcc-packed-width-v203.iNo9d35x/prefix-v203a.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-WIDE-FINAL-20261206-V203A.json.
SHA256: c5af8a69228bc14e45ca91e004e659257f82fbb628ff37b251a143d4e1e8d478.

Remaining mixed-stride SCmode and other unqualified pair layouts,
additional volatile families, scalar metadata/frame and derived
address provenance, exact cost joining and G2/G5-G7 remain open.
No fair speed/RAM comparison with incorrect baseline, physical
hardware timing claim, production install, commit or full
cross-CPU sweep. DAS size deferred.
source_complete=false, deployment_ready=false.
