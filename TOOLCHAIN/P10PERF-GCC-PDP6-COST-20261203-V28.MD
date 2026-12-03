# GCC PDP-6 execution-price adapter v28: integer conversion

GCC correctness 810c98cd, pricing bc12e190; testkit f8403d81.
Closes the extension-proof and conversion-price work deferred in v27.

## Correctness

The final-output zero_extended_p and sign_extended_p routines could
overstate leading-bit bounds. The AND mask count was off by one; the
IOR proof counted more sign copies than the forced leading ones.
Mask runs were subtracted from the remaining requirement as though
successive masks added their lengths. A narrow SUBREG did not prove
physical upper bits, and the old QI MEM bound assumed only six bits.
The UNSPEC_ADDRESS boolean result also did not respect the requested
width. These defects could remove necessary conversion instructions.

The replacement follows actual local register definitions, not
REG_EQUAL notes, with bounded recursion. It stops at control flow,
assembly, calls, unknown/partial register writes and the implicit
scratch AC0. It distinguishes forced leading zeros, copies of the
sign bit, mask-preserved runs and actual right shifts. A mask never
adds its leading run to the operand's run. Narrow register MOVE
copies the physical accumulator; an ordinary unsigned QI load
accounts for nine possible data bits. Unproven SUBREG and address
forms remain unknown. The sign_extendsi TRNE/ORCMI alternative is
restricted to retained widths of at most 18 bits, which fit the
immediate fields. These are conservative local proofs, not a
general dataflow or all-output-template verification.

The expanded test also exposed a separate exact32 cast defect:
expand_expr returned the operand unchanged when both source and
destination had SImode, even though their integer precisions
differed. Same-mode runtime integral conversions now normalize
the source when widening and the result when its declared precision
is narrower than the 36-bit container. This preserves narrowing
and signedness changes across a later wider cast. Initializer and
pointer conversion policies are unchanged.

## Pricing

The speed hook now recognizes exact-width UNSPEC_ZERO_EXTEND,
UNSPEC_SIGN_EXTEND and UNSPEC_TRUNCATE on ordinary word registers,
and the ordinary QI/HI register extension/truncation forms. It uses
the existing validated ordinary word and shift constants. The full
sequence is priced before allocation, not an assumed successful
late proof or an arbitrary register history. For exact signed
extension the bound is two shifts, 2*(4650+75*n), where n is the
number of extended bits. ANDI is 4451 ticks, TLZ 5150, ordinary
HRRZ/HRRE/HRR 4831, and indexed HRRZI is 5096 (4451+645).
Register truncation is routed through RTX_COSTS; existing byte-memory
prices and unknown-form fallbacks remain. No new timing calibration
or runtime change. Size-mode and other CPU pricing policies remain.

## Validation

gcc-pdp6-extension-v28.c tests exact signed and unsigned 6, 7, 8,
9, 16, 18 and 32-bit conversions, including boundary values,
one-extra-bit masks, full retained masks and upper-one masks.
Nine inputs, six forms per width: 378 independent host-integer
reference comparisons per run. All eight original AAP configurations
fail, O0 at check 5 and the other optimization levels at check 33.
The extension-proof-only repair reaches check 329 (exact32), which
fails in all eight. Adding the same-mode conversion correction
recovers all eight configurations. Both corrected-only and pricing
builds pass all 920 selected native/base PDP-6 AAP semantic cells.
The final candidate also passes six SIMH runs, PDP-6, KA10 and KI10
at O2/Os. No exhaustive proof of every exact-type expression or
natural consumption of every cost alternative is claimed.

The correctness-only comparison across the previous 912 successful
cells has 122 changed assembly/metric cells. Resident/object words
improve in 42 cells and grow in 72; ticks improve in 46 and increase
in 76. The net costs are accepted for correctness; conservative
proofs may retain some instructions that a stronger proof could
eliminate. Optional recovery is not a completion requirement.

| Metric (912 paired cells) | Previous | Corrected |
| --- | ---: | ---: |
| Resident words | 1016243 | 1016459 |
| Object words | 493571 | 493787 |
| Logical ticks | 32029633364 | 32033921565 |
| Instruction intervals | 4479486 | 4480514 |

The pricing-only comparison has identical assembly and all four
metrics in all 920 cells, with the same oracle, archive, schema and
timing model. No performance gain or new pricing regression.

| Metric (920 paired cells) | Corrected only | Priced |
| --- | ---: | ---: |
| Resident words | 1047869 | 1047869 |
| Object words | 520997 | 520997 |
| Logical ticks | 32295759261 | 32295759261 |
| Instruction intervals | 4516882 | 4516882 |

Coverage: 149 observed opcodes, zero unpriced intervals. Script
ownership: 705 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-extension-v28.3pyTDU2P.
Corrected-only cc1 SHA256:
95dc2ff98cccf66be66a9f68b0aeed06bdf122c8b35718ca8714de51d55db012
Pricing-enabled cc1 SHA256:
6919734005d7bfb06545cad4e348d56e88b1f25b3ef4e8d7c7064e836ef27738
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

## Completion gate

The outstanding native subtraction/division changes remain unchanged
in the private builds, outside these commits. Next consolidate all
remaining price/consumer gaps and source/assembler/runtime reachability,
instead of continuing optional individual optimizations. The remaining
72-bit arithmetic/runtime and clean-source validation are still open.
No installed tools or DAIMOS source changed; no push. Deployment
remains NOT READY.
