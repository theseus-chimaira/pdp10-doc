# PDP-6 GCC byte instruction price join (G5, v212a)

## Scope and method

Evidence-only checkpoint on unchanged v205a. Revalidate v211 lineage,
its evidence files, v208 compressed and uncompressed inventory, exact
compiler/tool/archive hashes and retained timing inputs. No compiler,
assembler, linker or runtime change. Retain the v211 native DAS
qualification limitation.

The 70 emitted byte-pointer forms are 5 IBP, 34 LDB and 31 DPB.
ILDB/IDPB are absent from this inventory, not from historical evidence.
The 400 original fixed-path byte components are rederived from all
266400 historical samples. They are empirical endpoint fits, not a
proof of arbitrary address paths. Use actual emitted AC/X fields,
all valid widths 1..36 and selected position endpoints/midpoints,
fast/core pointer and data, inner unit index and fixed core indirection.
Independent C result oracle checks pointer increment, field extraction,
masked deposit, physical AC/data/pointer aliases and next PC.
IBP rollover uses even Y, matching the original no-carry class.

## Timing extension

The unpublished v212 attempt completed all result probes but failed
26580 interval comparisons because it reused inner-index components
with a fixed calibration address. Preserve that attempt in the work
directory. v212a starts from the unindexed inner-path base and adds
645 + carry_extra(actual inner Y, 1) for the unit-index path. The
core occupancy floor is preserved. The variable outer index delay
comes from the existing EA model; a core pointer's first fetch can
absorb that delay. With fast pointer, the unconstrained path moves
while the initial core-bank floor stays fixed. Then use the original
75*position + max(width-dependent path, overlap floor) expression
for LDB/DPB, and the original increment component for IBP.
This extension is in the host evidence audit; the established fixed
GCC byte-price tables remain unchanged. No general cost-hook defect
or compiler semantic defect established by this experiment.

## Results

| Check | Result |
| --- | ---: |
| IBP / LDB / DPB forms | 5 / 34 / 31 |
| Encoded byte forms joined | 70/70 |
| Isolated timing/result/PC probes | 145758/145758 |
| Historical samples revalidated | 266400/266400 |
| Historical model components | 400/400 |
| Negative controls | 3/3 |

Negative controls reject missing/duplicate rows and one-tick corruption.
Two independent v212a runs yield byte-identical vectors, TSV and report.
Executive mode, core code, one 16K core bank, fast ACs, direct/indexed
outer EA, fixed inner unit-index/core-indirect path classes, no interrupts.
Arbitrary inner indices, longer indirect chains, IBP carry and wrap,
invalid widths/positions and other hardware configurations are not
newly qualified. No arbitrary runtime or physical timing claim.

## Remaining work

96 contextual forms from the v208 inventory remain: 45 multiply/divide,
10 BLT, 9 stack, 32 unlinked relocation. Explicit out-of-fixture policy,
current native floating and other missing source families, separate
native DAS requalification, G2/G5 consolidation, G6/G7 remain open.
924 natural configurations / 1848 prior guest results and 1536
transaction intervals remain bound. No new guest sweep, production
installation or commit. source_complete=false, deployment_ready=false.

## Reproduction and evidence

Compiler: HOME/tmp/gcc-packed-sc-v205.BqNSuPN2/prefix-v205a.
Work: HOME/tmp/gcc-byte-v212.fEUzaDXI.
Run tools/audit-gcc-pdp6-byte-price-v212a.py with --prefix, --work
(new directory), --output (new report). Manual test registered in
SPECIAL_TESTS.tsv. Manifests:
PDP6-GCC-BYTE-PRICE-20261206-V212A.json,
PDP6-PRICE-BYTE-FORMS-20261206-V212A.tsv,
PDP6-GCC-BYTE-PRICE-FINAL-20261206-V212A.json.
Final SHA256: dd47d9f55514dcfd0f92d21ef1b6b3e557d018ec57ecce5fc559a92633005a9d.
