# DSH native argument arena (V87)

Private V86-derived minimal candidate. Native store/insert/erase
preserve the existing arena layout: data, used, capacity, argc,
24 index pointers and 24 inline words. GCC source has compile-time
word-offset assertions, both GCC and KCC test callers verify actual
field addresses and size. Only valid bounded internal operands enter
these routines. Growth retains 16-word rounding, in-place grow first,
then alloc/copy/rebase/free. Retain the checked existing SIXBIT pack
call and failure semantics (partially expanded arena discarded by
caller). On erase BLT copies payload and index pointers downwards;
physical and logical record order may differ. Rebase every pointer
above the erased extent. Insert shifts pointers backwards, not BLT,
because destination is above source. No changes to quote mask storage,
maximum argument count, heap policy, fixed stack reserve or kernel ABI.

| Measure | V86 | V87 |
|---|---:|---:|
| Executor TEXT | 5075 | 5043 |
| Executor DATA/BSS | 7/7 | 7/7 |
| Initial VM words | 10703 | 10671 |
| Image octal | 017125 | 017065 |
| BSS octal | 003552 | 003552 |

New native routines128 TEXT, C executor without helpers4915. Net
-32 initial, deficit431 to10240. Exact V86 control reproduced.
Parser window1681 unchanged; both normal and STRIP manifest pairs
validate, equal size but distinct archive-order identities.

Native GCC and KCC SIMH old/new arena fixture PASS. Independent
logical vector oracle, 24-argument limit, lengths0..64, randomized
insert/erase including out-of-order physical records, both grow
and moving allocation paths, allocation refusal, sentinels, live
ownership and layout checks. Initial fixture wrongly assumed four
64-character arguments would exceed a 48-word allocation; corrected
to fifth argument. KCC fixture first lacked stddef.h; test now checks
field offsets at runtime without that header and both compilers pass.
Private GCC candidate still uses stddef.h compile-time assertions;
full native KCC shell build remains open. Matched GCC AAP whole
fixture3570709->3481364 instructions (-2.50%). No whole-shell elapsed
time claim. Full minimal normal/GCC and STRIP/KCC kernel suites
120/120 each, CLEAN; PS12288 not peak. V86 fixture also passed both
kernel suites. V87 replay rebuilt from one changed executor asm
layered over V79/V81/V83/V85, verifies all four original hashes,
no original scratch dependency. Matched toolchain still required.

Normal DXR b5dbdd494890878b9c454fec58beb020caaec61c20f4b309fa3431d0bdcc0338
Normal bundle 9d2420e67d85297f72660c8b548735b7f98f9931b0058e25d22bf71eb5735a4d
STRIP DXR fd107bad27a04f706ad1a6862abab5c93b9e490ec4ea4dc0e43beb49dfa2dcba
STRIP bundle 5906412cd5d6795e4e80111524db0cd18e0a39837158db041c30bb2a611dc27b

Testkit daimos-dsh-executor-20261208-v87.c, executor-link, argv-native,
argv-test files, dsh-v87-replay-20261208. Evidence HOME/tmp/
dsh-argv-v87.c2wXuG, dsh-executor-link-v87.snpdjyz9,
dlink-strip-dsh-v76.t2rz3s3k, dsh-argv-test-v87.jHYy83,
dsh-v87-replay.2fzyfgez, dlink-strip-dsh-v76.u9hyz3qi,
edcore-dsh-live-v4-gcc-off.esF6ia, edcore-dsh-live-v4-kcc-off.juQdrz.
V54 remains accepted. Full pressure, native KCC shell, standard,
no-reload observation and production integration remain open.
No install or commit.
