# Addressing-mode-aware PCODE register guards (v66x)

PCODE ring slots are reused. The secondary register field is meaningful
only for PTA_REGIS, PTA_MINDEXED and PTA_BYTEPOINT, not constants or
one-register instructions. Reading it outside these modes can falsely
block optimization based on previously emitted instructions. Frame
relocation changed the ring history and exposed this dependency.

An experiment clearing every reused slot made the two affected PDP-6
optimized assembly fixtures identical before and after frame relocation.
Do not add blanket slot clearing: use PCODE_REG2_VALID_V66X to restrict
register tests to operand-owning modes. Correct code00, rrpopt, rrpop2,
foldskip and foldboth guards, including ordering the mode test before
Register_Nopreserve. The actual fix reproduces the cleared experiment's
assembly for both fixtures, without clearing slots or adding persistent
state. Actual preserved-register operands still receive the guard.

## Native section measurements

Decimal 36-bit words; normal DXRs equal instrumented DLINK output and
pass dxrcheck. Data and BSS unchanged from v66u/v66v/v66w.

| Phase | v66w text | v66x text | Data | BSS | v66x static | Text excess over 56K |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| KCC/KCPP | 32943 | 32843 | 794 | 3125 | 36762 | 0 |
| KPARSE | 61162 | 60510 | 1075 | 2283 | 63868 | 3166 |
| KGEN | 58834 | 57929 | 886 | 1433 | 60248 | 585 |
| KOPT | 25894 | 25455 | 765 | 3805 | 30025 | 0 |

KGEN saves 905 words vs v66w and 1102 vs v66u. 585 more text words
are needed for 56K; the preferred static target needs 2904 more words.
KPARSE is still above both the text ceiling and the hard static limit.
No conclusion about peak stack/heap consumption or native runtime fit.

## Verification

Testkit tools/test-kcc-inactive-reg-v66x.py uses the actual optimizer:
64 inactive-field controls at each of MAXCODE=64 and MAXCODE=16, plus
a preserved-operand check per ring size. The previous optimizer fails
the regression even with slot initialization (the test poisons the
field explicitly). Both candidate rings pass. The fixture driver is
compiled at O2, matching the existing finalizer harness; an initial
O0 driver build retained an unused reference to symfidstr.

Full phase byte-identity gate passes, including 138 input/mode cases,
24 separate-TU executions, 24 identifier and 24 UCN linkage profiles,
180 constraint and 40 limit diagnostics. Paired frame executions
64/64 and 56 malformed controls pass. Pointer executions 32/32 and
15 malformed controls pass; instrumentation 24/24 plus disabled and
old-stream controls; split policy 16/16; assembly policies 8/8 and
40 negative mutations. Full compiler matrix and native compiler
execution/peak RAM/timing remain separate verification work.

Next examine static initializer output and remaining finalized machine
operations for the last 585 KGEN text words; then address KPARSE's
capacity without increasing KGEN again.
