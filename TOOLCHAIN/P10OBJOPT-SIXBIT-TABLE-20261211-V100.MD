# P10OBJOPT shared SIXBIT position table V100

2026-12-11. Reuse the V99 bounded remainder sites, exact four source
bindings. A six-word immutable table p10sixbit_position_v100 has
LH=0440600-r*060000 and RH=036-6*r (octal base constants, r=0..5).
Pointer construction HLL 1,table(4) preserves the RH address; indirect
LSH 1,@table(5) or LSH 4,@table(3) obtains the effective shift distance
from the same word. LH indirect/index bits are zero. Only existing
DIVI/IDIVI remainder paths, no arbitrary index admission. No new call,
stack slot or BSS; the old scratch values are dead at these sites.
Table permanent TEXT after existing objects, before reclaimable startup
DATA. No generic verifier, Policy change or arbitrary ASM rewriting.

Four coherent links, charge full six table words: reference10214,
pointer-only10216, shift-only10217, both10213. BSS933, fold41 throughout.
Combined five uses remove seven instruction words, add six table words;
net one word vs V99 minimum,22 vs V98,13 vs V99 no-extra-multiply
modular pointer choice. Reference DXR/map exact V99. DXRCHECK/layout4/4.
Candidate SHA256 a7eda144cd82da5593db45f5e23e2c2df52f77dedb8f2a2288c0d4385cc668ec.
Native V71/V74 curated libc fixtures and V99 shift oracle on PDP6/KA10
6/6 PASS; same actual sequences with existing AAP/P10PERF model
9/9 PASS. Expanded frozen V363 DSH65/65 PASS, PS12288 not peak.

Matched full fixture logical ticks (include setup, checks and unchanged
operations; model 33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593):

| Fixture | V99 exact or shift-add | V99 modular or multiply | V100 table |
| --- | ---: | ---: | ---: |
| Shift append/erase |85310391|77146551|69734455|
| SIXBIT range |4675973100|4671838084|4656027954|
| SIXBIT uint |4782481995|4770000227|4721493644|

Shift fixture all64 digits/6 positions, model ticks -9.61% vs multiply,
-18.26% vs shift-add. Range and uint full-fixture model ticks -0.34%
and -1.02% vs modular-rh. Stack peaks unchanged within each fixture
(2,13,17 words respectively). No physical cycle calibration, complete
DSH timing or peak RAM qualification. The table dominates V99 on
these measured fixtures and complete linked size, not guaranteed every
workload. Keep prior witnesses. Existing P10PERF and tests reused;
two versioned testkit drivers daimos-p10objopt-sixbit-table-20261211-v100.sh
and daimos-p10objopt-sixbit-table-perf-20261211-v100.sh. Research
p10super-p10fold-20261211-v100 retains table, source generator,
reports, exact plans, hashes, cumulative SQLite. All8686 V99 hashes
verified. No fixed DSH TEXT target, peak VM limit unchanged. No
production install, merge or KCORE/MRES changes.
