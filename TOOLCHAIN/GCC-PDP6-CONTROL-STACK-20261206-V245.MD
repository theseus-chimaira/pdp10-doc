# PDP-6 GCC control flow and stack contexts (v245)

Continue v244 with unchanged v240 cc1 and retained V8 DAS. Eleven
previously unwitnessed single-word templates: NOP, four indirect_jump
alternatives, PUSHJ, casesi_tablejump, POPJ, pushsi_combine and the AOJA
and SOJA peepholes. Four base/PDP6 71/72-bit profiles, 122 actual
printer outputs each, 488 total. Current generated table, selected
operand predicates and constraints, actual ABI and nonextended flags.
Use real CODE_LABEL/LABEL_REF and POST_DEC MEM operands. 96 local
label and 36 literal RH18 relocations; nine distinct literal words
and one table word per profile. No DATA/BSS; independently expected
instruction fields and relocation addends checked. No full recognition
or arbitrary symbolic relocation claim.

5248 control and 2560 stack isolated intervals, using independent
v210/v215 result, PC, EA and pulse timing models. Every fast AC guarded,
selected direct and one-hop indirect targets, indexed table and
register pointers, AOJA/SOJA signed carry boundaries, JFCL NOP flags.
Stack uses conventional AC 17 (octal); check both halves, stack word,
full PUSHJ return word and POPJ target, selected flags and PDL overflow.
Selected stack locations in core, direct/indexed operands and aliases.
No arbitrary stack register, deep indirection, interrupt delivery or
full RTL producer/consumer equivalence claim. Peephole output witness
is not proof of peephole transformation reachability or flag liveness.

Initial matrix passed but indirect literal probes reconstructed only
RH and did not explicitly sample the actual table base. Strengthen
full pointer word and table-base checks, and verify operand classes
and matching registers. Two complete runs of the strengthened version
(run-r2-v245, repeat-v245) have identical reports, printer output,
DOBJ objects, vectors and samples. Each run repeats machine samples;
three negative sample controls per family. No compiler or assembler
repair, no new guest runs. Existing 2262 observed forms remain separate
from synthetic contexts. No live DAS/DSH or KCC qualification.

312/377 nonempty static templates now witnessed; 65 unwitnessed.
All 283 prior semantic/RTL/operand/sequence reviews remain, including
v243 scalar SI upper-word and UNSPEC width questions. 121 dynamic and
104 lowering roots remain open. Next multiword template sequences,
including floating comparisons/conversions. No installation or commit.

Registered test: tools/audit-gcc-pdp6-control-stack-v245.py.
Private work: /home/theseus/tmp/gcc-control-stack-v245.22PGTyEw.
Manifest: PDP6-GCC-CONTROL-STACK-FINAL-20261206-V245.json.
SHA256: 4bf37e3737768bcab05bbe06eb472452657b816972ad5121c19e2b4f8cd4693f.
source_complete=false, deployment_ready=false.
