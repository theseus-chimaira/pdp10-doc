# GCC PDP-6 remaining generated lowering roots (G2.3, v132)

2026-12-04. Bounded source-constructor inventory on the retained
private v131 compiler. This completes mapping of surviving generated
lowering roots, not all of G2.3 or Task G.

## Inventory

The v131 scalar POP repair removed two invalid output patterns and
their two peephole2 rules. Of the 104 surviving candidate lowering
roots, 47 were already mapped by v129/v130. The remaining 57 are:

| Group | Roots |
| --- | ---: |
| Integer arithmetic and logical operations | 17 |
| Shifts and rotations | 10 |
| Floating-point operations/conversions | 10 |
| Block copy/clear | 2 |
| Calls and control transfers | 5 |
| Stack and frame management | 5 |
| Late peephole2 | 8 |
| Total | 57 |

The ledger retains 86 branch descriptions, 21 shared helper bodies,
and links to 105 distinct candidate output families. Stable MD IDs
are checked against the v131 code map and actual generated C; the
old ordinals are review identifiers only. Generated insn-emit.c
regenerates byte-identically. The union of reviewed IDs equals the
complete 104-root candidate set, without duplication. Output-family
links are conservative, not proof of every generic optimization or
semantic equivalence of every replacement.

## Lowering distinctions

Integer operations preserve native71/raw72 pair representation,
Type166 signed division, canonicalized low MUL result, unsigned
divisor-one/positive/general routes, and raw72 power-of-two division
bias. Shifts preserve the native71 sign-copy versus raw72 sign-fill
distinction and signed hardware count conventions. FP routes map
canonical D-format bare conversion calls to their exact runtime
symbols; pre-KI10 DFSC declines and its generic fallback remains
to be traced if selected. Later-CPU and extended/G-format alternatives
are outside the current profile.

Aligned BLK copy uses local physical-word BLT setup and an inclusive
end address. Packed or fractional copy uses explicit 9-bit pointer
construction, LDB/DPB, IBP and a tied loop count/branch. Clear retains
zero-length, scalar small-block and seed/propagate BLT routes. Generic
block move/clear fallback is separate from target instruction emission.
Computed jumps mask local constant address fields; casesi preserves
the indexed absolute table format. Frame lowering distinguishes genuine
stack PUSH/POP from ordinary pointer decrement, fixed-slot and BLT
callee-save runs, context save, return-PC relocation, frame-pointer EA,
constant/dynamic ADJSP and sibling epilogue without POPJ.

## Replay

Eleven existing fixtures or independent generators on v131 at O2/Os,
base/native166, both ABIs as applicable, and both PDP-6 emulators:
68/68 compiler cells, 136/136 guest checks pass (72 native71, 64
raw72). This is a focused guard, not a new whole-CPU sweep.

| Fixture group | Guest checks |
| --- | ---: |
| Native71 wide carry, signed/unsigned division, wide-memory, raw72 arithmetic | 56 |
| Native71 and raw72 shifts/rotates | 16 |
| Canonical float conversions | 16 |
| BLT crossover | 16 |
| Sibling calls and addressed stack parameters | 32 |

No compiler implementation change or new failure in this replay.
Earlier execution evidence is historical where not replayed. Three
negative inventory controls reject omitted or duplicate roots and
the removed scalar POP family. Two inventory generations match.

## Remaining obligations

Source-family mapping does not resolve semantic proof obligations.
The legacy BLT peephole (old code 543) requires verification of
dataflow, temporary liveness, volatile memory and overlap; adjacency
alone is insufficient. AOS/SOS copy combines need interference and
volatile-read checks. Inspect the raw72 constant ASHR signed host
mask shift, and retain the outstanding v130 scalar-store, combined
assignment, pair metadata, typed pointer wrap and constant ADJBP
narrowing questions, plus generic comparison condition reachability.
No new supported-C failure is established by the v132 replay.

G2.3 still requires the non-MD writer inventory and transitive generic
lowering. The 147 direct output and 254 stream sites overlap prior
helper reviews and must be reconciled, not added as independent sites.
G3-G7 remain open; source_complete=false, deployment_ready=false.

## Reproducibility

Tools in pdp10-testkit/tools:

* inventory-gcc-pdp6-remaining-lowering-v132.py
* test-gcc-pdp6-remaining-lowering-v132.py

Manifests in pdp10-testkit/manifests:

* PDP6-GCC-REMAINING-LOWERING-20261204-V132.json
* PDP6-GCC-REMAINING-LOWERING-REPLAY-20261204-V132.json

Inventory SHA256:
7f63f9e3a3361c43b3b2acd36df66e0720d2fe63483473e379e503c8c2e44bdd.
Replay SHA256:
49fb526795898c6201fdeffafbce7676f6cde29896dcb27731563085ad81307c.
Private compiler cc1 SHA256:
3c077a7b9a41128d166a9644d869b371a01fb796d0b41282e20b1cb4d61e9a56.
Evidence: HOME/tmp/gcc-task-g23-v132.Ai0MulQC.
No production installation, commit or DAIMOS source change.
