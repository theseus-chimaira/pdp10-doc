# GCC PDP-6 G3c3c2b2: paired relocation ownership and veneer table (v159)

## Correctness

A whole-instruction UUO rewrite cannot consume an RH18 call when
another relocation owns any part of the same original TEXT word.
The previous host and resident predicates could suppress required
archive extraction or overwrite the LH relocation. Native relocation
could also recognize a call created by an earlier LH fixup although
archive resolution inspected the original instruction.

Host DLINK checks competing relocation records at the site. Native
DLINK checks adjacent TEXT records in ordered sections and scans
unordered DOBJ1 records when necessary. Both archive classification
and relocation require an exclusive site. The native implementation
reuses existing section-order information and needs no image-sized
ownership table. Ordinary paired halfword semantics remain unchanged.

All 29 existing relaxation entries agree between host and native.
Twenty-eight match actual one-UUO/POPJ wrappers in syscall.s. The
remaining dsys_dtfs_format entry retains legacy UUO 065, whose kernel
handler explicitly returns failure. No new veneer or syscall is added.

## Qualification

224 exact-image host cases: 29 names by three provider states and
two bases, 48 paired-site configurations, and two batched table
cases. Paired cases cover DOBJ1 ordered/interleaved and unordered
records, DOBJ3 records in both halfword orders, and DOBJ3 instructions
created by LH relocation. Thirty-six old host failures reproduced.

Native PDP-6 harness: 50 optimized configurations and 12 unoptimized
configurations, each with normal and short reads (124 candidate
cases). Both builds include the complete batched veneer table and
all eight paired-order classes. Optimized coverage includes all
provider states and both bases; the unoptimized subset covers each
ordering at fixed base via archive extraction and samples other
provider states. Ninety-eight old native incorrect results reproduced.
Initial larger resident runs exceeded wall-clock or step budgets;
diagnostic runs showed progress. No emulator timeout is counted
as a passing test. The final bounded matrix passes.

Previous v158 host reference matrix (124 cells) freshly replayed,
unchanged. Prior PURE host and native, WORD36 host and native,
LH18, fold, absolute-map, DOBJ1/2/3, driver, integration and XIP
contract tests pass. Both archive matrices: 80 positive cells and
40 negative links. Independently reconstructed 1398 previous
linked images and recompiled 72 GCC objects unchanged; all 20
archive hashes unchanged. Two byte-identical source-bound rebases.
Host and native executable rebuilds byte-identical.

Native DLINK image 7047 words (+161), BSS unchanged 2803, estimated
process 10874 words including the assumed 1024-word stack. No
stack high-water or execution-cycle claim. Ordered candidate checks
read neighbouring relocation records; unordered checks may scan
the entire object's relocation list.

## Scope

G3c3c2b2 closes paired-site ownership and the existing veneer table
in the tested domain. The full previous native v158 reference matrix
was not rerun; new native paired/table and PURE/WORD36 replays pass.
Remaining optional output-mode coverage (including boundary limits
and cross-option checks), final relocation inventory and G4-G7 open.
The native harness is not booted-system acceptance. DAS size work
deferred. No production installation or commit.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-uuo-paired-v159.GzHSgtUG.
Ledger: PDP6-GCC-DLINK-UUO-PAIRED-REBASE-20261205-V159.json.
SHA256: a4dce86f99a957d7f4f286a16f78e7853402c8e83d0f3f987353bce9f49d6ae7.
