# p10perf KA10 dynamic nominal timing, v2 (2026-12-02)

Extends the initial model documented in
P10PERF-KA10-DYNAMIC-20261202-V1.MD. The historical configuration
remains unrestricted KA10 with one MA10 1 us core module and KM10
fast accumulators. No new guest RAM or per-instruction log is
required; the three fixed 512-entry counters are unchanged.

## Instruction timing additions

Source: DEC-10-HGAA-D (May 1968), chapter 2 and Appendix C:
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/KA10/DEC-10-HGAA-D_PDP-10_System_Reference_Manual_196805.pdf

Integer division (pp. 2-29--2-30): IDIV, IDIVI, IDIVM, IDIVB
have nominal times 16500, 15700, 17400, 17400 ns, respectively.
DIV, DIVI, DIVM, DIVB have 16200, 15400, 17100, 17100 ns.
Fast operand savings for the basic, memory and both forms are
300, 800 and 600 ns. Successful division is distinguished by
observed result stores, not the sticky no-divide flag. The
published failed-divide times are ranges (DIV 2.5--3 us; IDIV
3--3.5 us). They are not collapsed to arbitrary point estimates;
a failed divide remains unpriced.

Byte operations (pp. 2-15--2-17): IBP base 2870 ns. ILDB, LDB,
IDPB and DPB bases 4240, 4020, 5290, 4870 ns, respectively,
plus 150 ns times P+S, using the updated pointer for increment
forms. Word-boundary rollover adds 260 ns. Fast pointer savings
are 540 ns for IBP and 340 ns for the other byte operations.
Fast byte-data savings are 340 ns for loads, 540 ns for deposits.
The actual pointer before and after the operation is checked
against the documented increment rule. Noncanonical P/S, Y
overflow into X, and indexed/indirect byte pointers remain
unpriced. Outer instruction address timing is retained.

BLT (p. 2-10): 970 ns startup, then 2260 ns per fast-to-core
transfer or 2610 ns per core-to-fast or core-to-core transfer.
Only ordinary direct unindexed uninterrupted BLT sequences
are priced, with at least one core endpoint per transfer and
no overlapping pointer-register or fetched-instruction aliases.
Observe actual transfer reads/writes; no speculative access
or guest memory scan is used. Rewound-PC steps are grouped
into one architectural instruction. An inconsistent sequence
invalidates the profile.

## Protocol

P10PERF_KA_V1=1 remains the activation switch. The new
p10perf-ka10-v2.cjs backend emits P10PERF_KA_V2, P10PERF_KA_OP_V2
and P10PERF_KA_END_V2. The header includes source-derived model
hash, total instructions, priced instructions, nominal ns,
total extra backend steps, byte-phase steps, BLT-repeat steps.
Total extra steps minus byte and BLT steps equals indirect
decode steps. The terminal HALT remains excluded. The analyzer
validates record version, sums, and step reconciliation.

p10perf-v7.py retains support for older KA10 V1 and PDP-6 AAP
profiles, and the KI10 V1 interval model. Comparison requires identical schema and model hash,
complete priced coverage and independently asserted workload
equivalence. V1 and V2 profiles are not comparable as a speed
regression baseline. Unknown costs are not treated as zero.

## Verification

The full KA10 v1 regression suite (updated to use divide by
zero as the unpriced control), the new v2 suite, reference CLI
suite and testkit script ownership audit pass against the
private staged tool installation.

| Fixture | Nominal ns |
| --- | ---: |
| Mixed successful division (12 instructions) | 63980 |
| IDIVI | 15700 |
| DIVI | 15400 |
| IDPB first 7-bit core byte | 10690 |
| IDPB first 7-bit fast byte | 9810 |
| Three-word core-to-core BLT | 8800 |
| Two fast-to-core and two core-to-fast BLT transfers, two startups | 11680 |

Tests verify guest results, pointer rollover, sticky no-divide
followed by success, byte-phase counts, BLT grouping, unknown
cost rejection, old profile parsing and malformed aggregate
rejection. Nine archived successful KA10 V1 reports and fourteen
PDP-6 reports retain identical JSON under the new analyzer.
The ownership audit reports zero issues.

The nominal reference timings are not calibrated against real
hardware. Floating arithmetic, exotic byte pointers, failed-divide
point costs, other memory configurations, interrupt handling
and full instruction-boundary scheduling remain open.

The KA10 branch changes have been integrated into main together
with the KI10 analyzer and runner. See
P10PERF-PROCESSOR-INTEGRATION-20261202-V1.MD for installed
verification and the additional floating-point model.
