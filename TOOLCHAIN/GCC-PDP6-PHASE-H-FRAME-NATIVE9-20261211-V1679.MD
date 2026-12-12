# PDP-6 GCC Phase H: frame native9 V1679

V1666 adds an atomic frame-native9 instruction to experimental
V1658, reusing the existing V923 proof of a first native9 slot
with an exact virtual frame/argument origin. The index quotient
adds the eliminated effective address via ADDI; HLL installs the
selector from the shared four-word table. The separate pointer
base is no longer loop-live. V1666 focused116 PASS, -7990 words/
-2760962125 ticks/-108 summed stack vs V1631, eight individual
stack losses (previously ten). Not qualified.

V1668 isolates the frame lowering and canonical table reference
on V1631, excluding the broader register-origin, CSE scratch, GIV
and reload experiments. All256 O2 PASS,36 changed,-2816 words/
-811474684 ticks/-14 stack,zero absolute loss. V1670 also enables
the same frame rule at Os,256 PASS,36 changed,-1690 words/
-699147382 ticks/-14 stack vs V1631. V1675 defined frame object
fixture32 guest PASS,local and by-value parameter arrays, n=-4..19,
raw pointer and byte guards across calls, nine actual new frame
sequences per candidate assembly. One-past and ordered physical
transaction checks not part of this fixture.

H1024 both modes PASS,72 changed,-4506 words/-1510622066 nofold
or -1514385216 legacy ticks/-28 stack,zero absolute loss. G462
objects exact both modes,130 comment-only changes. KCC0/814.
O2 actual154/256 (12 ties),Os actual4/256 (28 ties), DI roots
+13 and element address +8 words in native PDP6 both ABIs.
Os itself improves absolutely. Cumulative -6712 words/
-2003116818 nofold or -2006888168 legacy ticks/-32 stack vs V1454.
Private candidate; relative Os deficits, ordered access evidence
and clean release remain open. No policy waiver.

Manifest PDP6-GCC-PHASE-H-FRAME-NATIVE9-20261211-V1679.json
SHA256 f258b4a1961e92674863716e6e96f30acb45a83d55552ad009f15d68cc49dbc7.
