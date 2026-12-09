# DSH bounded RUN and argument counters (V70)

Completed private C-only experiment based on V69. V54 remains the
accepted production shell. User direction: reduce resident memory
without sacrificing hotpath speed.

## Implementation

Use signed comparisons for quantities already bounded by internal
invariants. RUN uses at most 192 words, its lengths are small and
validated, and the 24-entry expanded argument arena holds at most
24 * 12 payload words. Its capacity is rounded to a multiple of
16. Signed private counters for used words, capacity, argument
count and live indices avoid general unsigned comparisons. Public
lengths, kernel ABI, record format and limits remain unchanged.
The RUN helpers retain their existing unsigned interfaces; signed
comparisons apply only after the trusted bounded inputs have been
established by their callers. Environment name and value lengths
are extracted from seven-bit fields and checked before copying.

The PDP-6 signed comparison instruction suffices for these
nonnegative, bounded operands. The matched GCC otherwise generates
additional sign-bit transformations for general unsigned comparisons.
This is a justified type choice in C, not a compiler bug workaround.
The existing native record copy, path packing and libc join
primitives remain unchanged.

## Measurements

Matched GCC v260 and DAS; no compiler or assembler change.

| Variant | Executor TEXT |
|---|---:|
| V69 control | 5359 |
| Bounded RUN arithmetic | 5334 |
| Bounded RUN with plain-record size calculation | 5333 |
| Shared reservation helper | 5355 |
| Bounded argument counters | 5300 |
| Bounded RUN and argument counters (selected) | 5275 |

All DATA7/BSS15. The plain-record alternative saves only one
additional object word and is not selected, because its speed
relative to the existing native record count has not been measured.
The shared reservation helper loses most of the arithmetic savings.
Only the combined variant is linked and guest-tested.

| Linked measure | V69 | V70 |
|---|---:|---:|
| Minimal initial | 11564 | 11480 |
| Standard-111 initial | 13165 | 13081 |
| Parser window | 2004 | 2004 |

Minimal DXR image020023 BSS004265, standard image027031
BSS000360, origin and stack02020 octal. Fresh V54 controls
byte-identical to retained images. Both minimal manifests verify.
Net -84 words in both profiles, -545 vs accepted V54 initial12025.
Deficit1240 to10240. Rounded initial VM12288 unchanged.

## Qualification

The existing V66 native RUN fixture compares the actual V69 and
V70 builders, including 4225 environment length pairs in three
modes, corrupt metadata, seven complete RUN block cases at all
applicable capacities, exact contents and unchanged guards.
SIMH PASS. This is reuse of the fixture, not reuse of old results.

Separate host differential uses independently generated V69 and
V70 arena structures and operations. 1200 cases cover original
argc1..24, replacement count0..24, repeated spaces, forced heap
relocation, argument erase/insert at live positions, complete
alias replacement, status, masks, and cleanup. PASS. Initial host
link included an unrelated unused output function with unresolved
u_putc. The same section garbage collection used by the earlier
host fixture corrected the test link; no production defect.

| Completed candidate guest suite | Probes |
|---|---:|
| Minimal KCC kernel | 120/120 |
| Minimal GCC kernel | 120/120 |
| Standard-111 GCC kernel | 139/139 |
| Focused PATH/alias/glob | 16/16 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE | 25/25 |
| Total | 430/430 |

All six candidate disks CLEAN. Fresh V69 focused/wide controls
26/26, both CLEAN; nested control retained from V69 (25/25).
All three candidate and both fresh control observed sessions
pass exact v34 startup-only I/O: parent2869 words/29 READ,
worker2435/23. No overlay reload.

## Runtime

| Parent peak | V69 | V70 |
|---|---:|---:|
| Wide BRK | 13018 | 13018 |
| Wide SP | 11592 | 11592 |
| Nested BRK | 12840 | 12840 |
| Nested SP | 12100 | 12100 |
| Nested reserve | 188 | 188 |
| Focused BRK | 12857 | 12857 |
| Focused SP | 11756 | 11756 |
| VM in all three suites | 13312 | 13312 |

The prior V69 focused BRK increase over V66 remains unresolved.
Standard PS14336 words is a momentary measurement, not peak.

| Worker suite | V69 instructions | V70 instructions | Reduction |
|---|---:|---:|---:|
| Wide (2) | 106993 | 106218 | 0.72% |
| Focused (5) | 275352 | 273173 | 0.79% |
| Nested (3) | 139446 | 138780 | 0.48% |

All ten measured workers improve. Wide and focused controls fresh;
nested control from V69 using equivalent instrumentation. No
actual PDP-6 elapsed-time claim.

No production DSH, libc, kernel or compiler change. No install or
commit. Full pressure, native KCC shell, separate malformed worker,
actual-terminal FG and DTFS/TSFS tests not rerun. Existing READ
regular-file defect, root fail-stop and worker compatibility
gates remain. V70 private candidate; V54 remains accepted.

## Evidence

    HOME/tmp/dsh-run-bounds-v70.pF2R3J
    HOME/tmp/dsh-run-bounds-link-v70.OPSw7R
    HOME/tmp/dsh-run-bounds-standard-v70.c2l4ms
    HOME/tmp/dsh-argv-bounds-test-v70.ZjhGtp
    HOME/tmp/dsh-run-native-v66.cy1iCS (V70 differential)

Testkit tests/experiments/daimos-dsh-run-bounds-20261207-v70.py,
daimos-dsh-run-bounds-link-20261207-v70.sh,
daimos-dsh-run-bounds-standard-20261207-v70.sh,
daimos-dsh-argv-bounds-test-20261207-v70.c and .sh.

    minimal DXR 6618042012b13dcddb593e626154576e9739b86a36214b21d17ee5ec2e361f54
    DSHOVL02    e75451a5864d4e451b5f9efa66e970acf85be24c3aa9261ee073df29a1336a32
    standard    3282da652afa4cf41a79bf5d0c82c0af54ff7c7a9f963757d21132bdb175d55c

    edcore-dsh-live-v4-kcc-off.z5sO7W
    edcore-dsh-live-v4-gcc-off.X69Sr0
    edcore-dsh-live-v4-gcc-on.ALWVcc
    edcore-dsh-live-v4-gcc-off.nrogzs (wide)
    edcore-dsh-live-v4-gcc-off.x6zr5p (focused)
    edcore-dsh-live-v4-gcc-off.abOSKn (nested)
    edcore-dsh-live-v4-gcc-off.nKoNNa (V69 wide)
    edcore-dsh-live-v4-gcc-off.l6593v (V69 focused)
    edcore-dsh-live-v4-gcc-off.LO6clb (retained V69 nested)

Active work in DAIMOS TODO_USERSPACE.MD.
