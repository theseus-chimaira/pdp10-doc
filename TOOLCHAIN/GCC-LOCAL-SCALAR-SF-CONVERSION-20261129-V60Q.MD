# GCC v60q: exact local scalar single-float conversions

GCC `2b872eaa`; testkit `811d57f0`; parent GCC v60o.

Native KI10/KS10 FLTR rounds half-ULP ties differently from the
project's nearest/ties-to-even compiler and portable-runtime convention.
Native FIX also fails the signed-minimum conversion in the unchanged
upstream conversion.c (first failing assertion at line 244).
The preexisting PDP-6-safe libgcc entries __floatsisf, __floatunssisf,
__fixsfsi and __fixunssfsi already implement the intended semantics.
Use them for local-address SImode/SFmode conversions across the CPU
profiles. An explicit unsigned FIX expander selects the existing
unsigned helper rather than a signed intermediate. The extended path
retains its prior behavior; it is not part of this acceptance.

No new runtime code, archive members, heap or persistent writable
storage. Correctness requires a tradeoff: native KI10/KS10 conversions
previously used one instruction or a short inline sequence, whereas the
shared routines require calls and may save four scratch words. Linked
program text can grow when a helper was not already selected. For the
new KI10 O0 oracle, __test_exit moves from 003232 to 003444 octal
(+138 words of preceding linked text/literals); this is not a universal
RAM delta. The existing libgcc archive is unchanged. Future fast-path
optimization must preserve the exact oracle, not change its rounding.

Four original fixtures: 32 historical failures removed, 64/64 candidate
PASS. Independent 245-row SF table (89 unsigned, 156 signed), volatile
casts, inverse representability, negative fractions and live arguments:
baseline 36/44, candidate 44/44. Host integer-only table audit passes.
Comparison of 1728 exact cells: before 1572 PASS, 108 compile_only,
32 run_fail, 16 compile_fail; after 1604 PASS, 108 compile_only,
16 compile_fail. All 32 recovered keys are the original four fixtures.
The 16 existing KCC-specific narrow-cast-conversion.c GCC compilation
failures are unchanged. No added failures.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h,
fp36-stage-v60q, fp36-oracle-{before,stage}-v60q,
fp36-guards-{before,stage}-v60q, fp36-installed-v60q.
Installed compiler-only install-v60q/local.tar.gz SHA256:
ddcad3c35b5795c983f2692ed039232c9a7e3f4ef5d41654c6b5aaec992d63b6
cc1 SHA256:
0841a09ace491a52bca8312d99187b58260688fc107a30e8a7d0e31092f8afdb
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77
No DAIMOS change or whole-matrix rerun claimed.
