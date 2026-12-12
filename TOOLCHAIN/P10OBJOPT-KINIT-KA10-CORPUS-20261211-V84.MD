# P10OBJOPT KINIT and KA10 corpus V84

2026-12-11. Extend V83 without replacing DSH or native tools. Reuse
V83 PDP-6/GCC full/auto isolated build, build its KINIT target; fresh
KA10/KCC lowmem/64K tape/three-member TSFS profile, PURE/mode3 off.
Both original KINIT links complete. V83 input hashes621 unchanged.
Read current KCORE contract: strict fixed end below020000 on BOTH
machines, maximum span8141. Existing permanent limit040000 unchanged.
No boot acceptance or change to production source/configuration.

KA10 KCORE baseline11863 resident, BSS272; 32 objects, no extracted
Libgcc members. 13 KCORE/MRES baseline links and maps byte-identical
using V76b DLINK. Existing scope21 objects min2 exact79 vs75 words;
relink KCORE11859 and all12 dependent MRES with new map/original
module plans, total19870->19866. Existing DF10 layout gate passes:
decoder/APR0147, CIA/completion0150/0151/0152/0153. End027211->027205.
Strict max span8141: deficit3718 after min2, not passed.
PDP-6 V83 candidate11652, deficit3511. Broader KA10 KCORE min1
118 fold words, min2 107; outside current scope report only. KA10
and PDP-6 use different compiler/profile, not isolated CPU comparison.

Two complete KINIT links replay byte-identically including map.
Boot images PDP-6 33193+BSS625, KA10 28074+BSS364. Exclude opaque
MRES packages, embedded KCORE slot, module table and layout markers
from executable analysis; separate early/late domains. Early21 and
late3 objects each. PDP-6 early TEXT7220, min1/min2 fold55/50, late
TEXT635 and0; KA10 early7254, fold15/11, late837 and0. No KINIT
fold applied, boot transient sizes not permanent savings. 24 DXRCHECK
across new reference/candidate DXR links; no guest execution.

V45/V58 report-only suffix census, KA10 KCORE/MRES preserve exact
scope2/original plans; KINIT assumes report-only min1 folds. Nine
nonempty domains,54 weighted searches complete. 167 sites/444 net
words: KA10 KCORE149, swap78, DTFS61, monitorfs7, CTY4, softclock3;
KA10 early KINIT39, PDP-6 early99/late4. Do not combine with other
fold selections without recomputation. No coldness proof or JRST
admission. No new verifier or policy change.

Fixed corpus67 domains, DSH V73 remains primary. Prior50 preserved,
13 KA10 KCORE/MRES and4 KINIT phase domains added. Optional PURE/
mode3 configurations remain separate future research, not enabled.
Research daimos-tools/research/p10super-p10fold-20261211-v84/;
SQLite dsh-functions-super-fold-v84.sqlite3 integrity ok, manifests,
plans, logs, exact input hashes. No shared toolchain installation,
production merge or full guest qualification. Next work return to
actual general optimization (automatic alternative generation and
literal/epilogue analysis) across the fixed corpus.
