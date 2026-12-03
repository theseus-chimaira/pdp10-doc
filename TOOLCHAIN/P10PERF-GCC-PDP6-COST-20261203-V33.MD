# GCC PDP-6 execution-price adapter v33: allocation and address ranking

GCC 830cd75c. Continues the consolidated cost-consumer audit after
the native runtime archive review in v32.

## Accepted register-move pricing

REGISTER_MOVE_COST uses units of one register move, not the four-unit
RTX_COSTS scale. Ordinary SI/SF and QI/HI register copies remain one
unit. The Type 166 uses two physical MOVE instructions for DI/DF
copies, including overlap-safe copies. The new
pdp10_register_move_cost_v33 returns two for those pair modes under
the existing Type 166 speed-profile gate. Size mode, other CPU
profiles, and other modes retain the previous value. Existing measured
word and pair MEMORY_MOVE_COST estimates remain unchanged; packed
QI/HI memory operands and spill representations are not assumed equal.
No emitted instruction template is changed. The generic reload fast
path for hard-register copies also recognizes cost two; ordinary DI/DF
register copies are valid, and the full selected suite passes.

Natural debugger instrumentation of the combined trial at O2 on
gcc-pdp6-shift-v23.c observes 52 DI requests and four DF requests
returning two; SI and SF requests return one. This includes allocator
table initialization, not 56 executed pair copies.

## Address ranking experiment (rejected)

CSE's address_cost wrapper compares small integer ranks and returns
1000 for invalid addresses. Raw timing ticks cannot be used directly.
The disabled loop address-cost comparison does not provide an active
consumer. The experiment retained the positive direct-address rank
one and used 1+ceil(index_ticks*4/4351) for ordinary nonzero-index
forms, reusing the v7 known-Y carry bound. An indexed register has
645 ticks of address work; the maximum unknown-Y bound is 1350.
The resulting ranks were two and three. The old policy ranks REG and
PLUS equally at two. Arbitrary indirect chains, byte-pointer history,
and final operand request cannot be determined from the address-only
hook, so they retained their previous ranks in the trial.

Instrumentation observes 520 PLUS requests returning three, 412 REG
requests returning two, and direct CONST/SYMBOL_REF returning one.
The new cost distinction was actually consumed; it was not a dead
hook. However, the combined trial increased resident words by 109
and ticks by 81952916 (about 0.254 percent), with 38 changed cells.
Two cells shrink and 27 grow; five improve in ticks and 25 worsen.
The register-only trial isolates the effect: its assembly and measured
metrics are identical to the baseline in all 920 cells. Therefore the
additional address ranking caused the observed regression in the
combined trial. The local timing equation itself is not invalidated.
An address-only rank ignores the cost of retaining or computing an
equivalent address register and its impact on register pressure and
other instructions. No claim is made that every changed cell has that
specific cause. The original CSE ranking is retained as a deliberate
policy, not a new correctness workaround. Detailed EA prices remain
in the instruction-level model; no optional CSE retuning is required
for this milestone.

## Paired validation

Both trial builds pass all 920 selected native/base PDP-6 AAP semantic
cells. Comparison uses the archived v28 baseline and the corrected
v31 private libgcc. The earlier v30/v31 archive changes do not affect
the selected baseline images (no modified member extracted there).
The comparison checks the same oracle, libc archive, timing model and
schema. The accepted register-only trial retains identical assembly
and all four metrics. No improvement or new correctness defect is
claimed. The combined address experiment is not committed.

| Metric | Baseline | Combined trial | Accepted register-only |
| --- | ---: | ---: | ---: |
| Semantic passes | 920 | 920 | 920 |
| Resident words | 1047869 | 1047978 | 1047869 |
| Object words | 520997 | 521106 | 520997 |
| Logical ticks | 32295759261 | 32377712177 | 32295759261 |
| Instruction intervals | 4516882 | 4533623 | 4516882 |

Accepted coverage: 149 observed opcodes, zero unpriced intervals.
The accepted compiler source matches the private register-only build.
Existing testkit fixtures were reused; no new tests are claimed.

Evidence: HOME/tmp/gcc-pdp6-consumers-v33.Luc1vfoy.
Combined cc1 SHA256:
f0231c9b02d6b783f04f08e3eea618de39cd5fb49f597644d45439489fecf765
Accepted cc1 SHA256:
81fa31a8886a3f68a43dfa7ec3510e8905a36db89a5e2d73767a6192433df5e3
Private libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c

## Completion scope

Register-move policy corrected; retain the measured-regression-tested
address heuristic. Remaining comparison and exceptional RTL costs,
72-bit arithmetic/runtime validation, native arithmetic integration,
and final source/assembler/runtime reachability review remain open.
The unrelated outstanding native arithmetic changes were preserved.
No clean build, installation, push or DAIMOS source change.
Deployment remains NOT READY.
