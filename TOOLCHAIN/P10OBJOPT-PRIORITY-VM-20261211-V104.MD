# P10OBJOPT structural priority and V100 VM peak V104

2026-12-11. Reuse V97 outline census and V92 register-role census on
all 33 selected V100 objects with exact assembler bindings, excluding
existing fold donor and anchor intervals from outline and role groups.
The current corpus has 8822 confirmed instructions, 28532 adjacent
sequences, 147 syntactic rule hits and 12 distinct raw-shape collision
groups with 61 tail occurrences. There are 21 positive outline groups
rather than the 41 in V97. Two previously attractive repeated
arithmetic sequences disappeared after the SIXBIT changes.

The report engine selects mutually disjoint complete groups exactly
for the supplied candidates and simple word-cost assumptions. It
does not determine semantic legality, construct register permutations
or enumerate partial-group alternatives. Projections are not measured
savings or global bounds. Outline costs include one call per site and
one shared return; role costs assume identical normalized tails.
Extra cost is per outline site or per role donor.

| Class | Independent optimistic sum | Disjoint projection | +1 word | +2 words |
| --- | ---: | ---: | ---: | ---: |
| Outline |38|32|2|0|
| Role |141|109|66|23|
| Combined |179|141|68|23|

R010 has 65 syntactic hits, R026 17, R025 16, R002 14, R029 12,
R030 10, R018 9, R007 2, R011 2. At most 144 of these enumerated
intervals are simultaneously disjoint in the one-word scenario.
Do not equate matches with admissible savings. The largest remaining
class is register-normalized frame/return sequences; consider
existing compiler/frame helpers first. Historical V90 native domains
are evaluated separately; MAKE has a modeled 51/27 (optimized) or
53/28 (reference) tail words at 0/1 extra words per donor; DLINK
31/18 or 37/21. These variants must not be added together.
Historical native figures have not been refreshed with V101-V103.

## Actual current DSH VM

Exact V100 DXR SHA256
a7eda144cd82da5593db45f5e23e2c2df52f77dedb8f2a2288c0d4385cc668ec.
Rebind the existing V74 read-only observer's 40 image signature words
using the linked V100 map; retain the V77 frozen V363 kernel map and
media harness, with private media per run and the retained frozen SIMH
source. No new verifier or policy. VM, BRK and stack only: allocator
specific heap probes were not enabled since their old private
coordinates are not valid for V100. No heap-live measurement claim.

| Profile | PASS | Observed VM peak | BRK max | BRK overhang | Max SP |
| --- | ---: | ---: | ---: | ---: | ---: |
| Expanded profile |65/65|12288|12288|0|11696|
| Depth |12/12|13312|12398|110|11987|
| Swap |11/11|13312|12340|52|11811|

All 88 probes pass, no invalid BRK/stack range marker, orderly halts.
Lifecycle counts starts/ends 30/29, 1/0, 1/0 remain incomplete.
Peaks are observed at matched user fetches, not universal high-water
proof. PS reports 12288 in all runs and misses the temporary 13312.
Depth/swap maxima unchanged from V77. 12KW goal still not met.

## Priority

Nominal current load budget: origin16 + image10213 + BSS933 +
stack1024 = 12186, rounded initial VM12288, difference102 words.
The minimal private reserve remains fixed at719 words (two source
definitions). Investigate using the existing allocation's alignment
slack for the reserve, without increasing initial VM or changing
kernel policy. This is a candidate experiment, not yet linked or
qualified; depth overhang110 is 8 words greater than nominal slack,
and fragmentation/lifetime constraints can change the required space.
Use actual measured peak as the principal metric. Do not trade
unproven outline savings against extra RAM or calls blindly.

Research p10super-p10fold-20261211-v104 retains fresh census, cost
reports, VM logs, exact input bindings and cumulative SQLite. All 68
selected V100 input hashes matched prior records; retained manifest
9194 entries, SQLite integrity OK. Full historical manifest was not
rehashed for this read-only stage. Testkit observer binding:
daimos-p10objopt-vm-rebind-20261211-v104.py. No changed DSH image,
compiler, KCORE/MRES, production installation or Policy.
