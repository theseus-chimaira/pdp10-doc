# GCC PDP-6 G3c3c2b1: resident UUO reference classification (v158)

## Correctness

Resident DLINK formerly marked only WORD36 uses of known veneers
as requiring a real definition. Ordinary halfword address-taking,
indirect/indexed calls, nonzero addends and LH references could
therefore suppress required archive extraction. The relocation
rewrite also did not require a TEXT location or undefined symbol,
and could rewrite instruction-shaped DATA or a defined symbol
reference.

Use one native direct-call predicate for archive classification and
relocation: TEXT, SYMBOL_RH18, undefined symbol, zero addend,
direct unindexed PUSHJ 17 and zero original RH. Inspect the on-disk
instruction only for possible veneer calls, then resume the
sequential relocation scan. The second existing reference bitmap
marks nonrelaxable uses. No new persistent allocation or BSS.
The host implementation is unchanged.

## Qualification

124 host configurations independently reconstructed word-for-word:
direct call, other AC, index, indirect, addend, instruction-shaped
DATA, address-taking, LH18, WORD36, mixed direct/address use, and
defined-symbol reference. Explicit object, archive, absent provider,
zero/fixed base and relaxation off/on as applicable. The focused
name is dsys_exit. Resident harness retains 80 configurations per
read mode, optimized and unoptimized builds, normal and short
reads: 320 candidate cases pass; 52 old incorrect results reproduced.
This covers real native linker code with mock word-file services,
not a booted DAIMOS execution.

Replayed v157 PURE suite (1728 host, 416 resident candidate cases)
and v154 native WORD36 suite (112 positive and 20 negative cases)
pass. Prior host qualification is inherited by exact unchanged
source, compiler-driver tool and archive identities rather than
claimed as a fresh full replay. Two canonical acceptance ledgers
match. Native executable rebuilds byte-identically and DXRCHECK
passes.

Native image 6886 words (+98), BSS unchanged 2803, estimated
process 10713 words including the assumed 1024-word stack. No
stack high-water or execution-cycle measurement; additional
candidate instruction reads are required in archive resolution.

## Scope

G3c3c2b1 closes the identified resident reference classification
defect in the tested domain. Remaining work includes the full
veneer-name table, paired halfword relocation interaction and
other optional output-mode coverage before closing G3c3c2.
Final relocation inventory and G4-G7 remain open. DAS size
optimization deferred. No production installation or commit.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-uuo-v158.Qnu3vpx1.
Ledger: PDP6-GCC-DLINK-UUO-REFERENCES-REBASE-20261205-V158.json.
SHA256: ce8096a1a0d684a42b6a35c9bec00bfabe16097d17e4f9c804b8a76abd14045b.
