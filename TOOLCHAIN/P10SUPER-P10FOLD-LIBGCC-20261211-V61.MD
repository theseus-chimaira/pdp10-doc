# PDP-6 Libgcc archive folding V61

2026-12-11. Research only; production integration deferred. V60
DARC/DLINK/OBJDUMP folded images and maps reproduced byte-identically
without any libgcc archive; no new saving in those three programs.
All V60 recorded input/tool hashes checked. Installed PDP-6 native71
libgcc.a is a DARC archive: 56 members,65 index records,1808 TEXT
words. Extract the exact member payloads by archive framing, preserving
on-disk order and bytes. Reuse V295 DOBJ reader; member definitions
match index, total archive length and member offsets checked. Not a
new archive admission verifier or changed Policy.

V49 P10FOLD and V37 exact selection min1/min2 both find seven folds,
32 words. Potential only when donor and anchor coexist; not an archive
size reduction and not a per-program guarantee. Five words are internal
to the div/mod member; largest cross-member fold18 words shares a suffix
of __divdf3 and __muldf3. P10SUPER global score0, one advisory one-word
peephole, four branch-report directions; not transformed.

## Native paired link fixture

New testkit C fixture compiles with current GCC -std=gnu99 -Os
-fno-builtin -march=pdp6 -mcpu=pdp6. Calls actual __muldf3, __divdf3,
__cmpdf2. Select four PDP-6 archive members (__main, __muldf3,
__cmpdf2, __divdf3) in original extraction order. Explicit member
link reproduces regular PDP-6 archive DXR and map byte-identically.
Link with --integer-abi=71 -b 1000 and regenerated member-only
min1 fold plan. Three DXRCHECK PASS. Decimal image366->348, BSS519
unchanged; no extra JRST. Testkit script substitutes these exact four
members for p10run's default archive inputs (which otherwise select
base libgcc); reference/folded images reproduced byte-identically on
both PDP-6 and KA10, four PASS. Positive, negative, zero arithmetic
cases. No claim of exhaustive floating-point correctness, timing,
production archive-aware plan format or full application qualification.
Archive stored unchanged; no forced extraction into real tools.

Research daimos-tools/research/p10super-p10fold-20261211-v61/:
member manifest, exact and greedy plans/groups, super/branch reports,
link and input hashes, native log, versioned SQLite
 dsh-functions-super-fold-v61.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10fold-libgcc-20261211-v61.c/.sh.
No production changes, installation, merge or DSH guest work.
