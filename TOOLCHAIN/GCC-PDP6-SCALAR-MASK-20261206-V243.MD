# PDP-6 GCC scalar QI and test-mask contexts (v243)

Continue v242 with unchanged v240 cc1 and retained V8 DAS. Eight
previously unwitnessed alternatives: three QI scalar MOVEM templates
(codes 11, 13, 14), four indexed TLZ/TLC/TLO templates and TSC.
Four base/PDP6 71/72-bit profiles, 419 printer words each, 1676 total.
Actual generated table, operand predicates, selected constraints,
matching operands and ABI bit checked. All numeric encodings and
four DOBJ objects exact; no literals, relocations, DATA or BSS.

756 positive metadata witnesses: VAR_DECL/PARM_DECL/RESULT_DECL,
char9 type, zero offset, scalar flag or frame fallback, direct and
frame-relative addresses. Two negative checks per positive witness:
SI narrow-slot guard rejects nonzero offset and full-word int type;
QI scalar guard rejects nested MEM even with scalar flag, and
anonymous non-scalar absolute MEM. 1512 negative guard checks.
Metadata restored before actual output. Each source register and
address context uses a fresh MEM for declaration changes.

26816 isolated result/PC/timing intervals, all 16 fast ACs and actual
operand checked, independent v231 word/EA model. Sixteen contexts
per printed word. Indexed left-mask effective-address identity and
TSC rotated-mask identity checked against the RTL bit expression.
The first attempt used noncanonical positive CONST_INT values at
bit 35; predicate rejected. Correct test inputs to signed 36-bit
values before successful r2. Machine samples repeated exactly;
four independently reassembled objects identical; three negative
sample checks reject. No new compiler/assembler repair or guest runs.

The QI language payload occupies the low nine bits, but MOVEM writes
all 36 bits. Code 11 has an SI sign_extract RTL expression; this
witness is NOT a proof of full SI sign-extension equivalence for
arbitrary dirty upper bits. Need a producer/consumer proof of the
narrow slot and upper-bit observability, or a correction if a valid
consumer can observe the difference. Codes 13/14 sampled with the
27-bit extension count; arbitrary UNSPEC widths not qualified.
Sixteen exploratory C compilations with signed/unsigned char/short
globals and locals use ordinary narrow stores and appropriate loads;
none naturally reaches the three selected templates. No full guest
semantics claim from those compilations. The ordinary HI stores and
loads are not new single-word witnesses in this batch.

283/377 nonempty static templates now witnessed; 94 unwitnessed.
All 283 prior semantic/RTL/operand/sequence obligations remain,
121 dynamic and 104 lowering roots open. 2262 observed bounded forms
remain separate. No promotion of live DAS/DSH or KCC qualification.
Next: remaining floating templates, then control/stack and multiword
sequences. No production installation or commit.

Registered test: tools/audit-gcc-pdp6-scalar-mask-v243.py.
Private work: /home/theseus/tmp/gcc-scalar-mask-v243.YUFE57ZX.
Manifest: PDP6-GCC-SCALAR-MASK-FINAL-20261206-V243.json.
SHA256: c88fad139446212d1b9ebcea4ce90ae49a3c0db831945c8933334459a671c1c0.
source_complete=false, deployment_ready=false.
