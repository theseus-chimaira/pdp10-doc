# PDP10 testkit inventory and ownership repair (2026-12-01, v1)

Implemented in pdp10-testkit 6d3cb814 and daimos-testkit 4b263a0.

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
