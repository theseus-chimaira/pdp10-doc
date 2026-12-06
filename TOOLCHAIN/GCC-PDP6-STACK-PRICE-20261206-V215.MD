# PDP-6 GCC stack instruction price join (G5, v215)

## Scope and method

Evidence-only checkpoint on retained v205a. Revalidate v214 lineage,
its evidence files, v208 compressed and uncompressed inventory, exact
compiler/tool/archive hashes and retained timing inputs. The DAS native
stage-partition work changed das.c, das_native_runtime.h and Makefile.
Exact old copies are verified against the retained source hashes; new
hashes are recorded separately and are NOT rebound. Current DAS source
and rebuilt host executable require separate requalification. No new
native DAS acceptance is implied.

All nine emitted stack forms use AC17: four PUSHJ, three PUSH, one
POP and one POPJ. Compose the existing transfer schedule with full-width
EA addition and single-bank occupancy. The independent C oracle checks
the entire saved executive return word for PUSHJ, arithmetic sticky
flags, PC-change flag, PDL overflow and all initialized physical cells.
Test fast/core stack tops, varied LH counter bits including wrap at
777777, operand/top aliases, index/top and index/operand aliases.
No new fitted timing constants. POPJ effective E is not a data fetch.
For unresolved direct relocations, probe both fast/core address classes
where applicable; this is bounded formula membership, not resolution of
actual archive relocations.

## Results

| Check | Result |
| --- | ---: |
| Encoded stack forms joined | 9/9 |
| Isolated timing/result/PC/flag probes | 21180/21180 |
| PUSHJ / PUSH / POP / POPJ probes | 8400 / 11268 / 792 / 720 |
| Indexed probes | 16992 |
| Fast / core stack top | 8472 / 12708 |
| Operand/top aliases | 2352 |
| Index/top aliases | 768 |
| Index/operand aliases | 1920 |
| LH counter wrap and PDL overflow | 1765 |
| Control transfers | 9120 |
| Historical transfer model rows | 5442/5442 |
| Negative controls | 3/3 |

Two final runs produce byte-identical reports, vectors and samples.
Missing, duplicate and wrong-tick evidence rejects. No compiler or
model defect established; no cost table change. The first unpublished
audit attempt failed due to a Python local name shadowing its output
path; corrected before measurement. A copied schema label was fixed
before final reproducibility runs. Neither affected the measured data.

Executive mode, core instruction fetch, single 16K core bank, fast
ACs, nonwrapping stack RH, no interrupts, no stack-pointer register
alias. PDL overflow indication checked without interrupt delivery.
Saved return flags are verified in this executive fixture, not user,
interrupt or byte-interrupted contexts. No physical timing claim.

## Remaining work

All 886 v208 context-family forms have bounded formula membership.
32 unlinked relocation forms remain from the v208 contextual inventory.
Current DAS changes require separate requalification; out-of-fixture
policy, native floating and other missing source families, G2/G5
consolidation and G6/G7 remain open. No new guest sweep, production
installation or commit. source_complete=false, deployment_ready=false.

## Reproduction and evidence

Compiler: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Work: HOME/tmp/gcc-stack-v215.Lr6J5JFa.
Retained DAS snapshot: HOME/tmp/das-segment-20261206-v1.rmPRLI.
Run tools/audit-gcc-pdp6-stack-price-v215.py with --prefix, --snapshot,
--work (new directory), --output (new report). Manual test registered
in SPECIAL_TESTS.tsv. Manifests:
PDP6-GCC-STACK-PRICE-20261206-V215.json,
PDP6-PRICE-STACK-FORMS-20261206-V215.tsv,
PDP6-GCC-STACK-PRICE-FINAL-20261206-V215.json.
Final SHA256: f86291e8e40cf8bcb0ed1b6e937e3f725c6d04964eae01307e66fdd0fdb8f031.
