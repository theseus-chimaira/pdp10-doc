# Native DLINK fixed-base bitmap and opcode compaction V55

2026-12-11. Research only; production integration deferred. User
confirmed a new compiler was installed before V54. V55 reproduces
V54 combined object and stripped image byte-identically; all V54
input and tool hashes checked unchanged. Same native71 GCC and DAS
options as V54. No compiler-reference difference counted here.

## Paired measurements (decimal 36-bit words)

| Variant | TEXT | DXR image | DXR BSS |
| --- | ---: | ---: | ---: |
| V54 reference |2921|5528|73|
| Fixed-base zero map |2964|5571|73|
| Grouped opcode predicate |2875|5482|73|
| Local halfword construction |2918|5525|73|
| Compact (opcode + halves) |2872|5479|73|
| Combined (compact + fixed) |2915|5522|73|

Grouped opcode test preserves the original classification of all 512
nine-bit opcodes: memory destination bit 1 in 0200..0237,
0270..0277 and 0400..0577 plus original isolated exceptions and
0350..0357/0370..0377 groups. No relaxation of existing checks or
new Policy. Local nd_halves expression uses unsigned native 36-bit
truncation and explicit RH mask; exported DOBJ ABI unchanged.

Fixed-base linking does not set relocation bits. Skip calloc for
nonzero base and emit exactly ceil(image_words/36) zero words using
a bounded 64-word stack buffer (67-word local frame in emitted code).
Relative images retain the V54 allocation and failure path. The
writer still emits the full DXR map; no format or limit change.
Allocation-free fixed linking costs43 TEXT words over compact.
For a 4096-word output it avoids114 heap payload words; compact
remains smaller for relative-only usage or very small outputs.
No measured actual peak RAM or execution timing. No default chosen.
The native command emits one output and exits, not a reusable writer.

All six paired stripped links pass DXRCHECK. Reference, compact and
combined on PDP-6 and KA10 6/6 PASS using the existing V54 in-memory
writer fixture extended with all512 opcode comparisons against the
original predicate, halfword truncation boundaries, fixed-base output
with allocator refusal, relative allocation refusal before output
open, 130-word zero map across three chunks and later-chunk write
failure. Real allocator, full guest tool invocation and measured
performance remain unqualified. No production changes or DSH work.

Research daimos-tools/research/p10super-p10fold-20261211-v55/:
source patches, six object and image hashes, input/tool hashes,
native logs and SQLite dsh-functions-super-fold-v55.sqlite3
(integrity ok). Testkit tests/experiments/
daimos-p10super-dlink-fixed-20261211-v55.c and .sh.
