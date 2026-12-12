# PDP-6 GCC Phase H: Os size rank reclosure V1965

V1959 revisits the single-deletion PRE interval limit on V1951.
The 56 and 64 CUID variants produce identical objects in all 256 Os
profiles, with no absolute losses. The earlier V1917 stack losses
do not recur with current lowering and allocation. Retain the smaller
tested useful limit of 56. This remains an empirical profitability
heuristic, not a proof of register pressure. Existing CFG join,
no-call and no-new-edge restrictions and PRE legality are unchanged.

V1961/V1962 H1024 both DAS modes PASS; four changed Os DI Roots
objects, each five resident words smaller. Delta against V1951:
nofold -20/-464840/0 and legacy -20/-453715/0 resident words/model
ticks/peak stack. No absolute regressions. V1963 G462 assembly exact.
Os221 wins/35 ties/0 deficits in both modes. O1 zero deficits;
O2 rank150/256 with 12 ties. Non-Os objects unchanged. Prior scoped
frame and V202/V203 physical evidence retained by object identity;
new DI Roots objects not independently physically observed.

V1964 diagnostic of existing V1951 instruction profiles: six packed
families account for 4301034992 of 4697884731 positive model-tick
rank gap. Across those 24 profiles, opcode 200 MOVE executes 1930066
more times (+8751483062 ticks), opcode 201 MOVEI 1811160 fewer times
(-7204614958 ticks), and opcode 254 JRST 667396 more times
(+4015479928 ticks). These are aggregate opcode deltas, not causal
proof. Investigate register-copy/immediate cost and loop/CFG layout
before introducing further specialized pointer rules.

V1959 span56 is the new private Os reference for O2 rank work.
Absolute gates unchanged; reconcile relative sizes after O2 changes.
Independent KCC comparison and consolidated clean release remain
open. Production V1454 unchanged. Rebuild with the exact gcse.c
overlay on the V1960 source root.

Manifest PDP6-GCC-PHASE-H-OS-RANK-RECLOSURE-20261211-V1965.json
SHA256 c5f3f5aba464d17132434ad1fe93858e94f59d57365a8b6621e6bb616371d44b.
