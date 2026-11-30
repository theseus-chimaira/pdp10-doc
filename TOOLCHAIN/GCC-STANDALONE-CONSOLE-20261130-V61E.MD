# GCC standalone console test runtime v61e

Parent testkit eea0aeef; testkit 4545ac56. GCC remains a52f1321
(v61d). No compiler, DAIMOS, assembler, linker or installed libc change.

## Implementation

All 65 historical GCC link failures were missing console entry points.
The standalone semantic runner now selects the required printf, vprintf,
putchar and puts definitions from support/gcc/console-stdio-v61e.c.
Only missing referenced definitions are compiled, including references
through function pointers; test-owned definitions are never replaced.
Formatted output uses the installed GCC v3 formatter's streaming
__p10stdio_vformat_v2 interface with its native va_list ABI. Character-only
output does not require the formatter. No global buffer or heap is added.
The test runtime has no DAIMOS monitor dependency and does not change the
freestanding memory-only stdio header or imply hosted FILE support.

The selected assembly sink is console-cty-v61e.s for PDP-6, KA10 and
KI10 (device 0120), or console-ks10-v61e.s for KS10 (mailbox 033, APR
front-end wakeup). Both wait for actual output completion with bounded
polling, reject characters outside the seven-bit hardware range, and
return failure rather than silently dropping characters. The last
character is delivered before successful return. These are standalone
executive-mode test adapters, not general OS libraries. KL10 and KCC
selection are unchanged. No dummy output implementation is used.

## Verification

- Fresh previous-runner replay: all 65 historical cells link_fail.
- Updated runner: 62 PASS, 3 run_fail, zero link_fail. Every historical
  link failure reaches guest execution. Remaining three are PDP-6
  O1/O2/Os stdio-opt-2.c: GCC retains calls to the test's own aborting
  printf instead of applying the expected builtin transformations.
  This is now an exposed runtime correctness issue, not a linker issue;
  the test was not weakened and its private printf was not replaced.
- 44/44 new gcc-standalone-console-v61e.c cells PASS, including function
  pointers, variadic formatting, floating point, mixed buffered and
  console calls, character rejection and callback failure propagation.
- 44/44 exact simulator transcripts, independently checked by the
  registered test-gcc-standalone-console-v61e.py. Output is checked
  byte-for-byte, not inferred from guest exit status.
- Guard comparison 136 exact cells: 92 PASS, 36 compile_only, 8 existing
  compile_fail; every status unchanged. Fresh old runner baseline was
  executed from detached eea0aeef worktree.
- 62 host selection controls, runner result accounting, and 11 compiler
  stdlib isolation/checkpoint controls PASS.
- Historical outputs observed: 920501-8.c prints the expected decimal
  and floating argument sequence, va-arg-21.c prints both hello-world
  lines, and strct-varg-1b.c prints both structures' numeric fields.

## Evidence and remaining work

Under $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
console-link-before-v61e, console-link-stage-v61e,
console-oracle-stage-v61e, console-transcripts-final-v61e.log,
console-guards-before-v61e, console-guards-stage-v61e.
The compiler and installed archives were not modified; no installation
archive is required for this testkit-only repair.

historical-closure-v61e-audit-v1.tsv: 148 outstanding compile cells;
zero remaining linker failures in the 65-cell historical set;
2418 runtime-related cells (436 confirmed including the three newly
exposed failures, 1982 unreplayed), 17 policy, one timeout. Total 2584
unresolved historical cells. By original category, three historical
link failures remain unresolved as execution failures. In total 698
historical failures are resolved or retired as inapplicable. These
counts are not a fresh complete matrix sweep.

Next: the 128 compilation failures due to KCC-specific spellings in
shared tests, then 20 missing hosted library declarations/interfaces.
Runtime-only defects remain deferred under the compilation-first policy.
