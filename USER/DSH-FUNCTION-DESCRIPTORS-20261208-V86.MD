# DSH one-word function descriptors (V86)

Private V85-derived minimal candidate. Each function descriptor now
contains only its counted-name pointer; the preceding postfix root
already encodes the body span and node count. A null name is a free
slot. The allocation start is derived from the validated root when
replacing the function. Reuse the common function lookup, keep the
existing total eight-node budget and four slots, replacement-before-
free, active-call restriction, and failure semantics. Signed local
counts are bounded by these limits. Function bodies, name comparison,
wire format and public state ABI unchanged. Four slots lose two words
each (8 BSS). Static canonical SIXBIT PATH and directly initialized
BEGIN eliminate the private runtime text construction helper. No
changes to PATH search or background-group label semantics.

| Measure | V85 | V86 |
|---|---:|---:|
| Executor TEXT | 5167 | 5075 |
| Executor BSS | 15 | 7 |
| Initial VM words | 10803 | 10703 |
| Image octal | 017261 | 017125 |
| BSS octal | 003562 | 003552 |

Intermediate executor TEXT count-cache removed5159, one pointer5149,
shared lookup5144, constant names5085, bounded counters5075. Exact
V85 executor object reproduced; net -100 initial, deficit463 to10240.
Parser window1681 unchanged; both normal/STRIP manifest pairs valid,
equal size and separate archive-order identities.

Native GCC/KCC SIMH old/new function descriptor fixture PASS: all
four slots, eight-node bound, active redefinition refusal, injectable
allocation failure, name lengths1/6/7/64,96 repeated replacements,
body/ownership oracle and untouched other functions. Matched GCC AAP
whole fixture379333->374994 instructions (-1.14%); not whole-shell
elapsed time. Full minimal normal/GCC and STRIP/KCC kernel suites
120/120 each, CLEAN. PS12288 words, not peak. No language/limit/stack
reserve changes. No production source integration or installation.

Testkit daimos-dsh-executor-20261208-v86.c, associated link and
function-test scripts. Evidence HOME/tmp/dsh-compact-v86.hCOs45,
dsh-executor-link-v86.jwxagd2z, dlink-strip-dsh-v76.ptni7lre,
dsh-function-test-v86.184wKl, edcore-dsh-live-v4-gcc-off.9scRLm,
edcore-dsh-live-v4-kcc-off.S6zPZN.
V54 remains accepted. Full pressure, native KCC shell, standard,
no-reload observation and production integration remain open.
No install or commit.
