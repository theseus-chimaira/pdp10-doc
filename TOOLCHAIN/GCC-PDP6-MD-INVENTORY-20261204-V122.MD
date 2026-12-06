# GCC PDP-6 machine-description inventory (Task G1, v122)

2026-12-04. G1 complete for the bounded bare local small canonical
D-format compiler profiles. This is a structural and profile-guard
qualification, not complete instruction-form reachability or deployment
acceptance. Task G2-G7 remain open.

## Inventory and generator reconciliation

The MD-aware parser in pdp10-testkit/tools/
inventory-gcc-pdp6-md-v122.py preserves balanced RTL, quoted strings,
comments and braced C actions. Stable IDs use definition kind/name or
the source-body digest for unnamed definitions. Each row retains its
source location and hash, operands, constraints, guard and output or
replacement body. Explicit alternatives and implicit output paths have
distinct IDs. A combined insn/split definition is mapped to both actual
generated entries. Alternative counts follow GCC genoutput's treatment
of empty constraints, not the earlier lexical maximum.

| Definition | Source count | Candidates | Excluded |
| --- | ---: | ---: | ---: |
| define_insn | 434 | 366 | 68 |
| define_expand | 97 | 82 | 15 |
| define_peephole | 10 | 10 | 0 |
| define_peephole2 | 27 | 23 | 4 |
| define_insn_and_split | 1 | 1 | 0 |
| Attributes/constants | 6 | n/a | n/a |
| Total | 575 | 482 | 87 |

The retained clean v119 genoutput and gencodes run on the current
pdp10.md and reproduce insn-output.c and insn-codes.h byte-for-byte.
All 570 generated rows reconcile in source order after gensupport
queueing, including operand and constraint-alternative counts and
unnamed instruction locations. All 220 named instruction codes agree.
693 explicit instruction constraint alternatives, plus five expansion
alternatives. Sixteen zero-constraint output paths are represented
explicitly in the ledger, giving 709 instruction/old-peephole output
paths: 584 candidates, 125 excluded. These are not distinct physical
opcode counts. Expansion and peephole2 replacement paths remain separate.

## Profile guard domain

Two architectures (base/166), two integer ABIs (71/72), eight tuning
choices (implicit and seven distinct CPU tuning selectors), and two
size policies yield 64 profile cells. The actual initialized cc1 globals
were observed with GDB for all 64 using the retained v119 compiler,
local D-format addressing, -O2 and -Os. Nonsize is a guard equivalence
class, not an assertion that all optimization levels generate the same
RTL. Default/base and CPU alias behavior retain the previous F evidence.
The implicit tuning name is NULL even though target_tune is CPU_166;
pdp10_pdp6_speed_active_v4 distinguishes this from explicit -mtune=166.
PDP10_BARE_LIBGCC_CONVERSIONS is true by none.h. Guard evaluation uses
three values, preserving unknown operand, liveness and reload tests.

355 definitions have true guards in all profile cells; 127 have
profile-specific or context-dependent guards; 87 are excluded in all
cells (ten literal-disabled). Ten attribute profile predicates and seven
contextual attribute expressions are recorded. The 66 remaining context
atoms are not assumed true or false. No unresolved direct target/tune,
bare, size or speed guard atom remains. Helper implementation reachability,
action-local C guards, legal operand combinations and emitted sequences
are explicitly later review work. A true guard is not a reachability proof.

Scope: bare section-zero small model, canonical D storage, both ABIs,
base and native 166. Non-small local model overrides are not qualified
here; extended and G-format, hosted/C++ and later CPU execution remain
outside the accepted domain. No arbitrary inline assembly, physical
hardware or exhaustive operand enumeration. No new full compiler sweep.

## Reproducible evidence

Manifest: pdp10-testkit/manifests/PDP6-GCC-MD-INVENTORY-20261204-V122.json.
Ten source identities and the compiler and generator SHA256 identities
are bound. Current cc1 SHA256 equals the F9 acceptance identity.
Two independent full invocations regenerate identical manifest bytes,
including actual compiler state observations. Three negative controls
reject omitted table rows, altered alternative counts and stale unnamed
locations. The testkit ownership audit reports 761 scripts, zero issues.
Manifest SHA256:
79273530f0488fb3e4e70558a49ce1b6828d8608655251828cb4eada16e82e4e.
Retained logs: HOME/tmp/gcc-task-g1-v122.nY1BZWAy.
The audit remains source_complete=false and deployment_ready=false.
No compiler, runtime, assembler or installed tool change; no guest
execution or production installation.
