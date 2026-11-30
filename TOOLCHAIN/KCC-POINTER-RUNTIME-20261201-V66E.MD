# KCC v66e: live byte pointers and dead stack updates

KCC c7191b2 (parent f470d41); PDP10-testkit 952d434a; branch kcc-repair-20261130-v65s.
Runtime correctness remains ahead of optimization policy and static
memory reduction.

## Negative byte-pointer adjustment

The generator's constant-negative native byte-pointer expansion in
`gbyteptrconstminus()` temporarily pushes the pointer, adjusts the
word coordinate on the stack, restores the pointer and executes the
remaining IBPs. `code0()` consumes its operand VREG. Using it for
both PUSH and POP released a still-live pointer and returned that
released VREG to the caller. Subsequent expression generation could
allocate its physical register again and overwrite the pointer.
Use `code00(P_PUSH, R_SP, vrtoreal(p))` and the corresponding POP;
retain the allocated VREG across the temporary save and restore.
Stack offsets and byte-position arithmetic remain unchanged.

The original GNU void-pointer alignment test recovers all ten
optimized failure keys. The first pointer-only repair recovered
these ten while the nine struct-member failures remained, confirming
that the defects were independent. A separate versioned source
covers three pointer types (GNU void, unsigned char, short), seven
negative offsets and twelve starting positions, 252 combinations
per execution. Test equality, dereference and pointer difference.
Baseline v66d: 12 pass, 10 run_fail; v66e: 22 pass.

## Dead stack update with live accumulator

`killstack()` formerly converted arithmetic BOTH operations into
MOVE temporarily and called `foldrcse()` to reuse a memory value.
This changes the read/modify dependency into a definition. The
backward CSE scan may eliminate the current instruction and change
the peephole buffer, or eliminate inputs still needed by arithmetic.
Restoring the opcode does not restore those dependencies. Actual
producer trace of the failing struct-member expression shows an ADDB
and a subsequent load, followed by loss of the arithmetic operation.

When a stack write is dead, remove only POF_BOTH, preserving the
arithmetic operation and its accumulator result. Mark the memory
operand read in the normal backward scan. A subsequent load still
requires the write, so the existing live-store path retains BOTH.
The original struct-member test recovers nine optimized failure keys.

A direct production KGEN/PCODE/KOPT fixture exercises ADD, SUB, AND,
IOR, XOR, IMUL and two controls in which the stack value remains
live (a later load and a second arithmetic update). All eight cases
run with and without optimization on four CPUs. Baseline reproduces
24 expected wrong-result executions; other 40 pass. Candidate:
64/64 pass, with assembly checks for the retained/removed B bit.
This removes an unsafe CSE invocation, not the stack optimization.

## Verification

- Exact original-source replay: 40/40 pass, 19 recovered runtime
  failures and 21 byte-identical passing assemblies. Original source
  files, matrix rows and expected results unchanged.
- Seven parse/gen/object optimization partitions per original source
  on PDP-6, all 14 pass.
- New negative-live fixture: 22/22 pass across the KCC matrix.
- Actual producer/consumer stack fixture: 64/64 pass.
- Three pointer fixtures through production KCPP/KPARSE/KGEN/KOPT,
  both modes and four CPUs: 24/24 actual executions pass.
- Standard integrated/split byte identities: 82/82 pass.
- Policy guards: all 392 assemblies unchanged (244 pass, 148 fail).

Full selected replay of the same 484 regression/base/runtime paths:
7842 cells, 6786 successful executions, 1056 compile_only, zero
failures. Exact v66c baseline comparison retains every earlier
6767 pass and 1056 compile-only outcome, and recovers all 19
run_fail keys. 61 assemblies changed, all optimized (including
prior v66d pair repair); no unexpected status transitions or
missing keys. See `PDP10-KCC-POINTER-RUNTIME-DIFF-20261201-v66e.tsv`.
Full current KCC semantic matrix: 22090 scheduled cells, not replayed.

No KIR/KPCODE record change. New regression sources and exact
recovered-key manifest registered in PDP10-testkit. The historical
raw ledger remains 280 (132 runtime, 148 policy), and the additional
19 v66d failures are resolved. Prior target ports verify 110 of the
historical runtime obligations. Remaining 22 profiling cells are
feature-dependent; no instrumentation extension added. Unsupported
historical cells remain unchanged. No full semantic-matrix claim.

## Native footprint and isolated installation

| Phase | Image | BSS | Total | Delta v66d |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31843 | 3464 | 35307 | 0 |
| KPARSE | 59556 | 3301 | 62857 | 0 |
| KGEN | 59275 | 1400 | 60675 | -31 |
| KOPT | 26096 | 3785 | 29881 | 0 |

All five native images link and validate. Native guest self-host
execution, peak dynamic RAM and target cycle costs remain unverified.
The 56K static target and subsequent 64K execution gate remain open.

Evidence: `$HOME/tmp/kcc-pointer-runtime-v66e.XN36gUXn/`.
Exact manifest: `PDP10-KCC-POINTER-RUNTIME-REPLAY-20261201-v66e.tsv`
in pdp10-testkit/manifests.
Compiler-only archive `install-v66e/local.tar.gz` SHA256:
b08992ba11eef40ccdd667cf38fc255cbde707571191b2d38073fa7136ff7620.
Installed compiler SHA256:
3b2a9e348c7b121b34d9114a5be68410c4d5542f6a0bec7bdd3a6521df79541e.
Isolated prefix-v66e only; shared v65q untouched.
