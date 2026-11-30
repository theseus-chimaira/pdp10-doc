# KCC v66a: terminal wide division and remainder

KCC b979f4c; PDP10-testkit e3151b5a; parent 7256bb1.
Branch kcc-repair-20261130-v65s.

## Direct-use proof

The parser recognizes a single terminal return of a DIV/MOD
operation with two distinct wide identifiers. Existing checks for
read-once, unmodified, non-address-taken, fully register-passed
parameters still apply. In the two-pair fixture the numerator and
divisor remain in AC1:AC2 and AC3:AC4. Both are consumed before
scratch allocation. No argument image reconstruction or reload.

Do not extend the general direct-use whitelist to arbitrary DIV/MOD.
Repeated operations can select a runtime helper and clobber live
incoming arguments. The repeated-operation cases retain the old
stack path and two helper calls. The divider expansion, allocation,
preserved scratch saves, and intermediate record layout are unchanged.

The four obsolete policies now distinguish mandatory preserved AC
saves from operand spills, check the exact low35 carry transfer
and temporary reuse, exclude quotient insertion from remainder
loops, and check signed quotient/remainder sign combination and
restoration. The small IDIV path remains. These are structural
checks in addition to independent execution, not blanket exemptions.

## Verification

- 450 selected wide-arithmetic semantic cells: 406 executions,
  44 compile_only, no failures.
- 22 new numerical profiles: 60 independently computed vector rows,
  each containing unsigned and signed quotient and remainder.
  Three repeated/mixed helper cases also execute in each profile.
- Ten mixed GCC/KCC preserved scratch ABI executions.
- 24 actual assembly positives, 80 rejected mutations, 16 helper
  fallback shape checks.
- 16 actual split-pipeline executions and 82 phase identities.
- Declared-oracle audit: 463 directives, 29 additional assertions.
- All pass. Exact 392 policy replay: 204 pass, 188 fail.
  Four sources recover eight cells each, no new failure identities.
  360 assemblies unchanged; only the 32 divider assemblies changed.

Real DOBJ text words for four-function dimode-div-one-scratch:

| CPU / mode | Before | After |
| --- | ---: | ---: |
| PDP-6, KA10 opt | 353 | 276 |
| KI10 opt | 341 | 276 |
| KS10 opt | 339 | 275 |
| PDP-6, KA10 noopt | 357 | 280 |
| KI10 noopt | 345 | 280 |
| KS10 noopt | 343 | 279 |

The code reduction is primarily in argument setup and return;
the 71-iteration restoring loop itself is unchanged. Scratch
protection is not removed. No measured target cycle counts.

## Native footprint and remaining work

| Phase | Image | BSS | Total | Delta v65z |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31843 | 3464 | 35307 | 0 |
| KPARSE | 58962 | 3301 | 62263 | +121 |
| KGEN | 59275 | 1400 | 60675 | 0 |
| KOPT | 25990 | 3785 | 29775 | 0 |

All native images link/DXR validate. Full native compiler execution
and dynamic RAM are unverified. The parser cost is accepted for
real application-code reduction, without KGEN or BSS growth.
Size reduction remains suspended until failure repair is complete.

Remaining 320 actionable historical failures: 188 policy across
65 sources (30 opt, 158 noopt), 132 runtime, no compile/link/timeout.
Unsupported 2008 unchanged. No full matrix replay. Continue the
policy audit, separating genuine optimization deficiencies from
unoptimized scope and obsolete instruction forms.

Manifest:
pdp10-testkit/manifests/PDP10-KCC-WIDE-DIV-REPLAY-20261130-v66a.tsv.
Evidence: $HOME/tmp/kcc-wide-div-v66a.PnyOcSiq/.
Host package install-v66a/local.tar.gz SHA256:
006d2d784fb47832853767ce38f16391dda202bbef46322ffd67db115382fa3d.
Compiler SHA256:
9ee22f037b247d44f8183ac07491aed8b39bdc8d662d65e3fa022e674347e5bc.
Installed only into isolated prefix-v66a. Shared v65q untouched.
