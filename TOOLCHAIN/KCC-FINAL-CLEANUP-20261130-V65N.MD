# KCC v65n: final identity and branch cleanup

KCC e08e4cf; PDP10-testkit f8d58cc4; parent 60a85bb.

KPCODED v25 moves the explicit-flush identity and branch sweeps
from KGEN into the finalized window. The physical branch matcher
is shared with the early producer call, which still owns label
reference deletion. The final pass can also inspect overflow
output. Keep skip targets and semantic barriers intact. Remove
the CAM-to-SUB transformation: comparison is non-destructive,
whereas subtraction can overwrite a live AC. No liveness proof
existed for that transformation. KIR7 and BSS are unchanged.

The registered final-cleanup test uses the real producer and
consumer, with 11 cases, two optimization modes and four CPUs
(88 executions). It checks both the branch outcome and live ACs.
The parent reproduces wrong results in all 12 optimized live-AC
cases; the corresponding 12 unoptimized executions pass. This is
a backend-level reproduction, not a minimal C-source reproducer.
All 88 candidate checks pass. The 82 phase cases, 74 selected C
control-flow matrix cells (also green on the parent), 32 address
executions, 88 v65m TRNA executions, v65j/v65k/v65l focused tests,
format checks and historical DAIMOS conditional-TRNA check pass.
The 392 policy guard keys/statuses are unchanged (132 pass,
260 policy_fail). No original failure cohort reclassified.

Native static footprint (decimal 36-bit words):

| Phase | Image | BSS | Total | Delta v65m |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31820 | 3464 | 35284 | 0 |
| KPARSE | 58223 | 3301 | 61524 | +1 |
| KGEN | 60173 | 1398 | 61571 | -145 |
| KOPT | 25423 | 3785 | 29208 | +285 |

All native images link and pass DXR validation; seven existing
build warnings remain. Native images are not installed or executed;
peak RAM and speed remain unmeasured. Production ring remains 64.
KGEN is 4227 words over the 56K static target. Host installed via
local.tar.gz with prior binary backed up. Installed SHA256:
7c4669d0483c5bb7de66701808d28f0cbb22ae0bdf4b4ba5d115bf68a576ac50.
Archive SHA256:
6cfe10a5c66399affa969d91d0e4f292c7d807156111da6112f38ad27b58accc.

Evidence: HOME/tmp/kcc-final-cleanup-v65n.5wVDiwJm/ (cleanup-final.log,
baseline-final.log, phase.log, semantic-m/n, policy-v65n, ea.log,
conditional.log, previous PCODE tests, native-v65n, install-v65n).

Further work: measure a smaller producer ring without confusing
KOPT's independent window with allocator history. Establish explicit
live-out proofs before transferring register-dependent optimizations.
