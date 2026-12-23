# GCC optimization quality repairs

## Implementation and scope

The compiler changes address size-policy transition failures on
early PDP-10 target profiles. They were qualified in a staged prefix on Basilisk before installation
there on 2026-12-23. This is not a released toolchain.

- Early-target loop header copying is suppressed when duplicating
  a long RTL header containing a mandatory memory store. Short
  and pure headers, extended addressing and KL10+ remain outside
  this restriction.
- Target peepholes simplify a sign-bit XOR bias on a nonnegative
  masked operand compared with a negative signed bound. The mask
  is retained, and the bound is adjusted instead of performing
  an unnecessary XOR. Separate scratch results are eliminated
  only when dead.
- Optimized bare early D-format multiplication and division by
  positive constant powers of two use the separate libgcc
  __pdp10_dfscale member. See the [softdf reference](GCC-PDP10-SOFTDF-20261203-V1.MD)
  for its ABI and representation behavior. The test
  tests/semantic/regression/gcc-soft-dfscale.c compares constant
  scaling against ordinary arithmetic using volatile factors,
  including signs, zero, noncanonical fractions and exponent wrap.
- Size optimization can move a narrowly recognized invariant
  byte-pointer reconstruction group in a short call-free loop,
  subject to the existing loop-invariance proof. This includes
  position/size extraction, bounded IBP operations and a dependent
  typed merge; it is not unrestricted invariant motion.
- Prior repairs in the same candidate address built-in memory and
  string expansion and block layout.

The policy exception for GCC 20010119-1.c is not a compiler fix:
__OPTIMIZE__ changes the workload. Its semantic checks remain
mandatory, as specified by OPTIMIZATION_PROFILE_SEMANTIC_ONLY.tsv.

## Measured acceptance (2026-12-23)

Evidence below is scoped to the staged compiler and matching staged
runtime on Basilisk, compared with the installed baseline.
Size-only runs measure test object words and linked resident words;
AAP runs also measure logical ticks and peak stack. Counts are
policy comparison failures, not distinct sources or executions.

| Replay | Passing execution cells (candidate) | Baseline failures | Candidate failures | New failures |
| --- | ---: | ---: | ---: | ---: |
| Original targeted size-policy replay | 120/120 | 104 | 0 | 0 |
| Expanded late-source size replay | 80/80 | 51 | 20 | 0 |
| Expanded AAP timing/size/stack replay | 16/16 | 20 | 11 | 0 |
| Broader size-only guard | 404/404 | 134 | 50 | 0 |

All replay comparisons had zero unverified rows. The original
104 rows comprise 96 repaired by compiler changes and eight
excluded from resource comparison for the explicitly approved
profile-dependent source. The two additional setjmp size
transition failures are also resolved. All four early bare runtime
archive builds completed; the new scaling regression passed all
20 selected simulator executions.

Representative PDP-6 measurements:

- 990222-1.c: object/resident words at O1/O2/Os are each 34/560
  in the candidate; installed values were 47/573, 49/575, and
  47/573 respectively.
- fp_struct_array_call_more.c (O1): resident 1509 to 1250,
  peak stack 53 to 40, AAP ticks 15840517 to 12428930.
- built-in-setjmp.c (Os): resident 642 to 641 and AAP ticks
  9848225 to 5494994. All its measured optimization transition
  gates pass.

The scoped raw reports and matching audits originally resided in the test kit at
workdir/optimization-small-recheck (final-candidate, late-final,
late-timing-final-aap-v1, final-guard, and their baseline and audit
directories). These reports were scoped evidence, not a full sweep;
the workdir was subsequently reset for the fresh sweep.

## Deployment boundary

Passing within-compiler optimization comparisons is not the same
as beating the installed compiler in every profile. Previous
memory/string expansion changes have measured absolute performance
tradeoffs relative to the installed optimized profiles, including
slower string comparisons and aligned memory operations. Setjmp
O1 and O2 also measure slightly slower than installed despite the
large Os improvement. Remaining failures in the expanded replays
were already present in the baseline.

The compiler and four matching libgcc variants are now installed
on Basilisk. The restricted GCC sweep covers all applicable profiles:
41636 SIMH cells (PDP-6 and KA10) and 9267 AAP semantic cells (PDP-6).
All checkpoints pass after the eight wkali-1.c failures were replayed
with updated DAS (see WEAK-SYMBOLS.MD). The other cells used the earlier
DAS installation. Reports are in workdir/sweep and workdir/sweep-aap-v1.

Full optimization-policy re-audit, absolute per-profile qualification,
consumer coverage and release qualification remain open. No DAIMOS
source was changed.
