# Native KCC v64w: finalized scalar initializer emission

Compiler af553d3, parent 863abb7. DAIMOS-testkit 7fac82a.

KGEN retains initializer classification, constant-address expression
interpretation, and symbol/literal ownership. KOPT emits complete
pointer words (prefix, value, newline, cursor advance), aligns
standalone byte constants, and emits standalone scalar label
differences with the requested byte width and unsigned mask.
Integrated emission uses the same helpers. KPCODED version 21
changes OUTPTR to a complete initializer word, extends INIT and
INITDIFF. KIR6 and KPT unchanged.

Consolidate repeated static-storage classification in gizptr.
Remove unused native generator switch-emission wrappers and
conversion/name helpers. Keep the historical hosted GEN evaluator
and assembler helpers: early validation found their link dependencies,
so pruning is restricted to the native build.

| Phase | v64v | v64w | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 64417 | 64104 | -313 |
| KOPT | 28410 | 28547 | +137 |
| Total distinct images | 188700 | 188524 | -176 |

Image plus BSS in 36-bit words. KGEN needs another 2664 words
removed for 60K and 6760 for 56K. Its static 64K headroom is
1432 words before load base, heap, and stack.

Validation: 112 baseline/candidate assembly byte identities,
eight PDP-6 guest executions, ten malformed record rejections,
both incompatible-version directions and 80 integrated/split
compiler comparisons passed. Two existing flexible-array parser
rejections retained. The final corpus intermediate streams shrink
from 56492324 to 56325764 host octets. Native phase builds and
five installed DXR checks passed.

Evidence HOME/tmp/kcc-static-init-v64w.zwxsSn
(native-final3.log, test-final2.log, phase-final.log, stage.log,
local.tar.gz).
Corpus HOME/tmp/kcc-static-init-v64w.y7kxe274.
Archive SHA256:
bbbffd1c33aa213bce0332946fbd1b047e1097127f6959bacb79f487b1b5c18b.
Installed matched development bootstrap into PDP10_PREFIX.
Rollback HOME/tmp/kcc-bootstrap-before-v64w.JbYJm5/local.tar.gz.

Remaining opportunity: the native generator links much of the
source conversion layer, mainly for synthesized VLA bounds and
strides. Investigate moving these typed conversions to parser
metadata or using a common, semantics-preserving narrow integer
construction path; retain arbitrary valid integer bound types.
Do not assume all VLA bounds are canonical signed int. Full native
compile, actual peak heap/stack and speed remain unverified.
