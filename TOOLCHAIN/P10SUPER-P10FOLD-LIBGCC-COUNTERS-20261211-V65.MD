# Libgcc branch and conversion compaction V65

2026-12-11. Research only; production integration deferred. V64 input
hashes verified. Preprocess current libgcc1.s and selected raw72 include
for each helper. Both as -c and DAS -F -C reproduce all13 inspected
installed member instances byte-identically. Initial command-line
option spelling error corrected before measurements. No compiler or
assembler code change. V65 references installed members, not V64
candidate sources (the optimized helpers are disjoint).

## Paired TEXT measurements (decimal words)

| Helper | Native71 reference | Native71 candidate | Raw72 reference | Raw72 candidate |
| --- | ---: | ---: | ---: | ---: |
| cmpdf2 |15|14|15|14|
| fixunssfdi |24|22|unchanged|unchanged|
| fixunssfsi |14|13|14|13|
| floatdisf/floatundisf |58|57|53|52|
| floatsidf |52|48|52|48|
| floatunsidf |41|40|41|40|

Native71 fixunssfdi merges equal/negative branches and clears both
result registers with SETZB. Unsigned SF->SI routes nonpositive values
to the existing zero return. Wide->SF inverts the final ties-to-even
bit test so rounding falls through without another JRST. SI->DF clears
AC2 before zero check and shares existing POPJ; the incoming AC2 is
not an input to these helpers. Signed SI->DF additionally removes
redundant clearing of the continuation sign before setting it, and
uses a conditional high-word increment. cmpdf2 compares high and low
words in order, preserving three-way results. fixsfsi inspected but
not transformed. No additional storage. Some changed return/compare
paths may execute different instruction counts; no speed claim.
No general flag/overflow equivalence claim or new Policy/verifier.

## Links and native regression

| Multilib | Reference image | Candidate image | BSS | Gain |
| --- | ---: | ---: | ---: | ---: |
| PDP-6 native71 |493|483|524|10|
| PDP-6 raw72 |493|485|524|8|

Regenerate explicit member lists in original archive extraction order.
Reference image and map reproduce archive link byte-identically.
All6 DXRCHECK PASS. Reference/candidate in each ABI on PDP-6 and KA10:
8/8 PASS, each exact DXR compared. Direct helper calls and volatile
operands exercise unsigned SF truncation, zero, signed SI minimum and
maximum, negative D-format continuation carry/no-carry, wide SF tie
rounding, high/low signed double ordering and equality. Raw72
fixunssfdi is the original shared member, not a V65 change. Tests
are focused regressions, not exhaustive arithmetic or flag proof.
No P10FOLD plan applied to these test images. Combined V64/V65/V63
savings not measured in one image and not a per-program guarantee.
No timing, Base links, automatic P10SUPER rewrite, archive modification,
installation, merge or DSH guest work.

Research daimos-tools/research/p10super-p10fold-20261211-v65/:
13 binding records, preparation script, source patches, 22 object
measurements, six image measurements, lists, hashes, native log,
SQLite dsh-functions-super-fold-v65.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-libgcc-counters-20261211-v65.c/.sh.
