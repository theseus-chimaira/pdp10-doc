# PDP-6 GCC control instruction price join (G5, v210)

## Scope and method

Evidence-only checkpoint on unchanged v205a. Revalidate v209 lineage,
its evidence files, v208 compressed and uncompressed inventory, exact
compiler/tool/archive hashes and retained timing inputs. The sole
changed input is das/DAS.SIXMD, an independently revised manual; both
hashes are recorded and every executable source identity is unchanged.
No compiler, assembler, linker or runtime modification.

All 614 context-family control forms map to 613 distinct decoded
shapes, 56 opcodes. Distinguish operand fetch, immediate masks and
branch targets. Reuse word_ticks for 454 compare/skip/mask forms.
The 160 jump forms use address_ticks plus ET/ST paths: JRST AC0
adds 1000 ticks; JFCL adds 301 or 1000 depending on flags; JUMP
reads/writes AC around the long execute path, AOJ/SOJ add the
existing carry-dependent increment/complement delays. Reconcile
74 historical JUMP/AOJ/SOJ/JRST/JFCL intervals and outcomes.

The C probe independently computes signed comparison, modular
increment/decrement, bit-mask results and next PC. It deduplicates
physical AC/index/operand cells, tests relevant direct/indexed and
single-hop indirect shapes, and checks memory and AC values. For
JFCL it seeds and checks the four flags at the IT0 boundaries,
including PC-change effects; all 16 initial combinations for each
of the six decoded emitted mask/context shapes. Core jump targets
are required except the never-taken direct AC target class.

## Results

| Check | Result |
| --- | ---: |
| Encoded control forms joined | 614 |
| Decoded shapes / opcodes | 613 / 56 |
| Compare/skip/mask intervals | 70296/70296 |
| Jump intervals | 13322/13322 |
| Total isolated intervals and result/PC checks | 83618/83618 |
| Control transfer / no transfer | 36397 / 47221 |
| JFCL flag probes | 96/96 |
| Historical branch samples | 74/74 |
| Negative controls | 4/4 |

Negative controls reject missing/duplicate rows, one-tick corruption
and incorrect control outcome. Two independent executions yield
byte-identical vectors, TSV and reports. Executive mode, core code,
one 16K core bank, fast ACs, supplied operand values and no interrupts.
The join is a bounded formula assignment, not a constant price or
proof of arbitrary address paths, machine flags or batch timing.
Arithmetic overflow/carry flags outside the explicit JFCL test are
not independently asserted by this new probe. No new guest sweep,
RAM or speed improvement claim, production installation or commit.

## Remaining work

304 contextual forms from the v208 inventory remain: 138 shift,
70 byte-pointer, 45 multiply/divide, 10 BLT, 9 stack, 32 unlinked
relocation. Out-of-fixture policy, native floating and other missing
source families, G2/G5 consolidation, G6/G7 remain open.
924 natural configurations / 1848 prior guest results and 1536
transaction intervals remain bound. source_complete=false,
deployment_ready=false.

## Reproduction and evidence

Compiler: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Work: HOME/tmp/gcc-control-v210.ZpDyQd2e.
Run tools/audit-gcc-pdp6-control-price-v210.py with --prefix, --work
(new directory), --output (new report). Manual test registered in
SPECIAL_TESTS.tsv. Manifests:
PDP6-GCC-CONTROL-PRICE-20261206-V210.json,
PDP6-PRICE-CONTROL-FORMS-20261206-V210.tsv,
PDP6-GCC-CONTROL-PRICE-FINAL-20261206-V210.json.
Final SHA256: 9168ad670e1b438ad72746838e1437bf089c193164c83a310774fee408baf03f.
