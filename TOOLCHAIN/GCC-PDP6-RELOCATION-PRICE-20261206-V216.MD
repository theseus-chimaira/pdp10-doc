# PDP-6 GCC relocation instruction price join (G5, v216)

## Scope and method

Evidence-only checkpoint on retained v205a. Revalidate v215 lineage,
its evidence files, v208 compressed and uncompressed inventory, exact
compiler/tool/archive hashes and retained timing inputs. The parallel
DAS native overlay work changed three files again. Original copies
remain hash-matched; the new Makefile, das.c and das_native_runtime.h
hashes are recorded separately and are NOT rebound. No current-source
or native DAS acceptance is implied.

All 32 ordinary context-relocation forms are direct RH18-relocated
instructions in archive members. Join the v165 instruction provenance
to the exact archived DOBJ records, preserving section, type, symbol
and addend. Check 611 sites in 93 member instances: 577 local TEXT,
30 local BSS and four external-symbol RH18 relocations. Every site is
represented in the retained G4 extraction witnesses. Use G4's exact
archive order, DXR section extents and map to derive each member's
section positions; independently verify every defined member symbol,
calculate the relocated Y and compare the complete instruction word.
This is a focused relocation replay against previously qualified
images, not a new whole-image or guest run. All 5004 linked site
instances lie in the installed 16K core bank, no fast ACs.

For each emitted form, compose the existing ordinary word model with
its resolved direct EA. Exercise every observed form/address pair,
all 16 fast AC addresses (including physical operand/AC aliases),
additional core boundary addresses and deterministic operand patterns.
Independent C oracle verifies word result and next PC; no new model
constants. Pre-link Y is not assigned an exact unconditional price.

## Results

| Check | Result |
| --- | ---: |
| MOVE / MOVEM / ADD / SUB | 11 / 4 / 7 / 3 forms |
| SETZM / SETZB / AND | 1 / 1 / 5 forms |
| Context-relocation forms joined | 32/32 |
| Archive sites | 611/611 |
| Archive member instances | 93/93 |
| Retained link configurations | 336 (137 distinct DXRs) |
| Relocated instruction instances | 5004/5004 |
| Distinct linked addresses / form-address pairs | 576 / 1047 |
| Isolated timing/result/PC probes | 51570/51570 |
| Core / disjoint AC / operand-AC alias probes | 36210 / 14400 / 960 |
| Negative timing controls | 3/3 |

Two complete v216 executions produce byte-identical reports, vectors
and samples. Missing, duplicate and wrong-tick evidence rejects. Initial
audit detected current DAS drift; exact old snapshot retained. Initial
link selection accidentally inserted empty keys into its member lookup;
corrected before the successful runs. The publication script initially
omitted the Counter import; already published files were hash-verified
and the registry row checked for uniqueness before completing publication.
No compiler, linker or timing model defect established. No changes to
GCC cost tables.

Executive mode, core code, one 16K core bank, fast ACs, direct E,
no interrupts. Result words and PC checked, not every arithmetic flag.
The ordinary direct word price is conditional on the resolved address
and operand contents; outside-bank addresses, user mode, interrupts
and arbitrary whole-program occupancy are not newly qualified.

## Remaining work

All 1663 formerly contextual forms from the 2149-form v208 inventory
now have bounded formula membership. This is completion of that
finite inventory's timing classification, not G2, G5, G6 or source
completion. Consolidate per-form evidence and explicit out-of-fixture
policies, requalify current DAS source and rebuilt host tools, reconcile
native floating and other unobserved producer paths, then close G2/G5
and G6/G7. No new guest sweep, production installation or commit.
source_complete=false, deployment_ready=false.

## Reproduction and evidence

Compiler: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Work: HOME/tmp/gcc-relocation-v216.bmRWCFtF.
Retained DAS snapshot: HOME/tmp/das-segment-20261206-v1.rmPRLI.
Run tools/audit-gcc-pdp6-relocation-price-v216.py with --prefix,
--snapshot, --artifact-root (HOME/tmp), --work (new directory),
--output (new report). Manual test registered in SPECIAL_TESTS.tsv.
Manifests: PDP6-GCC-RELOCATION-PRICE-20261206-V216.json,
PDP6-PRICE-RELOCATION-FORMS-20261206-V216.tsv,
PDP6-GCC-RELOCATION-PRICE-FINAL-20261206-V216.json.
Final SHA256: 3907ea40a66c1c42bfe4665c12eb6c83bedada84104176c97ec3df06f9ba5b26.
