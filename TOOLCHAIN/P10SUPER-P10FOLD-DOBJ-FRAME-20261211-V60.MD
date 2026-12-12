# DOBJ name decoding and frame experiments V60

2026-12-11. Research only; production integration deferred. V59
combined DOBJ object and all three folded reference images reproduced
byte-identically. All V59 recorded source/input/tool hashes match.
Same installed GCC native71 options, DAS and V49 min1 folding.

## Variants (decimal TEXT words)

| Variant | TEXT | Gain |
| --- | ---: | ---: |
| Reference |967|0|
| Reuse header buffer |969|-2|
| Local halves/name-word expressions |969|-2|
| Native signed addend expression |967|0|
| Remaining-length name decoder |953|14|
| Name decoder and header reuse |955|12|
| All changes |957|10|

The selected size variant (read) decrements the remaining name length
per emitted character, breaking the four-slot loop at zero. Retain the
same 7-bit mask, 63-character bound, one read per packed word, failure
behavior and success NUL. No additional buffer or checks removed.
The separately tested buffer variant reuses the already consumed
five-word header for the two-word symbol header. Actual nd_obj_parse
frame decreases from octal043 to042 (decimal35 to34); TEXT increases
by two. Keep this alternative separate; no claim of peak RAM saving.
Local-expression and addend variants not selected: no size benefit.
The addend experiment additionally depends on native signed conversion
semantics and has no separate native qualification. No compiler edits,
new verifier, shared epilogue transformation or Policy changes.

## Folded DXR image sizes (decimal words)

| Program | V59 | Read | Read+buffer | BSS |
| --- | ---: | ---: | ---: | ---: |
| DARC |2208|2194|2196|557|
| DLINK |5369|5355|5357|73|
| OBJDUMP |2690|2676|2678|45|

Nine DXRCHECK PASS. All fold plans regenerated; gains reflect linked
images with V49 zero-cost folding. No additional retained JRSTs.
Existing V53 testkit native DOBJ fixture, compiled in V59, replayed
against actual V60 reference/read/read+buffer assembly on PDP-6 and
KA10:6/6 PASS. No new testkit code. V59 partial-read/archive-specific
qualification still open. Full guest tool execution, timing and
peak stack measurements remain unqualified. No DSH work.

Research daimos-tools/research/p10super-p10fold-20261211-v60/:
source patches, seven object hashes, nine image hashes, input lists,
fold plans, native log, versioned SQLite snapshot
 dsh-functions-super-fold-v60.sqlite3 (integrity ok).
No production changes, installation or merge.
