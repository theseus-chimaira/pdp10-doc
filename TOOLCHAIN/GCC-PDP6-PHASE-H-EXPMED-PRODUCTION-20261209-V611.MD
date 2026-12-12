# PDP-6 GCC Phase H: arithmetic synthesis production V611

2026-12-09. V598 restricts the Type 166 -Os register-add synthesis
price to two instruction words (ADD and possible MOVE) in init_expmed.
General RTL costs and other optimization levels are unchanged. V596 and
V597 global alternatives were rejected for size regressions.

## Production qualification

V603 clean full build from the qualified sources in an isolated prefix.
All 11 generated machine-description files and four libgcc archives
are identical to V570. V604 matches 1024/1024 Phase H target objects
against V598/V591. V607 matches 462/462 extra Phase G objects (450
assembly identical, 12 object identical). V605 runs 78 historical
formatter/sink/console links with both AAP and SIMH, all 156 pass.
The six rebuilt stdio archives preserve exports, ABI tags, DATA and BSS.
Per ABI, TEXT shrinks 944->938, 978->972, 1916->1905 words for V1/V2/V3.
V608 rebinds six formatter objects to exact DAS instruction provenance.
V609 joins four additional actual encoded forms using the existing
Type 166 bounded policy: 181/181 vectors pass. No universal unknown-EA
timing claim. Formatter execution time is not separately benchmarked.

V610 promotes cc1 and 12 formatter archive/source files with verified
backup and rollback on failure. Original prefix-specific driver,
collect2 and tradcpp0 remain installed. All 12 postinstallation object
checks pass, as does the installed freestanding selector audit.
Source commit: fee1ce82c1ac3b7e0f7b9a2026af5a1b08a35d8c. Not pushed.

## Phase H quality status (256 groups)

| Criterion | Strict win | Equal, unclassified | Deficit |
| --- | ---: | ---: | ---: |
| O1 vs O0 time | 256 | 0 | 0 |
| O2 vs other levels time | 130 | 12 | 114 |
| Os vs other levels resident words | 129 | 43 | 84 |

60 Os cases smaller and faster than V570, 28 lower stack peaks;
no size/time/stack regressions in the H matrix. Ten new O2 ranking
violations result from faster Os, not slower O2. Measurements retain
the V591 exact AAP IT0 and resident-word contracts.

V606 tests 15 flag policies on each of four largest remaining families
(PDP6 ABI71). Disabling GCSE saves 14 words in packed-di-roots-v199
but adds 21 in packed-mixed-byte-v194; expensive optimizations save 8
in packed-mixed-grid-v194 but add 12 in packed-volatile-grid-v188.
No common tested policy resolves the four deficits. No new flag change.
Largest remaining deficits: packed-mixed-byte-v194 59 words,
packed-di-roots-v199 57 words (ABI72), packed-volatile-grid-v188 42
words, packed-mixed-grid-v194 37 words. Continue with local lowering
and cost analysis. H remains open; no KCC performance criterion.

Manifest: PDP6-GCC-PHASE-H-PRODUCTION-20261209-V611.json
SHA256 68ffbf93a65df41a40a8c577fc5ba4f38f45a6d08f6b8f54ea393c07efe03775.
