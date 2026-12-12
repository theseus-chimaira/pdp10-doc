# P10OBJOPT GCC masked stack copy V103

2026-12-11. V102 identified a local GCC MOVEI/HRRZ/MOVE sequence in
MAKE's make_expand_value. Its HRRZ disappears at machine reorganization,
after peephole2 has missed the copy retargeting. The V103 experiment
uses a private snapshot of the actual tracked GCC working tree
(including existing local changes), matched baseline and candidate
cc1 builds, and the unchanged installed driver/runtime/assembler.
The reference compiler reproduces V102 MAKE ASM byte-identically.

GCC 3.2 peephole2 scans backwards; deleting only the redundant mask
would not revisit the same starting insn. Match the complete three-insn
shape in the existing local stack-address peephole family. Require
the actual recognized local MOVEI pattern, SP or SP+offset, nonfixed
nonglobal hard registers, no frame-related insns, and the existing
peep2_reg_dead_p(3, temporary). Extended addressing excluded. Preserve
full-width ADDI (which shares UNSPEC_ADDRESS), live temporaries and
ordinary two-insn peephole. Reuse a versioned backend predicate in the
existing late upper-bit analysis; peephole guard reads the cached
recognition code, rather than clobbering recognizer operands.

Initial tracked-only snapshot lacked generated subconfigure scripts;
regenerate using the existing build.sh --regen-only. First candidate
failed to compile because generated insn-recog.c does not have
CODE_FOR_MOVEI; factor the shared backend predicate, V103b patch.
Both private compiler builds now succeed. MAKE complete ASM diff
contains just MOVEI4,0777754(17)/MOVE1,4 -> MOVEI1,0777754(17).

Matched normal compiler-only V363 minimal userland builds (not V100
research-optimized image set), same runtime and production folding:

| Program | Baseline image | Candidate image | BSS | Byte identical |
| --- | ---: | ---: | ---: | --- |
| DSH |10311|10311|933|yes|
| MAKE |8924|8923|903|no|
| DARC |2493|2493|557|yes|
| DLINK |5819|5819|2803|yes|
| OBJDUMP |2972|2972|45|yes|

DXRCHECK 10/10 PASS. Native C semantic fixture baseline/candidate on
PDP6/KA10 4/4 PASS: conditional local pointer, live local, full-word
sum and right-half mask. Fixture ASM is identical across variants,
so these are regression controls, not direct positive-rule coverage.
KL10 extended compile control ASM identical, no extended guest run.
Execute actual extracted MAKE address construction on PDP6 and KA10
for both variants, seven SP words including address wrap, high-half
sentinels, unchanged AC2/3/SP and expected AC4 behavior: 4/4 PASS.
First fixture lacked __test_exit and first generated site harness
incorrectly printed decimal17 as octal21; corrected fixture/harness,
not compiler workarounds. No whole MAKE guest run, measured timing,
or peak VM proof. DSH V100 remains separate 10213/933/41 reference.

Evidence and both patches in research/p10super-p10fold-20261211-v103;
private source/build path in data/work-v103.txt; native tests under
daimos-testkit/tests/experiments/daimos-p10objopt-gcc-stack-copy*
20261211-v103.*. Final patch gcc-masked-stack-copy-v103b.patch.
Do not install or merge until compiler qualification and reconciliation
with existing dirty GCC changes. No KCORE/MRES or Policy changes.

All 9093 V102 input hashes verified; 9154 V103 inputs/evidence
recorded; cumulative SQLite integrity OK.
