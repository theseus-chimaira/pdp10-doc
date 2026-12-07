# PDP-6 GCC floating evidence rebind (G5, v219)

## Current-candidate binding

Use unchanged v205a with the v218 private host DAS. The four libgcc
variants match both clean F118/F119 builds. Verify current source/tool/
archive hashes, the v120 floating inventory, the v217 form ledger and
v165 runtime provenance. AAP and p10run binaries match the F builds.

Recompile all 156 retained F77 translation units; exact old assembly,
DOBJ, extraction and DXR/map replay for 78 paired configurations.
The 156 old guest results are reused, not counted as new executions.
Their actual SIMH executable hashes are recorded separately: some
historical F77 SIMH evidence used the v67 floating-model binary, not
the current SIMH. The retained AAP executable matches the current one.

Recompile the 144 F115 translation units. 72 differ from F119, so do
not reuse their previous guest results or costs unconditionally. Run
all 48 focused composed cases with current AAP and SIMH: 96/96 pass.
The F118 and F119 old cost reports match; current selected archive
members match them. Recompile current F115 assembly and compare the
fresh exact DOBJ, extraction, DXR/map and both guest reports. In total
126 paired images/maps, 426 root object instances and 300 TUs. Real
DAS plus the v218 trace binary separate instructions from inline data,
literals, padding and rewrites. All 16 v116 natural traces and 384
synthetic price/fallback outcomes are identical to the F120 inventory;
14 eligible PDP-6/base hook objects additionally traced. Two complete
final audit reports match byte for byte.

The first audit incorrectly used -B, which intentionally excludes
floating instructions in the historical DAIMOS integer profile (G3
v144 and DAS manual). The next attempt incorrectly added -F optimizer
instead of the actual p10run -c -o mode. Use the actual compiler-facing
assembler options and separately inspect all numeric instruction forms.
Neither failure indicates a newly established assembler defect. The
first exploratory file enumeration also matched non-directory paths;
corrected before compilation. No production source changes.

## Supplemental form inventory

| Classification | Forms |
| --- | ---: |
| Existing exact v217 normalized form | 575 |
| Additional nonfloating form | 83 |
| Rounded FP model candidate | 18 |
| FADRI 0 conversion sequence context | 2 |
| Total supplemental | 678 |

Union with v217 is 2252 unique normalized forms, not a fully qualified
ledger. The new 20 FP forms comprise FADR 6, FSBR 4, FMPR 4, FDVR 4
and FADRI 0 2. All nonfloating numeric opcodes are already in v217;
83 exact new shapes need model/policy joins. The 18 rounded FP shapes
have existing isolated sample references and actual linked register/EA
classes; exact AC/X, carry, alias, operands and address-model join is
pending. FADRI 0 is an immediate operation, not a memory fetch; two
unlinked forms are observed in the unsigned narrow conversion hook
source, with existing v113 matched sequence evidence, not an isolated
opcode price. Other supported source-emittable SF memory/both forms
remain to be reconciled. The 288 linked FP instruction instances and
56 unlinked FP hook instances are static, not dynamic executions.
The original 2149 v217 forms and their 464786 retained rows stay intact.
No extrapolation to unobserved emitters, arbitrary exponent/flags,
interrupts or general hardware timing.

## Optimization regression

| Metric | Unchanged | Increased | Max increase |
| --- | ---: | ---: | ---: |
| TEXT words | 12 | 36 | 33 |
| Observed written stack words | 4 | 44 | 12 |
| AAP model ticks | 4 | 44 | 7258701 |

DATA and BSS unchanged. Stack sentinel observations are lower bounds,
not worst-case stack requirements. The changes are compiler output
changes, not demonstrated arithmetic errors; the focused semantic
checks pass. No cost table changes. The maximum increases at O0/O1/O2/Os
are 33/7/5/2 TEXT words and 12/2/2/2 observed stack words. Preserve the
correctness fixes while investigating removable temporaries.

A small retained-compiler comparison of the unchanged F115
71-bit mixed-op-v115.c, -std=c99 -march=pdp6 -mtune=pdp6
-mlong-long-71bit -O0 -S, shows the prologue stack increment grows
from 12 words (v119) to 22 (v196a). v197b, v198b, v199b, v202a,
v203a, v204c and v205a are byte-identical to v196a for this TU.
The increase predates the recent packed-pair correction; exact
introducing source change remains unproven. The nine compiler and
assembly hashes are recorded in the cost-origin manifest. Prioritize
RAM regression investigation, not rollback of the qualified fixes.

## Remaining work

Exact model joins for 103 additional forms, remaining source families
and policy applicability, and the measured RAM/speed regression.
G2/G5, G6/G7 remain open. No full guest regression sweep, compiler
change, production installation or commit. Native DAS overlay remains
separate. source_complete=false, deployment_ready=false.

## Reproduction

Prefix: HOME/tmp/gcc-das-host-v218.qWzTNH9h/prefix-v218.
Work: HOME/tmp/gcc-fp-rebind-v219.XAOkN456.
Retained F77: HOME/tmp/gcc-pdp6-fold-exec-v77.8ypu37me.
Old F115: HOME/tmp/gcc-pdp6-composed-cost-v115._6_hk1d8.
New F115: HOME/tmp/gcc-pdp6-composed-cost-v115.ikfzzci3.
New v116: HOME/tmp/gcc-pdp6-floating-price-hooks-v116.a72nv04v.
Run test-gcc-pdp6-composed-cost-v115.py and
test-gcc-pdp6-floating-price-hooks-v116.py with current private prefix.
Audit tools/audit-gcc-pdp6-floating-rebind-v219.py with --prefix,
--artifact-root HOME/tmp, --fold-root, --old-composed, --composed,
--hooks, --work (new directory), --output (new report). Manual test.
Manifests: PDP6-GCC-FLOATING-REBIND-20261206-V219.json, PDP6-GCC-FLOATING-COST-ORIGIN-20261206-V219.json, PDP6-GCC-FLOATING-REBIND-FINAL-20261206-V219.json.
Final SHA256: cbdd822048b01169bc8461d83a6e6db0158ff73f50e7b0a3a579024d073c67cd.

## Erratum (v225)

The historical FADRI 0 conversion is incorrect on Type 166: opcode
0145 is FADRL, reads AC0 and writes AC+1. Old compiled code fails
with nonzero AC0 on both models. See
GCC-PDP6-NARROW-FLOAT-REPAIR-20261206-V225.MD for the corrected
architecture-specific sequence and sampled costs. The original
evidence is retained, not an acceptance of the old conversion.
