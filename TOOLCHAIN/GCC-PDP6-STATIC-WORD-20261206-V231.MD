# PDP-6 GCC static ordinary-word context extension (G2, v231)

## Finite context qualification

Use unchanged corrected v225 cc1 and qualified V8 host tools. Of
62 additional static opcode values identified in v230, 50 are
ordinary word operations: three moves, two ADD/SUB both-result
operations, 27 Boolean, 15 halfword and three skip/test operations.
Use the existing independent word_ticks, address_ticks and control
prediction models, not observed times as input. The new C harness
uses the existing independent word/halfword/Boolean result oracles
and checks every fast AC, fetched operand and disjoint indirect
pointer, as well as next IT0 PC. No flag claim.

295245 exact isolated intervals. Direct fast and core addresses,
selected immediate values, all AC and X register fields, selected
full-word index values, operand aliases with AC/X, and one disjoint
fast/core indirect hop. Selected arithmetic carry lengths, bit
patterns and signed endpoints. No arbitrary pointer chain, code
alias, interrupt, all-value or physical timing assertion. Test
contexts conservatively include shapes outside individual source
constraints; no claim that every sampled shape is naturally
reachable. Five negative sample controls reject. Independent full
repeat produces identical vectors, executable, samples and report.

## Remaining static producer work

72 of 94 gap alternatives now have sampled bounded contexts for
all their additional opcodes. The remaining 22 use FSC (132),
FADR/FSBR/FMPR/FDVR M/B (146/147/156/157/166/167/176/177),
IMULB (223), DIVM (236), ROTC (245). The complete static producer
constraint/sequence join is still open. Do not extend the 2254
observed-form count using this separate synthetic domain. 121
ordinary dynamic roots and 104 lowering roots remain to reconcile.

Current V9/V10 DAS development is outside qualification; retain
exact V8 source snapshots and binaries; DSH Makefile remains frozen.
No compiler changes or new standard guest runs. G2/G5-G7 remain
open, source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-static-word-v231.CF43HkRm. Prefix:
HOME/tmp/gcc-floating-join-v225.zEfwlFQc/prefix-v225.
Registered script tools/audit-gcc-pdp6-static-word-v231.py with
--prefix, --work, --output. Run-v231 and repeat-v231 each produce
295245 vectors and samples. Retain deterministic gzip sample TSV
and raw sample SHA256; exact report lists sample ranges per opcode
and path IDs/constraints. Final manifest: PDP6-GCC-STATIC-WORD-FINAL-20261206-V231.json.
SHA256: e34f2766f19d79f05b6d4347ac04c19d0457b9b193c7ef97133fbf22e9dfcbdd.
