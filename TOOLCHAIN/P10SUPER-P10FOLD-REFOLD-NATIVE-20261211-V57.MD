# Refold current optimized native toolchain V57

2026-12-11. Research only; production integration deferred. Use V53
active DOBJ/DARC/OBJDUMP and V56 selected DLINK objects and the same
shared explicit library inputs. No-fold stripped DXRs reproduce V53
and V56 byte-identically. Prior V56 input/tool hashes verified.
P10FOLD/P10SUPER V49 and exact component selector V37 reused unchanged.
The archive libgcc is a link input but not enumerated for folding.

## Paired DXR image sizes (decimal words)

| Program | No fold | min1 | min2 | BSS |
| --- | ---: | ---: | ---: | ---: |
| DARC |2254|2246|2247|557|
| DLINK |5434|5423|5424|73|
| OBJDUMP |2727|2719|2720|45|

V37 exact selection completes for all six groups and matches greedy
savings; some anchor directions differ. All15 DXRCHECK runs pass.
The four DLINK min1 folds remove 5-word duplicated nd_read_at/write_at
error tails, 3-word heap_data_words suffix onto nd_name_words, 2-word
u_text_sink_flush inactive return onto attach return, 1-word strcmp
return onto __main. DARC and OBJDUMP share all but the heap fold.
No extra JRST in these zero-cost plans. BSS unchanged. All three
P10SUPER global scores zero, no new branch-report candidate. No
automatic transformation, changed admission Policy or new verifier.

Native standalone fixture links the exact original shared DOBJ objects
using original DLINK greedy/exact min1 plans (excluding production main,
CRT and syscall veneers). Reference/greedy/exact on PDP-6 and KA10:
6/6 PASS. Exercise both seek-error tails and successful/failed I/O,
attach/flush/detach, strcmp equal/unequal/empty, name-word rounding,
malloc/calloc/realloc/free with a bounded in-memory BRK stub. Actual
allocator code, but not real guest syscalls or full native tools.
No timing or peak RAM qualification.

## Remaining suffix potential

Reuse V45 exact range/shape census with V57 P10SUPER reports and
exact min1 baseline plans. DARC68, DLINK212, OBJDUMP49 reported pairs;
all exact by existing range comparison. Additional one-JRST projected
upper bounds (weighted nonoverlapping donor intervals ignoring anchor
conflicts/hotness): DARC35, DLINK103, OBJDUMP31 words. Report-only,
not additive, not a qualified plan or new executable saving. No
one-JRST transformations applied. Scope remains explicit objects.

Research daimos-tools/research/p10super-p10fold-20261211-v57/:
input lists/hashes, plans, raw super reports, exact candidate groups,
link sizes, suffix census, native logs and versioned SQLite
snapshot dsh-functions-super-fold-v57.sqlite3 (integrity ok).
Native fixture daimos-testkit/tests/experiments/
daimos-p10fold-native-reuse-20261211-v57.c and .sh.
No production install/merge or DSH guest work.
