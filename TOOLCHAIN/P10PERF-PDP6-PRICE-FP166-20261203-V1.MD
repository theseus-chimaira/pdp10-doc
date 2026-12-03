# PDP-6 floating multiply/divide and normalization prices v1

Date: 2026-12-03. Testkit commit 03f7bf3c.

## Primary evidence and scope

DEC F-67, Arithmetic Processor 166 Instruction Manual, Volume 2,
September 1965, figures 4-10 (PDF page 26, one-based), 4-11
(page 28), 6-7 (page 74) and 6-27 (page 114). The original
flowcharts show FMT0A selects the multiply shift count, FDT0A
selects the divide shift count, FDT1 and NRT0 perform preliminary
combined shifts, and NRT3/NRT5 round by incrementing AR while
retaining MQ, then return to NRT0.5. NRT2 normalizes by combined
left shifts. AR=FP HALF is a special fraction test; otherwise
AR9 is tested against AR0. The independent newer AAP implementation
also uses this loop. This is strong evidence for the examined
historical behavior, not physical hardware validation of every
floating-point path.

Source:
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-67_166instrManVol2_Sep65.pdf

The SAIL 10TO6.TED source referenced in
KCC-TARGET-FLOAT-FOLDING-20261020-V1.MD was indexed but could not
be retrieved in full during this investigation. No additional
claims about that text are made here.

## Arithmetic and normalization reference

pdp10-testkit/misc/compat/pdp6-fp-price-v1.h independently unpacks
the signed normalized input fractions and exponents. The product
uses exact signed host integer multiplication; the 27 fractional
bits below AR become the upper 27 low-word bits of MQ, with
redundant sign and eight residual sign-extension bits of E.
The multiplier pricing oracle checks 28 Booth transition positions
(27 shifts and the final sign position).

Floating division constructs a finite quotient by chopping the
magnitude ratio scaled by 2^28 toward zero, and obtains the
signed remainder. The independent 30-step non-restoring division
oracle checks this quotient and remainder and computes the carry
and sign correction costs. The two preliminary combined right
shifts retain the remainder bits in MQ.

The normalization model starts at the documented NRT0.1 decision.
It checks the zero condition, normalizes left at 150 ticks per
shift, includes 100 ticks each for NRT1 and NRT3, and when rounded
and MQ1 is set, increments AR with the established carry delay.
The increment costs max(65,50+20*n) logical ticks for n trailing
ones. It then performs the 300-tick return through NRT0.5 and
NRT0 before normalizing again, without a second rounding. The
result exponent is encoded in the appropriate sign-dependent form.
No pulse counts or observed final result are used as model inputs.

The total modeled instruction cost is a fixed path plus the
arithmetic and normalization components. The fixed path includes
the instruction fetch, fixed shift sequences, exponent calculation
and destination write. The ordinary nonzero normalized operand
domain and nonexceptional exponents are explicit. Fixed-address
forms are direct, unit-indexed, one-level core-indirect, and
unit-indexed core-indirect. No arbitrary-index or exceptional
operand coverage is implied.

## Previously disputed results

The FADR case from KCC-TARGET-FLOAT-FOLDING-20261020-V1.MD and
the FMPR case documented in
P10PERF-PDP6-PRICE-DIVIDE-TRANSFER-ROUND-20261203-V1.MD reach
the identical pre-rounding fraction state AR=777400000000,
MQ=600000000000. The original drawing's rounding increments
AR to 777400000001, then right-shifts and normalizes left twice.
The low bit from MQ returns into AR, yielding 777000000003
before exponent insertion. Thus the disputed low bits are
explained by the documented normalize-return sequence. The
private pulse traces of both cases confirm this. The mathematical
exact-result expectation is not the appropriate oracle for this
particular Type 166 path.

For the FDVR ratio -1/7, the independently constructed finite
quotient and signed remainder yield the same entry state as AAP.
The original normalization rule produces 601333333334, rather
than the ideal nearest 601333333333. The reference reproduces
both disputed multiply/divide cases without modifying AAP.

The evidence does not justify changing AAP to force ideal
arithmetic. SIMH and compiler constant-folding compatibility
with these historical results remains a separate question.

## Validation

55,296 new unique sample rows, across 12 ordinary floating
multiply/divide opcode variants (rounded and unrounded, register,
memory and both-result) and 96 fixed paths. Signed exactly
representable inputs and inexact/tie results are included. The
probe independently verifies the final result, operand preservation
or destination store, and next PC. It also checks the independently
predicted normalization entry registers and elapsed normalization
interval, and the complete IT0-to-IT0 interval.

All 55,296 rows pass with zero result or timing mismatches.
There are 1,236 ideal-arithmetic discrepancies counted before
replication across the four outer address forms, including
the AC/core and opcode-mode repetitions. Exact half-ULP ties
are excluded from that separate mathematical comparison.
These are differences from the ideal oracle, not failed Type
166 regressions.

The new enabled regression reproduces both manifests:

- PDP6-PRICE-FP166-20261203-V1.tsv:
  a178f63c068156a639a1a535fe390af1fdf069a0467f963b78da161d4df6a3e4
- PDP6-PRICE-FP166-MODEL-20261203-V1.tsv:
  e9a6deb77bd6fa64b16da62638b17d2571a70a1a1085e405ec1a1a8ab4ec849f

The prior rounded add/subtract regression still passes. The
ideal rounding diagnostic is retained as a manual failing test.
The cumulative structured dataset is 156,942 rows, including
overlap among suites. Script ownership audit: 660 scripts,
zero issues. No new compiler workload sweep was performed.

Evidence directory: HOME/tmp/p10perf-pdp6-normalize-v1.VQU3rIRq.
The earlier ideal-rounding discrepancy report is superseded
for the examined multiply/divide and normalize-return paths.

## Remaining

The source-complete compiler instruction and runtime inventory,
static floating add/subtract and other instruction-family price
rules, reachable long/immediate/exceptional forms, arbitrary
addressing costs and compiler scalar selection are unfinished.
The compiler and production emulator are unchanged.
PDP-6 remains active before KA10, KS10, KI10 and KL10.
