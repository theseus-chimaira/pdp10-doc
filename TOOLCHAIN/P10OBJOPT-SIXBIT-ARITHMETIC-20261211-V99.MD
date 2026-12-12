# P10OBJOPT SIXBIT arithmetic V99

2026-12-11. Review two existing libc SIXBIT pointer initializers and
three bounded remainder shift calculations in V98 DSH. Initial source
lookup incorrectly assumed an adjacent .s for archive members; use
V97 exact bindings instead. Four original DOBJ files reassemble
byte-identically. No new library helper, table, stack word, or call.
For u_s6_find/u_s6_uint, primed byte pointer LH is 0440600-r*060000
where r is the DIVI remainder 0..5. Exact-full form uses IMULI060000,
MOVN, ADDI0440600, HRL; modular form uses IMULI0720000,
ADDI0440600, HRL. HRL consumes only the low18 bits of AC4; full
AC4 differs in modular form but is not subsequently read. Arithmetic
flags are not part of these ordinary callable leaf contracts.
For u_putc, dsh_basic_append and erase in dsh_basic_key, shift count
is 30-6*r. Shift-add retains old multiply-by-six shift/add sequence,
uses MOVN and indexed LSH; compact form uses IMULI0777772 and
indexed LSH036(reg), with bounded 0..30 effective shift count.
No claim that extra IMULI is faster. Exact native fixture checks
both pointer alternatives and both shift forms on PDP6/KA10.

Four independent three-choice source slots, 81 joint scores; all
retain41 fold words. Reference10235, no-extra-multiply exact-full
10228, no-extra-multiply modular-pointer10226, minimum10214.
BSS933 throughout. Unique size minimum uses both modular pointer
variants and both multiply shift objects. Four DXRCHECK/layout PASS,
reference DXR/map identical V98. Native V71/V74 curated libc fixtures
8/8 PASS; actual basic append/erase sequences for all64 digits and six
positions, 4/4 PASS. Testkit daimos-p10objopt-sixbit-20261211-v99.sh.
Frozen V363 guest, V97 expanded profile65/65 PASS for both10226
and10214 variants. PS12288 sample not high-water. No measured hardware
cycle time, whole-workload timing or depth/swap/peak qualification.
Keep both alternatives for size/speed tradeoff; do not infer timing
from instruction count. No fixed DSH TEXT limit. No KCORE/MRES changes,
new Policy, production installation or merge. All8542 prior hashes
verified, research p10super-p10fold-20261211-v99 retains generator,
plans, linked witnesses, tests, cumulative SQLite. Next compare other
bounded arithmetic/library idioms, and measure performance tradeoffs.
