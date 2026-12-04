# PDP-6 native arithmetic integration v44 (2026-12-04)

GCC d2d36052; SIMH/sims fc6a8e0; testkit 7e299df8.
Consolidates the previously validated December 2 native arithmetic
corrections, which were present in the worktree and private compiler
builds through v43 but had not been committed. No new arithmetic
algorithm or target storage is introduced by this integration.

## Source contract

See GCC-PDP6-SUBTRACTION-CARRY-20261202-V1.MD and
GCC-PDP6-SIGNED-DIVISION-20261202-V1.MD for original hardware analysis,
provenance and targeted recovery. Native PDP-6/166 uses the Type 166
subtraction carry polarity. The portable base uses the complement/ADD
identity with common carry polarity, including ADD of negative small
constants. Later native processors retain their original sequences.
Signed word division on both base and native 166 uses full-width DIV
with signed dividend setup and an identity path for divisor +1.
The direct IDIV and IDIVM patterns cannot reintroduce the 166 minimum
integer defect. C undefined divide cases remain undefined. Earlyclobber
and instruction-length attributes are retained. The existing cost model
already prices the widened signed divide path.

SIMH now complements the two computed SUB carries only in PDP6 builds;
other CPUs, the arithmetic result and carry-XOR overflow detection
remain unchanged. Source line endings are preserved. The raw Type 166
IDIV minimum dividend discrepancy between AAP and SIMH remains explicitly
unresolved; this is not a claim that both emulators model that instruction
identically. The compiler's defined C arithmetic is correct on both.
No physical hardware validation was performed.

The carry and minimum-dividend probes were selectively committed from
the pending backend test changes. They test actual result words and
carry flags across PDP-6, KA10, KI10 and KS10 models, plus widened DIV
and the AAP-specific raw IDIV behavior. The remaining unrelated working
tree changes in test-p10run-backends-v1.py were preserved. The committed
script is byte-identical to the isolated script used for the 46 checks.

## Fresh private build

Official build.sh --no-regen, fresh build directory and private prefix,
both integer multilibs, the v40 tagged host toolchain, and v43 DF sources.
Fresh normal-feature SIMH PDP-6 and KA10 binaries built with make, both
passing RegisterSanityCheck. The sources were built before their pending
corrections were committed and are identical to the committed arithmetic
sources. SIMH's embedded build identifier therefore reports the preceding
commit plus uncommitted changes. A wrapper initially reached its SIMH
symlink setup before the parallel KA10 build completed; the compiler
installation itself was successful. Final private prefix links were
set to both finished binaries before backend testing. No installed
production binaries were overwritten.

All four freshly rebuilt runtime archives are byte-identical to v43,
including the v43 replacement DF members. Both libgcc symbol closures,
neutral libc identity and actual multilib selection pass.

| Archive | Members | SHA256 |
| --- | ---: | --- |
| native libgcc | 56 | 00c927d7121ffdd964116bedf062541c13843b46666abd14c993451b93b1a95d |
| raw libgcc | 54 | ae477671babad38424111a9a3ef0f20a9a11f9591ce89a46bc51fcfcbfc03112 |
| native core libc | 13 | c45afd2b2d1c14a4d1dc16089a777a8ff79c08c72e11d727277421d4fe2ebfef |
| raw core libc | 12 | db07049c2a5e561bacb4148cfa2dfbedc5c6b9deb9549faee721f08f86359b3a |

## Regression results

| Test | Passed |
| --- | ---: |
| Native/base AAP v34 semantic matrix | 928/928 |
| All original remaining arithmetic failure cells (AAP) | 86/86 |
| PDP-6/KA10 SIMH arithmetic and codegen guards | 580/580 |
| Portable base O0/O2 alternate backend controls | 20/20 |
| Committed backend raw/protocol checks | 46/46 |
| Raw-72 arithmetic | 20/20 |
| Raw-72 constant arithmetic | 20/20 |
| Multilib compiled selection probes | 5/5 |

1659 compiler/guest configurations and 46 backend checks, with overlap
between regression suites; not a count of unique tests. The guard set
uses the original 47 sources (33 semantic and 14 codegen) and expands
from the historical base/native family selection to all selected
PDP-6/KA10 families. The 20 portable controls span PCjs, PDP10-JS,
KLH10, KLH10-ITS and TS10. Raw arithmetic verifies 3400 results per
configuration, constant arithmetic 980. Script ownership 719, no issues.

All 928 clean-build AAP configurations have byte-identical generated
assembly and linked DXR images to final v43, with matching reconciled
profile totals: 32071639293 modeled ticks and 4493020 instruction
intervals; 1064259 aggregate resident words are retained. This is
reproducibility of the accepted v43 behavior, not an additional size
or speed improvement.

## Evidence and gate

HOME/tmp/gcc-pdp6-native-v44.paHNoutn contains clean compiler build,
private installation, simulator builds, logs, native-v44-aap-v1,
replay-v44-aap-v1, guards-v44 and portable regression directories.
Raw backend evidence: HOME/tmp/p10run-backend-regression-v1.12vt_pin.
Raw arithmetic: HOME/tmp/gcc-arith72-v35.ve_m_mb3.
Constant arithmetic: HOME/tmp/gcc-raw72-cost-v41.7cawnz8z.
Multilib probes: HOME/tmp/gcc-multilib-v39.cndznacg.

cc1 SHA256:
9ca7ee2f73b989afb9829a71da3f1e3277466dceae12757f79adb0d62ae92f43
SIMH PDP-6 SHA256:
b3c362a60535f9399212336e7a93b4d2577f0af6acfbc7adc83e0810ce84a480
SIMH KA10 SHA256:
ac53bc38f332d9a83a36453b5d1a2ddd7dfb2303e71e1872adf99ed7fb49b80f

GCC and sims arithmetic worktrees are now clean. Original December 2
analysis documents are checked in as historical records. Pending native
arithmetic source integration is complete. Remaining exceptional RTL
cost classification, final instruction reachability, comprehensive
regression matrix and coordinated deployment gate remain open. No
production installation or push. Deployment NOT READY.
