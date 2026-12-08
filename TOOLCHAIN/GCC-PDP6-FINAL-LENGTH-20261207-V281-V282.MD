# PDP-6 GCC finalized-length diagnosis v281 and BLT repair v282

## v281: distinguish maximum and finalized lengths

Repeat all 24 successful v279 natural boundary traces on frozen v277.
Read both insn_default_length and get_attr_length immediately before
get_insn_template; retain the exact source, final assembly, previous
per-call boundaries and the default length results. The 12576 printer
calls and 1078 default length differences reproduce exactly. Of these,
707 are correct variable-length shortening results: cbranchsi (453),
decrement_and_branch_until_zero (225), move_and_skipsi (23),
test_extract_skip (4), and cbranchdf (2). Final length equals the
emitted inline words in those cases. Do not modify those attributes
merely because their conservative default exceeds the chosen length.
There remain 371 finalized length observations to classify.

## v282: correct pdp10_blt_setup

All four alternatives in pdp10_blt_setup emit MOVEI then HRL/HRLI.
The default length was one, despite the two-word template. Add the
unconditional length attribute 2; no template, cost hook, operand
constraint or RTL change. Generated insn-attrtab.c differs only by
adding code 117 to the length-two group; other generated changes are
MD source line metadata. Private v282 candidate built from copied
v277 build tree and prefix. Exact frozen v277 remains preserved.

108 strict cases on each compiler, covering all four alternatives,
base/native PDP-6 and both ABIs, three destination ACs, direct,
register and indexed addresses including SP: old length 1, new 2,
all printer sequences identical. All 97 actual natural BLT setup
calls now have both default and final length 2, same UID/sequence.
All 24 natural fixture objects identical. The existing model evidence
is retained by identity within this scope; no new model execution
claimed. BLT selection: 384 checks pass, eight unoptimized/KA10
control assemblies exact (no KA10 integration).

274 original observations remain: sign_extendsi 93 (73 too short,
20 late elisions); cbranchltu 88; extension elisions 64 across four
patterns; anonymous extraction code 30 (14); movdi (6); extv_reg (4)
and extv_memsi (5). They require individual bound/context review.
These are counts from the v281 baseline minus the verified 97 BLT
cases, not a new whole-candidate measurement. Full v282 producer
and cost rebind, source coverage and deployment remain open.

Registered manual audit/test in pdp10-testkit. No production install
or commit; existing script ownership audit has 36 unrelated issues.

Evidence:
- PDP6-GCC-FINAL-LENGTH-20261207-V281.json
  SHA256 2e3ebc41de59d8b7d8a78a1ebeae2fdfd645c82948a8e983200bf8c378da9816.
- PDP6-GCC-BLT-LENGTH-20261207-V282.json
  SHA256 472507cecd2ce5650befb182da2ec0951dc18704a83d92095b954cbe362a69c5.
- Private work HOME/tmp/gcc-pdp6-final-length-v281.PDi9EFjJ and
  HOME/tmp/gcc-pdp6-blt-length-v282.fkziARKK.
