# DLINK whole-object reachability (V76)

Host implementation: DAIMOS/tools/host/dlink.c and dlink-strip-v1.inc.
`--strip-unused` is opt-in. Unlike UNIX symbol stripping, it discards
unreachable DOBJ modules (TEXT/DATA/BSS) before layout. Roots are all
explicit entry objects, or first TEXT object for an implicit CRT0
entry, plus `--keep-symbol NAME` and `--keep-imports FILE` roots.
Keep-imports marks referenced undefined symbols in a separately linked
DOBJ without including its words, for example overlay imports. Follow
symbol RH/LH and WORD36 relocations, extract archives only as needed;
exact direct UUO relaxation needs no callable veneer. Preserve indirect
and address-taken dependencies. Compact objects and remap validated fold
rules; remove folds whose anchor/donor was discarded. Entry order stays
unchanged. No heuristic decoding of code into functions.

Contract: cross-object dependencies must be symbolic relocations or
explicitly rooted; separately published entry points need roots. This
is not arbitrary binary rewriting. Ordinary DXR only; extended P10X,
absolute imports (-A), MRES and XIP are excluded. Native DLINK unchanged.
Multiple explicit entries are conservatively retained. No installation.

29 real DOBJ/DARC/DXR link cases PASS, including cycles, archive
transitive dependencies, data references, BSS, fixed/relocatable links,
WORD36, UUO relaxation, overlay import roots, folds and failure cases.
Legacy PURE v1614 and extern/expiry v1812 regression PASS; v1812's LH
case was updated for the already established fixed-base DXR restriction
(and now explicitly rejects base zero), confirmed with old control.
C89 and C99 host build accepted. Tests:
- daimos-testkit/tests/host/daimos-dlink-strip-20261207-v76.py
- daimos-testkit/tests/experiments/daimos-dlink-strip-dsh-20261207-v76.py

V74 complete resident and both DOVL02 manifests are rebuilt; no object
removed, DXR/map/bundle byte-identical with/without STRIP and retained
V74. Initial 11455 words unchanged. Six HELP/MAN/APROPOS GCC/KCC links
with V75 library remove the full unused syscall and syscall_helpers
modules, 162+3 TEXT, no BSS change. These are structural/link results,
not full guest executions. V54 remains last accepted DSH baseline.

Evidence HOME/tmp/dlink-strip-v76.fI7RqC,
dlink-strip-test-v76.fjc7lglr, dlink-strip-dsh-v76.bt2mogoz.
No full historical linker regression, native implementation, install
or commit. Do not enable by default before broader qualification.
