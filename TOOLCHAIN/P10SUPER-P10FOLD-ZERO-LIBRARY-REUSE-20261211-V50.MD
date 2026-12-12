# Redundant zero writes and output-loop reuse V50

2026-12-11. Object-size research; integration deferred at user request.
No production changes or DSH guest activity.

Report-only census of V36 hash-bound object inputs: 44 rows, 39 JUMPN
fallthrough zero writes and five PUSHJ/POPJ tail-call motifs. After V37
min1 fold conflicts, 36 zero and five tail-call rows remain. Overlapping
corpora and duplicated libraries mean only 24 distinct object-hash,
offset,kind triples in the full 44 rows. Twenty rows refer to libc/u;
three to native toolchain/dobj. No automatic admission: computed entry,
skip-return and other Policy restrictions remain. Two system-boot zero
writes overlap existing V48 source experiments and must not be counted
again. Tail-call motifs are advisory only.

DAS reassembles historical command libc/u and DARC toolchain/dobj
byte-identically. Remove the redundant MOVEI 4,0 after JUMPN 4 in
u_puts and nd_put_name: TEXT602->601 (DATA1 BSS45 unchanged) and
1310->1309 (DATA/BSS0). The historical DARC/DLINK/OBJDUMP inputs use
identical u and dobj objects. Source-level reuse in native/dobj_native.c
replaces the duplicate nd_put_name loop with
return u_puts(fd, name) != 0 ? -1 : 0;
Preserve defined valid-name success/error behavior; null nd_put_name
is outside original contract. Current installed GCC paired build
TEXT976->937, DATA/BSS0. The installed compiler/current source does not
reproduce historical dobj TEXT1310; only compare paired builds. Do not
add the historical dobj zero saving to the 39-word reuse saving.

Native71 source-slice fixture uses actual historical or current emitted
u_puts/nd_put_name and a stub u_putc. Four variants (historical, zero,
reuse-reference, reuse), PDP-6 and KA10, 8/8 PASS. Four byte offsets,
lengths0,1,3,4,5,15,16,63, ASCII and sampled 9-bit nonzero characters,
first-error behavior, null u_puts. No full tool link or native tool
execution qualification. No production source changes. The compiler
missed a local redundant assignment, not a demonstrated correctness bug.

Research daimos-tools/research/p10super-p10fold-20261211-v50/:
census, source patches, paired assembly measurements, native logs and
versioned SQLite DB integrity ok. Tests in daimos-testkit/tests/experiments/
daimos-p10super-zero-reuse-20261211-v50.c and .sh.
