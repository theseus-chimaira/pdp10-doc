# PDP-6 AAP semantic wall-clock budget v47

Testkit a37ae3b7. AAP's finer-grained Type 166 simulation requires a
larger host-time allowance than SIMH. The runner now defaults to 600
seconds for p10run and 602 for the outer runner when using AAP.
Other backends retain 18/20 seconds and the historical KCC wrap-test
exception. Explicit P10_SWEEP_TIMEOUT and P10_SWEEP_CELL_TIMEOUT
values retain their existing precedence. Compilation and the default
100000000 guest instruction limit are unchanged. Each semantic cell
log records the effective limits; setup records the backend default.
The host accounting suite passes the new budget policy tests.

## Observed wall-time evidence

The initial v47 replay used 120/122 seconds on the 49 AAP timeout cells
from v46, with the qualified v46 private toolchain and three workers.
The following completed checkpoints were recorded:

| Test | Profile | Status | Elapsed seconds |
| --- | --- | --- | ---: |
| kcc-libc-memcmp-words-v2.c | gcc-base-o0 | pass | 29.28 |
| 20011008-3.c | gcc-pdp6-o1 | pass | 99.32 |
| 20011008-3.c | gcc-pdp6-o0 | timeout | 121.03 |
| 20011008-3.c | gcc-base-o0 | timeout | 121.02 |

The memcmp program executes 6591599 instructions. Its observed rate
suggests roughly 444 seconds for 100 million instructions, not a
universal upper bound. This motivates the ten-minute host watchdog
instead of the insufficient two-minute trial. The trial was stopped
before completing all 49 cells; passing checkpoints were retained.
No replay remains running. The 600-second policy has host-unit-test
coverage; a complete guest replay under that policy is still required.
No guest correctness assertions were relaxed.

Evidence: HOME/tmp/gcc-pdp6-optional-v46.OdFg85xK/aap-long-v47-aap-v1
and aap-long-v47.log, timeout-accounting-final-v47.log in its parent.
The existing checkpoint directory can resume using the original exact
cell selection remaining-v46.tsv and the same qualified-prefix-v46.
No production installation or push. Deployment gate remains open.

## Extended-budget replay evidence

The next replay resumed the two passing checkpoints with the final
600/602-second policy, four workers and the same guest step budget.
Nine additional cells passed before the replay was interrupted. In
particular all eight base/native optimization profiles of 20011008-3.c
now pass. Native O0 required 264.85 seconds and base O0 270.37 seconds;
both executed 51794750 instructions. Two native 961017-2.c cells pass
(O0: 157.05 seconds, 29360144 instructions; O1: 87.71 seconds,
16777229 instructions). No new timeout or wrong-result checkpoint was
recorded during the resumed run. All eleven recovered AAP images and
assembly files are byte-identical to their passing SIMH counterparts.
The original 8810-cell matrix therefore has 8772 verified AAP passes
and 38 unresolved cells. This is a union of retained and replayed
passing checkpoints, not a fresh complete sweep. The extended-budget
policy is confirmed by actual guest execution, but its full-matrix
coverage remains incomplete. No replay remains running.

Additional evidence: aap-final-v47.log and recovered-aap-v47.tsv in
HOME/tmp/gcc-pdp6-optional-v46.OdFg85xK. The separate final bounded
reachability audit is recorded in
P10PERF-GCC-PDP6-REACHABILITY-20261204-V47.MD.
