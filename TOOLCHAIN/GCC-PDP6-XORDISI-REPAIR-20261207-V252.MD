# PDP-6 GCC raw-pair XOR constraint repair v252

## Defect and correction

MD pattern xordisi3 (generated code 274) consumes the same SI mask
twice while writing a DI register pair. Old constraints =r, %0, r
allow the mask to alias the high destination register. Actual strict
recognition and output: XOR 4,4 followed by XOR 5,4. The first
instruction zeros the mask; the second reads zero rather than the
original mask. The same defect is observed for a second register pair.
Wrong results reproduced on AAP and SIMH, not merely inferred.

Use earlyclobber = &r (actual constraint string =&r, without space)
and tied input 0; remove the commutative modifier on operands of
different shape/mode. Restrict the replicated radix-2^36 mask pattern
to !TARGET_71BIT, matching its variable signed-right-shift expander
caller. The template remains two XOR instructions. This conservative
constraint also rejects overlap with the low destination word, which
would be safe for this fixed instruction order; this may increase
register pressure in an overlap case. No extra instructions in the
template and no changes to the assembler or simulator.

## Qualification

48 actual recognizer/strict constraint cases across old/new,
base/PDP6 and 71/72 ABI. Old raw-72 accepts unsafe high overlap;
new raw-72 rejects both pair overlaps and accepts disjoint masks.
All 12 new 71-bit cases exclude the raw-72 pattern. 24 guest runs:
8 safe runs (168 checks, old/new), 8 old wrong-result failures,
8 explicit wrong-result controls. Encodings independently calculated;
objects, linked image, map and guest logs hash-bound.

924 prior natural C assemblies byte-identical. Six targeted raw-72 C
configurations (base/PDP6, O0/O2/Os) reach 12 actual xordisi3
occurrences, all safely disjoint and byte-identical old/new.
No naturally produced failing C example found; defect demonstrated by
strict post-reload RTL and guest execution. New compiler hash:
07e94c59a8589bc089b6f218e5aec012ddb28127d85f7c92cdc98d0600fe3864.

All 64 initialized profile states and 563 generated codes unchanged.
Only MD definition 274 and its compiled operand constraints differ
semantically. The generated recognizer delta is exactly the guard
at code 274; generated insn-output.c, insn-recog.c, insn-extract.c
differ, other generated files identical. Source-line labels may move.
No broader executable equivalence claim.

## Scope

Historical v248 v251 rebind complete for 352 static candidate
witnesses. New v252 adds one raw-72 witness; 353 of 379 candidate
paths have evidence across versions, 26 unwitnessed. The previous
352 require current-identity rebind, not new initial discovery.
The 2262 observed-form ledger, archives, producer/injection/observer
and static evidence remain historical until appropriate rebind.
All 283 semantic reviews, 121 dynamic and 104 lowering roots,
sequence timing, live DAS/KCC and G6/G7 remain.

Initial debugging probe emitted the intended instructions but GDB
rejected a void* cast of free's return; use call (void)free.
Completed probe and permanent regression passed. No natural C
wrong-result claim. Consolidated audit twice byte-identical.
No production installation, no commit.

Private work: /home/theseus/tmp/gcc-xor-v252.FIy1CzAA.
Manifest: PDP6-GCC-XORDISI-REPAIR-FINAL-20261207-V252.json.
SHA256: 41c53558a5fe206967a60616c4f925878e9a3c6c61523656adfde468da8f172d.
source_complete=false, deployment_ready=false.
