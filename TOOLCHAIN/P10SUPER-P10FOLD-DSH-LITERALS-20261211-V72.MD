# Extended DSH literal pool V72

2026-12-11. Research only; V71c retained32 object inputs and recorded
hashes reused. Explicit selected source operands, not an unrestricted
literal aliasing policy. Keep existing permanent frame helper pool.

Eight additional shared constants: -1, -2, negative signed comparison
limit, AND mask and four absolute indexed byte-pointer descriptors.
Derive the exact values using DAS on the original literal spellings,
rather than implementing another assembler expression parser. Emit
explicit octal full-word constants. Only the specific CAM, AND, LDB
and DPB uses are selected. DPB uses a fixed pointer word and writes the
addressed byte, not the descriptor. No ILDB/IDPB, address-valued symbol
literals or arbitrary equal data aliases. No new Policy or verifier.
58 operands (48 TEXT,10 executable DATA) in six consumer objects and
eight constants in existing helper; fixed regression confirms original
instruction LH and exact literal value for all58. All zero addends.

| Variant | Image | BSS | Fold words |
| --- | ---: | ---: | ---: |
| V71c folded |10317|830|41|
| V72 plain |10349|830|0|
| V72 folded |10308|830|41|

Raw TEXT9287->9278. Three DXRCHECK PASS; greedy and exact images
byte-identical. Existing non-PURE startup adjacency conditions PASS.
No extra instructions or calls. Reuse existing P10RUN regression
infrastructure with fixed native ASM fixture reading actual V72 pool:
comparisons, mask, LDB and DPB versus original literals. PDP-6/KA10
2/2 PASS. Not full consumer function or DSH guest execution; the
runner's assembler options are not established identical to DAS -F -C.

Recomputed V45/V58 suffix census unchanged:161 exact pairs,266
one-JRST directions,63 compatible donor intervals;26 sites/59 net
words after conflicts. All six penalty searches complete. P10SUPER
score0, one advisory peephole remains. Projected10249 with suffix
folding, not linked or qualified; cold-symbol Policy unchanged.
Need68 words to <=10240,69 strictly below;9 to strictly below10300.
No peak RAM or timing measurement. Integrated V359 remains10343.

Research daimos-tools/research/p10super-p10fold-20261211-v72/:
source experiment, exact literal probe,58 operand comparisons,
link/suffix records, input hashes, native log, SQLite versioned
snapshot dsh-functions-super-fold-v72.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-dsh-literals-20261211-v72.s/.sh.
No production edits, installation, merge or DSH system guest work.
