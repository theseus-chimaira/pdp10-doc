# DSH: bounded short RUN scratch and exact wide requests (v37)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

P1.5 audit: rerun installed p10fold against the actual v36 resident
object list. Minimum run lengths 1 and 2 each yield 25 nonoverlapping
zero-cost words. Lowering the existing threshold buys nothing in this
image. This is a TEXT folding result, not a proof of complete literal
or DATA pooling. Cross-object constant pooling remains open; no
folding policy or toolchain source change.

P1.6 implementation: reduce persistent RUN/path scratch 192 -> 48 words.
The 48-word choice is provisional, not a new language or ABI limit.
The bounded builder writes complete counted records only while they fit;
thereafter it counts the required size, still checking the original
192-word total bound. For a short request the same single pass fills
the entire RUN header and fd map. For a wide request, allocate the
exact required word count and repeat the builder into that allocation.
No partial block is submitted. The allocation is released immediately
after synchronous dsys_run, including failed RUN before the existing
stat/path-search classification. Allocation refusal returns DSH_ERROR.
The shared path operations fit within the short scratch (U_PATH_WORDS
18). No changes to the complete supported RUN capacity, argv/env
limits, status 126/127 distinction or overlay lifetime. The builder's
inputs are stable across the two passes; history cache discard cannot
invalidate the path/expanded argv/environment records.

An earlier pure count-then-fill trial used initial 12604 words, but
would scan the environment twice on every RUN. Retain the single-pass
short-request variant, 12617 words, for the common-case execution cost.
No measured elapsed-time claim. The wide allocation can temporarily
cost more heap than the old fixed buffer, and true kernel NOMEM may
terminate the requester. Do not equate static savings with worst-case
resident peak. Further lifetime reuse of dead expansion storage remains
open, including safe reuse of the input line when completion is off.

| Initial logical words | V36 | V37 |
|---|---:|---:|
| Monolithic minimal | 12640 | 12600 |
| Chained minimal | 12657 | 12617 |
| Standard all features | 14038 | 13998 |

BSS -144, code +104, net -40 in matched GCC v248 profiles. Rounded
initial extent 13312. Primary 2394, optional 434, combined 2828 words;
parser window 1980 and optional window 426 unchanged. 329 words to
unrounded initial 12K target. Matched instrumented wide RUN workload:

| Quantity | V36 | V37 |
|---|---:|---:|
| Parent exact BRK maximum | 14088 | 14088 |
| Parent logical VM maximum | 14336 | 14336 |
| Parent SP max | 12624 | 12625 |

Both use the same private observer and prebuilt 96K diagnostic kernel.
BRK floor 13312, includes pinned 426-word window, ordinary heap peak
350 words. Wide suite exercises four 64-char arguments, export, excess
request rejection and following short command. Both 10/10 CLEAN and
startup-only overlay checker PASS (parent and two script lifetimes).
V37 extended nested SOURCE/function/FOR suite 25/25 CLEAN, parent
BRK 14038, peak VM 14336, max SP 13118 (830 words of 1024 reserve,
194 remaining). Same test as v34, not a matched v36 extended result.
Checker PASS: one parent startup, three workers read primary only.
No stack/BRK/low-FD errors. No new overlay loads during the session.
No physical tape measurement required.

V37 33/33 regular expansion, 10/10 wide uninstrumented, 10/10 matched
wide, 25/25 instrumented extended; 78 successful probes plus 10 v36
control probes, all CLEAN. Host RUN encoder 4225 length pairs, exact
192-word request/overflow, guard checks for every capacity up to the
wide request, exact allocation/free, refusal and failed RUN PASS.
Host startup, AST, expansion, cleanup, fixed limits PASS; standard
GCC link PASS. Existing pipeline PID warning remains. No new compiler
or assembler fault; no KCC recompilation, install or commit. Full
maximum legal nesting/pressure, pipeline/full-GCC boot, standard
optional state and DTFS/TSFS integration remain open.

Tests in daimos-testkit:

    tests/host/daimos-dsh-run-packed-20261206-v14.sh
    tests/validation/daimos-dsh-run-wide-live-20261207-v37.sh
    tests/validation/daimos-dsh-no-reload-20261207-v33.sh
    tests/validation/daimos-dsh-no-reload-check-20261207-v34.py

Evidence under HOME/tmp:

    dsh-fold-audit-v37.PiJr9Q (actual object list and folding plans)
    dsh-run-scratch-v37.EvNSNa (two-pass trial, fast final, observer)
    edcore-dsh-live-v4-kcc-off.c9zRqL (33/33)
    edcore-dsh-live-v4-kcc-off.EvO1Zj (10/10)
    edcore-dsh-live-v4-kcc-off.IrdHfK (v36 matched 10/10)
    edcore-dsh-live-v4-kcc-off.Ag9RC8 (v37 matched 10/10)
    edcore-dsh-live-v4-kcc-off.9sMYyH (25/25 nested)
