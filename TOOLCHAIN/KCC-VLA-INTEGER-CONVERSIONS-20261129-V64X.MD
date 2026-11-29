# Native KCC v64x: integer-only synthesized conversion profile

Compiler 3fa3c94, parent af553d3. DAIMOS-testkit 5f1ce68.
KGEN's source conversion machinery was retained only for integer
expressions synthesized during VLA capture, extent and stride lowering.
The native GEN build now selects KCC_GEN_INTEGER_CONV_V64X=1.
Share the existing integer promotions, usual arithmetic conversions,
exact-width and wide precision handling, and implicit cast retargeting.
Omit source pointer/array conversions, general assignment conversion,
floating arithmetic selection, and the full source cast matrix. Integer
destination casts retain the original behavior for floating, enum and
pointer operands of retargeted implicit casts. Reject out-of-contract
synthesized noninteger expressions. The historical hosted GEN driver
retains its full evaluator and conversion profile. No wire changes.

| Phase | v64w | v64x | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 64104 | 62841 | -1263 |
| KOPT | 28547 | 28547 | 0 |
| Total distinct images | 188524 | 187261 | -1263 |

Image plus BSS in 36-bit words. 1401 above 60K and 5497 above
56K. Static 64K headroom 2695 words before load base, heap, stack.

Validation: 184 four-stream byte identities using the compact
profile in actual hosted split KGEN, 22 PDP-6 guest executions,
80 integrated/split compiler comparisons, native links and all
five installed DXR checks passed. Compile-only wide VLA tests
are not execution validation: an additional wide-bound runtime
probe (unsigned long long n=2, long long m=3, int a[n][m])
returns status 2 in both the baseline and the candidate. Treat
this as a pre-existing compiler bug, to fix before further sizing.

Evidence HOME/tmp/kcc-vlaconv-v64x.TB0b5x
(native.log, test.log, phase.log, wide-runtime-v64x/, stage.log,
local.tar.gz).
Corpus HOME/tmp/kcc-vlaconv-v64x.f14rh24a.
Archive SHA256:
d8d785f2daa716e0b8a6437c0a9fb1e0b3f8673222a36c80fad353be169ab0b0.
Installed matched development bootstrap into PDP10_PREFIX.
Rollback HOME/tmp/kcc-bootstrap-before-v64x.v46b52/local.tar.gz.
Full native compiler execution, actual peak heap/stack and
performance remain unverified.
