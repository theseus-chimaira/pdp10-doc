# PDP-6 effective-address timing model

Date: 2026-12-03. Testkit commit 0037e48a.
Extends P10PERF-PDP6-PRICE-TRANSFER-20261203-V2.MD.

## Model

The host reference tools/derive-pdp6-ea-price-v1.py composes
effective-address calculation with the existing static memory
and carry model. The input is a finite sequence of address
fields in execution order, with an optional full 36-bit index
word and an indirect bit for each stage. An index word of zero
is distinct from the absence of an index register. The address
result is the low 18 bits; carry propagation through the full
36-bit sum still affects completion time.

In the executive-mode, core-code fixture, initial address
decoding reaches AT1 at tick 3150 after IT0. Each indexed stage
adds 645 ticks plus the established carry-extra formula. Each
indirect stage reads the addressed word using the existing
fast/core memory model, then adds 200 ticks for address decode.
The model retains core-bank availability across all stages and
returns it to the caller along with E and the FT0 timestamp.
Thus a subsequent operand access can overlap or wait for the
previous core cycle; costs cannot always be added independently.

The witness instruction paths are MOVEI (FT0+821), MOVE
(operand read followed by 821), MOVEM (write requested at
FT0+781), and ordinary JRST AC0 (FT0+1000). The core memory
model determines the completion time of each read/write.

## Verification

The independent C probe test-aap-price-ea-v1.c checks effective
addresses, result words, preserved data and next PC. It uses
the existing AAP revision 8bb0fea, one private noninterleaved
Type 161C bank and Type 162 fast accumulators. The direct cases
exercise carry lengths 0 through 36, 128 deterministic random
index/address pairs, index registers AC2 through AC17, and
non-indexed instructions with nonzero AC0. The chain matrix
includes all fast/core pointer residence combinations at depths
0 through 6, three index-use patterns and ten full-word index
patterns. It exercises MOVE, MOVEI, MOVEM and JRST. Index and
pointer cells are distinct from destination and code cells.

All 26853 IT0-to-IT0 intervals and all 26853 independent FT0
timestamps match the formula exactly. The registered regression
reproduces the manifest byte for byte. Wrong stage ticks, missing
and duplicate records, and invalid path inputs are rejected.
Script ownership: 679 scripts, zero issues.

Manifest: PDP6-EA-PRICE-20261203-V1.tsv
SHA256: 42046add77f5f8bb6e129edf3413b9feb44255223741beaf2224d955c782499b

The manifest includes an internal stage row for every instruction
row. The stages are not counted as separate instruction intervals.
The cumulative direct sample count is now 508959, including
overlaps between test suites.

Evidence: HOME/tmp/pdp6-ea-model-v1.wszDRtl5.

## Gate and limits

audit-pdp6-gcc-price-forms-v4.py verifies the new model and
manifest in addition to the v3 checks. The report-only gate
passes; the strict deployment gate returns 1. All 1324 ordinary
fixed-address classes remain sampled; all 32 special mnemonic
cases retain their fixed-domain formula validation.

This is a finite validation of a compositional EA model, not an
exhaustive enumeration of all 36-bit operands. Cyclic indirection,
operand aliases, user-mode relocation, interrupts and other
memory configurations remain outside this fixture. Timing is
nominal logical ticks, not physical hardware calibration.

No production compiler or emulator changes were made. GCC still
uses the v6 cost adapter and its conservative address estimates.
The new model is a host reference, not a GCC cost consumer.
The existing uncommitted compiler correctness work is unchanged.
Next: ordinary instruction operand-dependent timing, floating
ADD/SUB pricing, GCC cost integration and reachability/deployment
validation. Continue PDP-6 before KA10.
