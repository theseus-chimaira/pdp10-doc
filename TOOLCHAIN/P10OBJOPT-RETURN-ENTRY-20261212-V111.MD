# P10OBJOPT register-role return entry V111

2026-12-12. Reuse V104/V110 exact source-bound census on the complete
V385 pre-strip corpus:34 objects,10104 marked instructions,32957 adjacent
sequences,266 tail occurrences,14 different-raw shape groups/93 sites,
177 syntactic rule hits. V106 retained-only corpus excludes two unused
objects and has the same 14/93 collisions. No general renaming proof.
Four frozen V385 GCC minimal builds (-Os baseline, -frename-registers,
-fcprop-registers, both) reproduce identical DXR and map. No compiler
source change.

Six reviewed closed-C MOVE1,4/JRST p10frame_pop3_v301 pairs become
JRST p10frame_pop3_ret4_v111. Add MOVE1,4 immediately before the existing
first POP3 entry, with a separate label. Original helper entry labels,
register save/restore order and stack geometry unchanged. No additional
executed instruction or stack slot. Do not apply this insertion before
POP2/POP1 because these entries have preceding fallthrough. Reuse V296
exact source binding and existing V301 native71 helper contract; no new
verifier or Policy. Compare whole coherent object alternatives using
production folding/linking and separate fixed V80 score manifests.

| Variant | Image | BSS | Raw fold words | V80 modeled resident | PURE skip |
| --- | ---: | ---: | ---: | ---: | ---: |
| V385 |10487|83|46|10616|10496|
| V111 |10482|83|46|10611|10496|

Raw plans include discarded-object folds. V80 score is a pre-strip
model, not linked footprint. DXRCHECK and existing exclusive-BSS-end
PURE marker check PASS. Candidate SHA256
6d4557708c5277a57545512d1214fd3c410362b85fcda3015c15b6864228751c.
Actual generated helper original/new entry test PDP-6/KA10 2/2 PASS,
versioned testkit driver replay 2/2 PASS. Frozen V385 kernel/media,
private repack, current installed PDP-6 SIMH,96KW, full existing
functional profile56/56 PASS, PS12288 logical words and CLEAN shutdown.
No depth/swap/physical-peak/timing measurement. At fixed VM, unchanged
PURE sector geometry; no physical DROP/restore claim. Research in
 daimos-tools/research/p10objopt-register-20261212-v111, testkit
 tests/experiments/daimos-p10objopt-return-entry-20261212-v111.s/.sh.
No production install, compiler/Policy/kernel changes or commit.
