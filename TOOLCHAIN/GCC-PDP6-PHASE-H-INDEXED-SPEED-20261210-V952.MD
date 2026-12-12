# PDP-6 GCC Phase H: indexed physical slices and induction costs V952

2026-12-10. V945 retains V943 local symbol+index physical effective
addresses in Os or when expensive optimization is available. The
address is validated, and physical MEM attributes are preserved.
The loop cost hook prices the otherwise omitted tied-subtraction
copy of an invariant minuend. An immediately negated, short-lived
subtraction is excluded from that extra copy price: combine can
fold it into opposite subtraction or addition. This avoids a new
long-lived induction AC in scalar transaction helpers. V943 had
ten one-word stack regressions; V945 removes all ten. No workload,
ABI, runtime or rank-policy change.

V945 H matrix: 954 identical, 24 reused, 46 freshly qualified
changed cells, all1024 PASS. 50 smaller,56 faster,6 lower stack;
-112 summed resident words, no size/time/stack regression.
Strict rank counts O1 256/0/0, O2 94/12/150, Os 208/30/18.
Eight improvements, no worsening; indexed-bitfield O2 beats
Os by6300 ticks on PDP6 both ABIs. Packed nested root Os improves
from three words larger to one word smaller in both PDP6 profiles;
packed word stride Os resolves four ties. Wide transactions improve
O2 rank in two PDP6 profiles. O1 objects and KCC O1 comparison
unchanged; GCC Os remains smaller in all80 compared cells.

V946 clean build reproduced all1024 V945 target objects, ticks and
stack measurements. V947 434 extra G assemblies exact,14 further
objects identical,14 changed; V948 replays all14 (28 guest PASS).
V949 uses existing V60A static validators and V202/V203/V206
physical observers on changed profiles: 8 static and12 dynamic
profiles,192 intervals PASS. V947 prior clear fixture32 guest PASS,
192 intervals/320 requests. V950 installs only cc1, all70 changed
objects exact postinstall, freestanding selector PASS. V951 three
prior fixtures96 guest PASS and24 registered SIMH PASS; four actual
O2 stack counters retained. Clear and volatile-halfword observers
1984 intervals/3400 requests total PASS. No new observer or policy.

Commit 0f2b9122706cfec039c6ab8f723c7cf689600973, not pushed.
cc1 SHA256 bb45b8aed9f345bba6c3510aabbb984de5324749c133af8959858d46d2b85af7.
Manifest PDP6-GCC-PHASE-H-INDEXED-SPEED-20261210-V952.json SHA256 218d54ce366bced3b26a96d6cafcef017da575f14d1c7ee80bd62783396769f5.
