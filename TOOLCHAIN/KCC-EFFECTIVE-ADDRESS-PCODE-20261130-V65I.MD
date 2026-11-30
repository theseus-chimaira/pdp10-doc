# KCC v65i: typed effective-address folds and PCODE separation audit

KCC de735e5; PDP10-testkit f641a9cc. Parent KCC b3b705c.

## Correctness repair

A local PDP-10 effective address has 18 bits; a C integer converted
from a pointer still has full 36-bit arithmetic. A symbolic MOVEI
followed by ADD/SUB cannot in general be rewritten into an indexed or
offset MOVEI: the relocation or runtime arithmetic may carry or borrow
into the left half. KGEN now supplies PTF_EA_SAFE only for typed local
word-pointer adjustment, not integer arithmetic or pointer difference.
The proof is transient and consumed by the immediate optimizer. No new
PCODE fields, KIR7 or KPCODED v22 layout changes. Extended addressing
does not receive this local-EA proof.

The registered test-kcc-ea-proof-v65i.py executes both the full fixture
and a subtraction-only fixture in GNU89/GNU99, optimized/unoptimized,
on PDP-6, KA10, KI10 and KS10. Candidate 32/32 pass; parent 16/32 pass.
Eight parent optimized full fixtures fail RH18 link overflow; eight
parent optimized subtraction-only fixtures link and execute with wrong
results. The latter prevents the first relocation failure from masking
the silent miscompilation. All candidate noopt and pointer controls pass.
82 integrated/split-phase identities pass. The 392 policy guard cells
have identical failing keys/status on both compilers: 132 pass, 260
policy_fail. WORD36 16 executions, 80 independent linked-word checks,
56 rejections, and 72 label-difference checks pass. No broad sweep or
original runtime-failure cohort replay. Historical KCC failures remain
440; all 2008 unsupported cells unchanged.

## Memory and deployment

Native phases rebuilt with the same DAIMOS libc worktree and installed
toolchain used for v65h. Image plus BSS in decimal 36-bit words:

| Phase | Image | BSS | Total | Delta v65h |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31820 | 3464 | 35284 | +317 |
| KPARSE | 58222 | 3301 | 61523 | +301 |
| KGEN | 60375 | 1391 | 61766 | +326 |
| KOPT | 24936 | 3785 | 28721 | +109 |

All native images link; native guest execution and live memory peaks
are unverified. KGEN exceeds the intermediate 60K static milestone by
326 words. The 56K working target and 64K total-memory constraint remain.
No native image was installed. Host binary installed via local.tar.gz;
previous binary retained. Candidate/installed SHA256:
a60a1ac1c4804ff347c1542e51a6ba23fe602f73af8f0c25a8990eec810d8b12.
Archive SHA256:
d3d306eed63673f8bb4a39dad57ef330b70a3a8c0e74f617bf8b202b8b23b13f.
Evidence: HOME/tmp/kcc-ea-proof-v65i.S0qzQeLd/ (candidate and baseline
test logs, phase-v65i.log, policy-*-v65i, native-v65i, install-v65i).

## Remaining PCODE dependency audit

Measured native object TEXT words (not removable linked words):

| Object | Words |
| --- | ---: |
| cccode-gen | 5987 |
| ccopt | 4492 |
| ccjskp | 2469 |
| cccse | 2293 |
| cccreg | 1985 |
| ccreg | 1235 |

The six objects total 18461 text words. They are not six independently
relocatable units. cccreg/ccreg implement generation-time register
reassignment and allocation; cccse and ccopt are called before later
instructions are generated. Preserve these dependencies until a
replacement producer contract is proven.

- newcode() advances the producer ring and emits 20 slots at overflow;
  these are outside FLUSH_BEGIN/END. flushcode() first removes identities
  and runs optjrst, then brackets optimized explicit blocks. Flushes
  also occur around volatile access, labels and fixed expansions; a
  flush is not synonymous with a control-flow basic block.
- cckpout realcode() still calls foldtrna(), which may modify successors
  still present in the producer ring. Integrated CCOUT also calls it.
  KOPT does not. Its direct body is 78 words in ccjskp.dobj (004102 to
  004220 octal), so do not project savings of the entire 2469-word
  module: newskip, unskip and their dependencies are shared with early
  generation-time control flow. optjrst also has an early call site.
- KOPT has already replaced the v63h two-slot consumer by a full local
  block using the union of a 2048-word record buffer and a short record
  buffer plus PCODE[MAXCODE]. Its matcher still uses the producer ring
  mask. A native PCODE is six words (64 slots occupy 384 words). Keep
  the producer ring at 64 until independent finalization is proven.
- Both production late_block_v63i calls supply all ACs live. Local
  liveness can prove unconditional overwrites within a flush but does
  not cross unknown instructions, calls, jumps or indirect addressing.
  A conditional overwrite cannot prove a kill. Function returns can
  use AC1..AC4, or an indirect return via an ABI scratch register;
  interrupt and assembly boundaries cannot use a generic return mask.

## Architectural acceptance criteria for further transfer

Separate finalized instruction order from allocator-visible PCODE.
First establish explicit consumer-side boundaries and skip-state
semantics, including overflow output, NOP holes, fixed expansions,
labels and volatile barriers. Make the consumer's linear indexing
independent of the producer ring; retain the bounded v22 reader until
an explicitly versioned protocol changes its contract. Move foldtrna
only once a shared finalizer can account for already-emitted predecessor
state and successor mutations without requiring the allocator ring.
Do not duplicate the remaining generation-time skip optimizer.

Then introduce verified register live-in/out masks on known boundaries.
Keep all-live when proof is absent; do not infer liveness from mere
absence of a read in a finite window. Track pair/implicit AC reads,
AC-address aliasing, skip-controlled writes and ABI return registers.
Use the existing storage union where possible, not a second resident
buffer. Further arithmetic, forwarding and CSE transfers must identify
which producer functions can actually be removed. Validate old/new
assembly where semantics are unchanged, independently executed negative
and positive controls at ring wrap/overflow, guard-cell outcomes,
native linked image+BSS and eventually peak heap/stack on 64K. No
post-allocation migration or wire change is claimed for v65i itself.
