# PDP-6 GCC signed symbolic packed word addresses (v201a)

## Defect and repair

The v200b packed-word splitter discarded the byte selector but kept
the unsigned low 18-bit symbolic displacement. The common word
address printer likewise masked symbolic addends without restoring
their sign. For the valid local signed displacement -1 this
produced symbol+0777777, rejected by DLink's checked RH18 relocation.

Restore the signed 18-bit displacement in both the early packed
store normalization and the common word address printer, using
the existing signed local pointer initializer convention. The
extended-address path, linker overflow checks, instruction patterns,
ABI and runtime are unchanged.

## Qualification

Inject actual packed FIELD_DECL metadata and symbolic addresses at
the real movsi expander. The old v200b negative control produces
symbol+0777777 and fails with RH18 relocation overflow; no image
is executed. The new compiler emits symbol-1 and links correctly.

Twelve candidate configurations: base/PDP-6, native71/raw72 and
O0/O2/Os. Each contains 48 variants: three field residuals, plain
word symbols or three local byte selectors, and offsets -2, -1,
0, +1. Six source words per variant; independent physical word
oracle verifies both modified words and all surrounding words.
12 independently replayed DXR/map links, 24 fresh AAP/SIMH passes.
These are synthetic producer tests, not proven natural C producers.

All 700 historical C configurations and all 12 v200b synthetic
split configurations recompiled to identical assembly; retain
1424 guest results after checking actual historical artifacts.
20 runtime archives / 263 members source-rebuilt identically,
72 G3 objects and six generated tables remain identical.

## Boundary

Candidate: HOME/tmp/gcc-packed-symbol-v201.EWt3mEDi/prefix-v201a.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-SYMBOL-FINAL-20261206-V201A.json.
SHA256: d4d9aa8d3847900a6fda0c3ebbb6cbea9c942757c24a2f599db4484d9461e7fc.

The symbolic qualification covers small signed offsets, not every
large local displacement or later processor configuration. Exact
price joining was deferred in favor of correcting the reproduced
relocation defect. Natural late split/derived-address reachability,
remaining pair/volatile domains and G2/G5-G7 remain open.
No new RAM/speed claim, production install, commit or full cross-CPU
sweep. DAS size deferred. source_complete=false, deployment_ready=false.
