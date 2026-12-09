# PDP-6 GCC Phase G static observation and lowering replay v334

2026-12-08. Installed v322/release v325 compiler and v333 optimized
common libc unchanged. The bounded static observation domain is now
rebound to the actual compiler; this is not full G2/G5 qualification.

## Exact static replay

Replay the 64 strict, 14 static-tail and eight focused SUBREG profiles
from v309 using the installed cc1 and live DAS. Verify the frozen v279
artifact index, the original control code remaps and the historical
focused/tail reports; compare all marker streams, seed assemblies,
printer output and individual SUBREG sequences. Assemble actual current
payloads in the original wrappers. All 86 profiles match exactly.

| Domain | Profiles | Bounded records | Encoded probe objects |
| --- | ---: | ---: | ---: |
| Strict | 64 | 37952 | 58 |
| Tail | 14 | 976 | 14 |
| Focused | 8 | 1504 | 0 |
| Total | 86 | 40432 | 72 |

The 556 forced retired IMUL printer records are included in strict
counts but do not constitute reachable instructions; four literal-zero
MD guards remain excluded. Tail rejects: 104. Six strict profiles are
recognition-only. The focused profiles compare all 1504 sequences.

## Natural lowering and observation joins

Replay the complete bounded v129/v130/v132 lowering fixture matrices
with the original source/oracle bytes, both integer ABIs where specified
and the actual compiler-owned runtime selection. Compare final machine
RTL relations and stack/sibling-call markers where required. All images
agree across AAP and SIMH, all 260 new guest executions pass.

| Matrix | Configurations |
| --- | ---: |
| Compare | 16 |
| Movement | 30 |
| Remaining arithmetic/FP/block/frame | 68 |
| Stack | 16 |
| Total | 130 |

Select ten deterministic greedy-cover witnesses from the historical
natural-only observations. Recompile plain and annotated roots; all
match the exact v325 assembly/object evidence, and annotated objects
are identical to plain objects. All 34 required natural-only paths
observed. Initial witness lookup incorrectly assumed a uniform v325
cell naming convention; some cells retain the historical candidate
prefix. Correct lookup and verify source/object hashes on retry.
No target defect inferred from this test harness issue.

Join actual current strict/tail/focused markers and the 140 current
natural annotations to the exact v333 generated-code inventory. Total
64363 annotations, zero unresolved; all 450 original paths reconciled:
441 bounded current observations, four retired guards, five split-only
or zero-output dispositions. The full 924-cell natural annotation
matrix was not replayed; the ten witnesses are a deliberately bounded
cover of the missing static paths, not a global natural reachability
or allocation proof. The 130 lowering cells likewise do not prove all
104 lowering roots or all 283 original semantic obligations.

## Historical no-library guests

For the 448 tail and 138 focused guest groups verify frozen source,
objects, complete images/maps, model identities, log hashes and expected
result markers. Link the actual retained roots with live DLINK and
independently reconstruct both baseline and current images/maps.
All 586 links are byte-identical; retain 1172 historical model outcomes
including 104 intentional negative outcomes and 70392 positive
vector/model checks. These are not new guest runs. No archive selection
or installed runtime dependency in these guest images.

## Status

Five versioned testkit tools registered. Ownership audit: 1368 scripts,
zero issues. No new backend/assembler fault found in this domain.
No backend or installed file changes, no commit/push. The bytepointer
size-quality issue remains open; no optimization claimed. Actual
semantic/context qualification, dynamic rebind, ordered requests and
cost/timing, live G3 tool qualification and G6/G7 remain open.
No KA10 or full cross-CPU sweep.

Manifest: pdp10-testkit/manifests/
PDP6-GCC-PHASE-G-STATIC-20261208-V334.json.
SHA256 49d7eaa72011fd8f1144a2745a8f5f06b8eeded7e60ebaf1231bc82b0cd020a5.
Raw evidence HOME/tmp/gcc-phase-g-static-v334.57GnsGub.
