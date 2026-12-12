# PDP-6 GCC Phase H: zero-endpoint interval branches V1303

2026-12-11. V1292 shortens the existing unsigned-range register
branch when the sorted signed interval is tested for membership and
one endpoint is zero. For [0,H), skip on >=H then JUMPGE; for [L,0),
skip on <L then JUMPL. Both preserve the source AC. Use CAIGE for
18-bit immediate H, CAMGE for a larger constant, CAML for L<0.
Shared predicate in the instruction length and printer selects two
words instead of four. Restrict to optimized local Type166.
Keep memory operand and Boolean result paths unchanged. V1291
crossword coordinate experiment remains blocked, not implemented.

H1024:320 exact/116 reused/588 fresh PASS,-9184 summed resident
words,-5659786960 ticks,unchanged stack,no absolute regression.
G462:276 exact assembly,186 changed TUs,330 exact immediate
branch substitutions with all other code/data text identical after
removing comments/spacing. V1295/V1297 reuse V300 printer/guest
oracle,108 length-checked branch cases including immediate and
sign boundaries. V1296 covers71 actual G462 ABI/AC/bound groups.
358 model runs,1647 boundary vectors per model PASS.

V1299/V1302 cover174 paired complete programs (696 model runs),
-660 words,-162829745 ticks,0 stack separately. V1298 selected
incorrect strict DAS for FP; V1299 restored historical commands,
128 pairs PASS. Remaining46 needed original startup roots and
historical SIMH FP executable; V1301 accidentally mutated archive
list across variants, corrected V1302 all46 PASS. Current SIMH FP
behavior is not requalified; historical FP model is hash-bound.
No compiler padding, no new policy exception. Bounded replay
results, not all RTL graphs or hardware timing.

v59x main O1 67->63 (KCC62), KCC shorter28/814 (was34),
Os22/256,O2 152/256. Total -20419 summed words vs V1038;
extra program delta not added to H1024. V1292 private candidate,
production unchanged; clean/legacy/release qualification open.

Manifest PDP6-GCC-PHASE-H-RANGE-SIGN-JUMP-20261211-V1303.json
SHA256 9ac6d9f3aeb6a9917abe2fe1604bb7a9efb83534f761f1cd91b556f664ed4441.
