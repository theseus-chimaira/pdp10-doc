# PDP-6 Task C: bounded exceptional RTL cost review v57

Task C CLOSED. GCC 312c5b42; testkit 534ebba0 and ae01efcf.
Production unchanged. Current candidate retained under
HOME/tmp/pdp6-task-c-v57.ySm2ZQoE/prefix-guard-v57.

## Review

All 32 UNSPEC/VUNSPEC declarations and their applicable patterns and
cost adapters were reviewed in pdp10.md and pdp10.c against V8.
The V9 ledger retains 16 bounded, seven context, eight excluded,
and one unused entry. The 16 bounded families have representative
positive hook checks in the applicable integer ABI. Contextual,
excluded and unused entries are checked for fallback, not claimed
as complete instruction forms. Explicit source/operand inventory
and all context-dependent emissions remain Task G.

The address, stack adjustment, byte adjustment, BLT setup, global
relocation, BLT and scheduling barrier forms have no single ordinary
expression cost. Later EXTEND, JFFO and native DF normalization
are excluded for this CPU. ASH71 is declared but unused. Raw memory
shift counts may contain indirect/index fields; native-byte LDB/DPB
requires pointer provenance. Retain the current fallbacks for these
and unsupported packed, indirect or composite address forms rather
than inventing fixed prices. No new instruction template is enabled.

## Correction

The scalar QI memory sign/zero extension UNSPEC templates previously
returned -1 from the speed hook and used the generic one-instruction
fallback (4 GCC units). The new helper pdp10_pdp6_scalar_extend_ticks_v57
prices only the existing SUBREG:SI(MEM:QI,0) form, recognized ordinary
scalar memory, without side effects or volatility. It checks the
actual memory_operand predicate, scalar predicate and count range,
and limits addresses to direct symbols or ordinary nonzero register
and valid frame-index addressing. Invalid nonframe indexed QI memory,
packed bytes, indirect pointers, invalid counts and truncation retain
fallback. No guest/runtime changes.

| Sequence | Nominal ticks | GCC cost units |
| --- | ---: | ---: |
| MOVE %W; LSH 033; ASH -033 | 21821 | 21 |
| MOVE %W; ANDI 0777 | 12922 | 12 |

These are sums of isolated Type 166 component prices. Indexed ordinary
core loads can overlap index calculation and core wait. The direct
word/logic/special AAP fixtures were rerun, matching their stored
manifests. The component samples include 12 direct/indexed MOVE
rows at 8471 ticks, five direct ANDI rows at 4451, and four direct
ASH/LSH count-27 rows at 6675. Complete batch intervals can include
memory-bank interactions with adjacent instructions; they are not
bounded by the isolated sum. The initial template test incorrectly
asserted such a bound; the final test independently checks isolated
components, exact batch opcode counts, summed interval accounting,
and result semantics. No attempt to infer isolated instruction prices
from mixed batch opcode averages. No new speed improvement claimed.

## Focused evidence

Permanent testkit tools/test-gcc-pdp6-unspec-cost-v57.py, registered
manual. The first GDB fixture used convenience-variable names that
collided with host registers; names are now versioned. The initial
recognizer check rejected an invalid nonframe indexed QI address;
this prompted the additional memory_operand guard and a permanent
negative case. Final fixture HOME/tmp/gcc-pdp6-unspec-cost-v57.rcmammh4.

- 780 compiled hook assertions, 65 shapes x six profiles x two cc1
  versions. Covers native/base both integer ABIs, Os and KA10 isolation.
- 72 actual recognizer matches for the six new scalar memory forms
  across the same profiles/versions. Synthetic RTL tests check the
  intended pattern, not natural reachability of every form.
- Six real AAP/SIMH template executions, 16 independent low-nine-bit
  sign/zero results each (96 total), direct/register/indexed word
  addresses; upper-word noise, sign boundaries, exact DXR pairs.
- Three direct isolated timing fixture regressions PASS.
- 24 baseline AAP and 24 final candidate AAP plus 24 SIMH focused
  semantic cells, 12 selected sources, native/base O2. All final
  before/after assembly, DXR and timing headers identical; candidate
  AAP/SIMH assembly and DXR pairs identical. Totals unchanged: 27192
  resident words, 198863 intervals, 1400083018 logical ticks.
- Script ownership 727, zero issues.

V9 binds the current 66 reviewed source hashes. Only pdp10.c changed
from V8. The retained v46 timing corpus passes offline: 1324/1324
ordinary forms, 32 special formulas, 928 exact image reconstructions,
4493020 priced intervals, 150 numeric opcodes, zero unpriced. This
is explicitly historical execution evidence, not a fresh 928-cell
run of the current compiler. Task G remains OPEN; no universal
coverage or new deployment decision. No full compiler sweep.

Evidence HOME/tmp/pdp6-task-c-v57.ySm2ZQoE: build-guard-v57.log,
cc1-before-v57, cc1-guard-v57, task-c-final-v57.log, sources-v57.txt,
baseline-v57-aap-v1, guard-aap-v57-aap-v1, guard-simh-v57,
audit-v57.json and log. Candidate cc1 SHA256:
349ebea6801f51c87f2bbe5c74aa72b0f4dea3be2ef301a7d3e732984e05a0db
V9 review SHA256:
1042dcb1a1bbc9416e4311d382719197468f8fbc1076b8f2bbe3d40a77e7bb37
Audit SHA256:
411d2b536286a8c447799d4c6624736cee2d91eadd9212014debdf238bd2dd6e

Next Task D: benchmark shared libc against scalar alternatives,
prioritizing RAM and then modeled execution speed.
