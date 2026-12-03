# GCC PDP-6 execution-price adapter v25: halfword shifts

GCC 48340391; testkit 45b46b73. Continues v24.

## Scope and implementation

Although C promotes short operands to word precision, the generic
signed field extraction path can generate HImode ASHIFT and ASHIFTRT
RTL. The private narrow shift templates operate on the right half of
a 36-bit accumulator. ASH_left_hi and LSH_right_hi emit HRRZ followed
by LSH; ASH_right_hi emits HRRE followed by ASH. The preparation does
not require the destination to be tied to the source accumulator.

The new pdp10_pdp6_half_shift_ticks_v25 helper estimates only the
three supported HImode shift expressions, using the existing 4831-tick
halfword load bound and the v24 raw word shift model. Defined constant
counts have absolute magnitude at most 17, including the already
negated machine encoding for right shifts. A variable register count
uses the measured full effective-count bound plus indexing; a generic
right shift includes the possible count-negation instruction. Memory
counts and other count constructions retain the old policy. Unrelated
HImode expressions, size-mode and other CPU profiles are unchanged.
No instruction template or runtime change is required.

An initial RTL dump of the new narrow-shift probe confirms HImode
shifts in the extraction path. Natural debugger instrumentation at O2
records six accepted ASHIFT prices of 9706 ticks (three positions)
and six accepted ASHIFTRT prices of 9781 ticks (four positions).
Other observed HImode expressions (MEM, MULT, UDIV) are rejected by
the new helper. This run does not demonstrate natural consumption of
the variable-count or logical-right halfword estimates.

## Validation

The new gcc-pdp6-narrow-shift-v25.c fixture compares target operations
against host-integer reference values. Nine patterns, including the
signed halfword extrema, alternating bits, zero and one, are combined
with each count 0 through 17. Seven checks per combination cover
unsigned left and right shifts, signed right shift, signed and unsigned
13-bit fields, signed 11-bit fields and a narrow signed shift sequence.
The 162 rows give 1134 reference checks per execution. C promotion is
part of the exercised path; the test does not claim exhaustive
execution of every private HImode RTL alternative.

All eight focused baseline and candidate configurations pass (native
PDP-6 and portable base at O0/O1/O2/Os). The final candidate also
passes six focused SIMH executions on PDP-6, KA10 and KI10 at O2/Os.
No compiler correctness defect was reproduced in these tests.

The full comparison reuses the 888 archived v24 baseline cells and
the eight new baseline cells. All 896 candidate semantic cells pass.
All paired assembly, oracle, runtime archive, model, schema and four
measured metrics are identical. No new performance gain or regression.

| Metric | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 982152 | 982152 |
| Object words | 467880 | 467880 |
| Logical ticks | 31027136480 | 31027136480 |
| Instruction intervals | 4352600 | 4352600 |

Coverage: 148 observed opcodes, zero unpriced intervals. Script
ownership: 704 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-narrow-v25.8ii2j9Wi.
Baseline cc1 SHA256:
0089b424905382e859554f109465bbc2424809502748cac030a2632131051fc6
Candidate cc1 SHA256:
3690e00991051f92a718674125cd65acf6306a18f3965f00d5bf6978c772a65b
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

## Remaining work

The outstanding native subtraction/division worktree changes are
unchanged and were present in both private compiler builds. The
v23 sign restoration remains necessary without a proven nonzero
count. Remaining exceptional RTL, the other 72-bit ABI operations,
source/assembler/runtime reachability and clean-source validation
are still open. Installed tools and DAIMOS source remain unchanged.
Deployment remains NOT READY.
