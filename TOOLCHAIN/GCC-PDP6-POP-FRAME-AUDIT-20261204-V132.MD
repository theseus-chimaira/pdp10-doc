# GCC PDP-6 priority POP and frame audit (G2.3, v132)

2026-12-04. Independent review and qualification of the v131 scalar POP
repair, plus true stack POP and adjacent frame lowering. Compiler source
unchanged in this checkpoint.

## Scalar POP is not scalar pointer arithmetic

The v131 repair removes the SI/SF scalar load/copy/decrement peepholes
and their recognition patterns. Native PDP-6 POP decrements both halves
of its pushdown pointer and may signal pushdown overflow. Scalar pointer
decrement does not have those semantics. The removed rules also failed
to establish temporary death and could alter destination address
evaluation. Restricting only aliasing or liveness is insufficient.

Independent replay of all 21 v131 cells reproduces the six old guest
failures, passes the 32 repaired scalar checks and four existing packed
scratch-stack guards. Exact assembly and dispositions match; RTL dumps
match after normalizing only host addresses in block notes. Raw RTL
hashes are retained separately. No general-register POP in repaired C.

## Real frame restores

The earlier positive POP guard used the packed HI scratch-stack helper,
not necessarily the actual callee-save epilogue. New ordinary C fixture
gcc-pdp6-pop-frame-v132.c creates one through four values live across
a call. Independent assembly caller sets AC10..16 sentinels, saves the
full 36-bit SP, checks all values after return, and clobbers AC0..7 in
the intervening callee. It checks the actual generated PUSH/POP register
lists and final POP RTL, not just the presence of POP text.

20/20 compiler cells and 40/40 guest checks PASS: base/native166,
native71/raw72, AAP/SIMH, O0/O1/O2/Os, additional Os with explicit
frame pointer. 52 actual frame POP instructions across compiled cells.

| Pure saved words, default frame pointer selection | O1/O2 | Os |
| ---: | --- | --- |
| 1 | PUSH/POP | PUSH/POP |
| 2 | Fixed slots | PUSH/POP |
| 3 | Fixed slots | PUSH/POP |
| 4 | BLT | BLT |

The size-mode two/three-word pure frame saves two explicit adjustments.
When a frame pointer is saved, it is saved first and restored last.
Do not disable these true-stack optimizations on account of scalar POP.

## Remaining stack output and lowering

Five frame expansion roots (prologue, epilogue, sibcall_epilogue,
allocate_stack, ADJSP), 13 branch descriptions, 16 helper bodies and
13 candidate output families are reviewed against actual v131 generated
C. In the supported local profile the POP predicate requires a MEM:SI
POST_DEC of the actual stack pointer. Six live MD POP/POPJ families
cover three raw ADJBP scratch sequences, POP, POPJ and POPJ_17. Two
direct C POP outputs restore the packed HI scratch; the H macro emits
actual stack POP for generic profile save/restore. The profiler hook
is empty; no profile runtime qualification. PUSH combine is restricted
to actual SP; generic SP-specific RTL and alias semantics still need
full optimizer-domain review.

Nested variable-sized record allocation/argument passing and split
sibling calls: 16/16 compiler cells and 32/32 guest checks PASS across
both ABIs, both architecture profiles, O2/Os and both emulators. Final
RTL contains 16 runtime stack adjustments and 12 O2 sibling calls. Os
executes the fixture but does not select sibling calls in these cells.
The initial native71 link failure was missing memcpy: the private
prefix lacks the lib/libc.a name expected by p10run. The accepted test
uses a separate copy of the v131 prefix with lib/libc.a pointing to its
existing native71 freestanding/libp10c-v2.a. The original prefix is
unchanged. Both archive hashes retained; native71 runner library
layout remains an integration obligation for G3/G4.

Raw register-count ADJSP uses MOVE/HRL/ADD of the count replicated
in both halves. A negative count gives an unwanted carry from RH into
LH even within a valid stack. Identified dynamic producers allocate
nonnegative sizes; negative fixed frame adjustment uses SUB. No
supported C negative-register witness established. Prove the complete
producer domain or repair and qualify before G5 closure.

## Evidence and reconciliation

Tools in pdp10-testkit/tools: inventory-gcc-pdp6-stack-lowering-v132.py,
test-gcc-pdp6-pop-frame-v132.py, test-gcc-pdp6-stack-lowering-v132.py.
Manifests in pdp10-testkit/manifests:

* PDP6-GCC-STACK-LOWERING-20261204-V132.json
* PDP6-GCC-POP-FRAME-REPLAY-20261204-V132.json
* PDP6-GCC-POP-SCALAR-REPLAY-20261204-V132.json
* PDP6-GCC-STACK-LOWERING-REPLAY-20261204-V132.json

Inventory SHA256:
4d477a8e44db7fc297d52f2a2dfc94e2e057640ca280b66cfbb48160142d5d13.
Evidence: HOME/tmp/gcc-task-pop-v132.EUmgohxy.
Two inventory generations byte-identical. Ownership audit: 782 scripts,
zero issues. Compiler remains private v131.

The separate remaining-lowering v132 ledger appeared during this
audit. Its parent/source identities, compiler and replay hashes were
checked. The five overlapping frame roots agree by stable ID, current
code, MD hash and generated-body hash. All 104 surviving candidate
lowering IDs accounted for by the union, not 109. The stack ledger
retains its own 52/104 subtotal relative to the v131 parent; use the
remaining-lowering ledger for the complete constructor-level domain.
G2.3 remains open for non-MD writers, transitive generic lowering and
semantic obligations. G3-G7 remain open. No production installation,
commit or DAIMOS source change. source_complete=false,
deployment_ready=false.
