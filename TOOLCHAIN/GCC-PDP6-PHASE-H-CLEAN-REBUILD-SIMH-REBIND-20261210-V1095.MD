# PDP-6 GCC Phase H clean rebuild and SIMH rebind V1095

2026-12-10. Scope: completed clean rebuild and finite arithmetic
requalification, not production acceptance. V1087 describes the
native byte compound-assignment optimization and correction of
uninitialized host padding in gcc/real.c PUT_REAL for DOUBLE_TYPE_SIZE
72. Candidate V1078 H1024, -2464 resident words summed versus V1038,
59 remaining KCC-shorter spans among 814 comparable O1 spans.

The V77 SF identity discrepancy was reproduced with unchanged V1065
and V1078 using the installed fc6a8e0 SIMH (17c73389d9d30ae64baa996fc8c86810f99e7b1cbe72710030e6d5a26a2ac5a3).
The previously qualified V67 passed the identical failing guest. The
current committed simulator source 7211d5a29fbf26836aedfac98a03f50c0f9a7ee3 already contains the
Type 166 floating correction. Clean V1089 build SHA256 092e8f0ee5b6acc580c51499234e11e4762fe9ec5fe2d6dacbac7a72543f3b66.
No new source change or guest workaround. The clean build excludes
unrelated uncommitted DCS edits and passes register sanity checks.

Existing testkit oracles: FAM 6192, FDV 1232, FDV addressing 640,
FP support 768, total 8832 cases per emulator, no disagreements.
V77 fold/execute: 48 SF,14 DF,8 identity,8 pool paired programs,
156 guest PASS. Clean V1091 compiler SHA256 9b6981607d86bef4795246e02041255c451fd696bc0b772c074beadb0cd603b3.
H1024 object hashes and measured words/ticks/stack exact to V1078;
824 unchanged against V1038,200 fresh AAP/SIMH runs using unchanged
production archives. Extra G462 assemblies exact to V1078; all 18
changed objects requalified on AAP and clean SIMH (36 guest runs).

Private stage differs in four host programs and fourteen freestanding
math/stdio archive or assembly files; libgcc and libc unchanged.
Neither GCC, SIMH nor rebuilt libraries were installed in production.
The latter fourteen files require separate runtime qualification if
promoted. Legacy -F and outstanding boundary/observer/smoke gates
are not complete. Phase H remains open.

Manifest PDP6-GCC-PHASE-H-CLEAN-REBUILD-SIMH-REBIND-20261210-V1095.json SHA256 ba2bf5d41f6973e9442e2844f0f8214bf064e8f038901fb3b82c051bcafd96bf.
