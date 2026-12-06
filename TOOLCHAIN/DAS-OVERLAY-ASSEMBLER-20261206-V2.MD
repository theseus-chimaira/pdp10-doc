# DAS native overlay assembler V2
2026-12-06

## Completed scope

A runnable experimental DAS executable and DOVL01 word-file bundle
now build from the repository. The native process has one resident job
and asmctx, one fixed logical BSS overlay window, four sequential
stages and one cold layout child. No phase EXEC, second window, new
kernel syscall or runtime relocation. The ordinary installed DAS
launcher/phase pair is unchanged. This is native functional acceptance
on a clean DAIMOS reference, not production or physical RAM acceptance.

Build with make native-overlay-bundle-v2 PREFIX=$PDP10_PREFIX.
The versioned output directory is printed by the target. It contains
das-overlay-v2.dxr, the map and overlays/DOVL01. The packer verifies
the static 16K gate, pure fixed-base TEXT payloads, and exact resident
relink. Failed attempts publish no executable/bundle pair. Default
window 11424 words; object directory incorporates the capacity.
The experimental executable opens the matching trusted word file at
/OPTION/BASE/LIBEXEC/DAS/DOVL01. No install rule was added.

## Layout cut and call contract

Layout keeps opcode/macro detection, ordinary line processing and
recursive source traversal. The cold leaf handles macro definitions,
invocation preparation after successful lookup, whole-body macro
materialization, skipped macro bodies, repetition capture/end scanning,
iterator specifications and value traversal, and iterator substitution.
The no-backslash iterator fast path copies the line locally. Ordinary
non-macro, non-iterator statements do not switch overlays. Literal
emission is now part of the final stage; the location consistency
check still follows literal emission before output finalization.

All cold-call blocks are typed stack structures. Source reader state,
FILE table, line buffers, symbol and literal state remain resident
or on the live stack. The three source-reader callbacks (ASCII7,
S6REC and word input) are resident so cold body capture does not
invoke overwritten parent text. Cold code is a leaf with respect to
overlay switching, not necessarily with respect to ordinary C calls.

The explicit das_overlay_child_v1 API permits exactly one live parent
and one leaf child. Ordinary call/open/close still reject a busy loader.
Before returning into the parent, reload and verify its original image
if the child replaced or invalidated it. On a pre-write child error,
the already active parent can remain published. On failed restore,
print OVL and terminate with status 126; never return into a partially
overwritten window. Do not retain pointers into evicted text/constants.
No general arbitrary nested-call support or asynchronous callback
support is claimed. The loader assumes trusted installed code.

## Measured sizes

Decimal 36-bit words, KCC -Pgnu99 -O -x=pdp6 -m=gas, DAS -F -C,
DLINK fixed logical origin 020.

| Component | TEXT | DATA | BSS |
| --- | ---: | ---: | ---: |
| Resident stage | 2076 | 17 | 12395 |
| Loader object | 517 | 0 | 0 |
| Layout | 11292 | 0 | 0 |
| Preparation | 1903 | 0 | 0 |
| Encoding | 11280 | 0 | 0 |
| Finalization | 9068 | 0 | 0 |
| Cold layout | 6390 | 0 | 0 |

Manifest 24 words; bundle 39957 words; window starts at 007315
(octal), capacity 11424. All five overlays fit. Linked executable
2802 initialized words + 971 persistent BSS words + 11424 window +
1024 reserved stack + 16 low logical words = 16237 before rounding,
16384 after rounding. Largest payload has 132 unused window words.
The rounded extent leaves no spare page for attributable kernel
allocations. Physical RAM acceptance, actual stack and transition
high-water are NOT established. No swap/paging exemption.

Legacy native DAS1 now has 16384 initialized words (+51 relative
to the preceding split) and 18247 including BSS and reserved stack.
Direct reference has 21187 initialized words (+55), 971 BSS and
1024 stack. DAS2 remains 14095 initialized, 641 BSS, 1024 stack.
Legacy size regressions are not accepted as production improvements.

## Qualification

- Seven actual PDP-6 SIMH loader CPU fixture cases pass, including
  full-window child replacement, rejected recursive/ordinary calls,
  corrupt payload/directory/header, truncation and deliberately
  corrupted parent backing after the initial transfer (exit 126).
  The CPU fixture uses a mock monitor, not DAIMOS file I/O.
- Legacy host loader failure/publication tests pass with new mock
  exit/writechar veneers. Host fast regression and SIXMD check pass.
- The six separate native translation units with host monitor and
  dispatch mock match the frozen legacy phases and direct reference
  in all 26 cells (52 byte comparisons), including successful scratch
  cleanup. The mock cannot prove replacement or physical memory.
- Clean DAIMOS 5ddb81d3 full guest, actual native overlay load and
  execution with real filesystem I/O: five assembly cells and five
  independent word-for-word file comparisons pass (STATUS:0).
  SIMPLE ASCII7 DXR, MACROS S6REC DXR, LITERALS ASCII7 DOBJ,
  FORWARD S6REC DOBJ, WORD36 S6REC DOBJ3. Writable /TEMP works on
  this reference. The independently rebuilt repository executable
  and bundle are byte-identical to the guest-tested pair.
- No current dirty-DAIMOS guest qualification, full negative
  assembler matrix, worst-depth stack or physical memory trace.
  The previous dirty build was blocked by the DSH image gate.
  That checkout was not changed or qualified here.

Tests: daimos-testkit/tests/validation/das-overlay-child-20261206-v1
and das-overlay-assembler-20261206-v1. The latter includes host
differential, independent fixture generation and guest comparison.
The guest runner accepts OVERLAY_EXE, OVERLAY_BUNDLE, FIXTURES and
WORK explicitly. Existing loader test remains compatible.

## Remaining work

First obtain physical attribution and stack traces, then reduce
both hot overlays and resident state to leave sufficient headroom
(ideally at least one additional 1024-word page, subject to measured
kernel cost). Measure reload counts, disk words and execution time:
cold macro/iterator calls replace and restore a large parent image;
literal-heavy and macro-heavy workload costs need qualification.
Do not enable default installation until the full 16K physical gate,
full native regression matrix, preemption, backing lifetime and
failure cleanup pass. No KCORE change, installation or commit.

Evidence:
/home/theseus/tmp/das-child-overlay-20261206-v1.FaNEQF
Final repository build:
/home/theseus/tmp/das-child-overlay-20261206-v1.FaNEQF/final-native-v2/overlay-v2-11424/bundle-v2.10lvvw
Guest results: candidate-v1/guest-v1/run/results.tsv.
Host differential: host-differential-v1.log.
Host fast: final-fast-v3.log.
CPU loader: cpu-v1.
Final source and image SHA256:
das.c: 057b1dde830b871062a67964ea9ccd8f7db366a0d2d0d1bf2bb8bcd2d887470c
das_native_runtime.h: bda1ecef6b608f3254a1b33ebe4a2dbd0e94ef2718ef668403a8e91f6e7aa464
das_overlay_v1.c: c952376e9327efcabd6606b82dfb2a4e5cfb4a3368b726561c6b555cc82294d0
das-overlay-v2.dxr: a5a02ab79851ad063cd7d88dd0c48ecd8c7a50e897dd733f86efdac8d61516b5
DOVL01: da36180b88b57194110a35a40220b25033d12e167d6ab5c2df444e0b4f1c24fe
