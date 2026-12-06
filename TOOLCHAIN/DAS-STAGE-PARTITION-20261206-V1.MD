# DAS native stage partition V1
2026-12-06

## Completed scope

The native single-image reference now uses a resident job/context and
four explicit sequential stage entry functions: layout, output preparation
(including forward resolution), emission, and finalization. The resident
orchestrator owns the output FILE lifetime, failure deletion and scratch
cleanup. Source expansion returns completely before output preparation.
The native stage build uses the same source, context layout and CLI as
the direct native reference. Stage modules share persistent FILE slots,
symbol/literal/IR state, mode flags and buffers. Resident shared routines
use external linkage only in the stage build; standard-library spellings
are privately prefixed. All overlay payloads are immutable TEXT only.

KCC retains many transitively unreachable static function bodies in a
translation unit. Merely exporting a different entry produced 20K-word
objects. Explicit source stage guards select the required transitive
functions. The guards were initially derived by conservative identifier
reachability in preprocessed C and checked by KCC, independent linking
and host differential tests. This is a source-level partition, not a
general linker GC or a compiler fix; future dependency changes need to
maintain the guards. No compiler or kernel change.

Remove optimizer-only operand fields and preparsing when the native
optimizer is disabled; use the existing phase1 membership tables in the
layout-only stage without changing persistent context ABI. The old
host/legacy native/direct builds remain available. Native phase2
shrinks by 82 initialized words relative to the preceding baseline.

## Final build

`make native-overlay-objects-v1` builds a resident image with placeholder
manifest and four DOBJ stage objects. `make native-overlay-check-v1`
runs the existing strict DOVL01 packer gate. It currently MUST fail,
because layout does not fit. No final executable or installable bundle
is emitted. The ordinary native target and installed command are
unchanged. Use a fresh versioned native build directory for changed
window size or toolchain inputs.

All counts are decimal 36-bit words, measured with KCC -Pgnu99 -O
-x=pdp6 -m=gas, DAS -F -C and DLINK at fixed logical addresses.

| Component | TEXT | DATA | BSS |
| --- | ---: | ---: | ---: |
| Resident stage | 1776 | 17 | 12747 |
| Layout | 14098 | 0 | 0 |
| Output preparation | 1903 | 0 | 0 |
| Encoding | 11643 | 0 | 0 |
| Finalization | 1559 | 0 | 0 |

BSS includes the 11776-word reserved overlay window and 971 words of
persistent state/buffers. Fully linked resident: 2410 image words,
12747 BSS, 1024 reserved stack, 16 low logical words = 16197 before
rounding, 16384 rounded. This is a static upper-bound planning window,
not a physical RAM acceptance result: it leaves no allocated page
for additional attributable kernel/transient costs. Layout exceeds
the window by 2322 words; encoding fits by 133. Reserving one
additional 1024-word page would reduce the planning window to 10752;
layout would exceed it by 3346 and encoding by 891. Rebalance using
physical measurements, not by relaxing the 16K gate.

All four final overlays individually link against the same resident
map and pass DXR validation with TEXT only, no DATA/BSS and zero
runtime relocation bits. Their analysis DXRs are not runnable
standalone executables. The complete packer rejects layout length
14098 outside capacity 11776, as intended.

| Existing native image | Initialized image | BSS | Stack-inclusive words |
| --- | ---: | ---: | ---: |
| Launcher | 378 | 0 | 1402 |
| DAS1 | 16333 | 839 | 18196 |
| DAS2 | 14095 | 641 | 15760 |
| Direct single-image reference | 21132 | 971 | 23127 |

## Qualification

The testkit directory
tests/validation/das-stage-reference-20261206-v1 compiles the original
native phase pair, direct native reference and all five new stage
translation units with a host monitor and stage-dispatch mock.
All 26 DXR/DOBJ/DOBJ3 cells are byte-identical across the three
paths (52 comparisons). ASCII7 and S6REC, macro/iterator, forward
assignment, literals, sections and 600-symbol source are covered.
Successful scratch cleanup passes. The host mock keeps stage code
simultaneously mapped; this is not target overlay execution.

Host fast DAS regression suite passes. Final KCC builds for legacy
native and direct reference, resident placeholder and four stages
succeed. DXR validation passes; complete bundle size gate fails
intentionally. Numeric native diagnostic line codes can move with
source changes; the full native diagnostic/negative matrix is not
yet qualified. No new native guest run, performance, stack or
physical high-water measurement. The previously accepted loader
itself remains unchanged; no installation or commit.

Evidence:
/home/theseus/tmp/das-segment-20261206-v1.rmPRLI
Final native build: final-native-v1.
Host differential evidence: HOME/tmp/das-stage-reference-20261206-v1.dT90jd.
Baseline source SHA256: 484597cb8f0970596019799fd8a26cad940ad3a6c2b6fba968318a78bcdff21f.
Final source SHA256: 7c130b06562d7e0490b9f0d57beef93b68d768c72a5917520c868999b766d5f1.

## Next partition decision

The hot path must not reload the layout overlay for every source
statement. Source closure analysis identifies cold macro materialization,
macro argument/definition parsing, repetition-end scan, iterator
materialization and iteration-value processing as candidates. Their
recursive callers and all live pointers must be audited. Prefer
grouped, coarse calls that return to resident code; if a child overlay
is needed while a parent continuation is live, reload and verify the
parent before returning to its saved PC, or terminate on failed restore.
The existing V1 loader deliberately rejects such nested calls; a
separate bounded child-return design and fault tests would be needed.
Do not enable it implicitly or allow an overwritten code/data pointer
to escape. Do not remove macro semantics or reduce supported limits
merely to satisfy the size gate. Further shared-table and native parser
compaction are also candidates.
