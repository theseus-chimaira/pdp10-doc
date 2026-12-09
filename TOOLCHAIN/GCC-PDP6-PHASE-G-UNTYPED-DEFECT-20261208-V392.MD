# PDP-6 GCC untyped-call defect reproduction v392

2026-12-08. Generator 577 (untyped_call) is naturally reached by GNU
__builtin_apply_args, __builtin_apply and __builtin_return.
Two minimal fixtures exercise four register arguments and an additional
fifth, stack-passed scalar. Each independently checks an ordinary direct
call before checking the forwarded call.

Test installed v382 and compare plain and instrumented assembly for
base/PDP-6, native71/raw72 and O0/O1/O2/Os. Both AAP and SIMH halt
normally and agree on every result. All 32 configurations emit one
nonnull generator 577 return; all 32 observer/plain assemblies agree.

Register-only: 12/16 pass; all four O0 configurations fail the forwarding
check. Stack argument: 0/16 pass, across both ABIs and architectures and
all optimization levels. Total 64 model runs: 24 pass, 40 reproduce
wrong results, with __test_exit=1 and fail_id=1. The ordinary direct
calls do not fail. The first runner incorrectly required the AAP
termination field in SIMH reports; correcting the HALT recognition and
rerunning the matrix gives the above results.

Source analysis identifies three distinct problems in the generic
untyped-call implementation for the word-addressed target:

* Argument/result save-block layout sizes are C bytes, but the
  adjust_address offsets on this target are physical words.
* Incoming argument displacement subtracts a byte count from a word
  address and assumes a one-past endpoint, rather than the PDP-10
  downward argument order. The generic dynamic allocation adds alignment
  slack, which can put the copied argument block below the call's
  actual stack argument positions.
* Ordinary stack-pointer copying matches move_from_sp, which strips
  the pushdown counter half. Restoring this as a raw stack word is wrong.

The evidence does not establish all repair requirements for variable
argument sizes, structure results, or every call ABI context. No source
repair or new installation is claimed. Preserve the existing successful
generator count of 87/104; record 577 separately as reached but defective,
not as qualified. Prioritize a correct private repair and a regression
matrix before promotion. No KA10 work.

Manifest PDP6-GCC-PHASE-G-UNTYPED-DEFECT-20261208-V392.json.
SHA256 c7b5a35ead43f5a9e255a17d3c973d70643fbd3e1584f973ecededbb0c9df716.
Evidence HOME/tmp/gcc-phase-g-untyped-matrix-v392-r2.vdSgpEWq.
Testkit script ownership: 1429 scripts, zero issues.
