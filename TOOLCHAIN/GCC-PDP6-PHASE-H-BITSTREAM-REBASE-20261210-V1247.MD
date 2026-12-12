# PDP-6 GCC Phase H: bitstream rebase under V1236 V1247

2026-12-10. V1237 applies exactly the V1143 output and instruction
length changes to V1231. Optimized Type166 unrolled logical S=1 HI
stores rotate a saved scratch AC and use initial DPB followed by
15 ROT/IDPB pairs; source and native bypass unchanged. Size-loop
and O0 unchanged. No production padding.

H1024:548 exact/468 reused/8 fresh PASS;16 changed objects,
-928 summed resident words,+1987760 natural ticks,zero stack delta.
12 natural timing losses. V1244 exact cold-body-only comparison,
matching step/opcode counts and memory-request counters and both
emulator guest results; all16 reference maps/ticks restored by
unreachable diagnostic words. V1236 classifies losses placement-only.
G462:454 assembly exact,8 residual373 changed. V1246 all8 exact
body/layout replays PASS,2 natural losses placement-only. V1245
assertion incorrectly excluded unrelated pre-existing ROT; fixed
by comparison with baseline counts, not by changing emitted code.

V1240 672 printer lengths,0 deviations,all sequences identical to
V1147 references. V1241 68 cells,2304 positive and8 negative model
checks. V1242 12 paired contexts,72 images,144 guest executions,
31.45-32.72% lower AAP ticks per store plus repeat control.
V1243 source/model/adapter-identical V202 observer rebuild (different
executable hash),40 cells,608 marked stores,ordered16 RMW requests
each plus pointer-slot read where applicable. No claim for arbitrary
pointer layouts, fault/interrupt restart, full execution traces,
or physical hardware wall time.

KCC shorter36/814 (was44); write_sh/write_uh/ptr_store_sh/
ptr_store_uh PDP6 O1 73->44 instructions, KCC66. Os22/256,
O2 156/256 relative losses unchanged. Total -10903 summed resident
words vs V1038. V1237 private candidate, production unchanged;
clean/legacy/release qualification remains open.

Manifest PDP6-GCC-PHASE-H-BITSTREAM-REBASE-20261210-V1247.json
SHA256 0f59c6d7519875e71e78a359ba0acb95593d0e422da893096d75b41aed98e03c.
