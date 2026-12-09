# PDP-6 GCC residual generator reach and private repairs v400

2026-12-08. The user required all remaining 16 generator roots to be
reached, in addition to the defective untyped_call root 577. No CPU
integration boundary change or production installation.

## Untyped calls

Private v393 corrected byte/word save-block offsets and removed outgoing
argument alignment slack, but the original 32 cells still had failures.
v394 additionally corrected the incoming argument boundary and generic
stack-save representation (retain the complete pushdown word using the
existing representation-preserving move), and used the normal typed
return path for a declared scalar return instead of allowing an
undefined return pseudo to overwrite it at O0. Original 32 cells pass.

The dynamic fixture v395 then exposed the relocated incoming return
PC for a register/stack-split argument. The separate v396 correction
subtracts the relevant pretend argument homes, accounting for the
existing legacy-varargs adjustment. The expanded 48-cell matrix
(register-only, stack, variable sizes including zero, three stack
arguments and split wide argument/return) passes both models.

The v400 clean compiler independently passes all 48 cells, 96 fresh
AAP/SIMH runs. This is bounded evidence, not an exhaustive GNU untyped
ABI guarantee. In particular untyped returns without a declared scalar
return, indirect calls, aggregate returns, legacy varargs and other
generic stack-save users need review/targeted coverage before promotion.

## Residual generator reach

The first private host probe v397 crashed in the probe's output walker:
a single generator return is a pattern, not an instruction chain.
Corrected v398 invokes the real generated matcher with explicit
synthetic RTL windows, the pre-reload splitter and registered optab.
All 15 PDP-6-applicable residual codes reach their actual generators.
The remaining code 560 (DFSC) naturally reaches its generator on KI10;
the base/PDP-6 diagnostic must prevent such a call.

Three distinct machine-description issues were exposed:

* 503: the split of a DI memory nine-bit field used a displacement of
  UNITS_PER_WORD physical words instead of one. Use explicit word
  address arithmetic with the storage-unit metadata offset.
* 597: the peephole expected and returned a stale same-mode TRUNCATE
  expression. Match the existing equal-count UNSPEC_SHIFTRT/ASHIFT
  pattern and emit a recognized MOVE, preserving the existing pointer
  shift cancellation contract.
* 619/620: the input SKIP-and-move pattern omitted the mandatory
  scratch clobber introduced in the current move_and_skipsi definition.
  Match its scratch clobber; the replacement uses no scratch.

v399 corrected 503/597, and showed the invalid 619/620 input even
though their replacements recognized. v400 also corrects the two
scratch patterns. The actual generated recognizer and constraints
accept all positive input and output patterns in the final peephole
probe; all targeted negative controls prevent the selected generator.
The 503 split explicitly checks address +1. The 534 constructor is
reached through expand_twoval_binop and the registered unsigned optab.
Both base/native166 and both integer ABIs are tested. Code 612 is
Type166-speed-only. Four base/PDP-6 DFSC negative controls diagnose
the unsupported builtin; two KI10 compile-only positive controls
reach 560. No KI10 execution or integration claim.

The union of v391 (87), natural untyped_call (577) and v400 residual
probe (16) contains all 104 original generator codes. Of these, 103
are in the PDP-6 domain. The 15 direct witnesses are not natural-C
observations, and explicit test-window liveness is not a full dataflow
proof. No fresh guest execution of the residual synthetic sequences
is claimed. v400 needs affected source/producer/context/cost rebind
and targeted runtime qualification before promotion.

## Build and evidence

Canonical independent clean build of private source based on
550d35f51cec0c9ff89e09794f8cf0064893a6db succeeds. All 44 non-host
installation files from v389 are exact, including target archives.
Four host executables differ. Generated code/constant/flag/config
headers match v390. Installed v382 remains unchanged.

Candidate cc1 SHA256
00d61b914a70b8c5f2b60ae14ff1ef47aa971bbbe61f28875b77138958d018dc.
Patch HOME/tmp/gcc-phase-g-repair-v400.X0lexErC/source-v400.patch
SHA256 ca984645dd4aa51fb29d7ccd8dbf0c7b6ded242ff476e2ba4782c09b3ad46d01.
Manifest PDP6-GCC-PHASE-G-REPAIR-20261208-V400.json,
SHA256 6401f419e65eae6beeb97c13731337bfb5816d41582d365166a38b81e943dbea.
Evidence HOME/tmp/gcc-phase-g-repair-v400.X0lexErC.
1432 testkit scripts, zero ownership issues. G6/G7 not complete.

## Patch packaging correction v401

The first difflib patch failed git apply --check (malformed final-line
handling). Supersede that packaging artifact, not the tested sources or
binary, with the Git-generated source-v401.patch in the same directory.
SHA256 a8f885cb6d4ea23b94509e82d67947b11c4f8a3600c943b713f85dab31b4e344.
git apply --check passes; applying to a separate archived HEAD produces
all five tested sources byte-for-byte. Manifest
PDP6-GCC-PHASE-G-PATCH-CHECK-20261208-V401.json, SHA256
bb2cda45a541e040573ccb71957adc5c7b1e0f3497656b46a6b4738fa1cebf53.
