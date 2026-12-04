# PDP-6 Task E: BLT crossover v59

Task E CLOSED after the focused qualification below. GCC f3e748a4,
common libc owner KCC 1c01dc1, testkit 90c93ec5 and 52ecb0be;
GCC task status 1966cc54. The previous
four-word rule was not a universal crossover. Runtime dispatch and
compile-time unrolled operations have different instruction budgets.
Current private combined prefix:
HOME/tmp/pdp6-task-e-v59.Z7WxUzwK/prefix-v59.
Production remains unchanged; no full compiler sweep.

## Selected thresholds (complete 36-bit words)

| Operation | Previous | Selected |
| --- | ---: | ---: |
| Runtime memcpy (aligned after peel) | 4 | 2 |
| Runtime memset (aligned after peel) | 4 | 4 |
| Runtime p10bcopy_v2 (6/9/18/36 bit) | 4 | 2 |
| Runtime p10bfill_v2 (6/9/18/36 bit) | 4 | 3 |
| GCC optimized aligned builtin copy, direct/direct | O2 3, Os 4 | 2 |
| GCC optimized aligned builtin copy, register/register | 4 | 2 |
| GCC optimized aligned builtin zero fill | O2 5, Os 4 | 5 |
| GCC optimized aligned builtin nonzero fill | 4 | 5 |
| KCC P_SMOVE short aggregate copy | 3 | 3 |
| GCC fixed-slot callee-save transfer | 4 | 4 |

Runtime thresholds are shared source changes and affect both integer
ABIs. No extra resident library words. Existing ordinary local,
canonical pointer and nonwrapping range requirements remain. The
runtime fill seed counts as one word; BLT propagates only the rest.
The ordinary runtime memset four-word choice is confirmed. No new
pointer representation or overlap behavior; memmove's forward path
inherits memcpy selection. The new GCC selector is restricted to
optimized Type 166 profiles (including size optimization), ordinary
symbolic direct pairs or plain nonzero register pairs. The earlier
v12 policy remains for unoptimized builds and additional address
forms. The generic aggregate zero-clear expander uses the same
policy including size optimization. No global change to generic
block-copy, overlap-safe structure return, extended addressing, or
mixed fast-AC/core transfers. KCC compiler implementation unchanged.
Other CPU runtime speed optima have not been claimed.

## Measured runtime variants

Testkit benchmark-pdp6-blt-v59.py uses the v58 checked link and AAP
execution harness. Force thresholds 1,2,3,4,5,8,64 in real assembly
sources (fill minimum two; threshold 64 forces scalar word loops
throughout tested range). Compare complete linked images and all
physical source/destination words and guards, return pointers, HALT,
and reconciled interval accounting. For every applicable width,
1..32 complete words with zero/max tail; C memory routines also use
same nonzero starting offset, exercising peel. Total 704 scenarios,
4928 executions, all pass. Repeated after the threshold changes;
result table is byte-identical. Additional 1408 executions compare
actual full old/new archive members, all 704 scenarios on each.

| Routine | Cases | Old ticks | New ticks | Member words (unchanged) |
| --- | ---: | ---: | ---: | ---: |
| memcpy | 128 | 58343760 | 58166084 | 46 |
| memset | 128 | 53693380 | 53693380 | 40 |
| p10bcopy_v2 | 224 | 95493555 | 94244410 | 179 shared |
| p10bfill_v2 | 224 | 95562360 | 95176922 | 179 shared |

The fixed workload improves by 1,812,259 ticks overall. This is a
small threshold improvement on top of Task D, with no RAM increase.
Small timing differences of a few tens of ticks occur even where
both threshold variants take the same path; the worst candidate
regression in the runtime selection is 60 ticks. The threshold is
chosen from the whole scenario mix, not from a single interval.

## Static sequence measurements

192 scenarios: copy, zero fill, nonzero fill; direct and register
indexed; 1..32 words. 383 executions: scalar, BLT (no empty fill
propagation), and three short KCC PUSH-sequence comparisons. The
same return and physical-word oracle is used. Size includes literal
words and the identical POPJ. These standalone sequences mirror
actual optimized GCC emission, not a claim about all RTL contexts.

| Boundary case | BLT minus scalar words | BLT minus scalar ticks |
| --- | ---: | ---: |
| Direct two-word copy | -1 | -4745 |
| Indexed two-word copy | -1 | -4614 |
| Direct three-word copy | -3 | -14105 |
| Indexed three-word copy | -3 | -13974 |
| Direct four-word zero fill | 0 | +11907 |
| Indexed four-word zero fill | 0 | +12038 |
| Direct four-word nonzero fill | 0 | +14100 |
| Indexed four-word nonzero fill | 0 | +14231 |

One-word copy retains scalar. Five or more static fill words save
resident words with BLT; retain that choice even when scalar stores
are faster. Batch timing reflects memory-system interaction, so do
not substitute isolated component sums for these complete sequences.
KCC two-word PUSH and BLT alternatives both occupy four words with
return, and PUSH is 30 ticks faster in the indexed fixture. KCC's
existing three-word BLT choice saves one word and 4715 ticks versus
PUSH. No KCC compiler change. The existing callee-save v18 regression
reproduces all 2688 alternatives and 16128 instruction samples;
four-register size crossover remains appropriate. Existing KCC
four-AC combined auto-frame save policy is unchanged.

## Focused compiler and library qualification

- New semantic fixture gcc-pdp6-blt-crossover-v59.c: 48 direct/indexed
  builtin cases per execution, 1..8 words, source and guards checked.
  Existing direct/price/general and BLT memory-effect fixtures included.
  40 baseline AAP, 40 candidate AAP, 40 candidate SIMH cells all PASS.
  40 candidate AAP/SIMH assemblies and DXR images compare exactly.
  No further full sweep. The focused AAP comparison saves 22 resident
  words (34872 -> 34850), 22 intervals (193321 -> 193299) and 260873
  ticks (1415126994 -> 1414866121). Six cells faster, none slower;
  five cells smaller, 35 equal; six changed assemblies.
- test-gcc-pdp6-blt-selection-v59.py: 384 actual function-selection
  assertions across native/base, O2/Os, native71/raw72. Eight exact
  baseline/candidate assembly comparisons for O0 and KA10 controls.
- Existing BLT/XBLT RTL memory-clobber test 4/4 PASS (PDP-6/KL10).
- Existing raw-byte copy/fill tests 4/4 PASS (AAP/SIMH).
- Repeated v58 compiled C memory test 12/12 PASS (GCC native/raw and
  KCC opt/noopt on AAP/SIMH); actual archive and integer ABI checked.
- Five multilib probes and common/split installation PASS. Native/raw
  common member objects remain identical. Only memcpy and p10bytes
  member objects changed; p10bytes exports all three raw byte ops.
  Archive member extents and exports unchanged. libgcc unchanged.
- Final comment-only source rebuild produces identical tested cc1.
  Script ownership 731, zero issues.

Permanent aggregate manifest: pdp10-testkit/manifests/
PDP6-BLT-CROSSOVER-20261204-V59.tsv (473 rows). Reproduce with
benchmark-pdp6-blt-v59.py, --static-only, or --candidate-archive and
--baseline-archive for actual archive comparison. Rebuild the private
prefix before using the selection fixture. Evidence and full tables:
HOME/tmp/pdp6-task-e-v59.Z7WxUzwK (logs, compiler and staged archives),
HOME/tmp/pdp6-blt-benchmark-v59.hdvnounr/results-v59.tsv
(forced thresholds), HOME/tmp/pdp6-blt-benchmark-v59._1ah86a4/static-v59.tsv
(static), HOME/tmp/pdp6-blt-benchmark-v59.6ii1s1s7/results-v59.tsv
(actual archive pair), HOME/tmp/pdp6-blt-benchmark-v59.e9fqidrr/results-v59.tsv
(replay), HOME/tmp/gcc-pdp6-blt-selection-v59.hlcaqc_c,
HOME/tmp/pdp6-libc-memory-v58._ovar41x.

Native archive SHA256:
26f580699b5daefbe50860a5ab82fdf9873f2a1e02d901ecec5aff51b504e0fa
Raw72 archive SHA256:
c17495e244ca670a7dd651c7b3a6cec4e2ee9629ea7787466f994357e49f8d5a
Candidate cc1 SHA256:
d1e8be58907bd6f03aa8a4e8cec6fac0b98e549232e95676936a174188aa6736
Runtime threshold table SHA256:
ad9ba51d3a02910e3aae45cae0f81d3e0868bc5c9f925b6e1cf8d7a8a2f5e1e8
Static table SHA256:
80c6738371e80fa09d346cb438a89a3c76ebdacc677d9fa8703c0f671b6b7486
Actual archive comparison table SHA256:
4ea3d3f6009da495a5aee0857c488c3ab71f91ff814b62cb2ac95723a48ac1dd

V11 source ledger binds 77 reviewed identities and passes the bounded
historical audit: 1324/1324 ordinary timing forms, 32 special formulas,
928 exact retained image reconstructions and 4493020 priced intervals.
No fresh 928-cell sweep and no universal source coverage claim.
V11 review SHA256:
cd5c024e853ca62b7dbbaed24809e2db5fc0eacfcef8fca61a0adb5026d78ee1
Audit SHA256:
0b0ffc4a69654ac08d4ee964231be7499d0b757281e801cd63edd7b8de19da65

Next Task F: native PDP-6 floating representation and instruction
implementation; subdivide before coding. Task G remains open for
source-complete supported instruction/operand classification.
