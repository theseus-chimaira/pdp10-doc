# GCC PDP-6 execution-price adapter v16: history-dependent byte deposits

GCC commit eb60d8bf. Follows v15.

The final QI store output can use a reconstructed literal POINT
selector if the hard-register history identifies a byte pointer
with folded word adjustments. Otherwise it uses the register
pointer, with MOVE and IBP corrections when metadata requires
them. The final decision depends on information not available to
the early RTL cost hook.

The v16 adapter shares the history-dependent bit-position
calculation with final output and prices the larger of the two
possible sequences for register-addressed metadata-bearing QI
stores. The earlier scalar-component reconstruction and PRE_INC
paths retain priority. Array COMPONENT_REFs bypass the history
path as before. An unreachable array-component branch inside the
history path is removed. No lowering or register-history policy
is otherwise changed. The estimate retains the existing finite
local byte/address-domain assumptions; it is not an upper bound
for arbitrary indirect pointer chains or invalid P/S fields.

## Validation

Both private compilers pass all 848 profiled AAP semantic cells
from the v15 selection. The paired archive audit confirms matching
oracle, library and timing-model identities and identical assembly.

| Metric | Baseline v15 | Candidate v16 |
| --- | ---: | ---: |
| Semantic passes | 848 | 848 |
| Resident words | 917777 | 917777 |
| Object words | 424141 | 424141 |
| Logical ticks | 28128852811 | 28128852811 |
| Instruction intervals | 4016178 | 4016178 |

Dynamic timing coverage: 142 opcodes, zero unpriced intervals.
No additional direct calibration samples, optimization gains or
regressions were demonstrated.

A controlled debugger probe on v15 copied a genuine QI MEM from
the packed-argument-copy fixture and varied its MEM_OFFSET over
-1, 0, 1, 2, 3, 4, 6 and 9. The shared load, fallback store and
PRE_INC selector helpers returned the expected correction counts,
including positive counts 1 through 5. The register-addressed
cost results were consistent with the v15 MOVE/IBP/byte envelopes.
This verifies the selector calculations on controlled RTL, not
natural optimizer consumption of the positive corrections. A
follow-up v16 debugger test was blocked before its results could
be inspected; direct validation of the new history-alternative
estimator remains incomplete. No new testkit fixture is committed
for this iteration. The existing testkit regression selection was
used unchanged.

Evidence: HOME/tmp/gcc-pdp6-byte-history-v16.jUhU5yUA.
Baseline cc1 SHA256:
4a000128fd4142f6f25a3383b71a4920fe2fd2341d6925b75a68d3c817a66e12
Candidate cc1 SHA256:
d54957799f3bb3c8dc529a6e6030706247e10d74ded3f6072eeb360d800cce19

Both builds contain the existing pending native arithmetic fixes,
excluded from the v16 commit. The installed compiler is unchanged.
Remaining work: targeted positive correction and history-alternative
tests, general BLT callers, exceptional instruction forms, natural
optimizer consumption, complete compiler/assembler/runtime
reachability, clean-only validation and deployment. The strict
deployment gate remains open. Continue PDP-6 before KA10.
