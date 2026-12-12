# PDP-6 GCC Phase H: compact narrow floor DIV pair V1215

2026-12-10. V1205 retains writable quotient and remainder SUBREGs
through RTL floor normalization; reload still copies both. V1206
introduces a six-instruction floor DIV pattern, then copies results.
V1207 consumes the normalized pair directly. The pattern uses the
existing Type166 widened DIV sequence, tests the signed remainder
and, when negative, decrements q and adds divisor to r. It does not
substitute IDIV or change the signed MIN contract. V1205/V1206 were
assembly-only. V1207 H1024:12 fresh changed PASS, -132 resident
words,-1527332 ticks,-4 stack words, but four O2 time regressions
(+9039 each). Representative run has four extra guest steps,
including five extra MOVE executions; not purely a layout issue.

V1211 selects compact floor DIV only for size and proved canonical
native narrow slots with existing residual proof. Speed expansion
retains explicit RTL control flow for allocation and scheduling.
H1024:548 exact/476 reused,4 changed objects hash-identical to fresh
V1207 qualification, -60 summed words,-1127764 ticks,-4 summed
stack words, no absolute regression. G462 object exact; 22 assembly
text differences. Both V1209/V1213 reuse V142b for 23040 checks each
on exact H1024 narrow function bodies in16 profiles on AAP/SIMH,
including 36-bit signed count extremes. Not a general DIV allocator
qualification. at_uchar6 PDP6 Os 19->16, at_char7 Os18->16;
O1/O2 unchanged in V1211. KCC shorter44/814, Os22/256 (4 fewer
losses), O2 156/256. Total -9963 summed resident words vs V1038.
Private candidate only, production unchanged; clean/legacy gates open.

Manifest PDP6-GCC-PHASE-H-NARROW-FLOOR-DIVMOD-20261210-V1215.json
SHA256 33e2da90e91e2c10a8458a35935e3f27c69d24b1b82dddbf102e0ac390328fa6.
