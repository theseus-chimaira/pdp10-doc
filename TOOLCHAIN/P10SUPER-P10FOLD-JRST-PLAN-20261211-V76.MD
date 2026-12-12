# P10FOLD1 retained JRST extension V76b

2026-12-11. User explicitly requests extending P10FOLD1. Experimental
host implementation; no production installation or change to DSH.
V73 inputs verified, V75 research database extended.

## Plan contract

Retain P10FOLD1 header. Two six-field tab-separated record kinds:

    FOLD    donor-path    donor-off    anchor-path    anchor-off    words
    JRST    donor-path    donor-off    anchor-path    anchor-off    words

Offsets and lengths are octal, original pre-fold TEXT coordinates.
FOLD unchanged, JRST requires at least two words and saves words-1.
Donor word zero remains at its mapped position and becomes direct
JRST 0,anchor; donor entry and fall-through preserved. Delete remaining
words. Retained first word is not an unchanged anchor. Reject donor
range overlap and any anchor intersecting either donor kind. Existing
halfword relocation equivalence and shared P10FOLD shape admission
reused. Discard original relocation(s) on overwritten first word;
install JRST with final anchor address after ordinary relocation.
For base zero set RH DXR relocation bit or MRES RH relocation code;
fixed base has no new relocation bit. Existing --strip-unused discards
fold if donor or anchor is stripped, leaving retained donor original.
FOLD-only plans remain compatible; old readers reject unknown JRST.
No new verifier or general computed-entry/address-observer proof.

P10FOLD cross-domain -a read-only anchors supports optional -P output.
Existing -C cold-symbol policy unchanged: only explicit cold-list
matches admit one-JRST candidates. Without cold list no JRST emitted.
-x recognizes JRST ranges and conservatively excludes entire changed
donor ranges, including retained word zero. Also avoid overlap of new
donors with those ranges. Cross-domain plan contains selected new rules
only; no automatic combining of earlier plans. Distinct anchor/donor
sets required; DLINK remains final conflict checker. Linker consumes
explicit trusted plans and does not infer coldness. Normal -P without
-a remains zero-cost only. Intra-domain weighted V75 selection remains
report-only; no DSH cold list or per-site policy approved.

## Implementation and qualification

Initial V76 standalone tools based on older daimos-tools main host
sources. New fixture initially differed in local vs symbol relocation,
corrected by moving shared test value into separate object. Both
native JRST tests passed. V73 replay exposed old DLINK lacked
--strip-unused and older folder lacked V36 span fix. V76b selected
base DAIMOS/tools/host/dlink.c with dlink-strip-v1.inc and V49 folder.
Shared V76 jump predicate includes V42 common shape header; resolved
initial duplicate header definitions by reusing that header. Strict
C99 host builds. All changes isolated in versioned research sources
and patches. No production edits or new installation.

V76b testkit tests/experiments/daimos-p10fold-jrst-20261211-v76.sh:
synthetic explicitly cold named suffix, first-word symbol relocation,
entry and fall-through, reference8 -> folded6 image words, fixed and
relative DXR plus MRES relocation bit/code, five DXRCHECK, strip kept
anchor and stripped-anchor fallback, -x overwritten-anchor exclusion,
no-cold-list refusal to emit, short/skip/interior/overlap/changed-anchor/
stale plans rejected, native PDP-6/KA10 2/2 PASS. V1277 legacy parsing
PASS (seven malformed records); V36 span fixture PDP-6/KA10 2/2 PASS.
V73 original FOLD-only DXR10277 BSS933 and symbol map byte-identical
using V76b host linker, DXRCHECK PASS. No new DSH JRST image, coldness
measurement or full MRES runtime execution. Native DLINK unchanged.

Research daimos-tools/research/p10super-p10fold-20261211-v76/:
selected source/dlink-jrst-v76b.c, source/p10fold-jrst-v76b.c,
shared source/p10-fold-shape-v76.h, patches, logs, SHA inputs and
SQLite dsh-functions-super-fold-v76.sqlite3 (integrity ok).
No merge, production installation or Policy change. DSH remains V73
functional reference; V75 suffix coldness and admission open.
