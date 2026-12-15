# PDP-6 GCC: DLINK PURE AND UUO

Historical host assembler/linker research and qualification from 2026-12-05 to 2026-12-06. Original measurements, source identities and qualification scope are preserved. These are historical reports, not a current DAS or DLINK contract. See GCC-CLEANUP.MD, the current DAS documentation and later compiler qualification for subsequent changes.

<a id="pure"></a>

## GCC PDP-6 G3c3c2a: relocation-aware PURE check (v157)

### Correctness

Host and resident DLINK previously classified effective-address
fields below 020 as AC addresses even when the RH relocation map
identified them as image offsets. A zero-base relocatable MOVEM
to the first TEXT word was consequently accepted with --pure.
The original PURE-marked image overwrote its first TEXT word on
SIMH after relocation to 01000. Both repaired linkers now consult
the existing RH bitmap for direct writing instructions and reject
a marked target within the TEXT extent. Unmarked AC references,
fixed-base address checking, nonwriting instructions and ordinary
links retain their existing behavior.

No extra persistent relocation table or BSS is required. The
resident DLINK executable grows from 6760 to 6788 image words;
BSS remains 2803 and process footprint grows from 10587 to 10615
words using the existing accounting. DAS size work remains deferred.

### Qualification

- 1728 host image/policy cases, 1608 accepted and 120 rejected.
  All accepted images checked word-for-word, including header and
  bitmap. 20 old missed TEXT writes reproduced.
- All eight selected relocation sites cover the two bitmap halves,
  word boundaries and native streaming-window boundaries. Targets
  include low and high TEXT offsets, DATA, BSS and unmarked ACs.
  Direct reads and indexed/indirect cases preserve the existing
  definite-write heuristic. Ordinary, PURE, RT and mutable flags,
  including supported PURE combinations and incompatible flags,
  are checked in the bounded matrix.
- Resident PDP-6 harness: 208 cases per build, optimized and
  unoptimized, ordinary and short reads. Both candidate builds
  pass (416 cases); the old builds reproduce 32 missed writes
  each. The initial larger unoptimized baseline exhausted its
  simulator step budget; the bounded resident subset retains
  every chosen site and target, with sampled additional controls.
- Previous absolute-map, fold, WORD36, LH18, DOBJ1/2/3, archive,
  XIP, driver and integration replays pass. Native WORD36 harness
  passes both builds. 1398 previous linked images, 72 GCC objects
  and 20 runtime archives unchanged.
- Host and resident binaries independently rebuild byte-identically.
  Two byte-identical source-bound acceptance ledgers.

### Scope

G3c3c2a closes the identified PURE relocation defect in the tested
domain. This is a definite-direct-write check, not a proof of
arbitrary program purity or dynamic/indexed effective addresses.
The existing XIP contract was replayed; further optional-mode and
UUO-relaxation review remains open. Booted-system resident
qualification and G4-G7 remain open. No production installation
or commit. source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-pure-v157.GC9mxoPU.
Ledger: PDP6-GCC-DLINK-PURE-REBASE-20261205-V157.json.
SHA256: 21d9882181cb94748743eceb679a5ee8f3cc09bf9f82093fb0e3fec16c6a8755.

<a id="uuo-references"></a>

## GCC PDP-6 G3c3c2b1: resident UUO reference classification (v158)

### Correctness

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

### Qualification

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

### Scope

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

<a id="uuo-paired"></a>

## GCC PDP-6 G3c3c2b2: paired relocation ownership and veneer table (v159)

### Correctness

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

### Qualification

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

### Scope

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
