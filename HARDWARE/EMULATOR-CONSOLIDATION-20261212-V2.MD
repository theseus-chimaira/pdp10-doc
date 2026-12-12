# PDP-10 emulator consolidation V2

2026-12-12. All seven maintained software emulator repositories have
one primary branch, clean checkout and identical local/GitHub heads.
The selected sources are:

| Repository | Branch | Commit |
| --- | --- | --- |
| sims | master | 65e27fd |
| pdp6 (AAP) | master | 20bb6a1 |
| klh10 | master | 0525d33 |
| kx10 | master | b675f2f |
| pdp10-js | main | 779305f |
| pcjs | master | 8a410a6 |
| ts10 | master | cc145ca |

SIMH master contains the DCS completion/readiness and CTY PIA-zero
fixes. The superseded checkpoint branch is deleted locally and
remotely; the detached DCS change was byte-identical to master and
is no longer pending. PDP10-JS integrates the consolidated build
script and completed TODO cleanup; PCjs fast-forwards to the new
build script. Other primary branches already contain their latest
committed source. No unrelated upstream merge or emulator redesign.

## Installed artifacts

All seven build/install scripts and six native batch/performance
adapter outputs succeeded. Adapter source is daimos-tools 6689ef7.
Install the staged/tested binaries atomically under PDP10_PREFIX/bin:
39 executable artifacts verified (23 replaced, 16 byte-exact retained).
The five SIMH PDP-family binaries are exact to the earlier same-day
qualified installation. Native AAP rebuild is exact. The AAP batch
rebuild has identical .text and .rodata after normalizing the one
versioned assertion source path; retain the exact installed binary
SHA256 842fd51234c2d5ef7bd606ef90f2b7acb74fa149e7be489e1c5562d3160a1e9c
for historical GCC evidence. Its model identifiers are unchanged.
DAIMOS-owned dta2dtr remains unchanged.

PDP10-JS and PCjs installed snapshots use new versioned directories
and atomic share-directory links. All files match staged contents.
KLH10 KL/KS/KS-ITS interactive binaries, KS/KS-ITS batch and KL/KS
performance observers, TS10 interactive/KS batch, KX10 and associated
utilities are included. Prior binary and snapshot paths are retained.

## Acceptance

Existing cross-emulator p10run suite: 88 named checks pass, including
actual console, long BLT, arithmetic/flags, shifts, floating point,
ADJBP, counted execution, expected wrong-result/low-core/limit and
protocol controls. Existing KI10 shift oracle: 92163 actual XCT cases
pass. KLH10 direct ISA: local KL/KS, section positive/negative, 92
extended ISA assertions and physical word checks pass. KL/KS observer
regressions pass. CTY V352 and DCS V40 original controls and fixed
results pass. Five SIMH launch/register/exit checks and AAP launch/quit
pass. TS10 interactive quit passes; KX10 build/argument smoke only.
This does not qualify every CPU/OS or physical machine timing.

Evidence: pdp10-testkit manifest PDP10-EMULATOR-CONSOLIDATION-20261212-V2.json.
Previous binaries, snapshot link targets and detached DCS patch are
preserved at HOME/tmp/emulator-consolidation-20261212-v2.5WM8G3MZ/backup.
The fpdpga-v1 FPGA hardware reference, DAIMOS and compiler sources are
outside the consolidation scope.
