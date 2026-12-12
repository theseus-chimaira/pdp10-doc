# PDP-6 GCC Phase H: indirect partial coordinates V1188

2026-12-10. V1179 cost inspection: portable expansion ADD is priced
at12 cost units, shift1 at4, MUL constant6 at20. Reusing the existing
conservative two-instruction ADD price (8) selects shift/add for six
and removes the extra AC10 save from V1175. Broad price change has
four H1024 regressions in multiply10 contexts, so is not retained.

V1183 retains V1175 direct P-indexed shifts for native partial fields
and extends the existing physical coordinate path for proved indirect
word origins, integer-only records and even byte displacement to
non-byte-aligned partial stores (9..35 bits). Evaluate pointer and
index once; compute physical word and bit residual directly. Retain
explicit preserving reads/writes; aligned byte/halfword paths are
unchanged. No extra cost hook or ABI change. V1182 broad experiment
was only inspected in assembly and superseded before qualification.

H1024 vs V1163:592 exact,420 historical reuses,12 fresh PASS;36 changed
objects including24 hash-identical previously qualified V1175 objects.
-445 summed resident words,-109826286 ticks,unchanged stack,zero
absolute regressions. G462 assembly exact. V1187 V194 value fixture
with existing V202 markers:24 cells,48 guest runs,2688 stores and8064
ordered physical requests exact. Each compiler contributes12 cells,
1344 stores/4032 requests. All marked put_h bodies match the H1024
body modulo local label names. Other partial paths not exhaustively
observed. V1183 put_h PDP6 O1 66 vs81, O2/Os 41 vs58 instructions.
Private candidate only, -9307 summed words vs V1038. KCC shorter46/814;
Os18/256, O2 156/256. Production unchanged; clean/legacy gates open.

Manifest PDP6-GCC-PHASE-H-INDIRECT-PARTIAL-COORDINATE-20261210-V1188.json
SHA256 9a4e2ef7b50e6677992fa6a3555f9c695ed0266f469dbfab79a29a15e9ee36de.
