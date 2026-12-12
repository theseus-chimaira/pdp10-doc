# PDP-6 GCC Phase H: S=1 store execution and layout diagnosis V1153

2026-12-10. V1134 reference, V1142 rotate stream, V1143 rotate and
IDPB stream. Strict storehi printer V1147:336 length checks per
compiler, both ABIs and base/PDP6, no deviations or rejects. V1148
uses V681 result oracle:102 cells,3456 positive checks and12 negative
checks on AAP/SIMH. V1152 uses the unchanged V202 observer:60 cells,
912 marked S1 stores; exact16 ordered target RMW requests per store
plus one pointer-slot read where applicable. Marker at DATA+4 fixes
V1151 collision with oracle DATA+2. No observer model change.

V1149 repeat counts1/33/65 in12 paired contexts (register, slot and
constant pointers, starting positions0/35, both ABIs). 108 images,
216 guest executions,108 AAP timing replays. Intra-variant images
have identical maps and differ only in count. V1142 is10.69-11.12%
faster; V1143 is31.45-32.72% faster than V1134. Timings include common
repeat control and are AAP model ticks, not physical wall time.

V1150 isolated H1024 placement effect: each of the32 changed images
(16 per variant) differs in assembly only in the two cold stream
bodies. Restoring original code addresses with unreachable diagnostic
words restores the original map, elapsed ticks and stack in all32.
No changed stream is executed in those natural workloads. Padding
is not an optimization and is not included in the compiler.

H1024 absolute timing gate remains unchanged: V1142 -448 words,
+390880 ticks,8 regressions; V1143 -928 words,+1437136 ticks,12
regressions. Both have zero stack regressions and functional PASS.
V1134 remains private candidate; production unchanged. Local observer
scope excludes interrupt restart, faults and arbitrary pointer layouts.

Manifest PDP6-GCC-PHASE-H-BITSTREAM-EXEC-LAYOUT-20261210-V1153.json
SHA256 442a279de06d99a6d542b0f63187193b63341345dddf00bbb6cd4fe6c269e563.
