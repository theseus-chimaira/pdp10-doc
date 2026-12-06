# GCC PDP-6 packed byte-stride subobjects of word roots (G5a3d5j, v193a)

## Defect and repair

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

## Qualification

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

## Remaining scope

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
