# Native DLINK relocation compaction V56

2026-12-11. Research only; production integration deferred. Reference
is the V55 compact variant, not the fixed-base zero-map variant.
Object and stripped image reproduced byte-identically; prior tool
and input hashes verified. Same installed native71 GCC and DAS options.

## Paired sizes (decimal 36-bit words)

| Variant | TEXT | DXR image | DXR BSS |
| --- | ---: | ---: | ---: |
| V55 compact reference |2872|5479|73|
| Reuse signed sum |2869|5476|73|
| Sum and relocation type encoding |2864|5471|73|
| Indexed section bases |2856|5463|73|
| Exact instruction and I/X comparison |2851|5458|73|
| Sum, types, comparisons |2843|5450|73|
| All selected changes |2827|5434|73|

Cache the signed relocation sum and type. Validate halfword relocation
types 1..4 before using the odd/even local/symbol bit and LH/RH range.
Retain negative RH18 displacement exception, overflow refusal,
relative LH refusal, full-word relocation handling and all existing
relocation ownership checks. Replace three named section bases with
a three-word array, retaining the existing invalid-section fallback.
Use equivalent full instruction equality for the existing direct-call
predicate and combine the indirect/index fields into one mask. All
preconditions and relocation conflict checks remain unchanged; no
new Policy or admission rules. No increased DATA/BSS or per-object
record size. No new fixed-base bitmap experiment in this version.

All seven paired stripped images pass DXRCHECK. Reference and selected
actual-source regression PDP-6/KA10 4/4 PASS. Reuses V54/V55 I/O,
bitmap, octal and 512-opcode witnesses. Adds 672 halfword relocation
cases (2 bases, 8 sections, 7 types, 6 addends), WORD36 absolute wrap
and fixed/relative local cases, invalid symbol indices, direct-call
positive and all 36 single-bit differences, and existing guard
conditions. Tests use in-memory I/O and allocation stub; not exhaustive
relocation validation, real allocator, full guest tool invocation or
runtime measurement. Combined image+BSS5552->5507, gain45 words
versus V55 compact; no additional heap payload changes. No fold plan
applied. Previous fixed-base variant remains available separately.

Research daimos-tools/research/p10super-p10fold-20261211-v56/:
source patches, seven object and seven image hashes, input/tool hashes,
native logs and SQLite dsh-functions-super-fold-v56.sqlite3 (integrity
ok). Testkit tests/experiments/daimos-p10super-dlink-reloc-20261211-v56.c
and .sh. No integration, install, merge or DSH guest activity.
