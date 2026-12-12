# PDP-6 GCC Phase H: named packed whole-word roots V727

2026-12-09. Continue after V716 closed all twelve V708 identifier
regressions. V611/V638 volatile-grid Os difference was -30 resident
words, +154320 model ticks. V717 eliminates the unnecessary dynamic
byte coordinate: named continuous packed array allocations start at a
word under target DATA_ALIGNMENT/LOCAL_ALIGNMENT; all variable strides
must be whole words. Use the existing separately accumulated word_delta
and pdp10_native_record_mem plus physical scalar slices. byte_stride=2
marks the named word-origin case; ordinary byte_stride=0/1 unchanged.
Do not infer origin for indirect pointers, register-held aggregates or
non-word variable strides. O0 unchanged. Volatile reads/stores retain
physical slices, no repeated subscript evaluation.

| volatile-grid PDP6 ABI71 | V716 words | V717 words | V716 ticks | V717 ticks | Stack delta |
| --- | ---: | ---: | ---: | ---: | ---: |
| O1 | 1607 | 833 | 864071777 | 208159913 | -6 |
| O2 | 1520 | 825 | 765414102 | 196730766 | -13 |
| Os | 1532 | 822 | 857187522 | 208966397 | -8 |

V717: 1012 exact, 12 smaller/faster/lower stack across 4 profiles and
3 optimized levels; -8706 summed resident words. Zero regressions.
V611 Os 1562 words, 857033202 ticks; all four old timing trade-offs
closed. V718 450 assembly exact, 12 object exact. V720 new named global,
frame, side-effecting subscripts, assignment result, neighbor and
escaped pointer controls, nonword stride. Initial fixture lacked
__test_exit, fixed before V721 (32 guest passes). V719 clean build
runtime and 11 generated files exact. V722 1024 H and V723 462 G exact;
V724 32 further guest passes. V726 installed cc1 only, 16 postinstall
objects exact, freestanding selector PASS. Fixture registered in the
compiler matrix. Commit 039a7b10b7f37e70e2eafe9cdc28aec4d260aa3b, not pushed. KCC unchanged.

H rank O1 256/0/0, O2 92/12/152, Os 198/32/26. 32 ties, 54 small wins
remain; 4 previous Os deficits become small strict wins. 80 candidate
O1 KCC comparisons still favor GCC, KCC smaller 16/lower stack 19.
V725 refreshed V666 inventory against V717 exact objects: 814 matching
label pairs, 110 KCC shorter (was 132), 682 GCC shorter (was 658),
22 ties. This is textual triage, not semantic equivalence or word count.
Next KCC-derived candidates: packed-record-byte-position change
169 vs 83 lines, two native nine-bit slots for packed 16-bit value;
ac0-crossword write_1 37 vs 25, four byte deposits for full36;
packed-param-array update/vupdate 231/168 and 240/179, similar byte
sequences and shared pointer adjustment; mixed-grid put_u 62 vs 44,
partial byte masks with two edge preservation accesses. Compare actual
semantics and measure RAM, time, stack; guard PDP6 local Y rollover and
volatile accesses. No copying KCC pointer representation assumptions.
Main function deltas may be inlining/layout, not direct optimization.
H remains open. No non-PDP6 CPU qualification in this round.

Manifest PDP6-GCC-PHASE-H-PACKED-WORD-ROOT-20261209-V727.json
SHA256 ba2f7604d42639c4b8409a235ddd635d5a124bedc390a46ec01e2c76b9cd4711.
