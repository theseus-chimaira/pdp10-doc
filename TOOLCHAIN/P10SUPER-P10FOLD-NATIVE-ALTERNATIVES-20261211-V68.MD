# Native tool alternative scoring and DOBJ parser frames V68

2026-12-11. Research only; production integration deferred. V60 and
V67 recorded inputs verified. Reuse V49 admission and V37 exact
selector; no new verifier or Policy. Seven prior V60 DOBJ alternatives
and seven new parser alternatives, two DARC apps, eight DLINK apps
(V59 magic and V56 variants), one OBJDUMP app. Same explicit library
inputs and --strip-unused --daimos-uuo-relax -b 020 with libgcc.
Earlier unqualified variants remain report-only. No flag changes.

## Exact selection and actual links

| Program | Combinations | Best image | BSS | Offset variant image |
| --- | ---: | ---: | ---: | ---: |
| DARC |28|2194|557|2200|
| DLINK |112|5355|73|5361|
| OBJDUMP |14|2676|45|2682|

All154 searches complete and all154 DXRCHECK PASS. Unique minimum
per program, V60 read with V59 apps. Score TEXT+DATA+BSS-fold_words
exceeds actual image+BSS by3 in every measured combination; exact
ranking matches for these input sets, not a universal linker model.
No extra image reduction. Best image sizes match V60; exact selector
reverses the common five-word read_at/write_at error-tail donor
relative to V60 greedy, so byte identity with V60 is not claimed.
No new full native tool runs or new native qualification of exact
folded images. Keep known V60 greedy reference distinct.

## Parser frame experiments

| DOBJ variant | TEXT | Local frame |
| --- | ---: | ---: |
| V60 read reference |953|35|
| discard |958|20|
| reuse |960|17|
| chunk |970|18|
| offset |959|17|
| remaining |962|17|
| countdown |965|17|
| shared |960|19|

nd_obj_parse needs readable symbol framing but discards decoded names.
Read every packed word using existing nd_read_exact and nd_name_words;
retain all name length, symbol, relocation and failure checks. Offset
variant reuses five-word header buffer for symbol header and one packed
word, increments off after successful reads. No seek-over-unread-data
shortcut. Public name decode ABI unchanged in selected candidates.
No extra DATA/BSS. Reference/discard/offset form static-size/frame
tradeoffs; offset reduces frame35->17 with six extra TEXT/image words.
Frame includes saved register area as emitted by GCC; no measured
peak RAM or speed. Other new variants not natively qualified.

New testkit fixture extends V53: all64 name lengths at five partial
read limits (320 valid and2640 truncated name cases per run), arbitrary
packed padding, existing DOBJ1/3/name/relocation tests; exact partial
reads at chunk sizes1..8, zero request, read failure/EOF, DARC header,
valid/missing symbol, wrong magic, truncated member, invalid member
offset and too-short payload. Reference/discard/offset actual-source
assembly on PDP-6 and KA10 6/6 PASS. Closes V59 focused partial-read
and archive regression gap, not full filesystem/guest qualification.

Research daimos-tools/research/p10super-p10fold-20261211-v68/:
source patches, score script,154 link/score rows,14 object/frame rows,
input hashes, best plans, native log and SQLite
 dsh-functions-super-fold-v68.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-dobj-parse-20261211-v68.c/.sh.
No production changes, installation, merge or DSH guest work.
