# PDP-6 GCC Boolean and halfword template contexts (v238)

Continue the interrupted v236 matrix using the v237-qualified v236
compiler, retained V8 DAS and current MD operand predicates and
constraints. Select 128 single-word templates with opcodes 400..577.
All 83 previously unwitnessed paths now have bounded actual compiler
printer and machine contexts. Preserve 42 natural witnesses, two
AC0 regression witnesses and the HRREM recognizer witness.

Four base/PDP6 71/72-bit configurations each generate 4068 outputs
using get_insn_template and output_asm_insn with selected hard RTL
operands, actual predicates, integer/zero constraints and scalar
memory/alignment guards. Index class x excludes AC0. Seed assembly
unchanged in every profile. 16272 instruction words exactly match
independent numeric encoding. Check 216 RH18 literal relocations
and contents; six distinct pool words per profile. No DATA/BSS.
All four printer and object hashes identical, four reassemblies exact.

Use the existing independent v231 word and EA timing oracle for eight
selected data/index contexts per printed word: 130176 intervals, full
fast AC state, operand contents and next PC checked, exact ticks.
Repeat machine samples byte-identical. Missing, duplicate, wrong tick
and wrong opcode controls reject. Direct/indexed AC/core and literal
contexts only; no flag, general RTL recognition, arbitrary memory
metadata, complete constraint satisfaction or reachability claim.
No new guest programs. Synthetic operand predicates do not establish
that every combination is a recognized complete RTL instruction.

The initial inventory refresh included match_dup entries that have
no predicate field. Restrict the refresh to actual predicate-bearing
operands; corrected r2 passes. No new compiler or assembler repair.
Retain frozen tool identities and record live source drift separately.
No new KCC qualification. The existing 2262 observed-form ledger
remains separate from these synthetic static contexts.

Of 377 nonempty static templates, 225 now have an output witness,
152 remain unwitnessed. Four zero-output and one split-only alternative
are separate. The 283 prior semantic/RTL/operand/sequence context
review obligations, 121 dynamic roots, 104 lowering roots, live tool
reconciliation and G6/G7 remain open.

Registered test: tools/audit-gcc-pdp6-logic-context-v238.py.
Private work: /home/theseus/tmp/gcc-logic-context-v238.CVliF9Lf. Successful run-r2-v238 and repeat-v238.
Manifest: PDP6-GCC-LOGIC-CONTEXT-FINAL-20261206-V238.json.
SHA256: 92fac019369760519daee91c40ec48555597f35bedb057a92ee47f2bb2077869.
source_complete=false, deployment_ready=false.
