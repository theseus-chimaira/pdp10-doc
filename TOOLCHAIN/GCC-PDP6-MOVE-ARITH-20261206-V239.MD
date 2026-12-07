# PDP-6 GCC ordinary movement and arithmetic template contexts (v239)

Continue the source inventory with the unchanged v236 compiler and
v237/v238 evidence. Select 45 of 53 single-word templates in the opcode
ranges 200..217 and 270..277. 34 previously unwitnessed paths now have
bounded actual compiler printer/machine contexts. Nine prior natural
witnesses and two targeted AC0 regression witnesses are preserved.
Eight special alternatives are outside this batch: three scalar QI
metadata/extension templates, move_two_halves, two MOVS rotate-operator
alternatives and two already naturally witnessed SF literal alternatives.
EXCH, multiply/divide and multiword sequences require separate oracles.

Each of the four base/PDP6 71/72-bit configurations generates 1302
actual printer words, with current operand predicates and constraints
(including the repaired MOVNI index class x). Seed assembly unchanged.
5208 independently checked instruction words, 72 RH18 literal
relocations and six distinct literal words per profile. No DATA/BSS.
All printer and object hashes identical across profiles; reassembly
byte-identical. Direct/indexed memory and register aliases, immediate
and numeric literal forms are represented.

Reuse the independent v231 word and EA timing oracle for eight selected
data/index contexts per printed word: 41664 intervals, full fast AC
state, operand contents and next PC checked, exact ticks. Repeated
samples byte-identical; four negative sample controls reject. Not a
flag, complete RTL constraint satisfaction, general source reachability
or arbitrary memory metadata claim. No new guest runs. The initial
witness-count expectation was 32 rather than the actual 34 because the
two excluded SF literal forms already had natural witnesses; corrected
before any accepted probe execution. No new compiler or assembler repair.

Of 377 nonempty static templates, 259 now have a natural or synthetic
output witness, 118 remain unwitnessed; four zero-output and one
split-only alternative separate. All 283 prior semantic/RTL/operand/
sequence context review obligations, 121 dynamic and 104 lowering
roots remain open. The 2262 observed-form ledger remains separate.
Live tool/source drift stays explicitly separate, no KCC promotion.

Registered test: tools/audit-gcc-pdp6-move-arith-v239.py.
Private work: /home/theseus/tmp/gcc-move-arith-v239.CPmDseUt. Successful run-r2-v239 and repeat-v239.
Manifest: PDP6-GCC-MOVE-ARITH-FINAL-20261206-V239.json.
SHA256: 9f43f64033537f8bc804bfa71e014d7f9df1f6384960eea52d9584b7b5f6c6c6.
source_complete=false, deployment_ready=false.
