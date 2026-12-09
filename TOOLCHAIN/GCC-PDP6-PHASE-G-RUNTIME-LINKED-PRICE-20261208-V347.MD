# PDP-6 GCC Phase G runtime linked forms and timing v347

2026-12-08. Bind the v345 actual archive instruction provenance to
qualified live v126 DLINK images. Independently reconstruct archive
extraction, relocations and dependency links at base zero and octal
20, and all 646 runtime caller images at octal 1000. Verify original
root, image/map and tool identities. The relocatable base-zero image
is not an observation of runtime AC residency; classify only fixed-base
member TEXT, not arbitrary caller words or literal/data words.

## Result

612 dependency links cover all 263 installed archive members. The 646
qualified caller images select 235 distinct members. Both fixed-base
corpora contain the same 935 normalized linked form keys. All 22 prior
unlinked gaps join to linked forms; 62 linked keys absent from the v261
ledger cover 33 known opcodes. Of these 62, 41 are direct relocated core
forms and 21 other forms. This is not a new opcode classification.

Reuse hash-anchored independent v209/v210/v212a/v213/v215/v231 result
and timing model sources and fresh host AAP probes. The five bounded
families produce 12492 intervals (byte 426, control 5220, multiply/divide
2041, stack 1164, ordinary word 3641). All results agree with the
independent models; exact repeat and missing/duplicate/wrong-tick
negative controls pass. First preflight rejected a transcription error
in the v212a manifest hash; corrected against the original manifest.

The initial generators match a representative actual Y for 15 forms.
Additional exact representative-Y tests for the remaining 47 forms
produce 6433 intervals (byte 426, control 3534, multiply/divide 1513,
stack 960). Physical operand/index aliases are preserved; DIVI uses
an independently constructed canonical dividend for the actual divisor.
All additional intervals repeat exactly; 12 additional negative
controls pass. All 62 forms now have bounded result and timing evidence
including at least one actual linked representative word. Total 18925
intervals plus exact repeat, 27 negative controls. This does not claim
all linked addresses or arbitrary dynamic operand/alias contexts, exact
application timing, complete ordered memory requests, or G5 closure.
No fresh guest-model runs, compiler/assembler defect or installation
change. No new classification. Full context and natural emitted-form
joins and heap/stdio optimization remain open.

Manifest PDP6-GCC-PHASE-G-RUNTIME-LINKED-PRICE-20261208-V347.json.
SHA256 68494d03e71e11af80cf9e895ba58e832853ad341394992a0c47cb634e68eb09.
Evidence HOME/tmp/gcc-phase-g-linked-v347.mgfqYRCJ.
1388 testkit scripts, zero ownership issues.
