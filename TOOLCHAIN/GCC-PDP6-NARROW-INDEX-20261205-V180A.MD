# GCC PDP-6 indexed narrow scalar store pricing (G5a3d2, v180a)

The previous compiler recognizes indexed scalar QI MOVEM and
HI HRRM stores but does not price them consistently with their
word-addressed output. Some QI expressions are priced as byte
operations; the indexed HI and complete pattern prices are
unknown. Add a shared narrow-index helper to pdp10.c, invoked
through the existing v174 scalar-store helper by both cost hooks.
No MD, predicate, instruction-selection or runtime change.

New numerical scope: nonvolatile QI/HI scalar memory with
actual VAR/PARM/RESULT integer declaration of matching precision,
known zero MEM offset, at least mode-width alignment, plain
nonzero index register or register plus bounded integer Y, and
existing memory operand and scalar predicate acceptance.
Use the word printer convention of the actual MOVEM/HRRM
templates, rather than the byte pointer address model.
Keep all direct-symbol prices unchanged. AC0, memory-held
pointer, symbolic indexed offset, absolute and encoded pointer
forms receive no new prices. Missing metadata, field declaration,
wrong precision, nonzero or unknown offset, inadequate alignment
and volatility are excluded from the new path.

| Instruction | Plain indexed | Worst carry indexed |
|---|---:|---:|
| QI MOVEM | 5650 | 6031 |
| HI HRRM | 8216 | 8296 |

Core-bank overlap uses the existing 781-tick MOVEM write and
480-tick halfword read schedules. These are nominal core-target
envelopes with fast ACs and a single noninterleaved bank.
Independent word model validates 62496 samples and 192 additional
indexed EA bounds. The known-Y carry model does not assert that
the longest carry necessarily resolves to a core address.

## Qualification

2112 recognition and price records per compiler: 11 addresses,
2 modes, 8 metadata variants, 12 profiles (base/PDP-6,
O0/O2/Os, native71/raw72). Exactly 48 positive records gain
the expected prices in both hooks, 2064 unchanged. Recognition,
scalar classification and explicit alignment checks unchanged.
The metadata probes are synthetic; their acceptance does not
prove that every form is naturally produced in a C compilation.

120 exact image/map links and 240 AAP/SIMH runs PASS.
All 120 prior assembly/object/image/map identities retained.
All 20 archives and 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
568 MD definitions, 563 generated rows, 64 profile states and
six generated tables unchanged. Two retained-evidence audits
match each price, semantic and G3-rebase manifest. No new
dedicated guest fixture for every synthetic EA, and no new
v176a frame matrix or v177 provenance replay.

No measured speed or RAM improvement. Indexed preserving field
stores, uncertain metadata and symbolic-indexed or indirect
narrow store prices, general fallback reachability, and other
G2/G5 domains remain open. G6-G7 open. No install or commit.
DAS size deferred. source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-narrow-index-v180.fW240mdt/prefix-v180a
Saved old backend: before-v180-pdp10.c in the same work root.
Final manifest: PDP6-GCC-NARROW-INDEX-FINAL-20261205-V180A.json.
SHA256: 1db67a1bc3a572873553b4f6ddfe06074223d466545b85e5ab5a844562ff6c7c.
