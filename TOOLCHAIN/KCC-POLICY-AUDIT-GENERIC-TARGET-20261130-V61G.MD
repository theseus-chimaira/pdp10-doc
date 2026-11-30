# KCC policy audit and generic target macro

User requested KCC policy failures be handled as well as GCC compilation
and linker failures. Historical full-sweep-current contained 258 KCC
policy failures in 77 sources (189 noopt, 69 opt). All 258 reproduced
with the installed host compiler. This is separate from GCC's audit.

## Generic target macro

KCC source parent 26471a9 (v65b), repair e3d97f9, testkit 7cc54461.
The requested tgarch, not the physical implementation tgcpu, now selects
__PDP10_PDP10__ for TGARCH_PDP10. Native KA10 and generic PDP-10 share
an instruction subset but are not the same target profile. No new
macro is defined on native or base targets. Six generic historical cells
pass on the candidate. Eight native cells of this generic-only fixture
were incorrectly admitted; retire these eight as inapplicable, not PASS.
All original generic macro assertions and registrations remain mandatory.
The new special test checks presence and absence in 16 preprocessor
controls (eight accepted target spellings, opt and noopt). KLX requires
a MULTI_SECTION build and was not tested. Host declared-oracle audit
passes: 465 directives, 29 assertions, synthetic mutation checks.

## Source versus installed compiler discrepancy

The installed host binary is older than the current source checkout.
A fresh source build exposed 16 additional optimization policy failures
in four previously passing groups (four native optimized cells each):

- terminal-commutative-ac1-codegen.c
- cheap-optimizer-final.c
- dimode-wide-identity.c
- gnu-packed-internal-stream-shape-1.c

Rebuild the unchanged 26471a9 preprocessor object and link it with the
same current source objects as the candidate. The 392-cell guard set
(76 sources) compares installed 148 PASS / 244 policy_fail, rebuilt
parent 132 PASS / 260 policy_fail, patched source 132 PASS / 260
policy_fail. All 392 generated parent/candidate assemblies are byte
identical. The 16 differences predate this macro patch. They are
policy failures; execution correctness and whether newer instruction
sequences are superior have not yet been established. No assertions
were relaxed to accommodate them. The 244 other historical policy
failures persist, including the two unoptimized pointer/copy fixtures.

The macro source change is committed and pushed, but the host binary
is NOT installed. Installing the current build would introduce the 16
additional observed policy failures relative to the installed binary.
Staged local.tar.gz exists for verification, not approved deployment.
Installed historical count after scope correction: 250 applicable
failures (six generic macro failures awaiting deployment, 244 other
historical failures). Candidate current-source count: 260 observed
applicable policy failures (244 historical plus 16 extra), not a full
KCC matrix sweep. Do not mix these with GCC's 2456 unresolved historical
cells. No GCC/DAIMOS or runtime archive changes.

Evidence root $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
kcc-policy-historical-v61g.tsv, kcc-policy-before-v61g,
kcc-macro-stage-v61g, kcc-macro-full-before-v61g,
kcc-macro-source-parent-v61g, kcc-macro-full-stage-v61g,
kcc-macro-oracle-audit-v61g.log, staged-kcc-macro-v61g/local.tar.gz.
SHA256 staged archive fd0356c74aa0415df155266b25e13b0af383ac619890ee5508e47391459a4e3f;
staged host binary 1b0aa682f3d2783536de823f34f0c7908566e6c0e7491234a3f5ca4056f60fd7;
unchanged installed binary 98c6baf40d1b7641561f0a05e90e8509e8990fecd9dc18a40083dfe0666b4799.

Next: establish source-matched baseline and assess the 16 additional
policy failures, preserving actual optimized code quality. Audit
remaining policy scope against original optimized and noopt contracts;
never count a disabled optimization as a compiler correctness repair.
Continue GCC compilation closure (20 hosted-interface cells) as well.
