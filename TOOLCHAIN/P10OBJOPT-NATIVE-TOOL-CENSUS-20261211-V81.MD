# P10OBJOPT current native-tool census V81

2026-12-11. User asks to check DLINK, DARC, MAKE and other native tools
again. Fresh isolated GCC builds from DAIMOS HEAD69961388 working tree,
including current modified Makefile (snapshot/diff retained); no changes
to production sources. Current toolchain compiler flags and ordered
link recipes captured in build.log. 13 programs, normal archive links
reproduced byte-identically including maps with explicit object sets.
No additional archive members required in these 13 builds, including
MAKE string archive (ordinary explicit definitions satisfy references).
Initial selection by map alone duplicated __main; corrected to exclude
already defined root symbols, then required exact link/map equality.
Reuse V80/P10OBJOPT and V76b/DLINK, no new verification or cold policy.

| Program | Normal image | Exact fold min1 | Strip + fold | BSS |
| --- | ---: | ---: | ---: | ---: |
| MAKE |8924|8919|8844|903|
| DLINK |5819|5804|5801|2803|
| DARC |2493|2481|2478|557|
| OBJDUMP |2972|2960|2957|45|
| SED |1859|1857|1692|45|
| XARGS |906|906|741|413|
| CONFIGCTL |1402|1400|1235|45|
| INIT |2150|2148|2145|350|
| LOGIN |2449|2442|2439|173|
| MOUNTALL |1595|1593|1428|45|
| TSFSPROBE |1694|1692|1148|45|
| DTFSPROBE |1715|1713|1169|301|
| LOGDRAIN |2250|2248|1707|173|

All decimal 36-bit words. 78 DXRCHECK on normal, min1/min2, strip,
strip+min1/min2. No admitted advisory peephole or branch report on
these normal object sets, super global score0. Reconstruct actual
retained sets from existing DLINK discard diagnostics and exact
no-strip image/map identity; reselect min1 on 13 current plus4
source alternatives (51 additional DXRCHECK). No extra gain over
pre-strip-selected plans in this set.

## Replayed source alternatives and new MAKE witness

Current DOBJ/DLINK baseline source byte-identical to V53 baseline.
Recompile V60 DOBJ and V59 DARC/DLINK variants with current exact
Makefile GCC flags; add existing native strlen/strcmp/strcpy objects
for all alternative families (including reference score slots), charge
actual linked size. MAKE variant reuses strlen/strcmp instead of
private loops; retains original NULL checks and boolean equality.
No changes to arena or graph logic. V80 score chooses both known
DARC/DLINK improvements and new MAKE alternative. 12 combinations,
eight selected links DXRCHECK PASS. Sizes after strip/refold:

| Program | Current | Selected | BSS old -> new |
| --- | ---: | ---: | ---: |
| MAKE |8844|8759|903 -> 903|
| DLINK |5801|5300|2803 -> 73|
| DARC |2478|2155|557 -> 557|
| OBJDUMP |2957|2637|45 -> 45|

Most DARC/DLINK/OBJDUMP gains replay earlier source research, not
new P10OBJOPT transformations. Dynamic DLINK bitmap replaces static
BSS, actual heap/peak RAM not measured. New MAKE gain85 linked words;
compile actual helper bodies, extract make_strlen/make_streq from
reference/candidate assembly for isolated native testing (exports added
only for fixture). NULL checks, 4x4 alignments, lengths0..63, unequal
lengths and high ninth-bit differences:4/4 PDP-6/KA10 PASS. First
fixture lacked __test_exit, corrected test only. Reuse V68 parser
fixture with fresh actual reference/candidate DOBJ assembly,4/4 PASS.
No new full native MAKE/DLINK/DARC/OBJDUMP execution, real heap or
peak RAM qualification. Current DARC source not independently verified
against V59 reference in this turn. No automatic alternate generation.

## Additional suffixes

Reuse V45/V58 on actual retained object sets, preserving existing
zero-cost fold donors/anchors. Initial report capture missed stderr;
combined stdout/stderr before final census. All17 domain selections
and102 weighted searches complete. Report-only extra JRST net gain:
selected MAKE75 (28 sites), DLINK62 (21), DARC28 (11), OBJDUMP25 (9).
Current unmodified source versions MAKE76, DLINK78, DARC30, OBJDUMP27.
Coldness unmeasured; no policy admission, plan emission or link of
these additional suffixes. Do not count as realized gain. Native tool
entry points remain unchanged in installed build. DSH V73 remains
separate reference, not rebuilt in V81. Research DB V81 integrity ok;
prior V80 inputs verified. Research directory
 daimos-tools/research/p10super-p10fold-20261211-v81/.
Tests in daimos-testkit/tests/experiments/daimos-p10objopt-make-strings-20261211-v81.c/.sh.
No install, production merge, or unrelated worktree changes.
