# PDP-6 GCC ordinary indexed word price join (G5, v209)

## Scope and method

Evidence-only checkpoint on the unchanged v205a compiler. Bind the
compressed and uncompressed v208 encoded-form inventory, all recorded
compiler/tool/source and runtime archive identities, and retained timing
sample hashes. No new compiler, assembler, linker or runtime change.

The 745 context-address forms are all ordinary word instructions, with
44 opcodes and 649 distinct decoded opcode/AC/I/X/residency/alias shapes
when the relocation-presence bit is omitted for isolated execution.
The 39 index-AC forms explicitly include AC == X. The relocation bit
is retained in each ledger entry; it does not change the execution
sequence after Y is resolved.

The companion C probe uses the existing independent word result oracle
and IT0 harness. Each physical memory/AC cell is initialized and checked
exactly once, including final E == AC, E == X and AC == X. Ten full-width
index patterns cover zero, both signs, asymmetric halves and carry
boundaries. Each non-immediate shape is tested with a core operand,
a disjoint fast AC and the actual AC/index alias(es). For the 11
indexed-indirect forms, one direct pointer is placed in either core
or a disjoint fast AC. Immediates use resolved 18-bit E without an
operand fetch. All tests check next PC and final data/index/pointer
words. The pre-existing word_ticks/address_ticks model predicts the
interval from full operand values and EA path without measured input.

## Result

| Check | Result |
| --- | ---: |
| Actual encoded forms joined to bounded EA/word formula | 745 |
| Distinct decoded shapes | 649 |
| Opcodes | 44 |
| Index-AC forms | 39 |
| New isolated IT0 intervals and result probes | 22790/22790 |
| Retained ordinary word intervals revalidated | 62496/62496 |
| Retained EA instruction intervals revalidated | 26853/26853 |
| Retained EA FT0 stages revalidated | 26853/26853 |
| Negative controls (missing, duplicate, one-tick corruption) | 3/3 |

Two independent executions produce identical vectors, sample TSV and
report bytes. No model or compiler repair was required. The fixture
is executive mode, core code, one 16K core bank, fast ACs, direct
indexed or one indirect hop with a nonaliasing pointer. The model
receives actual word values and resolved address steps. General
multi-hop/aliasing pointer behavior, other memory configurations,
interrupts and context-dependent GCC RTL estimates are not newly
qualified. The older broader EA model evidence remains available.
This join is a bounded formula assignment, not a constant exact cost
for each encoded form or a claim of full batch timing.

## Remaining work

Of the v208 contextual forms, 745 now have this bounded formula join;
886 family-dependent and 32 unlinked relocation-dependent forms remain
(918 total in the v208 inventory). Final policy for out-of-fixture
addresses, native floating and other source families absent from the
packed corpus, G2/G5 consolidation, G6 and G7 remain open. No new full
guest sweep or RAM/speed claim, production installation or commit.
924 natural configurations / 1848 prior guest results and 1536
transaction intervals remain bound. source_complete=false,
deployment_ready=false.

## Reproduction and evidence

Compiler: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Work: HOME/tmp/gcc-address-v209.tEaTNrgn.
Run tools/audit-gcc-pdp6-address-price-v209.py with --prefix, --work
(new directory), --output (new report). Historical rechecks:
tools/derive-pdp6-word-price-v1.py and tools/derive-pdp6-ea-price-v1.py.
Registered in SPECIAL_TESTS.tsv as a manual test.
Manifests: PDP6-GCC-ADDRESS-PRICE-20261206-V209.json,
PDP6-PRICE-WORD-INDEX-20261206-V209.tsv,
PDP6-GCC-ADDRESS-PRICE-FINAL-20261206-V209.json.
Final SHA256: 1c140d42f0f55d3a9c86ba2dc123868c5e0bd3d80c12c919c1fc9b52b8d4163c.
