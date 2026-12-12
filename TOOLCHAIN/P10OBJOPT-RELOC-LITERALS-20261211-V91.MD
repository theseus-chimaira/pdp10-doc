# P10OBJOPT relocatable literals V91

2026-12-11. Recheck selected V90 DSH and 17 native-tool domains using
existing V82 assembler markers and V295 DOBJ reader. All196 object
occurrences bind byte-identically. Automatic pool794 words (491
absolute,303 relocated). Raw absolute duplicates54 across domains;
not safe alias counts, and alternative domains overlap. For relocation
expressions preserve object identity/section/addend for local targets,
name/addend for symbolic targets and unrelocated halfword bits. No
identical relocated expressions within any domain. This is a conservative
census, not proof of semantic equality of distinct relocation forms or
an aliasing verifier. No general relocated literal merging attempted.
Only one relocated literal with zero high half; DSH symbol address.

One source-bound experimental transformation in V90 DSH execution
object: CAMN 011,[dsh_transient_v43] -> CAIN 011,dsh_transient_v43.
Both compare AC11 against the zero-extended relocated address and skip
on inequality. Use existing DAS and exact P10OBJOPT selector, joint
score and existing DLINK/DXRCHECK. No new Policy or generic rewrite
admission. Fixed-base DSH only. Reference DXR/map identical to V90;
both links pass DXRCHECK and startup adjacency. 10274 -> 10273 image,
BSS933, fold41 unchanged, resident model11207 ->11206. Candidate SHA256
14d1eeb7e0c27d066abd0e047800c22cb2aeafdd1335d9f5ca643447fa233c92.
One literal word and one operand memory fetch removed; no cycle timing
claim. Existing V74 frozen V363 96K GCC guest fixture:56/56 functional
probes PASS, orderly halt; PS12288 logical words, not peak. No new
production kernel, depth/swap/peak, or whole-tool qualification.

Census scripts, source patch, selected plans, binding records, logs,
input hashes and cumulative database in research/p10super-p10fold-
20261211-v91. Prior V90 hashes verified. Reused existing testkit harness;
no new test framework. No production install, KCORE/MRES changes or
Policy modification. Next investigate immediate forms of absolute
literals and residual epilogue/register normalization. Equal raw
constant values alone do not authorize pooling.
