# Native KCC v63h finalized peephole blocks

KCC commit 41cabb6, parent 4f5e0ff. DAIMOS-testkit 55df013;
PDP10-testkit 933c1258.

KPCODEA (numeric format version 10) retains the seven-character magic
length and activates the previously reserved FLUSH_BEGIN and FLUSH_END
record kinds. Both have zero payload words. Only optimized explicit
flushes use these records; automatic ring overflow and fixed-operation
expansion remain outside. Between them only PCODE, SYMBOL, SYMBOL_LINK
and the closing record are legal. The consumer rejects nested, missing,
oversized or misplaced boundaries. NOP holes retain their positions.

KOPT applies the shared cclate-v63h.h pair matcher in a rolling window:
emit the first slot and retain the second, or emit both if the pair
was consumed. This needs one additional PCODE on the replay stack,
not another MAXCODE array. Integrated KCC uses the same matcher in its
existing ring. Seven rules move: identical TLZ, left-half AND, left-half
shift, register DMOVE, forward memory pair, reverse memory pair, and
repeated indexed load. The matcher excludes skipped slots, overlapping
forward register-copy sources, index clobber and literal AC memory
addresses where the combined operation would not preserve dependencies.

The label-reference and allocator-dependent late rules, initial
identity cleanup and arithmetic cleanup preceding foldtrna remain
in KGEN. The new contract is a bounded final-output window, not a
general replacement for the allocator's peephole ring.

## Native static sizes (image plus BSS, 36-bit words)

| Phase | Before | v63h |
| --- | ---: | ---: |
| KCC | 6268 | 6268 |
| KCPP | 30466 | 30466 |
| KPARSE | 65431 | 65431 |
| KGEN | 74333 | 74018 |
| KOPT | 27121 | 27668 |
| Total | 203619 | 203851 |

KGEN saves 315 words, KOPT grows 547, total grows 232.
KOPT BSS remains 4908 words; the full-block prototype required an
additional 384 BSS words and was replaced by the two-slot window.
KGEN exceeds 65536 by 8482 words before dynamic memory.

## Validation

- Full-buffer and rolling-window candidates: 236/236 assembly identity
  comparisons (PDP-6/KI10, optimized and unoptimized), including compiler
  source units. Final guarded candidate also passes all 236 comparisons.
- 12 successful PDP-6 program executions, eight existing parser
  rejections, 31 malformed operation records and two incompatible
  stream versions rejected.
- Six malformed block streams rejected, including a block exceeding
  the native ring capacity. Direct matcher tests cover all seven
  relocated rules, skip slots and register/address overlap.
- KPCODE transport bytes 60956622 -> 61808582 (+1.40 percent);
  assembly instruction lines unchanged at 442122.
- Integrated versus split phase identity gate: all 80 cases passed.
- All five native DXRs build. No native compiler guest execution or
  peak dynamic RAM measurement. Installed bootstrap unchanged.

Evidence: HOME/tmp/kcc-late-v63h.t28dKq (native-final.log,
test-final.log, phase.log and staged local.tar.gz).
Final differential evidence: HOME/tmp/kcc-late-v63h.8u3ob8m6.
Archive SHA256:
66ed0e36681b8d2a3a43db9902c59afca40404322e1d823fda6bbde394de2be8.

Next candidates require an explicit live-out register contract and
correct skip state across block boundaries. Do not treat the absence
of a read inside a bounded window as proof that a register is dead
after it. Preserve generation-time label counts and all fixed-operation
barriers. A larger consumer buffer is not required merely to
implement independent two-instruction rewrites.
