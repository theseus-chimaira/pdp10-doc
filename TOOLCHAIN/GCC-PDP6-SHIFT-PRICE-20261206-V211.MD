# PDP-6 GCC shift instruction price join (G5, v211)

## Scope and method

Evidence-only checkpoint on unchanged v205a. Revalidate v210 lineage,
its evidence files, v208 compressed and uncompressed inventory, exact
compiler/tool/archive hashes and retained timing inputs. Independent
native DAS changes are reconciled separately below.

All 138 shift-count forms have I=0 and no relocation. The effective
address is a count, not a fetched operand, including forms previously
labelled AC/core or operand-AC alias. The signed count is the low eight
bits minus 256 when effective-address bit 0 (octal 0400000) is set;
the other nine bits are ignored by the shift counter. Reuse the
existing v23/v24 model: 4650 ticks for single-word or 5550 for pair,
plus 75 per absolute count step and the actual EA-stage increment.

The C probe reuses the independent single-bit result oracle, checks
the actual emitted AC/X registers, protects the index register when
it is not a result, and checks the next PC and all four sticky flags.
For left ASH/ASHC it independently derives overflow from each
magnitude bit discarded against the original sign. Positive and
negative endpoint, zero, sign/carry, asymmetric and redundant sign
patterns exercise both single and pair shifts. Every indexed and
core-class form exercises all 512 count values, with ignored middle
bits varied; direct low-E forms preserve their encoded class and
use the corresponding finite low-address count values. All 16 flag
seed combinations occur. The generated inputs do not claim that
all operand/flag combinations occur at every count. ROTC is absent
from the emitted inventory; its historical tests are retained.

## Results

| Check | Result |
| --- | ---: |
| ASH / ROT / LSH / ASHC / LSHC forms | 11 / 2 / 109 / 8 / 8 |
| Encoded shift forms joined | 138/138 |
| Isolated timing/result/flag/PC probes | 73208/73208 |
| Indexed probes | 50718 |
| Register-pair probes | 6548 |
| Distinct signed counts | 512 |
| Historical shift-full samples revalidated | 24576/24576 |
| Negative controls | 3/3 |

Negative controls reject missing/duplicate rows and one-tick corruption.
Two independent executions yield identical vectors, sample TSV and
reports. No change to compiler or timing formula. Scope: executive
mode, core code, one 16K core bank, fast ACs, direct or indexed
emitted forms, no interrupts. This is modeled IT0 timing, not an
arbitrary-context or physical timing claim.

## Concurrent DAS source reconciliation

The independently modified das.c and Makefile differ from v210.
The saved baseline C source and Makefile match their prior hashes.
The Makefile delta adds only the noninstallable native reference
build and help entry. The full DAS_HOST preprocessed translation
units differ only in braces surrounding an existing else statement.
Independent -O2 builds produce byte-identical stripped host binaries;
the unstripped filename symbols differ. The exact selected v205a host
tool binaries and archives also match the previous manifests. Record
both current and historical hashes. The changed native assembler is
NOT qualified by this check; native requalification remains pending
in the separate DAS work. No source was changed in DAS by this task.

## Remaining work

166 contextual forms from the v208 inventory remain: 70 byte-pointer,
45 multiply/divide, 10 BLT, 9 stack, 32 unlinked relocation. Explicit
out-of-fixture policy, native floating and other source families,
G2/G5 consolidation, G6/G7 remain open. No new full guest sweep,
RAM or speed improvement claim, production installation or commit.
924 natural configurations / 1848 prior guest results and 1536
transaction intervals remain bound. source_complete=false,
deployment_ready=false.

## Reproduction and evidence

Compiler: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Work: HOME/tmp/gcc-shift-v211.zlUn1l0N.
Run tools/audit-gcc-pdp6-shift-price-v211.py with --prefix, --work
(new directory), --output (new report), --das-old-source
(HOME/tmp/das-overlay-analysis-20261206-v1.aVf9Gc/baseline-das-v1.c)
and --das-old-makefile (work/das-old-Makefile-v211).
Manual test registered in SPECIAL_TESTS.tsv. Manifests:
PDP6-GCC-SHIFT-PRICE-20261206-V211.json,
PDP6-PRICE-SHIFT-FORMS-20261206-V211.tsv,
PDP6-GCC-SHIFT-PRICE-FINAL-20261206-V211.json.
Final SHA256: 2375a14e8cc3ed14cdfb57a35972435ce9307ef2615cb71f876df31b6b6605bf.
