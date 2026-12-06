# DAS V6: phase-live storage reuse

2026-12-06. First completed P2.1 experiment following the historical
MIDAS storage-lifetime findings. Scope: native PDP-6 SIMH/D6FS.
V5 remains the frozen semantic and memory reference.

## Design

The fixed window is 10400 words. Eight include paths require
206 words at four native characters per word; reserve 208 words
at the end of the window. The main input path is in the resident
job. Layout (payload 0) and its cold leaf (payload 4) are limited
to 10192 TEXT words, so reloading either cannot overwrite live
include paths. All stage compilations receive the same window and
tail constants. The packer applies explicit per-payload live-tail
limits in both build and final verification. The build directory
name encodes window and tail. The trusted resident manifest
continues to bind exact payload lengths and checksums; loader
behavior and DOVL01 format are unchanged. Later overlays may
overwrite the tail after layout returns.

The 400-word expansion-frame array is combined with the 64-word
output queue in a union; output begins only after layout returns
and all child calls unwind. Neither the repetition/IR packed
record buffer nor the phase-line/literal buffer aliases pending
output. No source-language limit is changed.

## Linked sizes (decimal words)

| Component | V5 | V6 |
| --- | ---: | ---: |
| Linked resident image | 2476 | 2476 |
| BSS incl. overlay window | 11775 | 11479 |
| Window | 10400 | 10400 |
| Reserved stack | 1024 | 1024 |
| Origin | 16 | 16 |
| Logical extent | 15291 | 14995 |
| Rounded user allocation | 15360 | 15360 |
| Directly owned peak | 15688 | 15688 |

BSS shrinks 296: old include paths 232, output queue 64.
Layout TEXT 10105 (-6); prepare 1905, emit 10379, finish 8562,
cold 10004, setup 1134. Layout has 87 words before its protected
tail, cold has 188. Window base 005564 octal; bundle 42117 words.
All six payloads remain TEXT-only. The first 1K allocation
reduction still needs 659 logical words. No measured physical
allocation reduction or speedup is claimed.

## Qualification

Plain SIMH stress 63/63 including combined eight INCLUDE,
eight REPT and eight macro levels, eight iterators, reader
resumption, concurrent jobs and controlled errors. Instrumented
SIMH installed command 28/28, 14 observed process exits:
15360 VM, 15688 direct owned peak, max stack 778/1024, bad=0.
Test-only poison variant overwrites both dead regions after
successful layout and before preparation. All 28 installed
command regression probes pass. Two packer verification
negatives reject a 500-word protected tail for payload 0 or 4.
The candidate and final regular native build are byte-identical.
Host executable is byte-identical to V5
(SHA256 5b374c140a4173684d798d829660fc451bc18625a33f6a6a26a15197b9e913ac).
No new full host, TSFS/DTFS, MEMFS, or other simulator qualification.

Kernel basis: clean DAIMOS 5ddb81d3 with the previously qualified
D6FS packaging changes; concurrent DAIMOS/DSH work is not included.
First experiment build failed because Makefile became the first
compiler input; corrected prerequisite order before successful
build. No compiler defect established. No installation in the
shared toolchain prefix and no git commit.

## Evidence

/home/theseus/tmp/das-lifetime-20261206-v1.t8mnKT
stress-v1/guest-v1/run/results.tsv
regression-v1/guest-v1/run/results.tsv
poison-regression-v1/guest-v1/run/results.tsv
tail-negative-0.log, tail-negative-4.log
final-build-v6.log
Testkit: tests/validation/das-lifetime-20261206-v1
Final SHA256:
- das.c: 796d1bae58a0583284db22545204e2a670e3ba21d882f47e46d7464c1ea822cf
- das_overlay_pack_v1.py: 0e14c19bc5a466c401ae1d793cee9a2dd9a97fa5ac0dfb588d3a43549d51c56a
- das.dxr: 0c632d5d2775a7b2e64e68df55901b0a26f4de67d19768b646a60d30fa542c32
- DOVL01: 09591934ad8560b4d89b6b8a057abcfc713949973a0c86d4a982f14a70461626
