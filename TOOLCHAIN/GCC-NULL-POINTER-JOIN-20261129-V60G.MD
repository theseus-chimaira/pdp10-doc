# GCC null pointer conversion control flow (v60g)

GCC `3f0e26d9` fixes pdp10_convert_pointer and pdp10_convert_ptr.
A conditional null bypass formerly skipped the definition of a result
pseudo when a local conversion allocated a different destination.
The initialized input pseudo now serves as the join value; on the
nonnull edge the converted result is copied into it if necessary.
The null edge retains zero. No new target runtime or permanent storage.

Testkit `d1f86475` registers gcc-null-pointer-join-v60g.c, covering
null and nonnull conversions with another live pointer and a store.
Old installed compiler: three KI10 optimized failures in the original
20001203-2.c and three failures in the new KI10 regression selection.
Candidate and installed v60g: 88/88 PASS across both programs.
Independent 368-cell comparison: 316 pass, 36 compile_only and 16
pre-existing run_fail, with exact per-cell status equality.

Separately testkit `19cb7246` recognizes the equivalent GCC 3.2
syntax-error wording for the original cpp-19990413-1.c diagnostic.
Original fixture, diagnostic line, token and severity are retained;
negative oracle controls and exact replay passed.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h, including
null-stage-v60g, null-installed-v60g, null-guards-before-v60g,
null-guards-stage-v60g and diagnostic-after-v60g.
Compiler-only install-v60g/local.tar.gz SHA256:
d1753df0f66c000d1626a42a44b81bbba69d673adab4a2db6554bd65883dd011
Installed cc1 SHA256:
468414102390a58f8b256d5219f309f0d2f1c1e0e38edfc7f0300a8c931441c8
No kernel changes or full-matrix acceptance claim.
