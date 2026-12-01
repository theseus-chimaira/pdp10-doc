# Finalized arithmetic relocation (v67a)

Continue from the v66z headroom milestone. The producer selects
arithmetic transformations, evaluates operands, materializes physical
registers, assigns labels, and maintains live register/stack state.
The consumer selects the finalized power-of-two template and computes
its mask/bias. Existing arithmetic emitters are reused; this does not
move the general divider or allocator-visible shifts.

KPCODED33 adds two fixed numeric ASM operations (40 and 41).
POWER2 carries high/low AC, exponent, local label, signedness and
remainder flags. KGEN retains the old negative-divisor negation path
and the two label namespaces. Signed low/high and unsigned high
divisions and remainders retain the original instruction templates.
STORE_PAIR carries high/low/address AC and emits the existing sign
duplication, two stores and canonical-low restoration as one record.
Named stores reuse the existing pair-encoding operation; their
allocator-visible DMOVEM remains in KGEN. KOPT accepts old v27-v32
streams, but rejects new records under an older version header.

## Correctness fix

The old DImode subtraction identity checked Niconst alone, which is
only the low35 part of a wide constant. On v66z, x=34359738373LL,
x-34359738368LL != 5LL incorrectly returned 1 in an actual optimized
PDP-6 execution. The fold now requires both canonical halves to be
zero. Regression covers signed positive/negative, unsigned and true
zero constants, plus indirect stores and wide prefix/postfix updates.

## Native linked sections

All figures are decimal 36-bit words. Instrumented DLINK relinks
match ordinary DXRs byte for byte; all five DXRs pass dxrcheck.

| Phase | v66z TEXT | v67a TEXT | DATA | BSS | Static |
| --- | ---: | ---: | ---: | ---: | ---: |
| KCC/KCPP | 32843 | 32843 | 794 | 3125 | 36762 |
| KPARSE | 60510 | 60510 | 1075 | 2283 | 63868 |
| KGEN | 56223 | 55974 | 886 | 1433 | 58293 |
| KOPT | 25455 | 25653 | 765 | 3805 | 30223 |

KGEN saves 249 text words, KOPT grows 198, total reduction 51.
KGEN text headroom below 56K is 1370; static is 949 over the
preferred 56K and 3147 below the hard 60K limit. No DATA/BSS
growth. KPARSE is unchanged and remains above both targets.

## Verification

New PDP10-testkit test-kcc-final-arithmetic-v67a.py: 32 split
guest executions on PDP-6, KA10, KI10, KS10 in -O and -n pass.
24 unchanged assembly identities vs v66z; all 32 v32 streams
replayed by the v33 consumer match their original assembly.
296 malformed streams rejected, including false version downgrade.
The initial focused suite passed execution but did not exercise
STORE_PAIR; adding wide prefix/postfix updates to the fixture
exercises that path in every CPU/mode. All six power-of-two
dispatch categories exercised. New fixture registered in compiler
matrix; three exact version assertions extended to v33.

Full phase byte-identity gate PASS: 138 input/mode, 24 separate-TU,
24 identifier and 24 UCN profiles, 180 constraints and 40 limits.
Native phase execution, peak memory, timing and full compiler matrix
remain open. No commit/push/install performed.

Evidence: TMPDIR/kcc-balance-v67a.JSN8B9 (native-final-v67a.log,
*-final-v67a.dxr/map, zero-baseline/guest/zero.report.txt,
arith-final-v67a.log, identity-v67a.log).
