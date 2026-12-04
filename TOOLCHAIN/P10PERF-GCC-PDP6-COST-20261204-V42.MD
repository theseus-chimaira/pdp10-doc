# GCC PDP-6 execution-price adapter v42: software D format and raw shifts

GCC c7f5263b; testkit 3363ef3a, runner correction f6dc5d57.
Continues v41. Existing private tagged native and raw runtime archives
are unchanged; no production installation.

## Software D-format call estimates

The new test-gcc-pdp6-df-cost-v42.py uses the v21 exact rational D-format
oracle and the v30 direct-call ABI harness. Each sample calls one real
archive entry with canonical normalized operands or zero and an in-range
expected result. Both physical words, callee-saved ACs and SP are checked.
Independent archive extraction, relocation replay and entry verification
check each linked image. A separate matched control replaces the helper
with two literal MOVEs of the expected result and POPJ. Subtract the
control program's total logical ticks and add the nominal component
prices of two core MOVEs (8471 each), direct POPJ (10240) and PUSHJ (6670).
This cancels the common harness approximately; these are sampled call
estimates, not exact isolated instruction intervals or certified bounds.
All complete opcode histogram counts and costs reconcile with the total.

| Operation | Samples per ABI | Minimum ticks | Maximum ticks |
| --- | ---: | ---: | ---: |
| ADD | 56 | 2441677 | 12619002 |
| SUB | 56 | 2440143 | 12617534 |
| MUL | 56 | 270307 | 3726543 |
| DIV | 55 | 240710 | 9109156 |
| NEG | 34 | 1006855 | 2990496 |

514/514 exact call/control pairs pass, 1028 guest executions per sampling
run. The two ABI sample sets, including control and call totals, match
exactly. Division by zero and noncanonical operands are outside this
oracle. The test samples alignment deltas through 100, cancellation,
zero, signs, limb boundaries, normalization and seeded random values.
The generated pdp6-prices-v42.h takes each sample maximum; the final
repeat with --check passed. These prices depend on the current runtime
implementation and must be regenerated when the routines change.

The speed hook accepts DF NEG/PLUS/MINUS/MULT/DIV with register or guarded
ordinary memory inputs, and a DF constant second operand, and adds a
conservative argument/result copy allowance. Hardware DF and G format,
other CPU profiles and size mode remain excluded. It deliberately does
not assign universal costs for comparison, conversion or exceptional DF
paths. Natural O2 requests were observed for DF PLUS (120 positive calls
per ABI at 12645108 ticks) and DIV (24 at 9135262 per ABI; 36 unsupported
requests per ABI fall back). Natural consumption of every other DF form
is not established by this probe.

## Raw integer arithmetic right shifts and bias

Raw DI ASHIFTRT 0..35 uses LSHC, a sign test and fill; counts 36 and 71
have separate word operations. Counts 37..70 use ASHC with magnitude
n-1. Variable counts use sign-mask generation and four XORs around LSHC,
with the existing ordinary count-address classifier. The v41 raw
UNSPEC_DIVDI_BIAS now has a nominal register/immediate estimate for
its corrected inline carry continuation. Native shift prices are not
changed. Natural O2 raw shift instrumentation observed 20 accepted
CONST_INT requests (20328 ticks) and six REG requests (70268 ticks).
The bias hook's positive natural use is not separately established.

## Regression and runner correction

Both fresh v41 and v42 private builds pass the 928-cell v34 native/base
AAP matrix, with matching library hashes, timing model and assembly.
All linked DXR images match byte-for-byte. The resident and object totals
aggregate separate programs, not a simultaneous RAM requirement.

| Metric | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 1068707 | 1068707 |
| Object words | 537635 | 537635 |
| Ticks | 32660098081 | 32660098081 |
| Intervals | 4570348 | 4570348 |

150 observed opcodes, zero unpriced intervals. The 24 compiled DF cells
(native/base AAP, native SIMH, both ABIs, O0/O1/O2/Os) pass 257 exact
results per cell on each build; all five actual archive helpers are
verified by independent link replay. The 20 raw-shift cells per build
pass 2870 checks each. The 20 final raw constant-arithmetic cells pass
980 checks each and match v41. All 992 paired DXR images are identical.
No code-size or execution-time improvement from pricing is claimed.

The native sweep exposed a runner bug: run-tests.py passed execution_name
(the shortened, hashed form for long source names) to p10run but looked
for safe_name + .report.txt. For 612 of 928 cells per matrix the recorded
report therefore referred to cell.log. All actual p10run reports existed.
The independent v42 comparison derives the exact execution name, checks
uniqueness, successful HALT, matching archives and full profile totals;
original checkpoints are preserved. The runner now uses one run_name
for invocation, report, timeout classification and profile output.
The host accounting suite covers short and long names, success and SIMH
wall-timeout cases. A fresh eight-cell AAP long-name fixture passes and
records the actual reports. Test ownership: 718 scripts, zero issues.

## Evidence and gate

HOME/tmp/gcc-pdp6-df-cost-v42.x7ZNsknB (build, private prefix, native
matrix and comparison logs, GDB traces, paired test logs and report-path
validation). Final sampled records:
HOME/tmp/gcc-pdp6-df-cost-v42.vhjkwnyq/df-price-samples-v42.json
SHA256 04ca75ceaa200ba6f7c60eabb388ab2695ba5b924172d16796d8a15da7de2d77.
Model 33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.
Candidate cc1 SHA256:
ec9a933713db2a7216028988d188f108cb8bab9697797652872c0e07428feebd.
Native libgcc SHA256:
19530da99b094812ae06e192b66f52219eecbc296b9055a11e8795e2cc754e3b.
Raw libgcc SHA256:
22c483271e67d64a05227412088595fb11981dc31f93c01df06a3f89e5e8409d.

Further optional runtime optimization: examine whether direct canonical
D-format negation can avoid pulling in the large add/sub member; compare
full representation and rounding contracts before accepting. Exponent
alignment/normalization is another expensive path. Remaining composite
comparison and exceptional RTL classification, native arithmetic commit,
reachability audit and comprehensive clean-source deployment gate remain
open. Pending native arithmetic edits are unchanged, no DAIMOS source
modification, physical hardware test, production installation or push.
Deployment NOT READY.
