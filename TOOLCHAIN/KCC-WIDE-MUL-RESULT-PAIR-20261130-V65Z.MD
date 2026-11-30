# KCC v65z: direct final modular multiplication result pair

KCC 7256bb1; PDP10-testkit 1ab218fc; parent a8973fc.
Branch kcc-repair-20261130-v65s.

## Arithmetic and implementation

For radix B = 2^35 the 71-bit result is computed modulo B*2^36.
The two full MUL cross-products still reconstruct their modular
low 36 bits from the low35 word and bit 0 of the high word.
IMUL cannot replace those operations: on overflow it retains
the mathematical product sign instead of modular bit 35.

The first cross-product leaves the original canonical BLO in AHI.
The second cross-product consumes BHI and the augmented saved ALO.
Accumulate the cross sum into BLO, rather than ALO, so the final
MUL can write AHI:ALO directly. Restore canonical ALO into BHI;
the two original low words are nonnegative, so their full product
already has a clear low-word sign bit. Add the cross sum from BLO
to AHI. Remove two register transfers and the final low mask.
Both free-scratch and one-stack-word paths benefit. No new storage,
allocator change, or intermediate format change.

The initial experiment left the cross sum in ALO and destroyed
it with the final MUL; 33/132 semantic cells failed. Correcting
the accumulation destination made all 132 pass. The rejected
experiment is retained locally, not committed.

## Verification

- 132 existing multiplication/division and pressure executions.
- 22 new numerical profiles, each executing 76 independently
  calculated unsigned products and two signed cases.
- Eight actual assembly positives and 64 rejected mutations.
- 16 complete split-pipeline executions of the numerical and
  pressure fixtures; 82 standard phase-equivalence checks.
- Declared-oracle audit: 463 directives, 29 additional assertions.
- All pass. Exact 392 policy replay: 172 pass, 220 fail.
  Eight AC-operand guards and two snapshot-count guards recover;
  no new failure identities. 376 assemblies unchanged, 16 changed.
- Replace the obsolete IMUL requirement with a structural guard
  checking three full AC MULs, original low-word preservation,
  cross-product bit recovery, final pair update, and no stack
  snapshots. Zero-size unoptimized frame adjustments are permitted.

Actual DOBJ sizes of both two-function fixtures:

| CPU / mode | Before | After |
| --- | ---: | ---: |
| PDP-6, KA10 opt | 54 | 48 |
| KI10, KS10 opt | 52 | 46 |
| PDP-6, KA10, KI10 noopt | 57 | 51 |
| KS10 noopt | 56 | 50 |

Relocations unchanged. Three fewer instruction words per multiply;
no measured cycle counts. The existing noopt snapshot-count policy
and all other policy requirements remain intact.

## Native footprint and remaining work

| Phase | Image | BSS | Total | Delta v65y |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31843 | 3464 | 35307 | 0 |
| KPARSE | 58841 | 3301 | 62142 | -15 |
| KGEN | 59275 | 1400 | 60675 | 0 |
| KOPT | 25990 | 3785 | 29775 | -15 |

All native images link/DXR validate. Full native compiler execution,
peak RAM, and target speed unmeasured.

Remaining 352 actionable historical failures: 220 policy across
69 sources (46 opt, 174 noopt), 132 runtime, no compile/link/timeout.
Unsupported 2008 unchanged. No full matrix replay. The divider
entry-stack reconstruction is partly due to the parser's direct-use
whitelist excluding DIV/MOD; audit helper-call and scratch-register
safety before allowing additional resident-pair paths.
Size reduction remains suspended until failure repair is complete.

Manifest:
pdp10-testkit/manifests/PDP10-KCC-WIDE-MUL-REPLAY-20261130-v65z.tsv.
Evidence: $HOME/tmp/kcc-wide-mul-v65z.h1aEdQXo/.
Host package install-v65z/local.tar.gz SHA256:
16be15e415a1810a657244ec59a18a8e1e984845db652d0a6eddb47545ba6567.
Compiler SHA256:
41e2da5bea5cb297c16d7157010bce46a3a9b1c43ca92352ccbf152b399d2430.
Installed only into isolated prefix-v65z. Shared v65q untouched.
