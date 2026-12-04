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
still open, not part of GCC processor integration acceptance.

## Focused remaining work before KA10

1. Review signed SI DIV/MOD with memory divisor in pdp10.c. The
   divsi3 emitter loads the divisor into a register, but the memory
   price branch passes the dividend to pdp10_pdp6_div_ticks_v2.
   Verify the exact reachable operand shapes and the register-divisor
   price plus load/address cost. Fix if confirmed; this is a suspected
   cost defect, not a demonstrated semantic failure.
2. Reconcile current host DAS provenance. The V7 ledger binds the
   exact qualified pre-v51 host source. c48ba8e includes native fixes
   and a shared private-name helper; the current source hash differs.
   Verify the host build and targeted phase/layout/ABI tests before
   certifying a new source hash. Do not silently rewrite old evidence.
3. Review any affected exceptional operand/address cases in the finite
   price domain. The strict exhaustive audit remains false; it is not
   a prerequisite for moving to KA10 within the supported scope.

Optional: benchmark common libc against scalar routines and measure
BLT crossover in AAP logical ticks. Retain the current implementation
if no meaningful improvement is demonstrated. Review code size first,
then nominal execution cost. No new full PDP-6 compiler sweep.

## Deferred or separate scope

- Exhaustive dynamic instruction/operand reachability and a general
  source-complete cost exporter are not claimed. Keep unsupported
  shapes as explicit fallbacks; broaden only when relevant to real
  compiler output. The dormant *adddi3 literal-pool templates at
  pdp10.md:3000 are guarded by 0 && !TARGET_71BIT; do not activate them.
- Separate -mpdp6-float/-mka10-float placeholders, further floating
  conversions, hosted stdio, UTF-9, huge/extended model, GCC 4.7
  migration and generalized GCC/KCC comparison are separate tasks.
- Native DAIMOS object ABI tags, guest console integration and Gen2
  self-hosting remain independent of GCC KA10 cost work.
- Full GCC/KCC cross-processor regression after all CPU integration
  stages, not before KA10 and not a repeat full PDP-6 sweep.

KA10 already has nominal timing models and targeted runtime evidence.
The next compiler stage is to connect a verified KA10 cost model to
GCC, without reusing Type 166 prices, and validate code size/speed
with focused workloads and exact semantic controls.
