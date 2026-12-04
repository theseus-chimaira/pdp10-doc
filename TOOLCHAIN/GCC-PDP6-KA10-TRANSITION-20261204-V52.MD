# PDP-6 to KA10 integration boundary v52

## Verification policy

At user direction, physical hardware is unavailable and permanently
excluded from acceptance steps for all processors. Use original DEC
material, AAP/PCjs/SIMH and other relevant emulator/model execution,
independent arithmetic and relocation oracles, and documented nominal
timing formulas. Do not equate modeled timing with measured hardware
performance. The physical MIN/-1 overflow policy, real-machine timing
calibration and other physical tests are no longer open work. Historic
reports describing these evidence limitations remain historical.

## Current PDP-6 scope

GCC 6744f602 is installed from v48. The original 8810-cell selection
has complete retained/replayed coverage; the final recovered table
contains 49 passing AAP/SIMH pairs. The 928-cell finite cost audit
covers 4493020 priced intervals and 1324/1324 ordinary timing forms.
Both integer ABIs and optional freestanding archives are qualified.
The IDIV discrepancy was corrected in v49; the historical DAS/KCC
corpus mismatch and signed shift boundaries were closed in v50.
The v51 repository consolidation is published; native KCC Gen2 is
closed on the recovered 169/169 Gen2 report (v53).

## Required remaining work before KA10

- Task A (CLOSED v55): signed SI DIV/MOD memory-divisor costs.
- Task B (CLOSED v56): reconcile host DAS provenance after c48ba8e.
- Task C (CLOSED v57): exceptional RTL fallbacks in the bounded price domain.
- Task D (CLOSED v58): common libc scalar comparison and optimization.
- Task E (CLOSED v59): measured distinct runtime and static BLT crossovers.
- Task F: implement and qualify optional native -mpdp6-float support, retaining
  portable D-format as the default.
- Task G: complete the source-based supported instruction-form coverage
  ledger, including native floating forms, operands, runtime and DAS rewrites.

Canonical task status: GCC-PDP6-PRE-KA10-TASKS-20261204-V55.MD.

All seven are mandatory. The v54 source-coverage report supersedes the
previous bounded-only transition requirement. No formal verification,
exhaustive operand enumeration or new full PDP-6 sweep is required.

## Deferred or separate scope

- Unsupported features and arbitrary inline assembly are outside the
  supported-form coverage domain; explicitly classify exclusions.
- Hosted stdio, UTF-9, huge/extended model and generalized GCC/KCC
  comparison are separate tasks.
- Native DAIMOS object ABI tags and guest console integration remain
  independent of GCC KA10 cost work. Gen2 self-hosting is closed.
- Full GCC/KCC cross-processor regression after all CPU integration
  stages, not before KA10 and not a repeat full PDP-6 sweep.

KA10 already has nominal timing models and targeted runtime evidence.
The next compiler stage is to connect a verified KA10 cost model to
GCC, without reusing Type 166 prices, and validate code size/speed
with focused workloads and exact semantic controls.
