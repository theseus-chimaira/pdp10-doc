# GCC PDP-6 execution-price adapter v34: Boolean results and normalization

GCC 3caca23b; testkit c840d622. Continues v33.

## Ordinary Boolean result costs

The Type 166 speed hook now recognizes SI Boolean-result comparisons
of ordinary SI/SF register operands, zero, and supported memory
operands. The result must be SImode and the outer RTL code SET.
Only EQ, NE, LT, LE, GT and GE are accepted; unsigned composite,
wide and branch comparisons retain their existing policy. A branch
does not have the same cost as a Boolean-result materialization.
BRANCH_COST remains a generic dimensionless heuristic.

The new generator checks the existing ordinary word timing manifests
and derives the nominal component prices from the verified model:

| Component | Ticks |
| --- | ---: |
| CAM AC (full carry bound) | 6080 |
| CAM core (full carry bound) | 9720 |
| SKIP AC (nonzero result AC) | 5315 |
| SKIP core (nonzero result AC) | 9435 |
| TDZA AC | 5530 |
| MOVEI | 3971 |

CAM/SKIP followed by TDZA/MOVEI executes one of the latter two
instructions, not both. The price uses the more expensive TDZA
path; NE against zero uses SKIPE and the MOVEI allowance instead.
Memory forms reuse the existing guarded request-aware address
model. These are conservative ordinary sequence estimates, not
prediction of every final allocation, skip combination or branch.

## Explicit register-only operations

The new UNSPEC dispatcher prices POINTER_INTEGER (one MOVE allowance,
possibly eliminated), MULSI_LOW, TRNE_TLO and TLNE_TLZA_TLO (one test
and at most one modifying test instruction), and native-byte register
truncation (MOVE allowance plus ANDI). It checks the register modes,
operand count and immediate width where relevant. These operations
reuse the existing word timing constants. Native-byte memory forms
with unknown pointer provenance, composite address expressions
that could select ADDI or MOVEI, and other unsupported RTL retain
their existing policy. No instruction template is changed. Size
mode and other CPU profiles remain unchanged.

Natural O2 instrumentation of the new comparison fixture observes
112 accepted EQ price requests with nominal costs 10845 and 11610.
The targeted probes of comparison, multiply, wide multiply and
packed conversion fixtures did not observe a positive call to the
new explicit register-only UNSPEC handler. Its estimates are based
on the inspected templates and validated component prices; natural
consumption of each alternative is not established by this milestone.

## Validation

gcc-pdp6-compare-v34.c exercises signed 36-bit values at sign and
halfword boundaries, register comparisons, values loaded from
volatile memory, and SF comparisons against zero and other values.
Each of 201 host-generated expected result masks represents six
comparison results. All eight native/base O0/O1/O2/Os baseline
and candidate configurations pass. The fixture does not establish
that every comparison uses a direct memory operand in final RTL.

All 928 candidate cells pass. All 920 prior cells and eight new
baseline cells match their corresponding candidate assembly,
oracle, library, timing model, schema and measured metrics exactly.
No additional performance gain or regression is claimed. No new
compiler correctness defect was reproduced.

| Metric (928 paired cells) | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 1068707 | 1068707 |
| Object words | 537635 | 537635 |
| Logical ticks | 32660098081 | 32660098081 |
| Instruction intervals | 4570348 | 4570348 |

Coverage: 150 observed opcodes, zero unpriced intervals. Header
generator passes; script ownership 710 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-compare-v34.khZNfIQU.
Candidate cc1 SHA256:
7b0af7592b64ca9f8aff7f2529e3cf67c1bd5e035a7c1a9d232b267c8666e10f
Private libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c

## Remaining deployment work

The ordinary comparison cost integration is complete within the
specified domain. Other exceptional RTL retains fallback policy;
its classification and any necessary context-specific pricing must
be reviewed in the final consumer audit. Do not equate complete
observed instruction prices with complete optimizer hook coverage.
Remaining 72-bit arithmetic/runtime validation, native arithmetic
integration, clean builds and final reachability/regression checks
remain mandatory. The outstanding native arithmetic changes were
preserved. No production installation, push or DAIMOS source change.
Deployment remains NOT READY.
