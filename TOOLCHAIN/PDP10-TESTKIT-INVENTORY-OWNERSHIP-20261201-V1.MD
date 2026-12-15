# PDP10 testkit inventory and ownership repair (2026-12-01, v1)

Implemented in pdp10-testkit 6d3cb814 and daimos-testkit 4b263a0.
This is the historical repair report, not a current clean-inventory
claim. The 2026-12-14 audit found 52 unowned test sources, 428
unowned/unconnected scripts, one raw-p10run review mismatch and 51
cross-repository boundary issues. Subsequent targeted registration
repairs reduced the counts to zero sources and 107 scripts; all 85
raw p10run callers pass their static review check. The latest repair
restored 21 existing companion mappings and eleven semantic matrix
sources. The latter passed 176 PDP-6 GCC native/base SIMH/AAP cells;
the original separate-unit alias driver passed another eight.
Fourteen further companion mappings are now covered by the registered
native-pointer-wrap and native-frame-address suites: 160 actual pointer
executions (34272 checks) and 48 actual frame executions (40 source/profile
cells, including 16 reused cells with equivalent assembly). Both integer
ABIs passed with the rebuilt private p10run and AAP batch adapter. The
initial raw72 failure exposed the stale installed archive-name lookup, not
a guest result. This does not requalify the 19 other historical companion
campaigns or replace physical-observation oracles with semantic-only tests.
The four remaining sources now have the registered native-physical-access
owner: 32/32 profiles PASS, 64 guest executions, 4800 marked intervals
and 14464 physical AAP requests. Original fixtures and ordered oracles
retained. Inventory PASS (2739 matrix sources, 142 companions and 1423
special registrations); raw p10run and registered fixture integrity
also PASS. The subsequent retirement of 31 historical revision-paired
campaign drivers preserves all original SHA256 identities and manifest
references in pdp10-testkit/manifests/retired-campaign-scripts.tsv.
Nineteen frame/symbolic drivers have current registered fixture coverage;
twelve G462 legacy/nofold comparisons retain historical evidence only.
No fixture or current registry changed. Static inventory, raw caller and
fixture checks passed (1942 scripts); no new guest execution is claimed.
A further 127 historical Phase G/H drivers were retired (45 G462
compiler comparisons, 18 H1024 production checks, ten requalification
runners, 35 textual GCC/KCC inventories and 19 Short-EA comparisons).
All original script hashes match Git and their historical manifest
entries. Total retirement ledger: 158 recoverable scripts. Current
matrix, registry, shared helpers and fixtures remain intact.
Static inventory, raw caller and fixture checks pass (1815 scripts).
These are inventory repairs, not new timing, codegen or guest
qualification. A further 40 drivers were retired (23 physical observer comparisons,
three selector replays, fourteen paired-division replays). Base
observer roots and original fixtures retained. The newly registered
native-paired-division suite retains the three original generated
source forms and both unsigned vector tables, verified against
historical report hashes; 96/96 actual guest executions PASS on the
matched private compiler/runtime prefix. Total retirement ledger:
198 recoverable scripts. Current inventory PASS, 145 companions,
1424 special registrations; fixture integrity PASS 1776 scripts.
Historical performance comparisons are not newly qualified.
A further twelve multiplication/narrow-slot replay drivers were
retired after qualifying native-modular-multiply (48 executions,
24480 checks, both lowering patterns reached) and native-narrow-slot
(32 executions, 23040 pointer checks). The existing matrix sources
are reused and the distinct 612-check multiplication source is
recovered byte-identically. Total retirement ledger: 210 scripts.
Inventory PASS, 146 companions, 1426 special registrations;
fixture integrity PASS 1766 scripts. Historical performance
comparisons and negative controls are not newly qualified.
A further thirteen historical truncation/bitstream drivers were retired;
the original V680/V681 StoreHI helpers now have current owners.
Native-truncation: 24/24 actual guest executions PASS, unchanged
matrix fixture. StoreHI length harness corrected generated pattern
number drift by using stable names, and now rejects incomplete
case coverage. All 1440 O2/Os length cases passed without rejects or
deviations. Native-storehi: 116/116 functional cells, 256 actual
guest HALTs including 24 negative controls, 3136 positive checks,
608 marked intervals and 9808 AAP requests. Existing result and
physical-access oracles reused. Historical timing pairs remain
historical evidence. Total retirement ledger: 223 byte-recoverable
scripts. Inventory PASS, 146 companions, 1428 special registrations;
fixture integrity PASS 1755 scripts.
A further 95 frozen measurement drivers (91 GCC candidate comparisons
and four GCC/KCC comparisons) were retired. Original hashes agree with
all retained manifest bindings. Current registered measurement roots,
matrix and ownership registries remain byte-identical. The independent
current KCC comparison and existing absolute measurement gates are
unchanged and not newly qualified. Total retirement ledger: 318
byte-recoverable scripts. Fixture integrity PASS 1660 scripts.
Script ownership remains open (102 scripts). The current boundary
audit reports 5 unregistered native KCC files, down from 55 on
2026-12-15. Five additional checkpoint-pinned GCC campaign scripts
were retired (323 in the ledger), as were four checkpoint-only KCC
resume scripts and eight older native DLINK replay variants. Retain
the final DLINK replay until current-source capacity and exact KCPP
comparison coverage is qualified. The native KCC filename-boundary
and phase-graph host checks pass via their canonical Make target.
Five more checkpoint-specific recovery sources and the superseded
one-generation runner were retired. Four canonical transition/probe
files have explicit OS Make targets. The generators preserve all 60
assembly comparisons and five phase-image comparisons; the DSH command
limits check passes. Fresh 256K guest build and four probes passed;
the positive transition was interrupted before completion. The transition
check is not a two-generation compiler qualification.
The fresh two-generation runner is now canonical, preserving its
five phase-image comparisons, 60 assembly comparisons and formatter
reserve. The two KGEN checkpoint replay modes and media helpers
share one implementation; assignment recovery uses one canonical
helper with six updated consumers. Host comparison checks passed;
no new guest execution or compiler qualification was performed.
The five outstanding diagnostic/replay paths remain unchanged.
The reviewed manual-root contract remains out of sync (1014 registered,
52 reviewed); aggregate manual selection is not qualified. Canonical destination paths, the transferred DAS RUN ABI
spelling changes and four registered native DLINK inputs are resolved.
Original transfer hashes remain intact. The corrected phase ownership
harness passes all six rejection controls. Fixture integrity and the
OS native dispatcher passed their static checks. Active remediation
belongs to the respective testkit TODOs. Retain the ownership rules
and original assertion evidence; do not reclassify failures as
passes merely because source names have changed.

## Ownership

The compiler, assembler and standalone PDP-10 execution tests belong to
pdp10-testkit. DAIMOS ABI, runtime integration and guest boot tests remain
in daimos-testkit. Native-configured host compiler phases and deposit-mode
program execution do not require a DAIMOS guest.

133 tracked files in 44 directories moved from daimos-testkit/tests/validation
into pdp10-testkit/misc/validation. All C, assembly and header fixtures retain
identical bytes. The transfer ledger records exact paths and hashes:
`manifests/PDP10-PHASE-SUITE-OWNERSHIP-20261201-v1.tsv`.
The 48 historical runner roots require explicit selection and are excluded
from aggregate execution. They retain their original revision prerequisites.
The DAIMOS integration tests retain their OS ownership; a shared helper path
was adjusted to support PDP10_TESTKIT_REPO.

## Inventory

The historical P1 admission ledger is unchanged. The current ledger
`manifests/PDP10-P1-HARNESS-ORIGINALS-20261201-v2.tsv` reconciles reviewed KCC
scope changes and the flat-address computed-goto exclusion with its active
native replacement. All 67 original identities remain recorded. The compiler
matrix is byte-identical to a97d8fa8. No failure was hidden by reclassification.
Four orphaned GCC fixtures and their existing manual wrappers, additional
manual codegen coverage, host checks, helpers and superseded scripts now
have explicit owners. No GCC compiler source or installed compiler was changed.

## Validation

- Inventory: 54 pre-existing errors reduced to zero; 2578 matrix sources,
  677 upstream identities, 53 companions, zero unowned sources.
- Script ownership: 766 scripts, zero issues.
- Cross-repository ownership: three errors reduced to zero.
- Upstream consolidation: pass; historical duplicate and gate records retained.
- Special dispatcher: 578 entries, 482 enabled (476 direct, six nested),
  96 manual roots (including 48 historical exact-ID roots), 11 routes.
- Native guest dispatcher: static audit of 25 suites and 71 fixtures passed.
- P1 scope and phase ownership mutation controls: seven and five rejected,
  respectively; legal P1 state transition also passed.
- All 48 moved runner scripts passed Python or shell syntax checks.
- Historical KIR streaming v65b replay: base f2b7c10, candidate 26471a9;
  196 four-stream identities, 22 standalone PDP-6 executions and seven
  malformed/truncated record rejections passed. Evidence:
  `$HOME/tmp/kcc-kir-stream-v65b.zfi6f_16`.
- Host oracle, failure selection, result accounting, optimization quality and
  freestanding selection checks passed.

The full compiler matrix, all other historical runners, guest boot and peak
RAM were not replayed. For the dispatcher verification, the actual utility
checkout daimos-tools was supplied through PDP10_TOOLS_REPO; DAS_ROOT and
KCC_REPO also identified the real sibling repositories. The shared installed
compiler was not replaced. Current v66g policy checks require the matching
compiler rather than the older shared installation.

## GCC integration, later on 2026-12-01

Testkit 4fd91e0f integrates the local GCC repair regressions and shared
C99 matrix through 97e64a1a. The freestanding selector maintains
compiler-specific math dependencies and console adapters. Five helper
scripts gained explicit ownership; three need prior evidence directories
and remain manual, two deterministic source generators run in check mode.
Inventory: 2659 sources, 591 special entries, 779 scripts, zero ownership
or inventory errors. All 43 shared C99 sources remain scheduled.

Four target-width adaptations are separate versioned GCC regression
sources, not replacements of the immutable upstream originals. Their
176 focused cells pass. See GCC-RUNTIME-ORACLES-20261130-V2.MD.
The merge checks executed 82 selected cells (77 pass, five known B11
failures), then the exact eight-cell B11 queue (eight failures, five
overlapping the preceding selection). Host member-selection, generated
oracle and phase ownership controls passed. Exact replay records:
pdp10-testkit/manifests/PDP10-GCC-CONSOLIDATION-REPLAY-20261201-v1.tsv.
No full matrix run or compiler installation was performed.
