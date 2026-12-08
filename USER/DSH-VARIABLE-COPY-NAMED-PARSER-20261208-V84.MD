# DSH native variable copy and named parser (V84)

Private V83-derived minimal candidate. Variable descriptors, heap
allocation/replacement policy, slot order, export flags, and public
C ABI are unchanged. Existing nonempty names are compared wordwise,
including the canonical last-word padding as before. GET/UNSET share
one AOBJN lookup over the 64 slots; SET uses the same count/address
iteration while recording the first free slot. Keep the resolved slot
address across allocation. BLT copies only used packed words; output
clears only the unused fixed-object tail. Empty value reads no payload.
The V45 fixture exercises every stored name length, value lengths,
full table, allocation refusal, replacement of borrowed value, export
and slot reuse. GCC/KCC native SIMH PASS. Matched GCC AAP V45 whole
fixture 733799 -> 654134 instructions (-10.86%).

FOR and DEF share the name reservation and DO/list/DONE suffix.
FOR alone consumes IN and the bounded operand list. IF and the named
subtree use the difference in the global used-node count for the
subtree count. Separator skipping is shared; expect-word diagnostics
receive the constant diagnostic ID directly rather than a second
keyword switch. Preserve all reservation points and diagnostics.
Exact V81 parser and dispatch controls reproduced. Intermediate
combined TEXT:1806 ->1728 named/IF ->1721 separators ->1700 expect.
Full parser/actual V83 validator differential matrix PASS:166867
host cases,32955 parsed,59909 relocated subtrees,362773 negatives;
GCC SIMH/AAP PASS. Matched whole parser fixture 2086952 ->2088918
instructions (+0.094%); slight regression, not a speed improvement.
V85 investigates this further. No claim of whole-system speed parity.

| Measure | V83 | V84 |
|---|---:|---:|
| Native variable TEXT | 256 | 230 |
| Combined parser TEXT | 1806 | 1700 |
| Pinned parser window | 1809 | 1703 |
| Image octal | 017323 | 017267 |
| BSS octal | 003762 | 003610 |
| Initial VM words | 10965 | 10831 |
| PS logical VM | 12288 | 12288 |

Net -134 initial, including 2 words folding/layout; deficit591 to
10240. Both normal and STRIP manifest pairs validated, equal size
and separate archive-order identities. Normal/GCC kernel and
STRIP/KCC kernel full minimal regression 120/120 each, CLEAN; PS
not a peak bound. No ABI/limit/stack reserve changes. Native variable
and parser source experiments in testkit; production source unchanged.

Testkit daimos-dsh-var-20261208-v84.s, daimos-dsh-var-test-
20261208-v84.sh (V45 fixture), daimos-dsh-parser-named-20261208-v84.c,
daimos-dsh-parser-var-link-20261208-v84.py, reuse V83 actual-validator
matrix. Evidence HOME/tmp/dsh-var-v84.p9flco, dsh-parser-v84.hwCdmd,
dsh-parser-var-link-v84.gcx9kysn, dlink-strip-dsh-v76.qynned6b,
dsh-validator-test-v83.DSJzEO, edcore-dsh-live-v4-gcc-off.Tjhtjp,
edcore-dsh-live-v4-kcc-off.rvojue.
V54 remains accepted. Full pressure, native KCC shell, standard,
no-reload observation and production integration remain open.
No install or commit.
