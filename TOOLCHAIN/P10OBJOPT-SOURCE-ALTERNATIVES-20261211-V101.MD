# P10OBJOPT reusable source alternatives V101

2026-12-11. Reuse the V92 R023 census and V296 exact assembler marker
binding to generate source alternatives for explicitly reviewed closed
ordinary-C sites. MOVEI temp,k / CAMcc target,temp becomes CAIcc target,k
when the original review establishes that the temporary is not live
after either successor and there is no interior entry or skip hazard.
Do not infer legality from the opcode pattern. V101 consumes exact
object/source review records, not arbitrary ASM or a new Policy.
Generate independent masks using original source line coordinates in
reverse order; default generates the complete reviewed set. Optional
all-mask enumeration is capped at ten sites per object. DAS assembles
each candidate and V80 scores supplied coherent object choices.
No generic register-liveness analyzer or proof engine.

All seven historical DSH R023 sites from V92/V93 reproduce three
previous selected DOBJ files byte-identically. Empty review emits no
alternatives; stale hash and unknown census offset rejected (3/3).
New reviewed sites in DTFSPROBE, INIT and LOGIN use existing native71
volatile-register contracts and the actual LOGIN POP1 helper body.
Six joint scores, six actual links and DXRCHECK PASS. Reference image
hashes and maps match V90 exactly.

| Domain | V90 image | V101 candidate | BSS | Fold |
| --- | ---: | ---: | ---: | ---: |
| DTFSPROBE |1169|1168|301|2|
| INIT |2116|2115|350|4|
| LOGIN |2381|2380|173|5|

Each saves one instruction without extra branches, helpers or stack
words. Candidate runtime not newly tested, no timing or peak RAM claim.
DSH V100 remains 10213 image / 933 BSS / 41 fold; no new DSH link or
guest run. No fixed TEXT target; peak VM qualification still open.
No new KCORE/MRES changes, production installation or merge.

Research p10super-p10fold-20261211-v101 contains reusable generator,
review records, selected plans, score/link reports and cumulative
SQLite (integrity OK). All 8924 V100 input hashes verified; 9012
recorded V101 input/evidence hashes. Testkit driver
daimos-p10objopt-source-alternatives-20261211-v101.py replays
the existing corpus and checks actual links. Only R023 generation is
implemented here; extending the existing policy-bound source
preparation to other reviewed forms remains separate work.
