# P10SUPER closed C-source experiment V294

V293 established bounded value/arithmetic-flag equivalence on AAP and
SIMH for two local guard shapes. V294 checks the exact source and closed
link input domain before emitting experimental assembler source. It
is not an arbitrary machine-code equivalence proof.

## Procedure

Use all31 V287 DSH objects in original link order; no-archive relink
reproduces original DXR and map byte-identically. All23 exported heap
TEXT references are direct PUSHJ17 with zero addend. New p10super
--guarded-plan uses existing local admission, the tested bounds and
whole-input direct-call gate. Reject nonzero symbol addend, function
address formation, indexed/indirect transfer, duplicate definition.
V291/V293 regression PASS and1 positive/4 negative domain cases PASS.

Companion p10super_source_v294.py consumes V292 source-binding and
marker-binding manifests. It reassembles every source, regenerates
candidate source markers using DAS and requires identical object and
label file. Changed source must belong to restricted direct-transfer
native71 compiler subset; numeric literal pools only, no code label
materialization, no entry/label between guards and arithmetic pair.
Emit only two source-bound MOVEI instructions in place of MOVE/ADDI
pairs; reassemble with DAS, regenerate fold plan and link normally.
No manual application ASM patches. Explicit --closed-c-domain required;
valid C, no arbitrary entry into function bodies, no code-address
arithmetic, no self modification or inline ASM, no required observation
of intermediate register state by asynchronous agents. Caller must
establish full input closure. No universal CFG/interrupt proof.
Python optimized mode rejected; stale marker map rejected. Prototype
uses V292 DSH manifest conventions, not a production source-map API.

## Results

Original11273 image words, candidate11271; BSS998, DATA6, reserve785,
initial13309 vs13311. Relocation table position moves by2; relocation
count unchanged. Initial regression assertion expecting unchanged
header offset was wrong; corrected and independent full replay PASS.
Fold plan21 entries/45 words unchanged. No new canonical schedule.
Native121 passed (45 quote/alias/identity,20 independent pressure,
56 serial profile/startup). Both pressure modes BRK14334, dynamic1022,
VM14336, SP13020, firstSP12320,879 allocator returns/138 allocations;
unchanged. No observer errors, CLEAN. Parallel candidate WAIT02 and
serial V287 reference WAIT00 timeout, serial candidate passes; unresolved
historical issue, not established transformation regression or fix.
No peak improvement at fixed reserve; retuning not performed.

Private daimos-tools branch experiment/p10super-v294-source-20261210-v1
commit2d79377af3c2e41264f409c2b18c35044a5de6eb; testkit7c6dbe2.
Scripts tests/experiments/daimos-p10super-direct-call-domain-20261210-v294.sh
and daimos-p10super-dsh-source-test-20261210-v294.sh. Set P10SUPER,
P10SUPER_SOURCE, DAIMOS_TREE, USERLAND_BUILD, PDP10_PREFIX; latter
fixture reproduces exact V287. No installed tools, compiler, DSH C or
KCORE changes. Evidence HOME/tmp/p10super-dsh-source-20261210-v294.gb44cS
and p10super-source-test-v294.f69XO6. 2046 raw BRK words remain.
