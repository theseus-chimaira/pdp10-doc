# GCC v60n: KI10 double division constant folding

GCC `2e7fe0db`; testkit `6356d1f3`. Parent GCC v60m.

The KI10 DFDV instruction truncates its 62-bit quotient; later CPUs
round it. The folded result of (35.7 * 100.0) / 45.0 formerly had
low word 125252525253 (octal), whereas native KI10 DFDV produced
125252525252. The distinction is also documented in the KCC v62c
exact-float report and the DEC Processor Reference Manual.

Pass the operand mode into tree and RTL constant evaluation. For KI10
DFmode division, normalize the existing software quotient without
rounding, clear bits beyond the 62-bit fraction before conversion to
REAL_VALUE_TYPE, and keep the existing sign/exponent handling. Other
arithmetic, decimal conversion and internal arithmetic calls retain
their previous rounding policy. No target code, ABI or RAM growth.

The new regression compares twelve signed, unsigned-magnitude, exact
and nonexact divisions against volatile runtime operands. Native DFDV
can leave the redundant low-word sign clear even for a negative result;
the test compares the high word and all 35 significant low-word bits,
not that ignored bit. The initial raw-word oracle was too strict.

Candidate: original 990127-2.c and new fixture 88/88 passes. Floating
comparison: 1128 exact keys, 1088 passes + 36 compile-only + 4 failures
before; 1092 passes + 36 compile-only after. Only the four historical
KI10 failures changed. No added failures.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h,
dfdiv-stage2-v60n, dfdiv-guards-before-v60n, dfdiv-guards-stage-v60n,
float-ki10-v60m/probe-neg-*-v60n, dfdiv-installed-v60n.
Installed archive install-v60n/local.tar.gz SHA256:
b36e78bb1015374249b30ce8066e91790481dc6ce87d101cd94fe0a75126bac2
Installed cc1 SHA256:
c9e73f07ab22ec9ee497513b3b3cc48c1ed6b67399e45109dcfd2173cb3cff42

This does not establish exhaustive rounding semantics for other
operations, modes, exponent extremes or floating exception flags.
