# PDP-6 compositional ordinary integer word timing

Date: 2026-12-03. Testkit commit 84f26b95.
Extends P10PERF-PDP6-PRICE-EA-20261203-V1.MD.

## Model

tools/derive-pdp6-word-price-v1.py composes the existing effective
address, carry propagation and memory occupancy references with
the fetch, execute and store paths for ordinary integer word
instructions. No measured sample value is a model input. The
scope remains executive mode, core code, one private Type 161C
noninterleaved core bank and Type 162 fast accumulators, using
AAP revision 8bb0fea. Times are nominal logical ticks, not
physical hardware calibration.

The address reference supplies E, FT0 time and core availability.
The instruction model then schedules the required AC read (plus
100 ticks to the next fetch step), optional E read, arithmetic,
and the selected memory/AC results. Ordinary execution costs
301 ticks; compare, skip and bit-test paths cost 1000 ticks before
arithmetic and result stores. Read-modify-write uses the existing
cycle's second call (265 ticks), not an independent core write.
An ordinary AC writeback adds the 100-tick store transition
and 420-tick fast memory write. MOVEM/MOVSM/MOVNM/MOVMM use
the independent write path. Self forms of the transfer and
halfword families omit the destination AC fetch and suppress
AC writeback when AC=0. SKIP/AOS/SOS likewise omit AC writeback
when AC=0.

ADD/SUB add 165/365 ticks plus the previously validated carry
extra; CAI/CAM use the SUB arithmetic path. For a single carry
input with n trailing one bits, increment costs max(65,50+20*n).
Negation adds a 100-tick complement and increments the
complemented word. Decrement adds both 100-tick complements.
MOVM only negates negative inputs. Immediate operands are the
resolved 18-bit E, not arbitrary 36-bit words. Because the core
availability persists across EA and instruction fetch/store
paths, arithmetic or addressing overhead can be hidden by
memory occupancy; independent additive constants are not exact
in all configurations.

## Verification

The model reproduces 9136 previous word and logical-address
samples and all 3920 existing ADD/SUB carry samples (including
reconstruction of the original deterministic PRNG sequence).
The independent C result probe test-aap-price-word-v2.c covers
all 257 encodings in the supported families. It uses full-width
operands, carry sweeps, signed boundaries, fast/core operands,
optional AC0 writeback, and six effective-address paths. These
include full-width indexing, fast or core indirect pointers,
and mixed two-stage indirect chains. The representative inputs
exercise all six paths; the rest of the carry sweep rotates
through the six paths. The probe checks result and preserved
words plus the next PC independently of the timing model.

| Family | New intervals |
| --- | ---: |
| MOVE / MOVS | 1080 |
| MOVN / MOVM | 3780 |
| EXCH | 120 |
| ADD / SUB | 2940 |
| CAI / CAM | 5040 |
| SKIP | 1920 |
| AOS / SOS | 13440 |
| Boolean | 6720 |
| Halfword | 8640 |
| Bit test | 5760 |
| Total | 49440 |

All 62496 old and new intervals agree exactly. The registered
enabled test-aap-price-word-v2.sh reproduces the extended
manifest byte for byte and validates both old and new samples.
The checker rejects a wrong tick, missing key and duplicate key.
Script ownership: 682 scripts, zero issues.

Manifest: PDP6-WORD-PRICE-20261203-V1.tsv
SHA256: 2319157e6c2453324ec2bf8b1a7738703baf66395745a3f31626e13b49fe7376

Evidence: HOME/tmp/pdp6-word-model-v1.5SyOSYDi.

## Coverage gate and limits

audit-pdp6-gcc-price-forms-v5.py adds this model and manifest
to the existing v4 evidence. All 1324 ordinary fixed forms
remain sampled; all 32 special mnemonic cases remain formula
validated within their domains. The cumulative direct sample
count is now 558399 (including overlaps among suites). Report-only
passes, strict deployment still returns 1. The 257 word opcode
encodings are broader than the GCC eligible mnemonic inventory,
not an additional source reachability claim.

Arithmetic flags are not independently validated by this probe.
General operand aliases, cyclic indirection, user-mode
relocation, interrupts, arbitrary memory configurations and
unrepresented exceptional behavior remain outside the scope.
This is finite model validation, not exhaustive enumeration of
all possible 36-bit inputs. The host model is not yet a GCC
cost consumer. No production compiler/emulator or installed
binaries were modified; preexisting compiler correctness work
was preserved.

Next: static floating ADD/SUB timing, then actual compiler
cost integration, source/runtime reachability, and clean-build
regression/deployment. Continue PDP-6 before KA10.
