# PDP-6 GCC Phase H: halfword dispatch and logical store V688

2026-12-09. Continue the V666 KCC assembly review with addressed-stack-parm.
Its copy_v60l carries a large S=1 fallback despite ordinary native
halfword pointers. Do not infer native provenance from register scans.
V678 tests the selector of register-held pointers before scratch/pointer
saves, avoiding all saves and restores on the native branch. Type 166,
optimized modes only. V679 adds an Os-only compact logical 16-bit store:
shift value to the high 16 bits, install a sentinel just below them,
rotate one bit into DPB source position, clear emitted bit, stop at
sentinel alone in sign bit. Preserve source, scratch restore, 16 DPBs,
15 IBPs and stack depth. Ten inline words replace 62 in the logical
store body, plus shared sign-bit literal. O2 retains the unrolled path.
Keep length queries consistent with the new emitter. No claim that the
logical loop is faster than unrolled code; RAM-first size trade-off.

| Fixture | Level | V677 words | V679 words | Saved |
| --- | --- | ---: | ---: | ---: |
| addressed-stack-parm-v60m | O1 | 702 | 699 | 3 |
| addressed-stack-parm-v60m | O2 | 701 | 698 | 3 |
| addressed-stack-parm-v60m | Os | 701 | 647 | 54 |
| frame-slots-v176a | O1 | 1406 | 1400 | 6 |
| frame-slots-v176a | O2 | 1388 | 1382 | 6 |
| frame-slots-v176a | Os | 1314 | 1205 | 109 |
| scalar-domain-v172 | O1 | 2303 | 2297 | 6 |
| scalar-domain-v172 | O2 | 2246 | 2240 | 6 |
| scalar-domain-v172 | Os | 2120 | 2011 | 109 |

PDP6 ABI71; identical word deltas on both base/native and 71/72.
V679 matrix: 988 exact, 24 reused exact qualified outcomes, 12 new
passes. 36 smaller and faster, 24 lower stack by two words; no size,
time or stack regressions relative to V677. O0 unchanged. Summed
resident delta -1208 words over repeated profiles, not one image.

| Criterion | Strict win | Equal | Deficit |
| --- | ---: | ---: | ---: |
| O1 vs O0 time | 256 | 0 | 0 |
| O2 vs other levels time | 92 | 12 | 152 |
| Os vs other levels resident words | 194 | 32 | 30 |

32 size ties and 50 small wins remain open, none approved trivial.
80/80 KCC candidate comparisons favor GCC O1, KCC smaller 16, lower
stack 19; equivalence review and eight near-miss cells remain open.

V680 720 length checks each at O2 and Os, zero deviations/rejections.
V681 each 46 actual printer sequence cells, 1424 positive checks and
12 negative runs on AAP/SIMH. Reuse V275 and add register overlaps and
logical start positions. First V680 invocation lacked module path,
fixed before qualification. No formal full-context proof claimed.
V682 extra G: 430 exact assembly, 12 exact object, 20 changed objects
(8 addressed-stack-parm lowering, 12 signed residual373). V683 all
20 exact reassembly, independent image/map replay and 40 guest passes.
V684 clean production, all runtime files and 11 generated machine
files exact. V685 all 1024 H objects exact; V686 462 extra G objects
exact to qualified candidate. V687 promotes only cc1 with V677 backup;
12 postinstall target objects exact and freestanding selector PASS.
Original driver, collect2 and tradcpp0 retained. KCC unchanged.
Source commit fba7a727c5f7b5862b124076014f90ad206a72c4, not pushed.

Next examine remaining KCC shorter sequences, especially direct halfword
accesses in indirect-record-index, and packed-record-byte-position.
Do not treat pointer representation differences as proof of alignment.
H remains open. No non-PDP6 CPU qualification in this round.

Manifest PDP6-GCC-PHASE-H-HI-DISPATCH-20261209-V688.json
SHA256 d64074318115259dd48d656644b5b3233749925768a0e4b1e334379b5dc9ea67.
