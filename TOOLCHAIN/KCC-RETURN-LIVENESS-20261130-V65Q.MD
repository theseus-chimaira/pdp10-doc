# KCC v65q: proven return liveness and finalized window overlap

KCC b5cf3a7; parent b4e9fee; PDP10-testkit 1bd8b133.

## Producer/consumer contract

KPCODED v26 defines the previously unused one-register POPJ offset as
zero for a generic return, or 1..4 for a normal C ABI return's observable
result-register count. KIR7 and the PCODE storage layout are unchanged.
Only the normal C epilogue attaches this proof. Void, unknown-size and
indirect aggregate result shapes conservatively reserve AC1..AC4.
Non-C and indirect-return paths remain generic. The reader rejects an
out-of-range count or a proved POPJ with the wrong AC/addressing mode.

A normal unskipped POPJ ends the path: result ACs, preserved AC10..AC16,
SP and AC0 (conservatively) remain observable. ACs above the result count
through AC7 can be dead at that boundary. The local liveness scan still
stops on calls, unknown operations, BOTH, indirect operands or unproved
control flow. No arbitrary flush or capacity drain provides a dead mask.

The old KGEN terminal producer/chain rewrites are removed. KOPT and the
integrated reference use the same return matcher. It rejects skipped
participants, live result or preserved ACs, self-referencing arithmetic
operands and unknown indexed/symbolic memory operands on the modifier.
Numeric non-immediate E operands are memory addresses, not constants.
The existing late-copy matcher can also use the new return proof.
The producer still owns allocation-sensitive return moves.

Capacity-only drains optimize with all ACs live at the end, emit the
prefix, and retain up to six actual instructions in the same 256-slot
array. NOP holes in the retained suffix are discarded; skip flags are
preserved. Explicit semantic flushes still drain completely. This
retains local matching opportunities across capacity boundaries and
does not extend any semantic, symbol-scope or fixed-expansion barrier.
The 64-slot native producer ring and KOPT record union remain unchanged.

## Validation

Six backend-level cases fail on optimized v65p (24 failures on PDP-6,
KA10, KI10, KS10); all corresponding 24 unoptimized executions pass.
These cover live multiword results, preserved registers, generic
returns, self-referencing register/absolute-memory operands, and
indexed AC-memory aliases. They are backend fixtures, not claimed
minimal C source reproducers. All 128 candidate executions pass;
three malformed proofs are rejected. The suite also covers positive
single/chain folds, skip fall-through, producer overflow, the old
256-slot capacity cut, NOP holes and wider results.

The existing continuation and TRNA tests require the newly possible
cross-capacity folds in v26, while retaining skip and explicit-flush
negative checks. Both continuation rings (64/16), all 88 TRNA and 88
branch/identity checks, finalizer and independent block-format tests
pass. The 82 phase identities, 466 wide execution/98 compile-only cells
and 32 address executions pass.

The 288 differential compilations yield 278 byte-identical outputs,
two smaller optimized outputs (ccoututil.c on PDP-6/KI10, each removing
one MOVE), and eight unchanged source rejections. All successful
unoptimized outputs are identical. In 392 policy guard cells, 140 pass
and 252 fail policy: eight exact historical keys recover and no new
failures appear (cheap-optimizer-final.c and terminal-commutative-ac1-
codegen.c, optimized on four CPUs). Testkit records exact transitions.
Historical KCC failures now 432: 38 compile, 8 link, 252 policy,
133 run, 1 timeout. Unsupported 2008 unchanged.

## Native static footprint

Decimal 36-bit words, same build configuration:

| Phase | Image | BSS | Total | Delta v65p |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31820 | 3464 | 35284 | 0 |
| KPARSE | 58223 | 3301 | 61524 | 0 |
| KGEN | 59214 | 1400 | 60614 | -276 |
| KOPT | 25897 | 3785 | 29682 | +474 |

All five native images link and pass DXR validation. Native compiler
execution, dynamic peak RAM and compilation speed are not verified.
KGEN remains 3270 words above 56K; KPARSE remains 4180 above it.
KOPT has 27662 words of static room below 56K. The 55K working target
and 64-entry producer ring remain appropriate.

Next: broaden audited physical operand effects (BOTH, pair operands,
AC-memory aliases) and add a precise proof at other semantic boundaries
only where allocator state can actually establish it. Do not equate
NF_DISCARD or a generic flush with arbitrary dead physical accumulators.
Halfword-store relocation must account for both recombined result and
shifted source, skip slots and observable memory. Remove producer code
only after semantic and optimization parity are verified.

Host installed via local.tar.gz; prior binary backed up. Installed SHA256:
382264872db971527f66b2d1f64b5852a27834489b202bb43fa3ac5c9e91437b.
Archive SHA256:
d7060838f2d8c7a8ae807a4d57e4a782e50b580e8d83cd1a52ab0244afa01038.
Evidence: HOME/tmp/kcc-return-live-v65q.Dk7M1mxW/.
