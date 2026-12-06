# GCC PDP-6 displaced indirect field selector repair (G5a3d5b, v185a)

## Defect and repair

The final output_bitfield_move helper accepts a derived
PLUS(MEM,CONST_INT) address, although ordinary SI memory
recognition rejects that address shape. The optional ADDI
after HRRZ can carry into the left half, including the
index field of the subsequently reconstructed byte pointer.
TLO merely ORs the selector into that corrupted half.

The v185a emitter uses HRLI after a nonzero displacement.
It replaces the complete left half, preserving only the
local 18-bit address. No new instruction, scratch register,
MD pattern or assembler change. Retain the already priced
HRRZ/TLO path when displacement is zero.

The focused original emitter oracle starts with
target=123456701234 and guard=777777777777 (octal),
then inserts 123 into the rightmost nine bits at a negative
displacement. The correct target is 123456701123.
The old TLO sequence leaves target unchanged and corrupts
guard to 777777777123 on both PDP-6 models. The HRLI
sequence passes the corrected target and guard checks.
The initial focused oracle incorrectly expected 123456700123;
the expected value was corrected by explicit masking.
An initial ad hoc control invocation also lacked the tools
PYTHONPATH; rerun with the correct environment.
Two exact independent DXR/map control links, four guest
runs, old expected failure and new success. Retain the
control source, actual emitter output, image and log hashes.

## Legality and cost domain

The v184a intermediate correction moves the ordinary SI
nested-address legality guard before the metadata branch
of pdp10_pdp6_field_ticks_v10. Anonymous invalid bare
symbol pointer locations no longer receive reconstructed
field prices. PLUS(MEM,Y) remains unpriced as a standalone
recognized RTL operand. The final output helper can still
construct adjusted operands after recognition; natural
reachability of the displaced emitter is not established.
Do not infer unreachable final output from recognition
alone. No new displacement timing claim.

4320 recognition/cost records per compiler, 20 removed
invalid prices, 4300 unchanged; strict and nonstrict
address validity and recognition unchanged. Independent
62496 word samples, 400 byte model components and 176
EA bounds validated. Compare published v183a directly
against v185a, including the v184a legality correction.

## Execution evidence

Actual emitter fragments tested for offsets -1, 0, 1,
-262143, 262143, -131072, 131072, fields (9,27), (18,18),
(6,0), and three initial/source word values each.
189 preserving stores and 189 readbacks on each model,
including wraparound and both neighbouring guard words.
One independent exact DXR/map link and two guest runs.
The stored pointer has a deliberately populated left half.
The independent oracle computes masks rather than using
hand-written expected octal words. These are synthetic
emitter probes, not natural C lowering witnesses.

120 ordinary exact links and 240 AAP/SIMH runs PASS.
All 120 prior assembly/object/image/map hashes, 72 G3
objects, 20 archives and all 263 runtime member instances
byte-identical. 568 definitions, 563 generated rows,
64 profile states and six generated tables unchanged.
Two retained-evidence audits each match the cost, semantic,
emitter and G3-rebase manifests. The minimal control
results are separately retained, not counted as duplicate
audit runs.

No measured performance or RAM improvement. AC0 scratch
alias/interference and natural producer reachability,
remaining metadata/fallback, pair operands, exceptional RTL
and other G2/G5-G7 domains open. No v176a/v177 replay,
production installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-selector-v185.hubMx1VS/prefix-v185a
Old v183a backend retained in the v184 work root; v184a
backend saved as before-v185-pdp10.c in the v185 work root.
Final manifest: PDP6-GCC-SELECTOR-FINAL-20261205-V185A.json.
SHA256: 933b3ff24ca41fe3b37b2525109a861d660cd1b227e5953001df6a6e5ebf16d8.
