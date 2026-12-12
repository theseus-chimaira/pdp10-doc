# PDP-6 GCC Phase H: direct halfword reconstruction V1484

2026-12-11. V1476 retains V1463 insert-mask changes and adds
nonvolatile local Type166 size-mode physical word reconstruction.
For the exact 18-bit crossing of a 36-bit field, use a single
RTL IOR of a left shift by18 and a logical right shift by18, with
both inputs direct constant-address SI MEMs. Output HRLZ then HLR
(two words). Keep the original read order. No volatile input,
side-effecting address, register-source, extended address or other
width admitted. Preserve the existing validated symbolic address
for static declarations with EXPAND_CONST_ADDRESS and reuse the
physical slice helper; all other accesses use the old path.

V1472 broad reg/mem recognition improves identifier by8 words but
causes eight focused absolute losses, rejected. V1474 constant
MEM restriction removes losses but misses the identifier because
flag_force_addr materializes addresses early. V1476 retains legal
direct addresses for the intended crossing, 48 focused PASS.

H1024 vs V1463:12 changed objects, no absolute loss in either DAS
mode. Native71/raw72 base/PDP6: identifier -8 each, union width
-4 each, packed pointer words -1 each. Total -52 words,
-678856/-674856 ticks (no-fold/legacy),0 stack. Cumulative -188
words vs installed V1454. G462:332 exact assembly,128 object
identical with text changes,2 changed packed pointer words
programs paired PASS,-2 words/-9222 ticks/0 stack, identical
objects across assembler modes. Residuals unchanged in each mode.
Existing V60C, V192 and identifier value/layout oracles retained.
No new physical transaction claim; volatile inputs excluded.

Actual Os10/256 from14 (strict38 from42). O2 160/256 from156
(strict172 from168), solely faster Os in four profiles; O2 itself
unchanged. KCC26/814 (O1 unchanged), O1 vs O0 all faster.
Remaining Os: RH18 2x3 words, unaligned complex4x2, dynamic
scalar member4x1. V1291 remains unimplemented. V1476 private
incremental candidate; V1454 production unchanged.

Manifest PDP6-GCC-PHASE-H-OS-HALFWORD-JOIN-20261211-V1484.json
SHA256 5b2dce08ee5545c4431faa53576d8e2f5643a838a78386c9e3980ddd013bcddf.
