# PDP-6 static multilib link qualification (F6.2, v99)

2026-12-04. F6 CLOSED for the supported static architecture/ABI link
contract. F6.1 build and selection are documented in
GCC-PDP6-STATIC-MULTILIB-20261204-V96.MD. Same private v95 compiler,
p10run and four ordinary built archives; no production implementation
change in F6.2. No runtime processor detection or resident dispatch.

## Test fixture selection

The existing raw72 division, float, runtime and cost tests, native
archive replay, softdf and DF cost tests now query the expected
architecture/ABI archive independently of the link report. For
precompiled assembly the explicit compiler architecture must be passed
to p10run, especially base code running on a PDP6 emulator. The
ordinary semantic matrix runner now forwards architecture and ABI
options in compiler order, including source-specific overrides.
Previously the emulator CPU could select the native archive for a
base assembly control. Shared raw72 libc still comes from the portable
raw72 directory; no duplicate library. Historical v42 cost samples
remain explicitly portable; F8 will calibrate native prices.

The v43 DF arithmetic oracle modeled the pre-F5 alignment and packing
behavior, including old rounding defects. Initial replay failed against
corrected arithmetic. Replace its expected-result model with the
independent exact rational oracle from v88; preserve the entire original
physical operand inventory. Nearest-even, normalized results and
established exponent wrap, not hardware flag equivalence. The new
oracle passes both native and portable archives. No production
arithmetic code was modified to satisfy the old model.

## Supported relocatable packaging and object formats

The existing DLINK -R/-N/-X interface creates a closed relocatable
MRES package, not an unrestricted relocatable object link. GCC forwards
these options and automatically chooses the requested architecture and
integer ABI archive. In all four combinations the GCC-generated
package and DXR are byte-identical to explicit DLINK using the chosen
archive. Independent DARC member selection and linked image replay
verify the exact single multiplication implementation, export offset,
package payload and integer ABI tag. Opposite integer ABI rejects.
GNU ld -r is not supported by this linker; all four requests reject
without producing an output object. Do not add general partial linking
merely for this task. Existing untagged object compatibility is retained.
The current DAIMOS host object tools rebuilt in a private directory
pass the v40 DOBJ2A/3A extended controls in addition to the tagged and
untagged DOBJ1 archive/link tests. No new object/archive format or
floating ABI tag is necessary.

## Qualification results

| Test | Result |
| --- | ---: |
| Raw72 division direct helpers | 16/16 |
| Raw72 compiled division | 20/20 |
| Raw72 compiled floating conversions | 20/20 |
| Raw72 direct runtime | 52/52 |
| Raw72 constant arithmetic | 20/20 |
| Compiled DF arithmetic | 24/24 |
| DF exact-oracle ADD/SUB/NEG v43 | 232/232 |
| Runtime ABI v30 | 28/28 |
| Runtime tables/helper v32 | 2/2 |
| Checked archive v31, correct base/native selection | 768/768 |
| v31 native libc | 21/21 |
| v39 native71 and raw72 libc | 42/42 |
| Ordinary semantic matrix native/base, AAP/SIMH | 16/16 |
| Object ABI v40 command checks | 101/101 |
| Static multilib v96 driver links incl. old compiler objects | 12/12 |
| Static multilib v96 guests | 24/24 |
| Static multilib MRES packages | 4/4 |
| Static multilib incompatible ABI rejection | 12/12 |
| Unsupported -r rejection | 4/4 |
| Missing selected native archive rejection | 2/2 |

v43 retains 1124 NEG and 1193 each ADD/SUB patterns, 3510 calls per
ABI/backend, 28080 calls total. Includes arbitrary physical fractions
and both redundant sign states. v30 852 exact calls. v31 separately
extracts 13/57 libgcc members in each architecture and 12/13 native
libc members; v39 12/13 native71 and 12/12 raw72 libc members.
Matrix reports independently confirm eight links to each correct
archive. All new tests are focused, not a full later-CPU or complete
legacy mode sweep. Some legacy modes (raw72 float direct, raw72 runtime
compiler/overflow and historical v42 sample/header check) were not
rerun in this phase; broader final integration remains F9 and cost
recalibration F8. F7 qualifies floating-dependent optional libraries.

## Evidence

Private prefix HOME/tmp/pdp6-task-f6-v95.DQpHzOZd/prefix-v95, unchanged
from F6.1. Logs in its parent:
- div-fixture-v97.log, float-fixture-v97.log, raw-cost-fixture-v97.log
- df-cost-fixture-v97.log
- runtime-fixture-v98.log, softdf-fixture-v98.log
- object-abi-v98.log, static-multilib-v98.log
- runtime-abi-v98.log, runtime-tables-v98.log
- matrix-v98.log and matrix-v98 / matrix-v98-aap-v1
- archive-v99.log, multilib-libc-v98.log

Other evidence directories in HOME/tmp:
- gcc-softdf-v43.om5itw27
- gcc-raw72-runtime-v38.4xkkvzdt
- gcc-object-abi-v40.k4js4dr1
- gcc-pdp6-static-multilib-v96.0p_51juv
- gcc-pdp6-archive-v31.2r4wegmf
- gcc-multilib-v39.zhb_o4z_

Testkit audit 753 scripts, 2700 matrix sources, 607 special tests,
zero errors. All code and document diffs checked. Future optional
shared-library load-time CPU/ABI selection is separately recorded in
DAIMOS TODO.MD P7. Static linking remains the default. F7-F9 and G
open. No production installation, commits or pushes.
