# PDP-6 GCC multiply/divide instruction price join (G5, v213)

## Scope and method

Evidence-only checkpoint on unchanged v205a. Revalidate v212a lineage,
its evidence files, v208 compressed and uncompressed inventory, exact
compiler/tool/archive hashes and retained timing inputs. The sole source
drift is a standalone native overlay loader Makefile target and help
entry; removing those additions restores the exact prior file hash.
No host tool, compiler, emulator or runtime changed. The previous
native DAS requalification limitation remains.

All 45 emitted context-family multiply/divide forms join the existing
Booth and non-restoring division models. Python arbitrary-precision
integer arithmetic supplies independent products, quotients and
remainders, canonical 71-bit signed pairs and operand patterns.
The C probe separately uses the retained Booth and division timing
references, checks all initialized physical cells, next PC and 36
successful division steps. Python also predicts arithmetic ticks
before the probe; missing, duplicate and wrong-tick samples reject.
The outer EA model supplies actual index carry cost and core fetch
wait. Fixed bases remain the previous calibrated instruction paths.
Direct AC operand includes AC+1 aliases; indexed MUL additionally
covers core, AC, AC+1 and index-register operand aliases. Only one
indexed MUL shape is emitted; no indexed DIV shape is claimed.

## Results

| Check | Result |
| --- | ---: |
| IMULI / MUL / MULI forms | 4 / 9 / 13 |
| IDIV / DIV / DIVI forms | 3 / 10 / 6 |
| Encoded forms joined | 45/45 |
| Isolated timing/result/PC probes | 28030/28030 |
| Multiply / divide probes | 14590 / 13440 |
| Indexed probes | 2245 |
| AC+1 operand alias probes | 9208 |
| Historical multiply/divide samples | 16344/16344 |
| Additional historical wide division samples | 5376/5376 |
| Negative controls | 3/3 |

Both historical scripts replayed and compared exact TSV files. The
10608 static-divider checks include 5232 rows already counted in the
16344 historical samples and 5376 additional wide cases. Two v213
executions produced byte-identical reports, vectors and samples.
No new compiler or model defect demonstrated. No cost table changes.

Executive mode, core code, one 16K core bank, fast ACs, ordinary
successful multiplication and division, canonical signed pairs, direct
and emitted indexed MUL; no interrupts. IMULI products must fit the
signed word; minimum negative input, exceptional division, overflow
and arithmetic flags are outside the new fixture. This is bounded
operand-dependent timing, not a proof of arbitrary machine contexts.

## Remaining work

51 contextual forms from the v208 inventory remain: 10 BLT, 9 stack,
32 unlinked relocation. Explicit out-of-fixture policy, native floating
and other source families, native DAS requalification, G2/G5
consolidation, G6/G7 remain open. No new guest sweep, production
installation or commit. source_complete=false, deployment_ready=false.

## Reproduction and evidence

Compiler: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Work: HOME/tmp/gcc-muldiv-v213.JCfLC3hP.
Run tools/audit-gcc-pdp6-muldiv-price-v213.py with --prefix, --work
(new directory), --output (new report). Manual test registered in
SPECIAL_TESTS.tsv. Manifests:
PDP6-GCC-MULDIV-PRICE-20261206-V213.json,
PDP6-PRICE-MULDIV-FORMS-20261206-V213.tsv,
PDP6-GCC-MULDIV-PRICE-FINAL-20261206-V213.json.
Final SHA256: 0f6540f26f39e4811fa0d1b7bd07a933087dad120639a9cf82dbb075b4afcda7.
