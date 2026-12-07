# PDP-6 GCC static sequence and length audit (v233)

G2 audit of the 382 static alternatives against the v225 and v233
machine-description inventories. Seven missing length attributes in
pdp10.md were repaired: codes 8/9/133/274 have length 2, code 134
length 5, and codes 135/136 length 6. The prior default was 1.
The mandatory split sentinel is not an output instruction. Four
zero-output alternatives have length zero. All 381 other static
alternatives now have exact template word lengths.

The private v233 build changes only the seven MD attributes. The
attribute table has seven new cases; output/extract table differences
are anonymous source-line labels only. The other compared generated
tables are identical. Generated code numbers and all 64 compiler
profile states are unchanged. Six anonymous definition IDs change
with their source hash, and are explicitly mapped in the result.

924 original and corrected -dp translations each yield 723913
annotations, of which 209778 are static template events (220900
instruction lines), 514135 are dynamic annotations. The natural
static witnesses cover 94 alternatives; 283 executable alternatives
are not witnessed here, four emit nothing, and one is split-only.
All complete matched sequences retain their exact text; 294 ADD/TLC
and 56 scalar QI events now report correct lengths. 224008 register
and 498 paired-register checks pass. The three negative controls
reject a missing word, changed literal and differing repeated operand.
Declared constraints, guards, 673 instruction template occurrences,
40 local branch targets and four loop paths are recorded. Operand
access follows the first constraint character as in recog.c. Printed
syntax is not a resolved relocation, and isolated timing costs are
not summed as sequence execution times.

Removing only the exact -dp annotations reproduces every v226
assembly. Independently, all 924 unannotated v233 translations and
300 floating translation units (126 configurations) are byte-identical
to the v226 baseline. The first floating replay used a wrong source
root for the fold fixtures; the corrected replay covers all cells.
No new guest runs or target size/speed changes were measured. The
20 retained archive bytes and 12 tool binaries match v232; archives
have not yet been rebuilt by v233. The previous v225 acceptance and
2254-form ledger remain historical evidence, not v233 source closure.

Permanent audit: pdp10-testkit/tools/audit-gcc-pdp6-static-sequence-v233.py.
Private evidence: /home/theseus/tmp/gcc-static-join-v233.44LW23vs. Old/new annotated trees, plain-v233,
floating-r2-v233, corrected profile inventory and build log are retained.
The audit supports --audit for revalidation and a fresh annotated run.
The final manifest binds the four reports, generated files, compiler,
source and retained archives/tools. Private prefix: /home/theseus/tmp/gcc-static-join-v233.44LW23vs/prefix-v233.

Remaining: current compiler rebind of archives, hooks, synthetic and
transaction/producer observers and form inventory; operand/sequence
contexts for the unobserved static templates and dynamic/lowering
roots. Frozen DAS V8/DSH sources are retained with live drift explicitly
recorded. No source or deployment acceptance, no production installation.

Manifest: PDP6-GCC-STATIC-LENGTH-FINAL-20261206-V233.json.
SHA256: 598ee9d5c111d8e3e1282a366cf774f272d6b43a6c84198adde0303d60bd6d61.
source_complete=false, deployment_ready=false.
