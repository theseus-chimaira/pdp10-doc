# GCC symbolic nine-bit pointer offset folding (v60h)

GCC `12ff00f6` retains a symbolic local nine-bit byte pointer when
EXPAND_SUM has a constant adjustment representable by the target
ADJBP simplifier. This restores the constant address information
needed by literal memcpy to select its physical word/tail insertion
path on KS10. The prior expansion emitted ADJBP before alignment
recognition, allowing a two-byte store through a word address to be
misinterpreted as a byte-pointer store.

Testkit `13779925` adds gcc-memcpy-literal-offset-v60h.c with
nonzero destination offsets, source offsets, 9-bit values, embedded
zero and adjacent-byte checks. Three optimized KS10 cells fail on
v60g; all 44 configurations pass on v60h. The unchanged historical
string-opt-6.c also passes all 44 configurations. A separate 220-cell
string/pointer guard passes on both versions. Installed acceptance:
88/88 PASS. No kernel, library, ABI or relocation changes.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h, including
string-stage-v60h, string-before-v60h-v2,
string-regression-stage-v60h-v2, string-guards-before-v60h,
string-guards-stage-v60h and string-installed-v60h.
Compiler-only install-v60h/local.tar.gz SHA256:
00cd02a7ee3dd0c4899d7dfec172a494e2b3f1be6a997b7019aab891a2acb8d0
Installed cc1 SHA256:
4a99cd350802c8976f44884695c63bc2c7233ca954929306b8c93527d7a5da6d
