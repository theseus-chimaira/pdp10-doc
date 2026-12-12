# P10OBJOPT specialized frame helpers V90

2026-12-11. Experimental specialization of existing V300/V301
ordinary native71 closed-C helper bodies, using existing V71c/V89
numeric pooled descriptors. Match adjacent MOVE descriptor/JSP or
MOVE descriptor/JRST source pairs in already transformed compiler
sources. Reassemble exact original sources for changed inputs. For
entry replace ADD17,0 with ADD17,descriptor; for exit replace SUB6,7
with SUB6,descriptor. Drop the caller's MOVE. AC0 is overwritten by
existing entry body; AC7 at exit is volatile under V300/V301 ABI.
No extra control transfers, no new stack slots; existing register
save/restore and SP publication order unchanged. Not an arbitrary ASM
rewrite, new admission rule, or proof of intermediate register state.
No change to Policy; production use still requires normal qualification.

Use existing relocation reference counts for complete replacement
of a generated helper when all references are matching calls with
one descriptor. Otherwise add specialized body only when call-site
count exceeds body words. Compare reference, entry, exit, both
coherent families, exact min1 fold and actual link; not exhaustive
across every possible descriptor subset. 247 descriptor groups
censused, 59 links/DXRCHECK PASS;18 reference DXR hashes exact.
14/18 domains improve including DSH; BSS unchanged throughout.

| Domain | Previous | Selected | Gain |
| --- | ---: | ---: | ---: |
| DSH V73 |10277|10274|3|
| MAKE optimized |8571|8561|10|
| DLINK optimized |5124|5122|2|
| DARC optimized |2116|2114|2|
| OBJDUMP optimized |2592|2590|2|
| LOGIN |2394|2381|13|
| SED |1674|1665|9|
| LOGDRAIN |1687|1683|4|
| TSFSPROBE |1146|1142|4|
| INIT |2118|2116|2|

DSH eight entry4 and eight exit4 descriptor4 sites: save16 words,
add13 helper words. Entry-only10275, exit-only10276, both10274,
all41 fold words preserved, BSS933, startup DATA adjacency PASS.
SHA256 6350002e88f9daec046adbcf774e93a17f85a956054160c7a9fb4ee5a4bb14a9.
Four native regressions PASS: actual DSH helpers with V132 sentinel
caller on SIMH/AAP, actual DLINK specialized parser with V68 fixture
on PDP6/KA10. Existing V74 frozen V363 kernel/prebuilt DSH test
fixture, 96K GCC/history off, repaired CTY simulator, new exact DXR
supplied using existing override:56/56 functional probes PASS,
orderly HALT; PS12288 logical words, not peak VM evidence. No new
production V37 kernel runtime qualification or depth/swap/peak test.
No complete native-tool runtime/timing qualification. One fewer
executed instruction at each specialized call, not measured speedup.

Research p10super-p10fold-20261211-v90 contains generator, selected
plans, source/link/test evidence, cumulative SQLite and input hashes.
Prior V89 7066 hashes verified. Fixed KCORE unchanged, MRES secondary,
Libgcc unchanged. No production installation or merge. Next investigate
remaining DSH descriptor/epilogue forms, literal pooling, and joint
helper cost selection within existing Policy.
