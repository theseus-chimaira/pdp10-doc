# GCC recursion and wide physical-word oracle corrections (v3)

Status: verified testkit corrections and remaining compiler symptom,
2026-11-30. No change to the installed GCC compiler.

## Deep recursion test

The upstream nestfunc-4.c uses DEPTH=500, alternating foo and bar
for approximately 1000 calls. The optimized PDP-6 assembly saves
AC10 in each function in addition to the PUSHJ return word.
The default startup reserves octal 1000 (512) words. Its failing
execution reaches low core rather than the intended exit.

The GCC test runner selects support/crt0-upstream-stack4096-v1.s
for this source only. The new startup reserves octal 10000 (4096)
words and sets the stack pointer accordingly. The original source,
depth, exit condition and simulator limits are unchanged. Strict
replay of the 33 original optimized cells changes all 33 to PASS.
No additional production RAM or default test-stack allocation.

## Canonical signed 71-bit pairs

The normalized wide data model uses high36:low35 payload bits;
the low word's sign position duplicates the high-word sign for
signed values. See GCC-NORMALIZED-WIDE-CARRY-20261130-V60V.MD
and GCC-WIDE-DIVIDER-20261126-V59M.MD. Physical raw72 mode is
distinct; these original fixtures use normalized mode.

runtime-reduce-dimode-bitwise-basic.c constructed three pairs
with an incorrect redundant sign position. Preserve their payload
and expected results but use canonical input words. In particular,
high=0, low=0777777777777 is replaced by high=0,
low=0377777777777. The bitwise result is still checked word by word.

runtime-reduce-dimode-divmod-arbitrary.c used inconsistent negative
input and expected continuation words. Host integers reconstruct the
71-bit numeric operands, compute quotient truncated toward zero and
remainder x-q*y, then pack the signed high36:low35 result. The
numeric expectations agree; the redundant sign positions do not.
Correct only those positions. For example, the expected negative
quotient low word 0377777777724 becomes 0777777777724. Both
storage words remain asserted. No relaxation to numeric-only tests,
no arithmetic-helper or compiler changes. All 36 cells of each
fixture pass strict replay (72 total).

## Defined first failure of arith-rand.c

All 33 historical optimized profiles reproduce. An instrumented
diagnostic copy retains the original operations and records the
failed assertion, iteration, operands, quotient and remainder.
All 33 report the same first failing case, signed-short assertion
6 at iteration zero:

| Quantity | Decimal | Octal word |
| --- | ---: | --- |
| Dividend | 1023 | 000000001777 |
| Divisor | -16384 | 777777740000 |
| Quotient | 0 | 000000000000 |
| Remainder | 1023 | 000000001777 |

Independent host reconstruction of the original 36-bit LCG
confirms those operands. The quotient and remainder are correct;
their magnitudes satisfy 1023 < 16384, and recomposition gives
1023. This case involves no overflow or zero divisor. The original
source's later potential ABS(INT_MIN) overflow and eight-bit
generator-bound assumption are not repaired by this investigation;
they do not explain this first failing case. Keep the existing
independent native-width oracle as a subsequent repair guard.

The new GCC-only semantic regression
gcc-signed-short-magnitude-compare-v1.c separates the original
signed-short magnitude comparison from random generation. All
22 O1/O2 cells fail at assertion 2; 22 O0/Os cells pass. The
representative O2 sequence uses CAIG followed by the failure branch
where the valid case requires skipping when the remainder magnitude
is less than the divisor magnitude. This localizes an optimized
comparison symptom, not yet its owning compiler pass. The original
larger Os failure remains; do not infer identical root causes.

## Acceptance and evidence

All 138 historical A04-A06 cells replayed: 105 pass and 33 remain
run_fail. The latter move to B13 (optimized narrow magnitude
comparison). The new reducer's 22 failing cells are additional
regression evidence, not historical audit cells. All preliminary
groups are closed or assigned to compiler investigation. Remaining
historical queue: 1557 cells, 46 sources. No full matrix replay,
KCC replay, or DAIMOS source changes.

Evidence: $HOME/tmp/gcc-runtime-oracles-v3.CLfUGlpC/.
Testkit manifests:

- PDP10-GCC-ORACLE-ENV-REPLAY-20261130-v3.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v4.tsv
- PDP10-GCC-SHORT-MAGNITUDE-REPRO-20261130-v1.tsv

Installed cc1 SHA256 unchanged:
2cf25d9cdcf75ac6a3a475cdd2d9b55baf0fffe0f85888d3f53e2975a3c9010d.
