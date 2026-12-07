# PDP-6 GCC runtime conversions and pair operations (F4, v85)

2026-12-04. CLOSED for the canonical finite PDP-6 domain. Keep the
canonical 62-bit D-compatible storage and both existing integer ABIs.

## Implementation

The bare-target DF-to-SF truncation pattern previously discarded the
entire continuation word. Replace it with __truncdfsf2, a separately
extractable libgcc1 member. Decode a negative packed value by exact
71-bit negation; ignore the redundant continuation sign bit. Compare
all 35 discarded bits with halfway, rounding ties to even. A retained
fraction carry increments the exponent and reinstates normalization;
rounding past maximum finite magnitude saturates, as in F3 constant
conversion. SF-to-DF remains exact sign-copy extension. Legacy non-bare
and G-format conversion paths are not changed by the helper selection.
The header default must be conditional because none.h precedes pdp10.h.
Both ABI archives contain the same 23-word text (including literals),
zero data/BSS, no local stack allocation and no external dependencies.
AC1:2 input, AC1 result, AC3 scratch. One call return word, no subcalls.

Unsigned QI/HI to SF/DF formerly used FSC alone, which scales the
exponent on Type 166 without normalizing the fraction. Mask unrelated
upper bits, set exponent 0233 with TLO 0233000, then FADRI 0. This
normalizes exact nonnegative narrow values, including canonical zero.
DF also clears the low word. SF sequence three words, DF four words.
Existing exact unsigned DI helpers are selected directly in bare
native71 as well as raw72; no signed conversion and floating rescale.
No runtime code duplication for this selection change.

Existing pair movement, sign-copy extension, comparison, negation and
absolute value pass the focused tests without new lowering changes.

## Qualification

| Test | Result |
| --- | ---: |
| Native integer conversion runs, both ABIs O0/O1/O2/Os | 752/752 |
| Native integer conversion observations | 143048 |
| Native DF pair operation runs, 613 distinct pairs | 160/160 |
| Native narrow/widen/folded cast runs | 224/224 |
| Base narrow/widen/folded cast runs | 224/224 |
| KA10 narrow/widen/folded cast runs | 112/112 |
| KI10 narrow/widen/folded cast runs | 112/112 |
| Direct narrowing helper calls with ABI/link replay | 6856/6856 |
| Ordinary compact regression runs | 48/48 |
| Base integer conversion O2 controls | 188/188 |
| KA10 integer conversion O2 controls | 94/94 |
| KI10 integer conversion O2 controls | 82/94 |

Narrowing uses 857 distinct finite values, 1714 physical patterns with
both states of the continuation sign. Covers exact ties, sticky,
exponent boundaries, zero, sign and exponent carry. Direct tests check
callee-saved accumulators and stack pointer, exactly one archive member
extracted, independent DOBJ/DXR reconstruction. Pair tests include six
relations and zero relations, negation, absolute value, indexed loads
and stores, same-element swaps, six live DF args across a separate
call. Integer tests cover signed/unsigned QI/HI/SI/DI, all power-of-two
boundaries, rounding neighbors, unrelated narrow upper bits, and finite
representable reverse casts. Both integer ABIs and four opt levels,
AAP and private qualified SIMH v67 for native tests. Paired native
DXRs identical. No physical hardware test or timing claim.

The original word-truncation path fails all 16 directed baseline runs.
The original narrow FSC path fails five O2 batches (178 passing guest
runs before skipping the second emulator for each failed batch).

## Separate KI10 finding

The later hardware signed SI-to-DF path (ASHC/TLC/DFAD normalization)
produces 576400000000:000000000000 for integer -1 in installed KI10
SIMH, rather than the canonical copied-sign pair
576400000000:400000000000. Minimal v78 and v83 source assembly is
byte-identical and yields the same words. This is a pre-existing
representation discrepancy; 12 O2 integer batches fail. Investigate
historical hardware low-word sign semantics and the compiler ABI
contract in later CPU work. Do not change simulator or mask the oracle
without this investigation. The narrowing helper itself correctly
ignores the redundant sign and passes both physical variants.

## Reproduction

Permanent pdp10-testkit scripts registered manual:
- tools/test-gcc-pdp6-df-narrow-v79.py (also --direct and --arch)
- tools/test-gcc-pdp6-df-pairs-v81.py
- tools/test-gcc-pdp6-int-float-v82.py (also --arch and --opt)

Ordinary semantic matrix: tests/semantic/regression/
gcc-pdp6-conversion-rounding-v84.c, PDP6/base and KA10/KI10 qualified
GCC columns. Script ownership 747 scripts, inventory 2698 matrix
sources, 601 special entries, zero issues.

Private prefix HOME/tmp/pdp6-task-f4-v79.y97ADECY/prefix-v85.
cc1 (v83) SHA256:
1bf9141bd530d6d30902196c6a0c6bac72f1062fd1d3a24ada9c9b0898dafeb4
Native71 libgcc SHA256:
01cf5dfdf4331a0cd3145dff591ac45ba8dff22f5b4eee3c4c8ea2b6c4a69f14
Raw72 libgcc SHA256:
1088f597c953a40729df2755bb257882d195f0aefbc1ead3ed8de0e7260c559c
All other archive members unchanged from v78 (56/54). Private archive
construction replaced only the narrowing member; full clean standard
build/install validation remains F9.

Evidence under HOME/tmp:
- gcc-pdp6-int-float-v82.f2i7hn32 (native full matrix)
- gcc-pdp6-int-float-v82.4s90bwzh (base), .3s9yegfi (KA10), ._wmushuv (KI10)
- gcc-pdp6-df-pairs-v81._gt_9xvx
- gcc-pdp6-df-narrow-v79.zx_fuv54 (native), .0o8atanj (base)
- gcc-pdp6-df-narrow-v79.618b4dj_ (KA10), .ru8tgdgo (KI10)
- gcc-pdp6-df-narrow-v79.2dw545zi (direct)
- pdp6-f4-smoke-v85.216yyCKV (compact regression)
- pdp6-f4-smoke-v84.kbw31PyK (KI10 baseline witness)

F5-F9 and G remain open. No production installation, commit or push.

## F8.2 follow-up (v114)

Bare __fixunsdfsi now shares the existing 40-word signed conversion
member, eliminating the old generic DF subtraction and comparison
closure. Defined unsigned conversion domain verified. No change to
signed body, ABI or arithmetic routines. See
GCC-PDP6-CONVERSION-COST-20261204-V114.MD.

## Erratum (v225)

The historical FADRI 0 conversion is incorrect on Type 166: opcode
0145 is FADRL, reads AC0 and writes AC+1. Old compiled code fails
with nonzero AC0 on both models. See
GCC-PDP6-NARROW-FLOAT-REPAIR-20261206-V225.MD for the corrected
architecture-specific sequence and sampled costs. The original
evidence is retained, not an acceptance of the old conversion.
