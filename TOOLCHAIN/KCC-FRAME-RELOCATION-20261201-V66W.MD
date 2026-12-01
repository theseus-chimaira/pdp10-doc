# Fixed-frame ABI relocation (v66w)

KGEN retains frame layout, stack-depth accounting, register ownership,
return-edge optimization and tail-call eligibility. Move finalized
physical frame transfers into the shared KOPT/integrated ASM emitter.
KPCODED 32 adds operation 38 (four-register BLT save: first AC, auto
words) and 39 (restore: first AC, count, depth, flags). Restore flags
select scratch AC16, VLA anchor and four-register BLT. The consumer
validates operand lengths, ranges, frame extent and flag consistency.
The producer shares the restore path between ordinary returns and tail
calls; stack teardown remains producer-owned. Reader accepts 27--31.
No persistent data or BSS increase.

## Native section measurements

Decimal 36-bit words, same native link inputs as v66v. Instrumented
DLINK output compared byte-for-byte with normal DXRs, dxrcheck passed.

| Phase | v66v text | v66w text | Data | BSS | v66w static |
| --- | ---: | ---: | ---: | ---: | ---: |
| KCC/KCPP | 32944 | 32943 | 794 | 3125 | 36862 |
| KPARSE | 61178 | 61162 | 1075 | 2283 | 64520 |
| KGEN | 58932 | 58834 | 886 | 1433 | 61153 |
| KOPT | 25598 | 25894 | 765 | 3805 | 30464 |

KGEN saves 98 text words, KOPT adds 296. Combined text increases 181.
The relocation reduces the binding per-phase footprint, not total disk
size. KGEN remains 1490 words above the 56K text limit. v66x supersedes
these figures (see KCC-INACTIVE-PCODE-OPERANDS-20261201-V66X.MD).

## Verification

Testkit tools/test-kcc-frame-split-v66w.py covers BLT preservation,
shared tail epilogues, VLA parameter bounds and ABI permutations on
PDP-6, KA10, KI10 and KS10 in both modes. 32 candidate and 32 v66v
baseline executions pass; 56 malformed records rejected. 32 pointer
executions and 15 malformed pointer controls, 24 instrumentation
executions with disabled and old-stream controls, full phase identity,
8 assembly policies and 40 negative mutations pass.

Of 32 assembled baseline/candidate objects, 24 are byte-identical;
four optimized tail cases differ at equal text size and four optimized
VLA cases grow one word. Investigation exposed inactive PCODE register
field dependencies, corrected separately in v66x. No native compiler
execution, peak RAM or complete matrix measurement is claimed.
