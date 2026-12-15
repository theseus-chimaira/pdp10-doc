# PDP-6 IDIV minimum dividend

SIMH dcb9323; testkit 6fa52450 and bdf8e41d. Continues the original
Type 166 signed division analysis in
TOOLCHAIN/GCC-PDP6-SIGNED-DIVISION-20261202-V1.MD and v48 integration.

## Behavior and scope

DEC F-67 (166), Vol. 2, figures 4-12 and 6-25, gives the original
DST0--DST10B dividend setup. Negation of the minimum signed 36-bit
integer (400000000000 octal) leaves the sign-only pattern unchanged.
The subsequent transfer and left shift of MQ discard the magnitude
bit. The existing AAP pulse model consequently produces zero quotient
and remainder with nonzero divisors, except for its explicit MIN/-1
special case introduced by AAP commit 97a15ac. This latter case routes
to the divide-overflow pulse, retaining destinations. Its physical
hardware overflow behavior remains unverified. No AAP change is made.

Previously SIMH PDP-6 produced mathematical quotients for most of
these minimum-dividend cases; MIN divided by +/-1 took an early
exit bypassing the normal destination stores. The corrected PDP6-only
path preserves divide-by-zero overflow, matches the existing AAP
MIN/-1 overflow policy, and otherwise sets the lost magnitude to
zero before the common quotient/remainder calculation and ordinary
IDIV, IDIVI, IDIVM or IDIVB destination-store logic. Non-PDP6 code
and full-pair DIV remain unchanged. No GCC lowering or ABI change.

## Verification

The permanent tools/test-pdp6-idiv-v49.py fixture independently
constructs expected signed quotients/remainders, the documented
minimum-dividend behavior, original destination sentinels, and
arithmetic overflow flag. It covers zero, +/-1, +/-2, other positive
and negative divisors, both signed extrema, adjacent minimum, and
ordinary signed controls. Immediate divisors are restricted to their
18-bit unsigned representation. It verifies all four destination
forms, including memory preservation on overflow and IDIVM's unchanged
accumulators. Each backend must HALT and pass every result assertion.
Corresponding passing AAP and SIMH DXR images compare exactly.

| Check | Result |
| --- | ---: |
| Installed AAP reference | 75/75 operand/store-mode cases |
| Old SIMH | all four form configurations fail |
| Corrected SIMH | 75/75 operand/store-mode cases |
| KA10 v44/v49 controls | 75/75 unchanged, exact images and examined words |
| Existing widened DIV, PDP-6/KA10 carry probes | 6/6 backend runs |
| Production SIMH post-install | 75/75 operand/store-mode cases |

Both freshly built PDP-6 and KA10 SIMH pass RegisterSanityCheck.
Only PDP-6 SIMH was published, with a verified previous binary backup;
AAP, GCC, KCC and installed KA10 are unchanged. The SIMH binaries
were built before the source commit, from the exact committed patch.
The reported version therefore identifies the prior commit plus
uncommitted changes. No full compiler sweep or push.

The V6 source review refreshes the single changed SIMH source hash
and closes stale original AAP matrix/installation review notes. Its
retained AAP evidence passes the offline audit: 66 source hashes,
32 exceptional RTL declarations, 1324/1324 ordinary forms, 32 special
formula cases, 928/928 exact image replays, 4493020 intervals across
150 numeric opcodes, zero unpriced. The conservative exhaustive gate
remains NOT READY; no new general reachability or hardware claim.
Script ownership 724, zero issues.

## Evidence

HOME/tmp/pdp6-idiv-v49.y3ZbB669 contains build-v49.log, baseline-v49.log,
candidate-v49.log, controls-v49.log, ka10-idiv-control-v49.log,
production-v49.log, production-install-v49.ok, production-pdp6-before-v49,
audit-final-v49.log and audit-final-v49.json.
Baseline fixture HOME/tmp/pdp6-idiv-test-v49.yd8imugv.
Candidate fixture HOME/tmp/pdp6-idiv-test-v49.qjh5rpd2.
Installed fixture HOME/tmp/pdp6-idiv-test-v49.v9g_ywe6.
Existing control evidence HOME/tmp/p10run-backend-regression-v1.jn6fsvev.

Installed PDP-6 SHA256:
17c73389d9d30ae64baa996fc8c86810f99e7b1cbe72710030e6d5a26a2ac5a3
Prior PDP-6 SHA256:
b3c362a60535f9399212336e7a93b4d2577f0af6acfbc7adc83e0810ce84a480
V6 review SHA256:
332715af2d00cdf4da90b225ece7170bd66e0958817238c6484e79d50d617489
Audit SHA256:
ff9de84011fbeda00777263326a2370a4620ee64c22ecb56adf0612c22978fa9

The physical MIN/-1 overflow policy, historical DAS/KCC branch corpus
mismatch and exhaustive dynamic instruction reachability remain open.
The tested raw IDIV SIMH/AAP discrepancy is closed.
