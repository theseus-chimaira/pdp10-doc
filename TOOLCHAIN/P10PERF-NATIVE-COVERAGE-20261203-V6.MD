# Native compiler timing coverage, v6

Date: 2026-12-03

## Scope and implementation

The KA10 and KI10 v6 timing models resolve the unpriced executions
identified in the preceding native GCC/KCC coverage audit. These are
nominal model prices, not physical hardware measurements. Complete
observed coverage is distinct from complete compiler-emittable coverage.

Implementation: daimos-tools bf71842. Installed models are
p10perf-ka10-v6.cjs, p10perf-ka10-float-v2.cjs and
p10perf-ki10-v6.cjs. Existing report formats and analyzer remain
compatible. Model identities change; do not compare old and new
model totals as optimization results.

### KA10

DEC's 1968 processor manual, pp. 2-9, 2-11 and charts C4/C5,
gives the core EXCH path and fast-memory correction. Core EXCH is
2900 ns, AC EXCH is 2360 ns, with the existing 280 ns indexing
increment. All 36 formerly unpriced AC EXCH executions are covered.

Floating v2 extends the exact rational result checks to signed and
zero add/subtract cases, including signed rounding. It recognizes
the documented zero alignment count for exponent differences above
63, and ordinary normalized positive multiplication requiring one
left shift. References: pp. 2-34 through 2-36. No approximate
midpoint is substituted when the documentation or observed result
does not justify a price.

### KI10

DEC's processor manual table D7 supplies ordinary double-move
prices: DMOVE 1730 ns, DMOVN 2070..2130 ns, DMOVEM 1850 ns and
DMOVNM 2310 ns. Chart D5 gives final index increments of 60 ns
for reads and 170 ns for writes. Chart D9 supports the 80 ns
fast-store correction per word. For fast double reads, the model
retains a nominal envelope from the full 375 ns per-word saving
to no saving because double-read overlap is not established.
These are model ranges, not experimentally established bounds.

The observer verifies existing read and AC results and fast stores,
without adding guest memory reads. Core stores are covered by the
semantic tests. Unsupported overlap and interrupted FPD paths remain
excluded. All 2162 formerly unpriced double transfers are covered.

Floating pricing extends the D7 single/double ranges to signed,
zero, indexed and AC operands. D5/D9 corrections are applied for
the relevant addressing and memory forms. DFAD/DFSB accept ordinary
unnormalized inputs as documented on pp. 2-23 and 2-24. The exact
result and exceptional-operand restrictions remain meaningful;
unverified forms are not silently priced.

## Validation

| CPU | Complete native cells | Priced intervals | Observed opcodes |
| --- | ---: | ---: | ---: |
| PDP-6 | 36/36 | 400020 | 105 |
| KA10 | 190/190 | 628121 | 118 |
| KI10 | 220/220 | 349918 | 130 |
| KS10 | 38/38 | 169304 | 96 |
| Total | 484/484 | 1547363 | |

The preceding native audit had 55 unpriced KA10 executions and
2420 unpriced KI10 executions. The expanded v6 KA10/KI10 selection
uses 88 registered source names, applicable native GCC O0/O2 and
KCC noopt/opt cells. All 410 selected cells passed. PDP-6 and KS10
figures are retained from the preceding native sweep.

All existing KA10/KI10 timing regression suites passed against the
candidate. The new native-form tests passed against candidate and
installed models. The old KA10 floating unpriced-control test now
expects FMPR one times one to be priced and retains two intentional
unpriced controls.

Evidence: HOME/tmp/p10perf-native-final-v6.ACgQzdE7.
The testkit's audit-p10perf-coverage-v1.py produces
coverage-four-v1.json and rejects the incomplete old KI10 evidence.
The audit validates selected-cell counts, semantic outcomes,
model identities and instruction accounting. Its source_complete
field is false. It is not a compiler price exporter.

## Compiler price coverage requirement

A source-complete inventory must account for compiler machine
patterns, output templates, expansion routines, assembler
transformations and linked runtime/library code, for each target,
supported compiler family, options and optimization level.
Distinguish opcode aliases, AC-dependent operations, EXTEND
suboperations, addressing modes and operand-dependent parameters.

Each emitted form needs a documented price formula or range,
units, model and reference. Define a separate reproducible scalar
selection policy for compiler cost interfaces. Do not equate
dynamic opcode averages with static instruction prices, or
confuse execution with fetch overlap. Missing rows must block
compiler price updates.

Remaining limitations include KA10 negative multiplication/division,
exceptional and long floating cases, and rounded subtract with left
normalization where the manual's per-shift figures conflict. KI10
conversion operand/address restrictions remain. The source-complete
inventory and static price exporter are not yet implemented for any
of the four processors; no compiler cost table is changed here.
Arbitrary user inline assembly and privileged OS-only operations
outside compiler/runtime output are outside this coverage criterion.

The existing cross-backend ASHC -256 discrepancy remains unresolved.
No guest stack or memory profiling extension is included.
