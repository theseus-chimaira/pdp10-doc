# P10OBJOPT PURE production rebase V106

2026-12-12. Adopt integrated V385 (DAIMOS 9c4861c3) as the current
reference. Do not apply V105's fixed reserve to this different heap
layout. V105 remains a statically checked historical experiment.
V385 already discovers the entire APR alignment gap from exclusive
BSS end and the initial BRK floor, keeping the 1024-word stack.

## Exact production corpus

Capture the existing V378 layout without deleting its temporary
generated frame objects; no change to the transformation or link
recipe. The actual V385 production DXR and map reproduce byte for byte.
SHA256 53c94a4c747573ebd984487bdd18aaa70d4ae114aa43a59a0108f5023e08e0f7.
The link discards two unused objects (50 TEXT words); two fold rows
refer only to a discarded donor. Removing these objects and rows
reproduces the same DXR/map. There are 32 retained source/object pairs,
all independently reassembled exactly. Existing P10OBJOPT V80 exact
selection produces the same 42 effective folded words and the same
DXR. No additional gain from folding selection alone.

Reuse V104 analysis. 10056 confirmed instructions, 32844 adjacent
sequences, 176 syntactic rule hits, 34 positive outline groups and
14 role collision groups (93 occurrences). Whole-group disjoint
projection, not semantic admission: outline 42/4/0, role 117/70/24,
combined 159/74/24 words at zero/one/two added words per site/donor
respectively. Current native tools not recensed in this stage.

## Replay of previously investigated immutable literal pools

Reapply V71c numerical frame descriptors and the eight constrained
V72 constant spellings with DAS-derived encodings, exact source
bindings, versioned labels and ordinary PURE linking. No arbitrary
object byte edits. 14 frame constants, 8 other constants, 208 rewritten
references in the combined variant. Preserve the final zero-size
heap marker and normal source-derived stack/heap layout.

| Variant | Image | BSS | Effective folds | APR heap | PURE skip |
| --- | ---: | ---: | ---: | ---: | ---: |
| V385 |10487|83|42|678|10496|
| Frame |10461|83|45|704|10368|
| Constants |10479|83|42|686|10368|
| Both |10453|83|45|712|10368|

All remain 12KW initially. Exact and all three alternatives pass
DXRCHECK and PURE marker checks. Combined SHA256
e6c3e4173c6ea0e30cae500a42ca056fd29f692ced83ff732fb4b4ccefcefbe7.

## Actual pressure observations

Reuse V74/V104 read-only observer on frozen V385 kernel/media
(307f9417317a0f359c85694ea33a702e1173b0959e32d8b2e81372ba570917f0).
Derive kernel addresses from its linked map, check PROC_WORDS,
PROC_BRK_OFFSET and U-area flag fields, bind 40 signature words
per exact DSH image. No new verifier or policy. Disable stale
allocator-specific and physical accounting hooks. Existing depth
and swap probe payloads, private media, 96KW PDP-6 SIMH.

| Variant/profile | Pass | VM peak | BRK max | Max SP |
| --- | ---: | ---: | ---: | ---: |
| V385 depth |12/12|14336|13572|11990|
| V385 swap |11/11|14336|13515|11812|
| Both depth |12/12|14336|13536|11990|
| Both swap |11/11|14336|13478|11812|
| Both profile |56/56|12288|12288|11664|

Reference 23/23, candidate 79/79 PASS; zero invalid BRK/stack range
markers. Observer lifecycle counts incomplete (1/0 in pressure runs,
26/25 in candidate profile). Peaks are observed logical VM at matched
user fetches, not physical peak or universal workload proof. No new
timing or allocator fragmentation measurement. Compared with V100's
historical 13KW pressure peak, V385 reaches 14KW; kernel, layout and
swap fixture differ, so this is not an isolated causal A/B comparison.

The 34-word linked reduction decreases BRK maxima by 36 and 37 words
on the matched V385 tests, but does not reduce the 14KW VM peak.
PDP-6 PURE omission is sector-rounded (0200 words), using
(text+origin)&~0177 from vm_pdp6_pure_range_v1604.h. All three
variants cross a boundary. At 12KW, the theoretical retained suffix
increases from 1792 to 1920 words; at 14KW, from 3840 to 3968.
Geometry only, not RAW DROP or restore proof. Do not integrate
the smaller candidate blindly: resident VM, BRK and retained
suffix are different objectives.

## Next priority

Current V385 depth BRK excess 1284 words; pool candidate 1248.
Even the optimistic enumerated code projections cannot by themselves
close that gap. Use the existing allocator observer/Policy facilities
to quantify live payload, descriptors, transient parser/argv buffers
and fragmentation before another structural change. Preserve PURE,
stack and admission limits. Consider joint scoring of actual linked
size, measured VM peak and sector-rounded PURE retained suffix.
Do not add padding solely to improve the projected metric.

Research p10super-p10fold-20261212-v106 retains source bindings,
replayed variants, observer commands/identity, exact linked images,
logs and cumulative SQLite. Fresh inputs are hashed; no overlapping
historical input paths in this rebase and no full historical rehash.
9443 cumulative manifest entries; SQLite integrity OK. Existing
production source, compiler, kernel and Policy unchanged. No install
or commit. V106 experimental only.
