# PDP-6 GCC split-pair frame repair (G5, v220b)

## Cause and repair

Compare 46 distinct retained cc1 identities using the same F115 native71
mixed-op translation unit at O0. All eleven through v139 emit the same
12-word frame; v140 and the 34 following distinct identities emit the
same 22-word frame. v140's correct volatile pair split introduced
force_reg(DF/DI, source) for a split MEM/MEM transfer. On this path the
pair pseudo receives two individual SUBREG definitions. Old local
allocation spills each of five pair temporaries to its own two-word
stack slot. Initial RTL and exact emitted loads/stores establish the
cause; do not revert v140's pointer stabilization, word/C-unit metadata
or volatile read-before-write semantics.

In pdp10_expand_dmove retain the original MEM source until splitting
its two word MEMs with the existing metadata helpers. In the split
MEM/MEM case force each word to a separate SI pseudo, high then low,
before either destination move. This retains both reads before writes,
permits independent register allocation, and removes the five spills.
No change to the nonsplit patterns, address predicate, runtime ABI or
cost tables. Source: pdp10.c only. Experimental v220a compiled the
versioned private source; v220b compiled the exact same bytes from the
live source path using the retained v205a object build. Host binaries
and sections differ, so execute both candidates independently rather
than claim bit-identical host code. Both private prefixes use v218 DAS
and the retained exact 20 installed archives. Six generated tables
remain byte-identical; this is not a clean runtime rebuild.

## Results

| Check | Result |
| --- | ---: |
| F115 dual-emulator composed cases per build | 48 / 96 guests |
| v140 volatile pair, metadata, adjacency per build | 76 cells / 136 guests |
| v140 field-offset replay per build | 80 cells / 160 guests |
| v220b focused total | 392 guest results |
| Natural recompilation | 924, 844 identical, 80 changed |
| Changed natural image/map replay | 80 / 160 guests |
| F77 recompilation | 156/156 identical |
| v116 hook traces / synthetic outcomes | 16 / 384 identical to F120 |

Both candidates' composed DXRs/maps and model results match exactly.
Targeted assembly and explicit access/metadata assertions match; raw
initial RTL hashes differ for host pointer fields and some raw
CONST_DOUBLE representations. Do not mask unknown numeric values or
claim full raw RTL identity. Keep both sets of dumps. No semantic
constant discrepancy was demonstrated; raw representation warrants
separate review if relevant. Both old negative controls and all
positive volatility assertions are preserved. Final v220b 552 fresh
guest results, plus 392 experimental v220a results (944 total).
No full guest sweep. The 80 supplementary SCmode and RH18 assemblies
are all unchanged. All 80 changed main cells execute on both models
and their new objects, complete images and maps are independently
replayed. Old installed archive identity and compiler evidence are
not equivalent to a fresh archive rebuild.

## RAM and modeled speed

Against v205a F115, 36/48 TEXT cells shrink (max20 words), 44/48
observed stack cells shrink (max12 words) and 44/48 modeled tick
counts improve (max6308702), none worsen. All 48 match F119 observed
stack occupancy; all O1/O2/Os TEXT and ticks match F119. Eight O0
mixed/combined cells still have 13 additional TEXT words and up to
956899 additional modeled ticks vs F119. These retain v140's correct
pointer handling. Investigate remaining overhead separately; no
worst-case stack or hardware timing claim. F115 DATA/BSS unchanged.
Across the 80 changed main images, 48 shrink up to 60 TEXT words,
28 equal, four O2 gcc-packed-double-words-v60d cells grow one word.
DATA/BSS unchanged; AAP dynamic instruction counts improve in 48,
unchanged 28, increase four. No universal RAM/speed claim.

## Source freeze and limits

Initial runpy import and raw RTL equality checks failed in the audit;
use registered script, preserve full raw hashes and compare the
specific semantic assertions and target assembly instead. Parallel
DAS V4/scratch work modified das.c and Makefile after the 80 executions;
source check correctly rejected publication. Reassemble/relink all
80 changed objects in a separate audit directory, compare bytes to
first successful execution, revalidate original guest results. Later
DAS.SIXMD changed to document -T/DAS_SCRATCH; publication rejected
again before writing. Retain all three exact v218 snapshots, record
new current hashes separately. Do not count audit as new guest runs
or claim current DAS V4 acceptance. Independent V4 state is preserved.

Rebind fresh archive builds, G3, synthetic injection and current
transaction/provenance evidence, then regenerate v208/v219 form
inventory for v220b. Old 2149 qualified forms and 103 supplemental
pending forms are historical, not a current source-complete claim.
Review remaining size regressions without undoing correctness.
G2/G5-G7 remain open; no production installation or commit.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-frame-v220.5RpypukQ; final prefix prefix-v220b.
Retain v140 and v205a source/build snapshots and both private builds,
F115 and targeted v140 results. Registered scripts
 audit-gcc-pdp6-frame-repair-v220.py (original strict scan requires
 the v218 source freeze) and replay-gcc-pdp6-frame-repair-v220.py
 (existing-work and das-snapshot options support the two recorded
 replay-time changes). Scan report-v220b.json, natural-scan-r3-v220b;
 original changed-v220b; changed-audit-v220b. Later manual drift
 recorded in final manifest. Recompile F77 using original v77 flags;
 rerun v116 hooks. Evidence manifests: PDP6-GCC-FRAME-REPAIR-SCAN-20261206-V220B.json, PDP6-GCC-FRAME-REPAIR-REPLAY-20261206-V220B.json, PDP6-GCC-FRAME-ORIGIN-20261206-V220B.json, PDP6-GCC-FRAME-FOLD-SCAN-20261206-V220B.json, PDP6-GCC-FRAME-HOOKS-20261206-V220B.json.
Final manifest: PDP6-GCC-FRAME-REPAIR-FINAL-20261206-V220B.json.
SHA256: 5414af24bea719ff3eefc38e3ab2057c882f81e3bb990ed5fc79e8a422a6d192.
