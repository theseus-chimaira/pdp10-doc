# Native DOBJ string and name decoding reuse V51

2026-12-11. Object-code size research; integration deferred. No DSH or
production changes. Paired current GCC native71 builds, -std=gnu99 -Os
-fno-builtin -fno-common -march=pdp6 -mcpu=pdp6; DAS -F -C.
The V51 reference reproduces the V50 reuse object byte-identically.

## Transformations

Replace nd_strlen, nd_streq and nd_strcpy with wrappers for the existing
PDP-6 libc strlen-v1.s, strcmp-v1.s and strcpy-v2.s. Preserve the defined
valid-string contracts; strcmp==0 maps to the original boolean. The
three external library objects consume 7+12+8=27 TEXT words. DOBJ
TEXT937->811, net99 words. No new string implementation.

In nd_read_name replace the four-word unpack array and repeated indexing
with an unsigned local word shifted left nine bits per emitted byte.
Keep the 7-bit mask, one read per packed word, 63-character maximum,
partial-output behavior on I/O failure and final NUL on success.
DOBJ TEXT811->769, additional42 words. Emitted local frame 012->004
(octal), six fewer stack words per invocation. DATA/BSS unchanged.
No claim about whole-program peak stack or execution speed.

## Linked images (decimal words)

| Program | V50 reference | Strings | Strings+unpack | Gain | BSS |
| --- | ---: | ---: | ---: | ---: | ---: |
| DARC |2057|1958|1916|141|541|
| DLINK |3887|3788|3746|141|8483|
| OBJDUMP |2621|2522|2480|141|45|

Current native program sources, common historical startup/syscall
objects, V50 u-v50.dobj, same libgcc, DLINK --daimos-uuo-relax -b 020.
The three library objects are charged to the candidate link. With
--strip-unused all variants discard the same three-word syscall_helpers
object: reference/candidate2054/1913,3884/3743,2618/2477; gain141 each.
All18 DXRCHECK runs pass. No folding plan applied. Separate executable
sizes are not additive resident RAM savings. V50 historical compiler
mismatch remains; do not compare these images with historical DOBJ1310.

## Tests

Native71 test links full DOBJ implementation against in-memory read
and seek stubs and unused output stubs. Reference, strings and unpack
on PDP-6 and KA10:6/6 PASS. Four pointer alignments, lengths
0,1,2,3,4,5,7,8,15,16,31,32,62,63, high packed bits ignored, NUL and
adjacent sentinels, short input, invalid64 length, unequal/equal and
nine-bit strings. Existing runner; no new verifier or Policy admission.
No integrated native DARC/DLINK/OBJDUMP execution, performance or
peak RAM qualification. Production tools remain unchanged.

Research daimos-tools/research/p10super-p10fold-20261211-v51/:
source patches, assembly and link hashes, native logs, input hashes,
versioned DB dsh-functions-super-fold-v51.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-native-names-20261211-v51.c
and .sh. No install or merge.
