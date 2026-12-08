## 2026-12-07: PDP-6 GCC bounded HI/DI fields and spill repair v266

Extend v265 non-lowpart repair to HI->QI offset 0, DI->QI offsets
0/1/2/4/5/6 and DI->HI offsets 0/4. Old matrix 320 strict cases,
162 guest cells, 90 wrong-result cells on both models; 70 ordinary
passing cells and two intentional negatives. Complete each matrix
before repair. 45 explicit new instructions, old 580 rows mapped
unchanged (codes 0..450 preserved; 451..579 shift by 45), 625 rows
and 64 unchanged profile states. Early lowering selects full SI
word and explicit field position. HI conversion uses value
extension, not paradoxical storage view. First candidate four O0
ICEs, second four O0 wrong results from spill byte offset loss.
Fix actual post-reload SET lowering before cleanup_subreg_operands:
explicit SI ZERO_EXTRACT/SIGN_EXTRACT read or insert, retaining
word and bit offset; no new AC allocation or stack slots.
Final candidate: 1504 strict register cases byte-identical to
v265/v266-r1, 276 retained model runs; 720 new strict memory
cases / 76 model runs / 5040 positive checks. Register HI/DI
matrix 7280 positive checks. 1008 field injections / 14112
positive checks: 8 fresh model runs, 24 reused from identical
images. Pressure: 448 injections / 6272 positive checks plus
20 live-word comparisons per result; all 16 cells byte-identical
to v265 pressure baseline, 32 model runs retained. Each function
contains 20 exact load/store pairs and 8..10 SP/FP-relative
stores. No full historical rebind. 84 fresh and 332 retained
model outcomes in the final bounded repair slice. Diagnostics
retained separately. Two final audits identical. 14 manifests,
8 manual tools registered. No installation or commit.
v261 remains last integrated qualified compiler; v266 r3 bounded
candidate. Physical field tests are not a 71-bit arithmetic
qualification. Further consumer/reload forms, memory SUBREG
simplification and dependency-scoped historical rebind remain
open. No global semantic closure claim. Next: review narrow
MEM simplification/remaining cleanup paths and use dependency
checks to rebind affected evidence, before new optimization work.
Manifest: pdp10-testkit/manifests/PDP6-GCC-SUBREG-SPILL-BOUNDED-20261207-V266.json.
SHA256: ff2b2a39681e1237c492ce3f0fb105ef820895dda6f6feba4d7a5959130fe729.
source_complete=false, deployment_ready=false.

### Repair details

The first v266 change broadens PDP10_INTRAWORD_SUBREG_P to integer
HI and DI containers. HI denotes the low half of one accumulator;
DI denotes two physical words. The existing generic simplifier,
recognizer and cleanup guards therefore retain nine additional field
positions. Explicit MD reads, zero/sign extensions, ordinary and
strict writes match the entire container, not a bare narrow AC.
The second word uses %Z. In early lowering, HI is zero-extended to
a full SI value and written back through its defined low half;
DI is split into SI word views before field extraction/insertion.
The direct instructions introduce neither scratch AC nor stack
slots. The early lowering can use pseudos, whose pressure behavior
is not assumed to be free.

The first candidate compiled the twelve optimized injection cells,
but all four O0 cells failed in probe_5 at extract_insn: a nested
ZERO_EXTRACT was treated as a memory address after a paradoxical
HI view was spilled. Use an explicit HI value conversion, also
for the low QI source of a HI insert. The second candidate removed
all ICEs, but all four O0 cells returned fail_id octal 111 (decimal
73). Probe_10's low QI of spilled DI word zero had become a plain
MEM:QI after alter_subreg, with the original offset 3 discarded:
LDB 4,[POINT 9,1(016),8] instead of POINT 9,...,35.
GDB trace identifies cleanup_subreg_operands -> alter_subreg during
reload, after spilled pseudos have been changed to MEMs.

The third candidate adds pdp10_fixup_spilled_word_fields in
reload1.c, before generic operand cleanup, after the existing
pdp10_fixup_subreg. It lowers eligible plain SETs involving QI/HI
SUBREGs of SI/DI MEMs to explicit word-addressed SI field RTL.
The word offset and intra-word offset are independent. Read,
zero/sign extension and ordinary/strict writes are covered, using
the same physical AC without allocating a temporary. This changes
the affected four O0 images; the twelve optimized images remain
byte-identical and reuse their prior successful guest outcomes.
The direct post-reload synthetic matrix covers every aligned QI/HI
position of both SI/DI memory objects, indexed AC14 with distinct
and tied result/source registers, volatile word memory, seven
input patterns, complete AC/SP/neighbor word checks. The exact
request count/timing of these new instructions is not yet a
separate observer qualification.

### Incremental execution and limitations

The original v265 pressure test was invalid because the injected
array address increment used four physical words per element.
All 16 cells finished; fix fixture to unit word offsets, not the
compiler. All 16 corrected cells pass with 20 live values.
The first new direct spill test failed in GDB because its synthetic
standalone instruction lacked initialized chain links. Correct the
test only. Initial reprint check used sorted JSON dictionary order
instead of the original script generator order; recover original
ordering. Initial final audit rejected octal register spelling
016 vs 16; compare parsed numeric register identity. No simulator
matrix was rerun for those audit-only errors. Preserve diagnostics.

The 90 old wrong-result cells are independently audited against the
wrong physical MOVE value and the intended RTL field, both simulator
logs and reconstructed linked images. The 1504 reprinted strict
cases bind the previous 64 SI and 212 HI/DI model runs; the 76
memory runs include 4 intentional negative outcomes. Final field
injections have 32 valid model outcomes, 24 reused. Pressure
rebind retains 32 valid outcomes and confirms the 448 generated
functions each load and store offsets 0..19 exactly once, with
8..10 SP/FP-relative stores. These stores include saved-register
traffic, so the count is not a measured spill-slot size. The
pressure matrix is the original SI injection slice, not a claim
of arbitrary pressure qualification for every wider field form.

Physical DI word fixtures deliberately do not assign arithmetic
meaning to a noncanonical 71-bit result. The direct repair does not
cover every possible nested SUBREG, memory simplification, complex
mode, PARALLEL, or other consumer, nor does it establish natural
C reachability for every synthetic field. Existing simplify_subreg
MEM handling and other final/early reload paths require separate
review. Runtime archives remain the retained v261 bytes. No live
compiler/DAS/KCC installation or final deployment claim.

Private work: HOME/tmp/gcc-subreg-v266.yvjDJxeC.
Compiler SHA256: c384fda5d8c4d3bd91a8180c624727877b98f5bb4618ac26949188e1f55ead7d.
