# PDP-6 GCC BLT instruction price join (G5, v214)

## Scope and method

Evidence-only checkpoint on unchanged v205a. Revalidate v213 lineage,
its evidence files, v208 compressed and uncompressed inventory, exact
compiler/tool/archive hashes and retained timing inputs. No source drift
or executable changes. Retain the native DAS qualification limitation.

All ten context-family BLT shapes (one direct, nine indexed) use the
existing Type 166 transfer schedule and full-width EA model, with the
actual AC and X fields. The model schedules the source read, destination
write, comparison carry, simultaneous halfword increments and continuation
pulses against a single core-bank availability clock. No fitted new
constants. The independent C oracle executes ordered forward word copies
in a deduplicated address map, checks data, neighboring guards and next
PC, and counts completed BLT iterations. Index registers may lie in
source or destination ranges. The control AC is outside the block and
its final architectural value is unspecified; it is not asserted.

## Results

| Check | Result |
| --- | ---: |
| Encoded BLT forms joined | 10/10 |
| Isolated timing/result/PC probes | 22408/22408 |
| Completed word transfers | 649189 |
| Indexed probes | 22376 |
| Index in source / destination | 1296 / 1296 |
| Overlap / forward / backward / identical | 6788 / 2709 / 2711 / 1368 |
| Fast/core crossing | 6674 |
| Maximum sampled length | 100 |
| Historical transfer model rows | 5442/5442 |
| Historical callee-save price rows | 16128/16128 |
| Negative controls | 3/3 |

Both historical inventories are formula-revalidated, not new guest
runs. The callee model reproduces 2688 transfer alternatives and the
existing three-register scalar-vs-BLT timing bounds. Two v214
executions produce byte-identical reports, vectors and samples.
Missing, duplicate and wrong-tick evidence is rejected. No compiler
or timing-model defect established and no cost table change.

Executive mode, core code, one 16K core bank, fast ACs, nonwrapping
blocks, no interrupts, no code or control-AC overlap. Lengths are
selected values up to 100 words; the finite test grid is not proof
of arbitrary lengths, wraparound or interrupt restart. Architectural
final control AC remains unspecified. No arbitrary machine timing or
physical calibration claim.

## Remaining work

41 contextual forms from the v208 inventory remain: 9 stack and 32
unlinked relocation forms. Explicit out-of-fixture policy, native
floating and other source families, native DAS requalification,
G2/G5 consolidation and G6/G7 remain open. No new full guest sweep,
production installation or commit. source_complete=false,
deployment_ready=false.

## Reproduction and evidence

Compiler: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Work: HOME/tmp/gcc-blt-v214.wBZQbmby.
Run tools/audit-gcc-pdp6-blt-price-v214.py with --prefix, --work
(new directory), --output (new report). Manual test registered in
SPECIAL_TESTS.tsv. Manifests:
PDP6-GCC-BLT-PRICE-20261206-V214.json,
PDP6-PRICE-BLT-FORMS-20261206-V214.tsv,
PDP6-GCC-BLT-PRICE-FINAL-20261206-V214.json.
Final SHA256: 34f660166cff71013b7e74912eb20f94c3ac3831a4c97e7476bd00ac7336c4f9.
