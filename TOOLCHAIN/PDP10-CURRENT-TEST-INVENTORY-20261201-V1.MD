# Current compiler test inventory and one-time codegen execution

Testkit ec579100 retires historical observation-only rows, obsolete
phase-revision comparison runners, superseded scripts, unused original
source copies and archived-output replayers. Git history is not rewritten.
Remaining historical result manifests and reports are non-executed
diagnostic records; active upstream-origin tests remain registered.
Two phase fixtures are retained because live KCC regressions consume
them. The original MACRO-10 assembler input and three included
prefetch sources are owned by active regression checks. Independent
shift-oracle generators, live stdio archive checks, and compiler/OS
ownership checks are retained.

The four incompatible originals 980526-2.c, 991118-1.c, bf-sign-2.c
and bf64-1.c have been deleted, with their previously verified native
counterparts remaining. All 38 removed matrix rows were selected for
retirement; no other compiler profile was disabled. The current
source inventory rejects inactive-only rows and unowned sources.
The script ownership ledger has no superseded or replaced-assertion
entries. The historical manual profile is removed. The default tools
suite source path now names the independent daimos-tools repository.

## Matrix execution

The earlier sweep recorded 3144 compile_only results for 58 semantic
sources lacking main. Fifty-seven genuine codegen sources now belong
to codegen, retaining the exact 3090 compiler/CPU/optimization cells.
Their assembly policy checks now run rather than being bypassed by
semantic compile-only fallback. The remaining source,
runtime-computed-goto.c, had real assertions but no entry point. Its
main invokes the existing assertion function and returns its result
through the normal exit contract. A semantic assembly result missing
main is now a policy failure. Prior semantic compile_only checkpoints
are invalidated, not accepted as passing runtime evidence.

The all-backend dispatcher runs nonsemantic cells once, in the SIMH
stage, without launching an emulator. Alternate backends execute
semantic cells only. Existing compatible checkpoints remain reusable;
reclassified cells must be rerun because checkpoint kind has changed.
Old output directories and reports are not deleted by the cleanup.

| Inventory | Before | After |
| --- | ---: | ---: |
| Matrix sources | 2710 | 2672 |
| Special registrations | 615 | 437 |
| SIMH cells | 138350 | 136282 |
| All-backend cells | 251327 | 242361 |

Current SIMH selection: 68925 semantic, 61307 codegen, 6050 negative,
zero diagnostic. The removed rows account for 2068 SIMH cells and
4040 all-backend cells; codegen reclassification removes a further
4926 redundant alternate-backend cells. All 66 compiler profiles,
four supported CPUs, existing optimization levels and seven emulator
backends remain enabled. GCC O3 and KL10 remain outside the matrix.

## Verification

3090/3090 reclassified compiler cells passed; the default all-backend
codegen-only restart selected just SIMH, skipped all 3090 completed
cells and executed none. The repaired computed-goto runtime source
passed 140/140 cells on all seven backends. Inventory, script and raw
p10run ownership, registered fixture syntax/includes, special dispatch,
cross-testkit boundary, exact failure selection, ICE accounting,
missing-main policy, declared codegen oracles, and independent shift
generator checks passed. The direct GCC stdio archive cross-link
probe passed. The complete matrix was counted, not executed.
Evidence: HOME/tmp/p10-clean-inventory-v1.o790QkyV.

A separate deterministic KS10 sample selected 100 identical cells on
SIMH, KLH10 and KLH10-ITS. SIMH passed 97 runtime and three compile-only
cells. Both KLH10 variants passed 96 runtime and three compile-only
cells, with one wall timeout each (KCC noopt strncmp-1.c). This sample
predates compile-only reclassification. No widespread KLH10 failure
was reproduced. No emulator or timeout policy was changed.
Evidence: HOME/tmp/klh10-audit-v1.JGfBP0jW.
