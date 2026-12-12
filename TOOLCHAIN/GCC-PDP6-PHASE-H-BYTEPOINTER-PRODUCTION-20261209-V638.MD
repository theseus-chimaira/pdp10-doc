# PDP-6 GCC Phase H: local bytepointer production V638

2026-12-09. V618 proves a local pointer selector in a bounded
straight-line RTL scan; the carrier is omitted only when residual IBP
cannot carry out of Y. Unknown definitions and control boundaries
fail closed. The symbolic word-coordinate ADD installs P/S once.
V624 additionally removes the countdown when slots == 2: the prior
zero test establishes exactly one IBP. Unknown selectors still use
the established carry-protection path. Changes restricted to Type 166
size mode. No new optimization flag or workaround.

## Production qualification

V629 clean full build. All 11 generated machine-description files and
all runtime files are exact to installed V611. V632: 1024/1024 H
objects identical to qualified V624/unchanged V611 levels. V633:
462/462 extra G objects exact to V630 (450 assembly, 12 object exact).
The two changed short16 objects vs V618 pass four AAP/SIMH runs V635.
V634 directly checks 4094 RTL cases on the actual production cc1.
V637 replaces only cc1; original prefix-specific host tools retained.
16 post-install objects exact; installed freestanding audit passes.
Source commit 097b44f149dfd1c20ecce61d12b43f592e16434d. Not pushed.

## Matrix results vs installed V611

152 Os images smaller, 104 exact, 148 faster, four slower. Sum of
resident differences across the 256 repeated profiles is -4822 words;
not a saving for a single program. V624 adds 356 words of savings
across 24 profiles over V618, all 24 faster. Stack peaks unchanged
in 248, four lower, four higher. In frame-slots-v176a, saving AC16
adds one stack word (21->22) in check_uh/check_sh, while resident size
falls 72 words and time falls 95728080 ticks vs V611. Accepted as
an explicit size-mode trade-off, not hidden as zero stack regression.

Volatile-grid-v188: -30 resident words, +154320 logical ticks
(0.018%), unchanged 158432 steps, all opcode execution counts and
memory request totals. Per-opcode timing difference: ADD +120510,
MOVE +32670, MOVEM -4320, BLT +3300, SUB +3220, POPJ -1040,
PUSHJ -20. Exact microarchitectural contribution remains open;
AAP models operand-dependent carry and memory-bank occupancy.
Retain the size-mode gain under the RAM-first priority; revisit
speed and stack effects rather than inventing a tolerance.

| Criterion | Strict win | Equal | Deficit |
| --- | ---: | ---: | ---: |
| O1 vs O0 time | 256 | 0 | 0 |
| O2 vs other levels time | 92 | 12 | 152 |
| Os vs other levels resident words | 190 | 32 | 34 |

O2 objects unchanged; additional rank deficits arise because Os is
faster. Phase H remains open.

## Weak and equal-size cases

V636 tracks 140 cells in 36 families (previously 152/39): 32 ties
(12 exact object, 20 distinct object), 50 small wins vs best other
level, 104 unchanged vs V611, 28 small improvements vs V611.
Categories overlap. Small means <=5 words OR <=1 percent solely
for investigation. No tie approved as trivial.
V624 improves dynamic-scalar-member by 12, halfword-member-array by
5 additional words and stack-pointer-insert by 3. V627 changes the
HI ASHIFT cost to two words but produces all 256 objects exact to
V624; rejected as ineffective. V631 tests 7 flag configurations on
39 weak primary families (273 successful links, no guest acceptance).
Expensive optimizations remove two words in narrow-register-truncation
but worsen four families; with force-mem three families regress.
No common tested policy is adopted. Next isolate the early Combine
simplification of narrow shifts and classify equal-sized objects.

Manifest PDP6-GCC-PHASE-H-BYTEPOINTER-PRODUCTION-20261209-V638.json
SHA256 a01d6463248fb627156850f2b58aae14a61abc71d0bee9887093f94f5e2c8bea.
