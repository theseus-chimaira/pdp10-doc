# KCC v65m: finalized unconditional-skip elimination

KCC 60a85bb; PDP10-testkit bee2a7df; DAIMOS-testkit 6e1572f;
parent 51cb6f6 (v65l).

## Ownership and correctness contract

Remove foldtrna from ccjskp.c and the producer finalization call.
KGEN now emits the original finalized instructions without a late
successor mutation. KOPT and the integrated reference compiler run
late_trna_v65m before the existing finalized local matcher. This
requires no allocator state, label reference counts or register
reassignment. KPCODED v24 marks the ownership change; the record
layouts and KIR7 are unchanged. Matched native producer/consumer
versions are required. Noopt retains the original instructions.

An unconditional TRNA with a proven ordinary non-skip predecessor
and no incoming skip makes the following machine word unreachable.
Rather than exchange the following operations to form SKIPA/JRST,
remove both the TRNA and unreachable word. Labels and other semantic
barriers are outside the finalized window. Require the exact TRNA
opcode, one-register or bounded right-half constant form, and a
marked skipped successor of a known one-word JRST, POPJ, SKIPA,
AOSA or SOSA form. Do not remove simulated/multiword operations,
unknown operand modes or unknown incoming edges at window starts.
When removing a skipped skip, require its marked successor in the
same window and clear that skip flag. NOP holes do not count as
physical words. No matching across consumer capacity cutoffs.
This is deliberately more conservative than the old producer rule;
it is not a claim that every historically accepted case is safe.
Generation-time newskip/unskip and label rewrites remain in KGEN.

## Verification

Registered test-kcc-trna-v65m.py: 11 scenarios in -O/-n on PDP-6,
KA10, KI10, KS10 (88 guest executions). Positive JRST, POPJ and
SKIPA removal; conditional skip chains; unknown incoming edges;
capacity cutoffs; actual two-word PDP-6 DMOVE expansion whose
second word must execute; inconsistent skip flags. Assembly checks
require removal only for the three positive optimized cases and
retention elsewhere. The historical module_minit conditional-TRNA
codegen check passes. The old v63f test harness dispatches to the
new interface on v24+ and preserves the independent self-copy tests;
its selected 24 guest executions and self-copy checks pass.

82 integrated/split-phase cases, 32 address executions, v65j
15 valid/18 malformed streams, v65k 8 ring cases, v65l continuation
and malformed-stream tests, and KPCODE format tests pass. The 392
policy guard keys/statuses are identical to v65l (132 pass,
260 policy_fail). The old producer ring regression now asserts
untouched serialization for v24+, rather than a removed producer
optimization; historical versions retain their original oracle.
No original failure cells reclassified and no full historical sweep.

## Native static footprint and installation

Decimal 36-bit words, image+BSS:

| Phase | Image | BSS | Total | Delta v65l |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31820 | 3464 | 35284 | 0 |
| KPARSE | 58222 | 3301 | 61523 | 0 |
| KGEN | 60318 | 1398 | 61716 | -89 |
| KOPT | 25138 | 3785 | 28923 | +180 |

The constrained KGEN image shrinks by 89 words; total static size
increases 91 words. Neither phase adds BSS. Native images link and
pass DXR validation; seven existing build warnings remain. KGEN is
4372 words above the 56K static target. Production ring remains 64.
Native images not installed; native execution, peak memory and
compilation speed not measured. Host installed via local.tar.gz;
previous binary backed up. Installed SHA256:
1478e66e681eee5e1803d9de1d335030d3b5b80388d5f206b64d5c3a92f916b4.
Archive SHA256:
af3afb5c265a3e9c4508ce06d7b44ed6bf383539697e30c5a8328074ae412e8b.

Evidence: HOME/tmp/kcc-trna-v65m.Bm0dt9tw/ (trna.log, trna-extra.log,
phase-final.log, conditional.log, legacy-focused.log, ea.log,
policy-v65m/, prior regression logs, native-final/, install-v65m/).

## Next transfer candidates

Audit the producer's explicit-flush identity cleanup against the
final output cleanup, and separate label-dependent optjrst rewrites
from pure physical-slot transformations. Preserve the allocator's
early optimization dependencies. Live-out proof and a smaller
production ring remain open; the all-live consumer contract stays
unchanged. Prioritize actual removable KGEN code over adding
new late rules that only increase total compiler size.
