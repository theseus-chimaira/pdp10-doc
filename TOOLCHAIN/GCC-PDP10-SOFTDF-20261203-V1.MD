# GCC software D-format multiplication and division

GCC 69d08637, testkit 8485220e. Resolves the floating-point runtime
regression identified by GCC-PDP10-TRAPV-20261203-V1.MD. The installed
library and all private compiler baselines are preserved.

## Cause

Extracting DARC members and comparing the actual DOBJ bytes isolates
the ordinary-runtime differences to __muldf3 and __divdf3. Software
addition, subtraction, negation, conversion and all other ordinary
members are unchanged. Recompiling the original multiplication source
with the archived v1 through v20 pricing compilers reproduces the
357-word rebuilt version (apart from an early v1 object encoding
difference). The clean v5 compiler without the outstanding arithmetic
corrections produces a 340-word version. Comparing the assembly shows
the signed division correction replacing IDIVI by full signed DIVI
setup in bit-index division and remainder by eighteen. This increases
register pressure and adds saved registers even inside wide_bit.
The Type 166 signed-minimum correctness fix is necessary and retained.
See GCC-PDP6-SIGNED-DIVISION-20261202-V1.MD.

## Algorithms

Multiplication still uses radix B=2^18 schoolbook multiplication.
Each complete partial sum fits one unsigned 36-bit word: its maximum
is (B-1)^2+2*(B-1)=B^2-1. The next carry is simply the upper half;
the row's final carry is written to the next previously untouched
limb. No carry propagation loop is needed. A normalized 124-bit
product requires a right shift of 61 or 62 bits (three whole limbs
and seven or eight additional bits). Four adjacent-limb extractions
replace per-bit quotient/remainder addressing. The rounding half bit
and the OR of all lower discarded bits give round-to-nearest-even.
The exponent normalization bit is bit 15 of product limb six.

Division first tried accumulating each quotient limb in order rather
than dividing the bit index by eighteen. That version passed every
semantic and exact-value test but eight cells of fp_double_more_edges
were slower even than the rebuilt baseline. It was not accepted.

The final restoring division represents each mantissa as two full
unsigned 36-bit words, with no copied sign in the low word. The high
word has at most 26 significant bits for normalized input; a doubled
remainder occupies at most 63 bits. Shift the remainder and quotient
pairs, subtract the denominator with explicit unsigned low-word
borrow, and append each quotient bit. Comparing twice the exact
remainder to the denominator preserves nearest-even rounding;
rounding carry and renormalization are explicit. This removes the
four-limb arrays and all inner helper calls. No new instructions,
ABI, static storage, or floating representation are introduced.
The old zero-denominator and exponent-field policies are retained.

## Size and timing

| Member | Installed text words | Rebuilt before | Final |
| --- | ---: | ---: | ---: |
| __muldf3 | 340 | 357 | 277 |
| __divdf3 | 325 | 336 | 216 |
| Total | 665 | 693 | 493 |

The division entry's fixed stack allocation shrinks from octal 034
to 016 (28 to 14 words). The multiplication entry remains 30 words;
its extraction helper shrinks from nine to three words and no longer
calls the bit helpers. These are static frame allocations, not an
independent measurement of whole-program peak stack use.

All three full sweeps use the same cc1 and same test assembly, oracle,
timing model and schema. Only the libgcc archive differs. Each has
872 passing semantic cells; the final version improves all 40
previously regressing cells, in both resident words and logical ticks.
The other 832 cells have identical measured metrics.

| Metric | Installed | Rebuilt before | Final |
| --- | ---: | ---: | ---: |
| Resident words | 934492 | 935208 | 929928 |
| Test object words | 428256 | 428256 | 428256 |
| Logical ticks | 30948787123 | 32532092265 | 24687514339 |
| Instruction intervals | 4412526 | 4608828 | 3504380 |

The totals aggregate independent test executions, not a single
system's RAM requirement. Relative to the installed library the
aggregate reductions are 4564 resident words and 6261272784 logical
ticks. Relative to the rebuilt library they are 5280 resident words
and 7844577926 logical ticks. No measured regression. The final
trace covers 143 opcodes with zero unpriced intervals. Exactly two
of 56 archive members changed from the rebuilt baseline; the other
54 are byte-identical. No compiler code or timing tables changed.

## Exact-value oracle

tools/test-gcc-softdf-v21.py generates raw D-format operands and
expected results using host exact rational arithmetic. It links the
selected libgcc through ordinary archive resolution, calls both
helpers with the GCC ABI, checks both result words, callee-saved
accumulators and stack restoration. 752 cases per configuration,
36/36 batches across PDP-6 AAP, PDP-6 SIMH and KA10 SIMH (2256
case executions). All pass. The cases include both normalization
shifts, constructed multiplication halfway and adjacent sticky
cases, signs, limb boundaries, zero numerator, exponent endpoints,
and seeded random mantissas and exponents. The exact oracle covers
canonical normalized inputs, zero and in-range results, not every
unnormalized representation, exponent wrap or divide-check status.
Script ownership: 700 scripts, zero issues.

## Evidence and gate

HOME/tmp/gcc-pdp6-softdf-v21.o0Njsxhc (final archive and profile
have v22 suffix). Exact oracle HOME/tmp/gcc-softdf-v21.37m8pa5i.
Unchanged cc1 SHA256:
704a524d559cfa5153883930249848d3051940b4b3abe517976c7de500524df3
Final archive SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

This resolves the measured floating-point runtime regression.
The outstanding native subtraction/division worktree changes are
still present in the private compiler, unchanged by this work.
Clean-only validation, complete timing/consumer coverage, and the
deployment gate remain open. No installed tools or DAIMOS source
were modified. Deployment remains NOT READY.

## Constant power-of-two D-format scaling

For the bare early PDP-10 targets, optimized multiplication or
division by a positive constant power of two can expand to the
standalone libgcc member __pdp10_dfscale. It adjusts the exponent
rather than calling the general multiplication or division kernel.
The AC1:AC2 operand/result and signed AC3 exponent adjustment use
AC4:AC5 as scratch. The helper normalizes noncanonical fractions,
canonicalizes zero, restores the sign and preserves exponent wrap.
The KI10 hardware floating-point path is unchanged.

See [GCC optimization quality repairs](GCC-OPTIMIZATION-QUALITY-REPAIRS.MD)
for the scope, regression fixture and measured evidence of this
additional compiler/runtime change. This does not change the
deployment status of the earlier softdf work.
