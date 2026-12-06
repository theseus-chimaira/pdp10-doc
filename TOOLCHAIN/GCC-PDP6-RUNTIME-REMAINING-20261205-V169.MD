# GCC PDP-6 remaining libgcc contracts (G4c3a, v169)

## Execution

All four current libgcc archives are bound to the v164 build
and v168 cumulative execution inventory. Eighteen remaining
exports per profile have been accounted for. The v32 independent
local byte-pointer table oracle checks all 134 affine intervals
(50,855,839 slot/difference combinations per profile), and runs
all 268 endpoint witnesses through the real MULI/ASH/ADD sequence.
Four profiles, 1072 endpoint witnesses per run, both emulators.
Only canonical local pointers with I=X=0 are in this proof.

The v32 C byte-comparison and cache harness runs with actual
__gcc_bcmp and __clear_cache providers in every profile.
It tests equal ranges, unequal ranges, zero count and a cache
no-op with unchanged observed data. The separate __main direct
call checks selected AC values, callee saves and SP. No hosted
constructor or instruction-cache support is implied.

For both SI and DI checked helpers, test positive and negative
addition/subtraction/multiplication overflow, minimum-value
negation and absolute value. Test direct abort as well.
17 terminal cases per profile, 68 per full run, both emulators.
The CRT preloads exit=1; a marker records test entry and an
unexpected return writes exit=2. Exact link replay establishes
that the only HALT instructions are the actual archive abort
and CRT exit. Both engines halt with exit=1 and marker=1.
This verifies bounded overflow witnesses, not every input pair
or compiler-generated -ftrapv path.

## Static compatibility and data classification

Seven member instances per profile are classified without
claiming executable semantic coverage: four extended byte-pointer
table objects (five exports), bit-length table, constructor/
destructor BSS object and generic unused division dummy.
All 256 bit-length entries checked, constructor/destructor
storage layout checked, dummy exact two-word no-op return
verified. These compatibility/data entries have no internal
archive references in the tested libgcc profiles. Extended
pointer semantics remain excluded. The dummy __udiv_w_sdiv
does not implement division; hosted constructors remain outside
the freestanding contract.

## Reproducibility

Each full run: 80 exact linked images/maps, 160 guest executions,
68 terminal links, 1072 table endpoint witnesses. Two independent
full runs pass: 160 links, 320 guest executions in total.
All corresponding images, maps, inputs and AAP logs match.
Three SIMH raw logs differ only in the disassembly displayed
at PC zero after HALT, for pdp6/raw72 trap-00, trap-15 and trap-16.
Both raw hashes are retained. The separate audit replays every
image/map and checks stop and memory results; only that diagnostic
suffix is excluded from the log-equivalence comparison.
The cause of the disassembly variation has not been investigated.
Two independent evidence-audit ledgers are byte-identical.

## Cumulative scope

All 220 libgcc member instances accounted for: 192 with guest
evidence (including table reads and terminal tests), 28 with
static bounded classification. Including three optional
conversion members, cumulative 195/263 instances and 108/150
distinct object identities have guest evidence, 28 instances
(14 identities) static classification, 40 remaining instances
(28 identities) open. G4c3b: core libc, ctype, heap, math, stdio
and DAIMOS console adapter. No runtime source changes.
DAS size deferred. No production install or commit.
G2 parent and G5-G7 remain open.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g4-remaining-v169.ycwbjYJp.
Replay: PDP6-GCC-RUNTIME-REMAINING-REPLAY-20261205-V169.json.
Repeat: PDP6-GCC-RUNTIME-REMAINING-REPEAT-20261205-V169.json.
Ledger: PDP6-GCC-RUNTIME-REMAINING-REBASE-20261205-V169.json.
SHA256: ea5989f88652a5a1de72fc34e42fcb326827e7587054040333f09d596d081e20.
