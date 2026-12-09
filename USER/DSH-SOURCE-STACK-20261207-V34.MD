# DSH: nested SOURCE stack lifetime repair (v34)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Defect and correction

Extended normal-interactive session test: a stored function invokes an
outer SOURCE, which invokes an inner SOURCE containing a FOR loop.
Matched v32 and v33 controls both execute the first call, cross the
fixed initial stack end 13312 (SP max 13329), and exit; the second call
fails. Not a compiler fault or a regression of v33 node layout.

SOURCE and dot dispatch now consume the already counted path directly,
without entering the fixed three-record builtin materialization and
large generic builtin dispatcher. File startup/login paths retain a
wrapper packing their fixed SIXBIT path into the existing RUN/path
scratch before synchronous open. The file reader shares the resident
input line: script feed copies text to owned tokens before execution,
so nested SOURCE can reuse it without changing ancestor AST data.
Each reader retains its own descriptor and parsing state as before.
No extra global storage, lowered language limits, kernel changes or
stack reservation change. Existing argument views remain borrowed
and restored on return. The reader frame falls 58 -> 26 words.

| Initial logical words | V33 | V34 |
|---|---:|---:|
| Monolithic minimal | 12675 | 12680 |
| Chained minimal | 12692 | 12697 |
| Standard all features | 14073 | 14078 |

GCC v248; overlay primary 2394 words, interactive 434 file words,
426-word window, combined 2828; primary window 1980. Initial rounded
VM 13312. Extended workload peak logical VM 14336, BRK 14038
(floor 13312, 726 increment including pinned 426-word window, hence
300 ordinary heap words). SP max 13107, 819 above stack base 12288,
205 words remaining to upper boundary. Compared to the failing
controls, observed SP max is 222 words lower, but the controls exit
early; not a matched successful worst-case proof. Keep full 1K reserve.
Initial overlay deficit to 12K 409 words; measured peak two pages
above 12K. No physical RAM/worst-case claim.

## Normal interactive overlay acceptance

25/25 final instrumented session probes include 12 successive nested
SOURCE/function/FOR calls, then -C, -S substitution, and file workers,
then another parent function, cleanup, PS, orderly HALT. D6FS CLEAN.
Automatic no-reload checker tracks all matched lifetimes and complete
successful OPEN/SEEK/READ/CLOSE sequence; validates contiguous returned
words and exact expected endpoint. Parent one OPEN, two SEEK, 29 READ,
one CLOSE, 2828 returned words. Three workers each one OPEN, two SEEK,
23 READ, one CLOSE, 2394 words (no optional tail). No second open or
reload in the observed parent lifetime, no bad BRK, low FD or stack
range reports. The v33 33-probe expansion trace likewise passes the
checker with four workers. User requires no overlay reload in normal
interactive operation; physical or simulated tape movement measurements
are not required. Functional DTFS/TSFS integration remains open.

V34 25/25 uninstrumented session, 33/33 expansion, 25/25 instrumented
session (83 successful probes total), all CLEAN. Host startup, AST,
expansion, grammar, positional, RUN, cleanup and fixed resource
contracts PASS; standard GCC link PASS. Existing pipeline PID warning,
full-GCC boot, full frozen-language and maximum nesting/stack pressure
remain open. No new compiler/assembler defect demonstrated. No new
KCC compilation; use prebuilt diagnostic kernel only. No install or
commit.

Tests in daimos-testkit:

    tests/validation/daimos-dsh-no-reload-20261207-v33.sh
    tests/validation/daimos-dsh-no-reload-check-20261207-v34.py
    tests/validation/daimos-dsh-io-observer-20261207-v32.py

Evidence under HOME/tmp:

    dsh-source-stack-v34.53KElI
    edcore-dsh-live-v4-kcc-off.uCg9fk (25/25)
    edcore-dsh-live-v4-kcc-off.oc9JL2 (33/33)
    edcore-dsh-live-v4-kcc-off.flJ3QV (25/25 instrumented)

See DSH-TYPED-AST-20261207-V33.MD for both failed controls and the
node layout comparison.
