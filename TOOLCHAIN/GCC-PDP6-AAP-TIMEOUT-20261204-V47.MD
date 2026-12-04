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
