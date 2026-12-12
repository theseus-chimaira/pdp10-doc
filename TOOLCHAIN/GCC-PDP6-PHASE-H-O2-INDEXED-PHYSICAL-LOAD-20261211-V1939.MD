# PDP-6 GCC Phase H: indexed physical load V1939

Resume O2 rank work from frozen V1923 Os reference. The six largest
packed pair/DI/SF families account for approximately 91 percent of
the accumulated positive model-time rank gap.

V1933 extends the existing local indexed physical load selection to
O2. Retain the prior direct-origin restriction for volatile native18
loads, and leave all store lowering unchanged. V1935/V1936 H1024
both DAS modes PASS; 40 changed O2 objects, all other levels object
exact. Delta against V1923 (resident words/model ticks/peak stack):
nofold -114/-61596874/-2; legacy -114/-61564006/-2. No absolute
losses. V1937 G462 assembly identical.

O2 rank154 -> 150/256 deficits; O1 zero. Four relative Os deficits
(one word each) arise solely because O2 has become smaller; Os
objects unchanged. Under V1809 the nonstrict ranks are phase
completion gates; reconcile Os after O2, without absolute waivers.

V1933 experimental join/clear expansion changes failed recognition
because the corresponding MD guards were not extended. Not integrated.
V1934 separate pair-shift probes retain physical order and use existing
signed indexed LSH counts instead of materializing both complementary
counts. All three O2 matrices pass semantically: load -282/-114799771/-2;
store -297/-35344900/0 but one V202 +967-tick absolute loss; combined
-583/-135862497/-14 with zero absolute losses and O2 rank146/256.
These are independent nofold probes versus V1923, not cumulative
gains. The pair changes require combined qualification before promotion.

V1933 Indexed is a private scoped candidate. Existing physical observer
rebind, independent KCC comparison, relative reconciliation and clean
release remain open. No production installation; V1454 unchanged.
Rebuild using the exact manifest source overlays on V1892 root.

Manifest PDP6-GCC-PHASE-H-O2-INDEXED-PHYSICAL-LOAD-20261211-V1939.json
SHA256 0118273f179689fa7bcb25c7db7933582529b7feb4c4aa566982cec0d2d4055a.
