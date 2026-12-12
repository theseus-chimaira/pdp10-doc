# DSH-targeted suffix census and source-bound peepholes V70

2026-12-11. User explicitly requests continued P10SUPER/P10FOLD
research with DSH as corpus. Use isolated V359 retained32 objects and
V69 exact min1 reference. No productive DSH changes or system guest
runs. All V69 recorded input hashes verified. Reuse V45 range/shape
adapter and V58 weighted exact selector; no new verifier or Policy.

## Report-only additional suffixes

158 distinct pairs,158 exact; 260 one-JRST directions overall,60
baseline-compatible donor intervals,81-word interval-only upper bound.
Weighted exact conflict selection completes with 24 sites/55 net words
(713 nodes), retaining V69 donor and anchor ranges. Alternatives with
higher synthetic jump penalty:18 sites/49 words,9/31,2/10,1/6. All six
searches complete. Biggest donors: execution layout18, variable code7,
environment encoder6, postfix parser5, s6_join4, others15. No retained
JRST plan emitted. Existing explicit cold-symbol Policy still required;
not all sites classified cold. 10341-55=10286 projected image, not linked
or qualified. Re-evaluate after any source/layout change. No measured
hotness, speed or peak RAM. Not an additive guarantee with peepholes.

## Source-bound peephole witnesses

V69 report identifies three ADDI1/JRST pairs. Two direct assembly
sources reproduce original V359 DOBJ byte-identically under DAS -F -C.
Replace ADDI 2,1 / JRST s6_append_raw_v209 with AOJA in the packed
append wrapper (valid bounded pointer); ADDI 15,1 / JRST s6o_find_v297
with AOJA in bounded option-index loop. The local report admission is
not a general flag/overflow proof. No new automatic rewrite/emitter.
Third candidate dsh_receive_release_v313+074 in synthesized layout
remains unmodified. Keep source patches in research only.

| Variant | Image | BSS | Fold words |
| --- | ---: | ---: | ---: |
| V69 retained exact |10341|830|41|
| Append only |10340|830|41|
| Getopt only |10340|830|41|
| Both |10339|830|41|

Decimal 36-bit words. Four exact selections and DXRCHECK PASS; V69
reference reproduced byte-identically. Startup adjacency checks PASS.
No BSS growth, no additional jumps. Reuse existing testkit V209 packed
append and V127 scanner fixtures, compile against isolated V359 headers.
Reference/candidate standalone SIMH PDP-6/KA10,8/8 PASS. Test runner
assembles sources (not proven byte-identical to DAS -F -C link objects).
No full DSH guest execution, exhaustive flag or peak RAM qualification.
No new testkit C code; existing tests reused. Initial unsupported DAS
-c invocation corrected before measurements. Need99 further image
words to reach <=10240,100 for strictly below. Reference integrated
V359 remains10343, not replaced by this experiment.

Research daimos-tools/research/p10super-p10fold-20261211-v70/:
source patches, exact suffix directions, selected candidates and
tradeoff, four link/plan records, native log, inputs, SQLite snapshot
 dsh-functions-super-fold-v70.sqlite3 (integrity ok).
No installation, merge, production changes, new Policy or system test.
