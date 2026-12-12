# Native DOBJ packing and halfword expressions V52

2026-12-11. Object-size research; integration deferred. No production
source changes or DSH guest activity. V51 combined object and all
three V51 stripped reference images reproduced byte-identically.
Same installed GCC native71 options and DAS/link inputs as V51.

## Independent variants (decimal TEXT words)

| Variant | TEXT | Gain vs V51 |
| --- | ---: | ---: |
| V51 reference |769|0|
| Pack partial word then shift padding |764|5|
| Pack four slots with remaining length |744|25|
| Shared symbol-field decoder helper |771|-2|
| Local halfword expressions |727|42|
| Combined remaining length + halfwords |702|67|

Keep the original strlen/63-character limit and one-word write/error
semantics. The selected packing loop uses a remaining-length counter
and increments the source pointer only for actual characters. Each
word contains four 9-bit slots masked to 7-bit character values, with
zero padding. No shift by 36. No additional buffer. For the native
36-bit unsigned kword_t domain, local halfword expressions replace
calls to nd_lh/nd_rh after their definitions; exported ABI retained.
This is target-specific, not a generic host-width macro contract.
The shared symbol decoder is rejected on size grounds, not a failure
of the underlying reuse idea. No new Policy or equivalence verifier.

## Linked images with strip-unused (decimal words)

| Program | V50 | V51 | V52 | BSS |
| --- | ---: | ---: | ---: | ---: |
| DARC |2054|1913|1846|541|
| DLINK |3884|3743|3676|8483|
| OBJDUMP |2618|2477|2410|45|

Additional67 words per executable, 208 since V50 reference; separate
images are not additive resident RAM savings. All6 DXRCHECK runs pass.
No change in DATA/BSS of DOBJ object. No fold plan applied.

## Focused regression

Native71 full DOBJ implementation linked against in-memory word I/O
stubs and existing libc string routines. Reference/combined PDP-6 and
KA10 4/4 PASS. Reuses V51 string/name cases and adds packing lengths,
byte alignments, high-bit masking, zero padding, failure on last word,
64-character refusal, nonzero-base DOBJ header, indexed and callback
symbol access (callback changes file position), relocation fields,
positive/negative addend boundaries, invalid relocation type and short
relocation record. Not an exhaustive malformed-file test or native
whole-tool execution. No measured runtime speed or peak RAM claim.

Evidence daimos-tools/research/p10super-p10fold-20261211-v52/:
source patches, six object and six image hashes, native logs, versioned
SQLite DB dsh-functions-super-fold-v52.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-native-pack-20261211-v52.c
and .sh. No integration, install or merge.
