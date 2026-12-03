# GCC PDP-6 execution-price adapter v13: reconstructed byte pointers

GCC commit 42845cd2; testkit commit e8eed468. Follows v12.

The Type 166 cost adapter distinguishes selected metadata-dependent
QI operations from simple pointer-based transfers. For scalar
COMPONENT_REFs with a register address, the unsigned load and store
output paths reconstruct a local nine-bit pointer in AC0 using HRRZ
and TLO. The rounded in-word selector calculation is now shared by
the estimator and the three existing component output routines.
Unreachable array-offset code inside those scalar-only branches was
removed. Native signed QI extension normally uses LDB followed by
TRNE/ORCMI rather than that reconstruction path; the special PRE_INC
component load instead uses a known literal selector, with sign
extension when required. Ambiguous signed component cases retain
the existing fallback. No new instruction lowering is introduced.

The new generated header derives the direct core-data AC-pointer
components from the existing 266400-sample byte-domain model:

| Instruction | A | B |
| --- | ---: | ---: |
| LDB | 7828 | 8372 |
| DPB | 8403 | 8467 |

For width S and left-origin position L, the transfer cost is
75*(36-L-S)+max(A+75*(S-1),B). Pointer construction is priced
separately. Explicit supported unsigned indirect fields with a
plain core-held containing-word pointer are priced as HRRZ/TLO
plus the known-selector AC-pointer transfer. The ordinary v7
word-read overlap estimate covers the pointer-slot address.
The indexed literal path retains its conservative 705-tick
carry allowance. Direct nine-bit left extracts without ambiguous
metadata or encoded byte pointers are admitted. Promoted packed
parameter loads use the existing packed-parameter position and
signedness predicates to estimate the exact literal selector
sequence. These are conservative local-domain estimates, not a
complete model of arbitrary runtime byte pointers.

The private baseline and candidate pass all 812 AAP profiled
semantic cells. The previous 788-cell selection was extended by
four existing packed-record/parameter/array fixtures (24 cells).
The archive auditor verifies matching oracle, library and timing
model identities. Every paired assembly output is identical.

| Metric | Baseline v12 | Candidate v13 |
| --- | ---: | ---: |
| Semantic passes | 812 | 812 |
| Summed resident words | 886601 | 886601 |
| Object words | 413161 | 413161 |
| Logical ticks | 27962788175 | 27962788175 |
| Instruction intervals | 3995751 | 3995751 |

Debugger observations on the by-value packed parameter and QI
array fixtures record 426 and 736 natural literal-component cost
calls respectively. This includes the previously supported literal
field forms now using the shared helper; it is not evidence that
all new metadata paths are naturally reached. A separate direct
debugger evaluation of the reconstructed-pointer helper checks 316
load/store/width/position cases against the model formula. It does
not establish whole-pattern reachability or complete expansion
latency. One supplementary debugger compilation of the packed
record fixture lacked the testkit include paths; the registered
semantic run of that fixture passed. The generated header check
and script ownership audit pass (692 scripts, zero issues).
Dynamic coverage is 140 opcodes, zero unpriced intervals. No new
guest calibration samples, optimization gains or regressions.

Evidence: HOME/tmp/gcc-pdp6-byte-meta-v13.JL8lvefI.
Baseline cc1 SHA256:
e64da0ba9aa4b07206b056b590108e1883e5758157cc4c45f3941aa24920149b
Candidate cc1 SHA256:
9854ac85e6ac75ed7b10337c243166ab8bb060ba48d9878cbe7acb73ee8585d8

Both private builds share the preexisting native arithmetic
correctness changes, excluded from the pricing commit. Remaining
byte domains include history-dependent array address corrections,
arbitrary encoded selectors, more complex indirect addresses,
scalar spill forms, and natural consumption of reconstructed
pointer and store prices. Other open domains from v11/v12 include
wide negation and constant forms, generic BLT callers, exceptional
instruction cases and source/assembler/runtime reachability.
Clean-only validation and deployment remain open. Installed compiler
and emulators are unchanged. Continue PDP-6 before KA10.
