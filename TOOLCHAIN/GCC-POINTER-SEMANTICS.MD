# GCC PDP-10 pointer representation and correctness

The current ABI distinguishes word pointers and native byte pointers. See [DAIMOS-DATA-ABI.MD](DAIMOS-DATA-ABI.MD). The records below describe completed historical corrections and their exact qualification scope, not a new ABI.

Historical record commands, symbols and evidence paths remain unchanged except for documentation cross-references. Current naming policy is in [GCC-CLEANUP.MD](GCC-CLEANUP.MD).

## Address subtraction and reassociation

2026-12-14. The constant folder formerly rejected pointer operands in
split_tree before applying negate_p, which could turn subtraction into
addition. The repair in gcc/fold-const.c rejects reassociation at entry
when result or stripped operands have pointer type. This preserves the
word/byte pointer representation distinction without losing negation.
The already corrected private compiler (cc1 SHA256
cb1c409bef4e08be60ab148b9b47c152b0e077cd6bc68436345e7a42e083c59f)
passes 48/48 reserve and arithmetic regression cells: both integer ABIs,
O0/O1/O2/Os, PDP-6 SIMH/AAP and KA10 SIMH. Use the existing
`make test-gcc-address-subtraction` target in daimos-testkit with a matched
private prefix and compiler. Evidence HOME/tmp/gcc-address-subtraction.mUziREXD.
The installed compiler is not repaired by this documentation change;
full compiler release qualification and coordinated installation remain open.

## Packed record bytepointer

Historical record: GCC PDP-10 Packed 9-bit Record Pointer Correction.

Status: implemented, committed, and verified on 2026-11-18.

Compiler repository: `pdp10-gcc`, commit `c099c40`.
Test ownership: `pdp10-testkit`, original
`misc/compat/packed-char.c` and new
`misc/compat/gcc-packed-record-pointer-v1.c`.

### Problem

For an explicitly packed structure containing three 9-bit C
characters, `sizeof(struct packed3)` is 3 addressable characters
(27 bits). An array of such structures must use a 27-bit stride.
The GCC PDP-10 constant array-offset path previously inserted unused
padding to the next 36-bit word. Consequently, its emitted stores
used word-separated records while `struct packed3 *` pointer
arithmetic advanced by three 9-bit bytes.

Independent errors compounded the mismatch. Ordinary field expansion
discarded the native pointer's byte position and reconstructed
`POINT 9,(register),position` from the record's field offset.
That is not equivalent to loading or storing through a native PDP-10
byte pointer whose P/S selector already identifies a byte in a word.
At higher optimization levels, GCC also merged distinct fields'
loads before final output, so an assembler-output-only substitution
could not repair the lost accesses.

At `-O0`, the record pointer could be held in an automatic
stack slot. The address constructor then discarded the P/S bits
of the loaded pointer and reinstalled a default selector, even
though the pointer had already been advanced across a word boundary.

### Compiler correction

The PDP-10 GCC 3.2 backend now makes three coordinated changes:

1. `gcc/config/pdp10/pdp10.c`:
   `pdp10_md_array_offset` skips whole-word tail padding for
   explicitly packed record/union constant array subscripts,
   preserving the actual type-size bit stride. Ordinary scalar
   byte-array padding is unchanged.
2. `gcc/expr.c`: the packed 9-bit `COMPONENT_REF` read and
   assignment paths form exact native QImode byte-pointer MEMs
   before the normal RTL optimization passes. This preserves
   distinct byte addresses for loads and stores through packed
   record pointers; the constant-index field-read case is also
   lowered to the exact byte address.
3. `pdp10_dynamic_addr_expr_byte_pointer` accepts the encoded
   indirect pointer whether stored in a register or stack memory,
   and applies the field-byte displacement without clearing its
   P/S selector.

The special early paths are restricted to nonvolatile explicitly
packed 9-bit scalar record fields. No general volatile-field,
other-byte-size, or cross-compiler packed aggregate ABI claim follows
from this check. No runtime helper or DAIMOS resident object was
introduced.

### Verification

Two source-level regressions execute against the real target CPU:

- Original packed-char oracle: record/array size, contiguous fields
  and pointer increment to the next three-character record
- Expanded packed-pointer oracle: field writes and subsequent reads
  through a pointer, increment across 36-bit word boundaries, and
  constant-index verification of all six affected fields

Each passes for PDP-6, KA10, KI10 and KS10 with `-O0`,
`-O1`, `-O2` and `-Os` (32 successful target-executed cells).
The same 32 cells passed with the repaired GCC installed as
`$PDP10_PREFIX/lib/gcc-lib/pdp10-dec-none/3.2/cc1`.
Its SHA256 is
`d43034a6151e57787514ff6293b6d8da846de34a6192766d701505dab1eb6cc8`.
The prior compiler is saved as
`cc1.pre-packed-record-20261118-v1`.

Adjacent PDP-6 packed-bit-pointer, bit-pointer arithmetic and
char-word-boundary tests passed in six additional staged
compiler/runtime cases. The complete source/verification record,
including the failing pre-fix output-stage-only experiments, is in
`pdp10-testkit/docs/PDP10-GCC-PACKED-RECORD-BYTEPOINTER-20261118-v5.md`.

### Unrelated open compiler and runtime gates

The earlier GCC dynamic-sized `va_arg` compiler ICE was resolved
separately in `pdp10-gcc` `66f5a15`. Its original variadic
aggregate execution still fails; the compiler-generated copy must
be investigated against the real 9-bit byte-pointer `memcpy` ABI.
Historic `varargs.h`, hosted allocator/I/O dependencies, and full
compiler/DAIMOS matrix verification remain separate.

## Static byte pointer relocation

Historical record: GCC PDP-10 Static Byte-Pointer Relocation Correction.

Status: repaired and verified using a staged GCC build on 2026-11-23.

### Architecture and failure

An unextended PDP-10 byte pointer uses a 36-bit word containing a
byte-position/size (P/S) selector in its left half and an 18-bit
word address in its right half. A static symbolic pointer contains
a relocatable word address plus an encoded selector.

GCC's generic static `MINUS_EXPR` expansion combined the address and
an integer displacement using `plus_constant`. For subtraction this
can borrow into the P/S field. That transforms a valid 9-bit byte
pointer into a different byte-pointer encoding even when the object
file assembles successfully. The proper operation advances the byte
position across 36-bit word boundaries while preserving the byte size.

Tree reassociation was a second independent problem. The generic
folding pass can strip a Pmode pointer cast, treating an `int *` word
pointer and a `char *` 9-bit byte pointer as the same representation.
Their target representations are not the same. Preventing a bad raw
subtraction alone is insufficient if the cast is already discarded.

### Compiler implementation

Four areas cooperate to preserve static pointer semantics:

- `gcc/fold-const.c`: preserve pointer-typed subtrees rather than
  reassociating an offset across a representation-changing cast.
- `gcc/varasm.c`: retain pointer-typed expressions in static scalar
  and aggregate initializer expansion instead of discarding the cast.
- `gcc/config/pdp10/pdp10.c`: evaluate constant word-pointer offsets
  symbolically, and constant local byte-pointer offsets with the
  existing ADJBP simplifier, without generating temporary registers.
- `gcc/expr.c`: in a constant static byte-pointer `MINUS_EXPR`, use
  the target ADJBP simplifier instead of `plus_constant` on the 36-bit
  encoding. Unfoldable cases remain visible to the initializer
  validation path instead of being silently emitted as raw arithmetic.

The assembler's local symbolic pointer output keeps selector and
relocatable right-half address independent. The fix does not introduce
any new runtime helper or DAIMOS resident code.

### Verification and limits

The `pdp10-testkit` source
`tests/semantic/regression/pdp10-static-pointer-cast-offset-v1.c`
exercises static pointer variables and a static aggregate. Volatile
accesses force reads of the initialized pointer words. It checks
four-, five- and eight-byte negative offsets, casts to and from
word pointers, plus-negative syntax, and referenced integer values.

All **44 applicable local GCC profiles passed** in the target emulator.
The exact original 414-cell GCC ICE baseline remains at zero ICEs,
with its prior 205 passes, 176 diagnosed compile failures, and 33
runtime failures unchanged. Nineteen adjacent pointer tests had
identical statuses with staged and installed compilers; the eight
runtime failures observed there are not resolved by this change.

Evidence and the A/B experiments are recorded in
`pdp10-testkit/history/GCC-STATIC-POINTER-RELOCATION-20261123-v1.md`.
The testkit records live in its versioned `workdir` result folders.
The installed compiler in `$PDP10_PREFIX` was left unchanged.

An additional independent test,
`tests/semantic/p10-static-pointer-rh18-v1.c`, was incorporated
from the previously untracked testkit source during repository
consolidation. It compares dynamically computed pointers with
standalone and aggregate static initializers after negative byte
offsets and casts back to word pointers. All 44 registered GCC
profiles passed in the emulator; see
`pdp10-testkit/workdir/static-pointer-orphan-20261123-v1/results-v1.tsv`.

### Verified additional upstream GCC linkage repair (v8)

The unmodified GCC upstream test
`tests/semantic/upstream/generic/20021101-1.c` contains global
initializers casting a word pointer to `char *`, subtracting eight
9-bit bytes, and casting back to `int *`. All its 44 previously
registered `link_fail` cells were due to corrupt negative RH18
relocation addends: `dlink` reported `RH18 relocation overflow`.

After the compiler repair, all 44 original cell identities pass
compilation, linking, and execution using the staged compiler.
The exact original failure keys were compared to the 44 new
checkpoints, and every new status is `pass`.

Result table:
`pdp10-testkit/workdir/static-pointer-upstream-link-20261123-v32/results-v1.tsv`.
This establishes the repair of those 44 link failures only; other
previous linker failures remain separate and require their own
verification.

This verification applies to local RH18 pointers; extended addressing
and unrelated compiler/runtime behavior require their own acceptance.

## Bitpointer speculation

Historical record: GCC logical bit-pointer speculation repair v20.

Status: verified bounded runtime repair, 2026-11-24.

### Failure

PDP-10 short16 pointers can denote native S=16 byte positions or
exact packed fields represented by logical S=1 bit pointers. GCC
selects these representations at runtime. On pre-KL10 CPUs, the
logical branch previously contained an opaque untyped ADJBP
operation lowered at assembler output into a reverse IBP search.
GCC optimization could hoist this ostensibly pure instruction ahead
of the selector branch. A native S=16 pointer then entered a search
intended for S=1, which never found its target. A representative
PDP-6 O1 guest looped at octal PC 005127..005132 and expired the
100-million-step simulator limit.

### Correction

The logical S=1 branch now expands through typed one-bit pointer
arithmetic expressed as real RTL. Constant multiples of 36 bits
become right-half word-address adjustments without loops; otherwise
the established real RTL pointer adjustment remains available.
Large counts are not truncated through the host-int helper. Zero
offsets preserve the original pointer. The optimizer sees the real
control flow of any necessary bit steps, and cannot speculate an
opaque nonterminating assembly loop into the native pointer path.
KS10 native ADJBP continues to use the hardware instruction.

Implementation is in `gcc-pdp10/gcc/config/pdp10/pdp10.c`.

### Acceptance

The official independent PDP-10 testkit run of
`runtime-byte-pointer-diff.c` advanced from 9/36 PASS and 16
timeouts to **33/36 PASS and zero timeouts**. The remaining three
failures involve two separate KS10 optimized load defects (one O1
signed 9-bit extraction and O2/Os halfword selection); they have not
been accepted or discarded.

The new registered C89 short16 reverse-pointer test passes 36/36
GCC profile cells. All 216 cells of six older v17-v19 GCC test
sources also pass unchanged under strict exit policy. This is a
bounded correctness result, not a complete full matrix run.

Detailed source-linked results are in
`pdp10-testkit/history/PDP10-SHORT16-REVERSE-POINTER-20261124-v20.md`.

## Packed pointer word strides

Historical record: GCC packed pointer storage and word strides (v60c).

GCC `e13df473` extends the existing physical packed-scalar reference
recognizer in expr.c to pointer-valued fields. Pointers remain full
36-bit values: their encoding, null value, and call ABI do not change.
Previously an unaligned pointer load could reconstruct both halves
while the store overwrote the whole containing word.

The recognizer retains the constant physical field position and
accumulates a separate word displacement whenever all variable
array strides are word multiples. A direct, memory-backed,
word-addressed declaration can use this coordinate with the existing
native record MEM and constant scalar slices. Continuous byte-addressed
records retain their existing byte-coordinate path. Both integral
and pointer-valued packed scalars use this rule; the wider scope is
necessary to preserve neighboring indexed integer fields in the
same aggregate. The halfword-aligned crossing case uses the
existing native halfword loads/stores. No runtime routine,
new ABI, fixed storage or runtime archive change.

The initial pointer-only change passes the original constant-index
probe but fails the variable-index probe. The separate word
coordinate repairs dynamic pointer indexing; the physical-word
oracle then exposes the same issue for neighboring integer fields.
The final v3 candidate covers both. These intermediate failures
are preserved in the evidence directory.

### Acceptance

Testkit `698ae8a8` adds gcc-packed-pointer-words-v60c.c and
gcc-packed-pointer-continuous-v60c.c, each registered across 44
GCC profiles. The first independently compares the physical
halfwords of local and global aggregates, nested array strides,
pointer assignment results, null values, neighboring fields,
single-evaluation subscripts and function pointer calls. The
second tests indirect and indexed continuous records with a
nonzero byte position. Both fail with the saved v60b compiler
on PDP6 O2 and pass with the final candidate.

Original pdp10-packed-pointer-array-v1.c 16/16 PASS, new word
oracle 44/44, new continuous oracle 44/44: 104 targeted passes.

Separate 556-cell guard replay: 512 PASS, 44 existing run_fail.
Comparison with the applicable prior checkpoints and exact
v60b replay of 15 apparent recoveries: 508 prior passes retained,
four genuine packed-pointer-global-1.c recoveries and 44 unchanged
strct-pack-1.c failures (packed double fields). Eleven strct-pack-3.c
cells already pass with v60b and are not new recoveries.
Combined 660 distinct selected matrix cells: 616 PASS,
44 unchanged run_fail. No new regression.

Original 404 link-failure cohort remains 259 verified runtime
passes, 48 corrected registrations and 97 unresolved. This repair
addresses runtime failures, not that linkage cohort.

### Scope

No general claim for volatile packed fields, arbitrary indirect
word-addressed packed records, packed multiword floating fields,
extended-section runtime or native self-hosting. No full-matrix
rerun. The 44 existing packed-double failures are a candidate
for the next compiler investigation. New target runtime routines,
when required, are to use hand-optimized PDP10 assembly with
RAM consumption and execution speed prioritized. No new target
routine was required by this repair.

### Evidence

`$HOME/tmp/gcc-packed-pointer-v60c.oVkEQwwA`:
probe-v1, dynamic-v1/v2, words-v2/v3, words-before,
continuous-baseline, continuous-candidate-v3, targets-v3,
continuous-v3, guards-v3, recovery-baseline-v1,
recovery-baseline-v1.tsv, guard-comparison-v60c.tsv and build-v3.log.
Installed compiler-only install-v3/local.tar.gz SHA256:
`6dc870fbb96a9707a1a9f20e35fff075d935c69f7699a9dde2069fd7339b8c8f`.
No DAIMOS kernel changes.

## Local pointer integer

Historical record: Local pointer-to-integer representation (v60i).

GCC `0006e0ce` preserves the full materialized pointer word at a
runtime conversion to a 36-bit integer. The new RTL conversion is an
identity on the register bits, but not a symbolic relocation. It
coalesces to no instruction when input and result use the same AC.
Subsequent integer ADD/SUB operations can therefore carry or borrow
between halves instead of being folded into an RH18 relocation that
changes the byte-pointer selector. Absolute integer constants need no
materialization. Scope: local pointer representation only.

Testkit `f6c56341` adds gcc-pointer-integer-runtime-v60i.c, comparing
byte, halfword and word pointers converted to integers against volatile
reference words, including actual carry/borrow. The original volatile
short-offset regression failed three PDP-6 optimized cells on v60h;
all four original and all 44 new regression cells pass on v60i.
The old compiler failed 33 of the new cells at link time. Candidate
and installed acceptance: 48/48 PASS. Broad comparison, 836 cells:
676 PASS, 144 compile_only, 16 pre-existing run_fail on each version,
identical per-cell status. No ABI or runtime library changes.

This does not implement full-word symbolic integer initializers or
new relocation kinds. See KCC-EXTERNAL-VOID-20261128-V61P.MD and
DOBJ1-RELOCATION-BOUNDARY-KCC-INDEX-20261128-V61QRS.MD.

Evidence under $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
pointer-integer-before-v60i, pointer-integer-stage-v60i,
pointer-integer-guards-before-v60i, pointer-integer-guards-stage-v60i,
pointer-integer-installed-v60i, install-v60i.
Compiler-only local.tar.gz SHA256:
793a49b7a7366aa638c7aecdd32dbe59b57215b3ff3417e2388cd1fe5982bbe6
Installed cc1 SHA256:
b01f17253ba25db1f1db492a2440782b3c7647d49c7508db70e8af78579aea0a

### Four-cell harness corrections (v60j)

Testkit `26685864` explicitly selects ISO C99 for c99-scope-1.c,
matching its original language-mode oracle. Optional simulator
observations now require a public definition in the linker symbol
map; private `static got` remains verified by the unchanged program
itself. Required exit status and failure-ID assertions are untouched.
Host runner-accounting tests and exact 8-cell replay pass.
Evidence: harness-replay-v60j. No DAIMOS kernel changes.

## Null pointer join

Historical record: GCC null pointer conversion control flow (v60g).

GCC `3f0e26d9` fixes pdp10_convert_pointer and pdp10_convert_ptr.
A conditional null bypass formerly skipped the definition of a result
pseudo when a local conversion allocated a different destination.
The initialized input pseudo now serves as the join value; on the
nonnull edge the converted result is copied into it if necessary.
The null edge retains zero. No new target runtime or permanent storage.

Testkit `d1f86475` registers gcc-null-pointer-join-v60g.c, covering
null and nonnull conversions with another live pointer and a store.
Old installed compiler: three KI10 optimized failures in the original
20001203-2.c and three failures in the new KI10 regression selection.
Candidate and installed v60g: 88/88 PASS across both programs.
Independent 368-cell comparison: 316 pass, 36 compile_only and 16
pre-existing run_fail, with exact per-cell status equality.

Separately testkit `19cb7246` recognizes the equivalent GCC 3.2
syntax-error wording for the original cpp-19990413-1.c diagnostic.
Original fixture, diagnostic line, token and severity are retained;
negative oracle controls and exact replay passed.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h, including
null-stage-v60g, null-installed-v60g, null-guards-before-v60g,
null-guards-stage-v60g and diagnostic-after-v60g.
Compiler-only install-v60g/local.tar.gz SHA256:
d1753df0f66c000d1626a42a44b81bbba69d673adab4a2db6554bd65883dd011
Installed cc1 SHA256:
468414102390a58f8b256d5219f309f0d2f1c1e0e38edfc7f0300a8c931441c8
No kernel changes or full-matrix acceptance claim.

## Same base pointer units

Historical record: GCC v60x: same-base pointer difference storage units.

Compiler `197d392d`, testkit `64e13ead`, parent v60w.

The original sixteen failures of pdp10-aligned32-array-strides-v1.c
were reproduced on v60w. C front-end pointer_int_sum scales a PLUS_EXPR
offset into native address units (word, halfword, or unscaled units).
The same-base optimization in pointer_diff cancelled the bases but
then treated the offsets as C character units. For aligned records
of size 32, the old constant differences were 8 instead of 32 for
char pointers, 2 instead of 8 for int pointers and 0 instead of 1
for record pointers. Dynamic differences had the same factor error.
When both offset trees retained pointer type, the custom typed
subtraction could also prevent folding valid static same-base distances.

Restore C storage units before subtracting the two offsets: multiply
word offsets by four and native 18-bit offsets by two, using the
original arithmetic pointer type before the outer conversion. Other
widths retain their existing C-unit offsets. Strip an integer-to-pointer
wrapper from the numerical offset, convert to ptrdiff_type, and fold
ordinary integer multiplication. Only cancel a shared base across a
cast when its native coordinate is preserved: same-width representations
or finer native 36/18/9-bit pointers. Coarsening and mixed exact-width
representations retain the typed subtraction. No runtime helper,
mandatory stack allocation, writable global storage or ABI change.

The new gcc-same-base-pointer-units-v60x.c regression checks static
same-base differences and runtime differences across ordinary word,
halfword, byte, aggregate and aligned aggregate types, exact 6/7/8/16/32
widths, negative differences and single evaluation of side effects.
The original 16/16 and new 44/44 pass. On v60w the original 0/16
passed, and all 44 new cells rejected static initializers. A separate
runtime-only diagnostic (static checks removed solely to isolate the
runtime behavior) failed eight native O0/O2 executions at the halfword
assertion on v60w and passes eight on v60x. The unchanged original
alignment oracle validates strides, not physical global placement:
GCC still warns of maximum object-file alignment of four C units.

Guard replay: 1904 exact keys, 1476 PASS, 396 compile_only, 32
pre-existing run_fail (16 packed-complex, 16 byte-pointer-torture)
on each version. Every status matches individually. One initially
selected source, byteptr2/no-xkl2-byte-extend.c, was not registered;
the rejected guard invocation was replaced by a registered-only list.
No original matrix registrations or oracle expectations changed.

Extended KL10: all 48 existing gcc-global-* compilation checks at
O0/O1/O2/Os pass on both versions. The new fixture compiles in all
four profiles with eleven correct folded initializer values. Execution
was attempted, but installed dlink rejects --extended; no earlier
staged extended tools were located in HOME/tmp. This is a linker/tool
availability limitation, not evidence of extended runtime acceptance.
The full matrix, coarsening casts and arbitrary mixed packed logical
pointer cases have not been exhaustively tested.

Evidence $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
aligned-stride-probe-v60x (native runtime-only, extended compilation
and failed extended link), pointer-units-stage-v60x,
pointer-units-oracle-{before,stage}-v60x,
pointer-units-guards-{before2,stage2}-v60x,
pointer-units-installed-v60x.
Compiler-only install-v60x/local.tar.gz SHA256:
eade9380e8e2036aa5d59ca6e7bffa0af454a3bc2af7a931ba04e135ca2800ba.
Installed cc1 SHA256:
dcac2e4931e798e8e1f9a4fba9897c25be7dd6764fe9969ae99ef95816899f56.
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
No DAIMOS kernel changes.

## Stack pointer insert

Historical record: GCC v60t: right-half insert in outgoing argument slots.

GCC `9f4cf29e`; testkit `a6a9f207`; parent GCC v60s.

The original va-arg-2.c, va-arg-9.c and va-arg-10.c each had ten
historical O0 runtime failures. Instrumentation of va-arg-2.c identified
f5: strlen(format) returned 2 instead of 11. The caller correctly
expanded f+5 as a one-word address adjustment and one IBP, but stored
the updated address into the left half of the outgoing argument slot.
The first RTL dump contains a SET of ZERO_EXTRACT:SI, width 18,
position 18, and an AND with RIGHT_HALF. The final RTL recognizes the
older scalar-memory pattern (pdp10.md:799), whose output is HRLM rather
than HRRM. Anonymous outgoing slots satisfy pdp10_scalar_mem_p even
though they lack a pointer-valued MEM_EXPR. The physical extraction
position is already explicit; the scalar-memory predicate cannot
legitimately change it. Remove the conflicting redundant pattern and
use the existing HRR instruction pattern, which emits HRRM for memory.
No change to the ABI, runtime library, argument layout, or stack size.

Independent gcc-stack-pointer-insert-v60t.c checks positive and negative
constant steps with byte and halfword pointers, fifth and later
arguments, adjacent sentinel values, pointer equality and dereference.
Old compiler 34/44; candidate 44/44. All three original fixtures pass
132/132 applicable cells, including all 30 historical failures.

Separate guard comparison: 656 cells, identical per-cell statuses:
568 PASS, 72 compile_only, 16 pre-existing byte-pointer-torture failures.
The unrelated scalar-extension peepholes were not changed or claimed
fixed by this patch. No new exclusions or test modifications.

The next eleven-cell group was replayed against the candidate: 22/33
pass (990324-1.c and memcpy-1.c already repaired); all eleven O2
20020404-1.c failures remain. A diagnostic PDP6 O2 build with
-fno-optimize-sibling-calls passes, which isolates the next investigation
to the sibling-call path. That flag is diagnostic only, not a repair.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h,
varargs-probe-v60t, varargs-rtl-v60t, replay-10-before-v60t,
varargs-stage-v60t, stack-pointer-{before,stage,installed}-v60t,
stack-pointer-guards-{before,stage}-v60t, replay-11-before-v60u,
sibcall-probe-v60u. Compiler-only install-v60t/local.tar.gz SHA256:
dea9255a2e773c94515b2d96a6ce435f7f47c021ba3e960483e82dfa9d1105db.
Installed cc1 SHA256:
eef2f57688f290499847833638c694ec037af3189d6eb23f374569029c0b85ac.
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
No DAIMOS change or whole-matrix rerun. Extended-section execution is
not newly verified.

## Typed pointer wrap

Historical record: GCC PDP-6 typed local byte-pointer adjustment (v142d).

### Scope and implementation

G2.3e closes the remaining bounded typed-address obligation. The local
pointer result retains I/X and unused left-half bits, updates P/S as
appropriate to its canonical slot, and reduces Y modulo 2^18. This is
not an assertion that arbitrary C pointer arithmetic beyond an object
is defined. The assembly caller supplies synthetic encoded words and
does not dereference them. Ordinary object accesses are tested separately.

A full-word ADD/SUB can propagate address overflow into metadata.
On the 166 and KA10, native IBP can also carry into the left half.
The raw instruction semantics remain unchanged. For typed local
adjustments, split the signed count into floor word quotient and
nonnegative residual. Power-of-two slot counts use shift and mask;
other counts use signed division and normalize a negative remainder.
The residual loop is bounded by slots per word minus one (at most 35
for a logical S=1 pointer). Signed 36-bit counts, not host int counts,
are used throughout the existing v141a constant path.

For the bounded residual on pre-KI10 targets, HLLZ constructs a
zero-Y carrier with the original metadata. Fewer than one word's
worth of IBPs can advance that carrier by at most one word; its
Y therefore cannot overflow. Add its carry to the real address
and restore its updated left half with HLL. Later raw hardware
already preserves the left half. The word-add path updates only
Y using HRR or a constant-displacement HRRI. The new
pdp10_local_hrri_v142 pattern has an explicit nonzero index-register
constraint (x), an 18-bit immediate (I) and a local-only guard.
Numeric and symbolic constant construction retains canonical RTL.
Constant residuals greater than three use a bounded loop rather
than an unrolled instruction sequence.

### Candidate history

- v142: rejected during the private build because a noncanonical
  unsigned SI mask caused an unrecognizable AND instruction in calloc.
- v142a: canonical mask correction; 98,280 repaired synthetic cases
  plus ten expected old mismatches; 144 ordinary C guest checks.
- v142b: compact constant HRRI via the old address expression failed
  reload at O0 in four configurations (memory-held index); rejected.
- v142c: explicit index operand fixes the reload defect. All 116,856
  repaired synthetic checks and 144 C guest checks pass.
- v142d: zero-Y carrier replaces the saved-metadata mask sequence.
  Selected after the complete independent replay and size comparison.
  No general old-HRRI rewrite is implied.

### Qualification

Both AAP and SIMH, base and pdp6, native71 and raw72, O0/O2/Os:

- 4,869 synthetic cases per repaired profile/model: 116,856 passes.
- Five old failure controls on each model (ten expected mismatches).
- 2,352 direct numeric/symbolic constructor checks, three old
  constructor mismatch controls.
- 72 ordinary C cells, 144 guest checks, 36 unchanged assembly cells.
- Raw constant and dynamic ADJBP: 1,629 and 3,407 template cases per
  model, 14/14 configurations each, preserving native rollover.
- Optional heap/math/stdio archives: 40/40 configurations for each
  of base and pdp6 on both models; 20 negative links rejected for
  each architecture.
- 568 MD definitions, 563 generated rows, 64 profiles, 577 output
  paths and 104 lowering roots. All 567 surviving definitions and
  562 prior generated rows reconciled, including code ordinal shifts;
  132 output and 123 lowering function bodies unchanged. Six
  generator replays match. Two rebase runs identical; three negative
  ledger controls rejected. Inventory and ownership audits pass.

### Resident storage tradeoff

12 of 20 archives are byte-identical to v141a, including all four
libgcc archives. Eight optional archives change. Their DARC resident
word totals (text + data + BSS, not archive file length) are:

| Archive (per ABI unless noted) | v141a | v142c | v142d |
| --- | ---: | ---: | ---: |
| heap native71 | 287 | 307 | 303 |
| heap raw72 | 285 | 307 | 303 |
| stdio-v1 | 894 | 972 | 962 |
| stdio-v2 | 928 | 1006 | 996 |
| stdio-v3 | 1786 | 1992 | 1972 |

The final carrier saves 88 resident words across the eight archive
instances compared with v142c. It still costs more than the faulty
v141a lowering; the archives are not all simultaneously resident.
No runtime cycle estimate or exhaustive size proof is asserted.
Changed archive indices and member counts match the prior versions.

### Status and evidence

G2.3e and G2.3 closed in the bounded review scope. G3 (DAS/link
transformations), G4 (full archive/member/dependency audit), G5
(form and semantic/price gaps), G6 and G7 remain open. No arbitrary
noncanonical field pointer, later-CPU execution, physical hardware
or exhaustive input-space qualification. No production installation,
commit, or DAIMOS implementation change.

cc1 SHA256:
7997107ae1d4d161a25bcc6c2ec7632a0b9ec13c4f893daf3a52c84c8151cec2

Rebase SHA256:
48713f971fa5cc0ea3fe63f19c7a000b8a234eac2b5d9d6bb28d4e6708e0c22d

Manifests: PDP6-GCC-MD-INVENTORY-20261205-V142D.json and
PDP6-GCC-TYPED-WRAP-{REPLAY,CONSTRUCT,REBASE,RAW-CONSTANT,RAW-DYNAMIC}-20261205-V142D.json
in pdp10-testkit/manifests.
Source-bound private evidence: HOME/tmp/gcc-task-pointer-wrap-v142d.cFmaKNjs.
Earlier candidate evidence is retained in the versioned private
v142, v142a, v142b and v142c directories.

source_complete=false, deployment_ready=false.

## Extended continuous packed record pointers

GCC b336380f extends the established continuous-record native9
representation to KL10 extended addressing. The global byte pointer
contains selector 070..073 in the high six bits and the full 30-bit
word address. Record stride follows the declared size in 9-bit
units. A named record allocation or incoming by-value memory home
has a physical word origin, whereas a record lvalue reached through
a pointer can start in any of four byte positions. Neither a word
address nor a zero-relative field offset proves the latter is aligned.

Field access and aggregate return share the global byte origin
decoder and physical slice expansion. Return registers preserve
the existing aggregate justification; indirect, array and nested
lvalue addresses are evaluated once, named word homes use fixed
physical slices. No new runtime helper or scratch record buffer.
The local pointer ABI is unchanged. The extended continuous-record
pointer encoding differs from earlier incomplete builds; rebuild
mutually dependent extended objects exchanging these pointers.
See GCC-CLEANUP.MD and the existing KL10 record runner for the
bounded qualification. No live runtime migration is established.
