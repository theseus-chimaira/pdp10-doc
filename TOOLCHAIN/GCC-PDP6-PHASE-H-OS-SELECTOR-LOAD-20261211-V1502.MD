# PDP-6 GCC Phase H: size selector load V1502

2026-12-11. V1495 retains V1486. Packed Unaligned Complex
kept the constant 27 across possible calls and added a callee-saved
AC and duplicate restore operations. Reuse the V1171 indexed shift
patterns and the V1175 physical scalar helper for nonvolatile local
Type166 Os full-word loads at native byte boundaries.

For canonical P in 0,9,18,27, residual = 27-P. Negate P once.
The first LSH has count 27-P; the second has count -9-P,
corresponding to logical right shift 9+P. The second physical word
is read only for P<27 (exactly residual>0). The original address
construction, access ordering, field width and return bits remain
unchanged. No modification of volatile or extended lowering,
pointer adjustment, ABI, runtime or global register allocation.
The existing V60 packed complex oracle covers every incoming byte
position; V197 checks finite SF and independent physical layout.

48 focused cases pass. Both H1024 DAS modes pass,28 changed vs
V1486, -124 words/-34187768 no-fold or -34208168 legacy ticks,
-4 summed stack, zero absolute loss. Unaligned complex -4 words
and -1 stack each; complex words -3, crossword -4, embedded
and parameter pair -4 each, SF parameter -8, SF -4 each
(four profiles per group). G462 exact assembly; V1501 binds
the retained V1492/V1482 evidence to unchanged assembler identities.
No new physical transaction claim.

Cumulative vs production V1454: -416 words, -42333182 no-fold
/-42349582 legacy ticks, -4 summed stack. Actual Os4/256 from8
(strict32 from36), O2 160/256 (strict172), KCC26/814 unchanged.
Only dynamic scalar member4x1 remains among actual Os deficits.
V1291 stores remain open; the present crossword gains are loads.
V1495 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-OS-SELECTOR-LOAD-20261211-V1502.json
SHA256 644a300a5a90479b829a901e8d8125b93baf8e56d976df710e76b7ffdf3256d0.
