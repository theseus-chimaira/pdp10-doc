# GCC PDP-6 execution-price adapter v8

Date: 2026-12-03. GCC commit a0924a24; testkit commit a19028f2.

## Complete-pattern costing

GCC 3.2 combine previously accepted recognized legal combinations
without a complete-instruction profitability comparison. The new
optional TARGET_COMBINE_PATTERN_COST hook uses a common raw tick
unit for old and replacement patterns. The original costs are
saved before RTL substitution. After recognition, a replacement
with an ordinary memory result is compared only when all old and
new patterns have supported costs. A strictly higher estimated
cost causes undo_all and rejection. Unsupported shapes preserve
the previous decision. Combinations modifying an additional
instruction are excluded. The hook uses the existing Type 166
speed selection; -Os and other CPU profiles remain unaffected.

The target helper recognizes one SET or two SETs in PARALLEL
with the same value and distinct memory/register destinations.
It prices ordinary register copies, word loads/stores, integer
ADD/SUB/AND/IOR/XOR register operations and M/B results, simple
register immediate addition, AOS/SOS memory results, and ordinary
SF arithmetic including M/B variants. An untied register
destination includes a possible MOVE before reload. Memory
results share one arithmetic and memory cycle, not two expression
prices. Volatile, unaligned, promoted byte-field, explicit AC
address, and unsupported memory forms are excluded. The v7
address/core scheduling helper is reused. The result remains a
nominal scalar estimate; it is not an exact sequence simulation
or a model of register allocation and spills.

New generated prices from the previously validated models:

| Instruction | Memory-only core | Both-result core |
| --- | ---: | ---: |
| AOS | 9685 | 10205 |
| SOS | 9885 | 10405 |
| FADR | 16817 | 17337 |
| FSBR | 17686 | 18206 |
| FMPR | 18352 | 18872 |
| FDVR | 36877 | 37397 |

Integer arithmetic and logic use the existing M/B constants.
Floating prices are finite-domain maxima, not universal bounds.
No additional direct calibration samples were generated.

## Validation

The registered semantic fixture gcc-pdp6-price-pattern-v8.c
covers five integer and four floating arithmetic/logical families
with both memory-only and both-result variants, plus increment
and decrement and neighbor-word preservation. The separate manual
test-gcc-pdp6-pattern-cost-v8.py checks emitted instructions and
actual combine cost events. The PDP-6 O2 dump contains 18 accepted
comparisons, two unknown old costs (AOS/SOS memory-only), and no
rejected comparisons. All nine binary families emitted both M and
B variants. AOS/SOS with a live AC result were not emitted, although
their costs are modeled. Increment/decrement with the updated
value returned still uses a load, arithmetic, store and copies.
Investigate this missed combination as a separate optimization.
The rejection branch has not been exercised by a natural workload.

The focused compile comparison is byte-identical across 12
O2/Os pairs for base, PDP-6, KA10, KI10, KS10 and KL10. The new
cost events occur only for PDP-6 O2 in this matrix. Generator
verification passes; script ownership reports 688 scripts and
zero issues. The focused price test is manual until installation.

The paired private builds use the same preexisting, uncommitted
native subtraction/division correctness changes, excluded from
the pricing commit. Both builds pass 748/748 AAP semantic cells
with complete profiling. The previous 740-cell selection was
extended by eight cells for the new fixture. The paired archive
auditor verifies matching oracle/runtime/model identity, assembly,
opcode counts and timing for every cell.

| Metric | Baseline v7 | Candidate v8 |
| --- | ---: | ---: |
| Semantic passes | 748 | 748 |
| Summed resident words | 832401 | 832401 |
| Logical ticks | 27666216029 | 27666216029 |
| Summed object words | 394373 | 394373 |
| Instruction intervals | 3953150 | 3953150 |

No optimization improvement or regression is demonstrated.
The dynamic audit records 138 observed opcodes and zero unpriced
intervals; direct timing evidence remains 643935 samples.

Evidence: HOME/tmp/gcc-pdp6-price-v8.VIq9xrFi.
Baseline cc1 SHA256:
96f279568ec00189cff228c2b3b2ab42cf194f1548cea42388d1c45142fb6ef5
Candidate cc1 SHA256:
488c35720622b6208373b752f8074bf465610456140175ba2016cf3bb45a9954

## Remaining

Complete the pattern cost domains for remaining byte/extract/store,
nonregister multiword, and length-dependent BLT operations.
Investigate the AOS/SOS live-result missed combination and the
unknown earlier increment/decrement patterns. Continue the
source/assembler/runtime reachability review, exceptional reachable
forms, clean-only builds and full deployment testing. The strict
deployment gate remains open. Installed compiler, KCC and production
emulators remain unchanged. Continue PDP-6 before KA10.
