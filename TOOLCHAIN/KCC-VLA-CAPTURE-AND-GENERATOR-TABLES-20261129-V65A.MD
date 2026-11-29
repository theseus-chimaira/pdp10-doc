# Native KCC v64z/v65a: declaration capture and compact generator tables

Compiler c1e90e4 (v64z), then f2b7c10 (v65a).
DAIMOS-testkit ed78188, then 4f64efc. Baseline e55b685 (v64y).

## v64z: variably modified declaration capture

Capture the dimensions of fixed-size variably modified automatic
and block-scope static objects at the declaration point, before
the ordinary initializer. Bind the hidden locals before parsing
the initializer. Use the existing declaration region and N_VLA
capture mechanism, without allocating a variable-size object.
Static object storage remains in the static declaration list;
its runtime capture remains in lexical order. Distinguish array
extent from variably modified pointer element types. Retain the
existing typedef and parameter capture mechanism.

The previous wide-bound fix did not address this defect. The
automatic and separately reproduced static pointer probes returned
status 1 before correction. Regression fixture covers initialized
and uninitialized automatic pointers, changes to the source bound,
loop declarations, shared typedef dimensions and static pointer
recapture on repeated function entry.

## v65a: remove general native generator symbol/type subsystems

KGEN only creates runtime-helper references. Use the allocator-owned
prefix of the module symbol list, searching backward from its tail.
Keep source symbols separate, preserve order and reference counts.
Remove the 256-word symbol hash and the general hash/name machinery.
Use a nonallocating compatibility predicate for tail-call decisions;
source composite type construction remains in the frontend.

Remove the 251-word type hash. Canonical builtin types remain
module-owned. Synthesized initializer-address types are interned in
a small linked list and released before the imported graph types.
Previously the global cache retained pointers to freed imported
types, a lifetime defect identified by inspection, not a separately
reproduced wrong-code failure. The new lifetime also avoids permanent
accumulation of synthesized types. Actual lookup speed and peak
heap usage are not yet measured. Historical hosted GEN retains
the old source-evaluator profile.

Synchronize daimos.mk with the cross-build inventory: omit CCTYPE-GEN,
use the generator-profile KIR reader and backend bootstrap, preserve
archive order, split the oversized KOPT prerequisites into two
rules supported by native MAKE. Host-built objects linked using
the actual on-target archive grouping produce identical DXR sizes.
No native self-host execution is claimed.

KPT, KIR7, and KPCODED21 unchanged.

| Phase | v64y | v64z | v65a | Net delta |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 34952 | 0 |
| KPARSE | 60993 | 61056 | 61056 | +63 |
| KGEN | 62387 | 62394 | 61172 | -1215 |
| KOPT | 28547 | 28547 | 28547 | 0 |
| Total distinct images | 186879 | 186949 | 185727 | -1152 |

Image+BSS in 36-bit words. All four phases are now below 60K
(61440). KPARSE has 384 words, KGEN 268 words of margin to 60K;
actual 64K headroom before load base, heap, stack and OS is
4480 and 4364 words respectively. The 60K static milestone is
met, not the native compiler execution or 56K preferred budget.
The reconstructed 100-commit v59x baseline had KGEN 77907 and
total 196727; current reductions are 16735 and 11000 words.

Validation: v64z 184 KPT comparisons (168 identical assembly,
16 intentional changes), 18 guest executions; v65a 188 identical
KPT/KIR/KPCODE/assembly comparisons, 18 guest executions using
the compact profile. Each final candidate passed the 80 integrated/
split compiler gate. Native phase builds and reconstructed native
archive links passed. v65a installed DXRs matched staged files
and passed dxrcheck. Native compiler RAM and execution time remain
unmeasured; linear helper/type lookup performance needs measurement.

Evidence: HOME/tmp/kcc-vlaptr-v64z.M4M0yf (native-final.log,
test-final.log, phase-final.log); HOME/tmp/kcc-helper-symbol-v65a.UsLHVB
(native-types.log, native-live.log, test.log, phase.log,
archive-link-v65a/, stage.log, local.tar.gz).
Archive SHA256:
04478a22275585d639ba28ffff8d5c4ade91beebf9597a5216d1dacd4904a141.
Installed matched v65a into PDP10_PREFIX.
Rollback: HOME/tmp/kcc-bootstrap-before-v65a.25k3G9/local.tar.gz
(previous installed v64y). v64z is an independently committed
and tested intermediate; it was not installed separately.

Next: verify actual native compiler execution and peak memory.
Continue whole-subsystem elimination toward the 56K static
working target, prioritizing KPARSE as well as KGEN.
