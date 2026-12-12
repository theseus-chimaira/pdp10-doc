# PDP-6 GCC Phase H: direct physical halfword clears V939

2026-12-10. V933 isolates native zero stores from the V928 combined
experiment. For local Type166 Os constant-zero stores of a physical
18-bit halfword, emit HRRZS (clear left) or HLLZS (clear right)
without allocating a zero AC. An unaligned 36-bit field at position
18 uses the two corresponding preserving halfword operations. The RTL
remains a partial store, with the original physical MEM and volatility.
No ABI, runtime, workload or policy change.

V933 H matrix: 1000 identical objects, eight fresh dual-model PASS,
16 exact reused PASS. All24 changed cells smaller and faster, no
size/time/stack regression, -40 summed resident words. Six families
per profile: packed-pointer-words -1, frame-slots -2, packed-named
-2, packed-union-width -1, packed-volatile-grid -2, scalar-domain -2.
H ranks unchanged 256/0/0, 92/12/152, 202/34/20. KCC O1 comparison
unchanged and Os still smaller in all80 comparable candidates.

V935 460 extra G objects identical, two changed lowering objects
replayed by existing V169/V818 procedure V936 (four guest PASS).
V930 fixture checks both halfword edges and crossing fullword stores,
all neighboring fields and records. V935/V938 each32 AAP/SIMH PASS;
V934/V935/V938 reuse the V202 observer and V60A physical request
policy. Each report:192 intervals,320 requests, no additional words.
V937 installs only cc1; 24 exact postinstall objects, freestanding
selector PASS. V938 registered8/8 PASS.

V925/V926 failed to remove extra indexed address formation. V927
retains static relocatable indexed EAs; V928 adds native clears.
Combined V928: -1648 summed words,144 smaller,148 faster,16 lower
stack, zero absolute regressions; grid Os 822->816 vs O2 817.
V929 clean isolated indexed+clear: -100 summed words,40 smaller,
44 faster,4 lower stack; 454 G identical,8 requalified (16 guest PASS).
Both remain unpromoted because strict O2 ranks regress when Os becomes
faster; V928 also retains addressed-stack ties. Candidate patches and
reports retained in manifest. No rank policy weakening.

Commit 7bdcf819883905158fa33ab1a7080834914c7591, not pushed.
cc1 SHA256 2e00875b75aab604b218fb49e4c2d407617c255fae47e7c1ae0195c8e8022214.
Manifest PDP6-GCC-PHASE-H-CLEAR-HALFWORD-20261210-V939.json SHA256 c60a83ad440c3ddfe1f22efb826ddc6dc2079a27b15e80309a2db9c4136e13c8.
