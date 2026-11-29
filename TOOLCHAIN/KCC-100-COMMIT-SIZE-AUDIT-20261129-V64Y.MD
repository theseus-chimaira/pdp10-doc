# KCC native footprint: 100-commit retrospective at v64y

Scope: KCC 783e1db (v59x, HEAD~100, 2026-11-27) through e55b685
(v64y, 2026-11-29). 51 commits to v62j (4fccc7e), then 49
commits through v64y. No compiler changes in this audit.

The v59x source was reconstructed in an isolated git archive.
Unmodified source failed with the sprintf format const mismatch.
Apply only the existing 82f074c prototype correction to the
archive's runtime/daimos-bootstrap.c. A clean separate native build
with current DAIMOS libc and installed assembler/linker reproduced
the first reconstructed build's exact image/BSS sizes. This is a
reconstruction, not a contemporaneous bit-identical v59x binary.
Evidence HOME/tmp/kcc-100-commit-audit-v64y.wTMeHZ:
native-base.log, native-historical.log, prototype-fix-v59x.patch,
native-reconstructed.log, native-clean-reconstructed.log,
base/build-native-audit-v59x/*.dxr. v64y measured from the installed
matched development build, HOME/tmp/kcc-vlaword-v64y.pa8mwA/native.

| Phase | v59x image | v59x BSS | v59x total | v64y image | v64y BSS | v64y total | Delta |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| KCC + KCPP | 31646 | 4098 | 35744 | 31488 | 3464 | 34952 | -792 |
| KPARSE | 55711 | 4562 | 60273 | 57692 | 3301 | 60993 | +720 |
| KGEN | 74870 | 3037 | 77907 | 60485 | 1902 | 62387 | -15520 |
| KOPT | 17895 | 4908 | 22803 | 24762 | 3785 | 28547 | +5744 |
| Total distinct images | 180122 | 16605 | 196727 | 174427 | 12452 | 186879 | -9848 |

All sizes in decimal 36-bit words. Old KCC alone 6271, KCPP 29473.
Merged KCC/KCPP alias counted once. Total is an inventory measure,
not simultaneous process RAM. KGEN -19.92%, aggregate -5.01%.
Aggregate image -5695, BSS -4153. Relative to the documented v62j
native build (KGEN 78948, total 203685), KGEN -16561 (-20.98%),
aggregate -16806 (-8.25%). KGEN remains 947 words above 61440;
94.25% of the reconstructed v59x reduction requirement met.
Heap/stack peak, full native execution and speed not measured.

## Source history

Counts are physical newline-terminated lines of root-level tracked
C and H files, including comments and blanks, excluding runtime,
self/include and other subdirectories. Counts do not measure
compiled code or active preprocessor branches.

| Revision | C | H | Total |
| --- | ---: | ---: | ---: |
| cc60d49 historical import, KCC 2A(52) | 40529 | 3532 | 44061 |
| 374f199 initial DAIMOS port | 54845 | 3765 | 58610 |
| 783e1db v59x | 65498 | 4439 | 69937 |
| 4fccc7e v62j | 66590 | 4455 | 71045 |
| e55b685 v64y | 63365 | 8531 | 71896 |

Last 100 commits: root C -2133, H +4092, total +1959 (+2.80%).
Much of the apparent C reduction is relocation into shared headers
(e.g. ccasemit-v63b.h, ccinitlayout-v64q.h, ccfnsummary-v63q.h).
Historical ccgen2.c 2941 lines; v59x 10220; v64y 8199.
Historical source directly parses and generates one external
definition at a time (cc.c: nodeinit, extdef, gencode). No KPT,
KIR or KPCODE transport, native DAIMOS bootstrap runtime or GCC
ABI adapter. Original ccparm.h defines 36-bit int/long but not
the current 71-bit long long model. c-env.h defaults to KL0/TOPS-20;
original tree already handles several PDP-10 CPUs and systems,
so do not attribute all size differences to earlier CPU support.
Historical source uses shared typed trees, direct PCODE generation
and operating-system/assembler/library facilities. It also has
large defaults (4096 symbol buckets, 2557 type buckets, 256 PCODE
entries and 16000-char literal pool). A small source tree does not
prove the original compiler ran within a 64K physical memory budget.

Important distinction: 51 earlier commits primarily address
language/ABI/precision/linkage defects; subsequent 49 include
phase redistribution, pruning, lifetime corrections and frontend
merger. Static net reduction includes all fixes and growth.
No compiler source or installed bootstrap changed during the audit.
The outstanding v64y VLA pointer declaration capture defect remains
the next implementation priority.
