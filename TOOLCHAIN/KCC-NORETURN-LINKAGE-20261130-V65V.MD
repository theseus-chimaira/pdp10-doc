# KCC v65v: noreturn and late static library linkage

KCC 39c5f78; PDP10-testkit adec0346; parent 1203151.
All changes are on kcc-repair-20261130-v65s. Shared main and the
shared toolchain installation remain untouched.

## Contract

The original builtin-noret-1.c calls _exit before a later static
void(int) definition. A plain implicit-int declaration is not the
library ABI. GNU long-identifier GAS mode now provisionally declares
undeclared _exit as void(int), with a noreturn contract. A compatible
late static definition resolves that identity to internal linkage
while retaining its already emitted plain assembler spelling.
GAS/DOBJ can keep a plain-spelled symbol local. Export selection
continues to use the final symbol class. A separate object exporting
_exit does not intercept calls to the local definition. Explicit
external declarations terminate provisional status; ordinary
implicit names and incompatible declarations retain existing
diagnostics. This is a bounded library compatibility rule, not a
general solution for arbitrary late linkage changes or MACRO syntax.

A direct call can carry a noreturn fact from a declared attribute,
or in GNU mode from the compatible external abort, exit, _exit or
_Exit library prototype. Returning local functions of the same name,
indirect calls and incompatible prototypes do not acquire that fact.
The existing statement-fallthrough analysis uses it when optimizing,
with existing alternate-entry label checks. Unoptimized noreturn
suffixes are preserved. Native output may retain parser-only unused
.extern declarations; these are not relocations. Actual linkage is
verified rather than treating those declarations as calls.

KIR8 adds the noreturn call fact and stable binding semantics;
KPCODED v27 carries the stable late-static library binding flag.
Both retain their record layouts. Old-version streams are rejected
rather than silently changing the assembler spelling. The KIR reader
accepts a call's fallthrough proof only with the matching noreturn
flag. No new symbol/node storage fields.

## Verification

- Eight original builtin-noret-1.c cells pass on four CPUs, with the
  optimized profiles explicitly enabling the original __OPTIMIZE__
  oracle so link_failure has no definition. Source unchanged.
- 22 companion semantic executions cover actual late local _exit,
  returning local abort and indirect call, alternate label entry
  after a noreturn call, and a user-declared noreturn function.
- 144 GNU/strict declaration and binding controls.
- 16 complete split-pipeline executions of original and companion,
  with a separate DOBJ provider exporting _exit and returning a
  failing status if incorrectly invoked.
- Two earlier stream-version rejections.
- 224 scope/linkage checks, 82 phase identities and format checks.
- Exact 392 policy guard keys/statuses unchanged (140 pass, 252 fail).

The initial phase check exposed missing KIR consumer validation for
the call fallthrough fact. It was corrected and the complete final
phase gate passed. No source-oracle weakening.

Exact replay manifest:
pdp10-testkit/manifests/PDP10-KCC-NORETURN-REPLAY-20261130-v65v.tsv.
Configured actionable failures: 388 (4 compile, zero link, 252 policy,
132 other runtime, zero timeout). Historical raw audit and 2008
unsupported cells remain intact.

## Native footprint and staging

Decimal 36-bit words, same configuration as v65u:

| Phase | Image | BSS | Total | Delta v65u |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31850 | 3464 | 35314 | 0 |
| KPARSE | 58872 | 3301 | 62173 | +286 |
| KGEN | 59241 | 1400 | 60641 | +27 |
| KOPT | 26013 | 3785 | 29798 | +12 |

All native images link and pass DXR validation. Native compiler
execution and dynamic RAM remain unverified. Size optimization
remains suspended during failure repair. Producer ring 64 and
KOPT window 256 unchanged.

Evidence: $HOME/tmp/kcc-noreturn-v65v.LnbcA6pS/.
Host package install-v65v/local.tar.gz SHA256:
d6d7a60bdfa6e9c2bd2ca5410f5602675f8d495f42f34a1b7f8b646d1cc3b290.
Installed only into isolated prefix-v65v; executable SHA256:
6a4de789e8c2517f0cdcc386ed87cbf52dd6c98ed9cd0f06080abe50b42deed8.
Shared PDP10_PREFIX remains v65q.

## Remaining compilation work

The four remaining historical compilation cells are 980709-1.c and
990826-0.c (pow and floor, PDP-6 opt/noopt). No installed native
math.h or corresponding implementation was found in the KCC
freestanding or DAIMOS libc trees. Provide a genuine mathematical
library implementation and test the floating-point ABI, numerical
accuracy, negative inputs and range behavior; do not substitute
constant results or prototypes alone. Policy and remaining runtime
repair follow the compilation stage.
