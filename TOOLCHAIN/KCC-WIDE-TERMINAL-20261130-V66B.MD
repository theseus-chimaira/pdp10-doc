# KCC v66b: terminal wide comparisons and power-of-two arithmetic

KCC 8964532; PDP10-testkit 2ffc08e6; parent b979f4c.
Branch kcc-repair-20261130-v65s.

## Direct-use proof

Extend the v66a single-terminal-return proof to wide comparison
operators and division/remainder with a constant divisor. Retain
the existing parameter read-once, unmodified, non-address-taken
and fully register-passed checks. Do not extend the general
direct-use whitelist: repeated operations and hidden calls can
clobber live incoming arguments. The comparison fixture consumes
AC1:AC2 and AC3:AC4 without reconstructing the argument image.

## Arithmetic correctness

The canonical wide integer is high36:low35, with a sign-copy slot
in the low ABI word. Signed low-word division bias and remainder
masks must be derived from the positive divisor magnitude, not
the negative divisor's low-word representation. After masking
the magnitude for a high-word signed remainder, negate both
limbs with borrow rather than replacing the high word with a
sign extension of the low word. Classify bit 70 as a negative
divisor in signed operations, including the minimum signed value.
Use unsigned modular arithmetic for power detection and magnitude
conversion on native 36-bit words.

For unsigned division by 2^k, k >= 35, the original low35
contributes no quotient bits. At k=35 transfer the original high36
to the low word, moving its top bit into the high result word.
For k>35 logically shift the original high word by k-35 and
clear the high result. A bare LSHC crosses a 36-bit low word and
does not implement the canonical 71-bit division.

No stream record layout changes. The fixed expansion corrections
require the matched repaired KOPT for correct results.

## Verification

- 182 independently computed power-of-two cases per profile.
  v66a: all 11 optimized profiles fail, all 11 unoptimized pass.
  Aggregate PDP-6 optimized failure mask 034630, identifying
  p36, n1, n36, n70, u35, u36, u70. Candidate mask zero.
- 22 candidate power-of-two profiles, 22 six-way comparison
  profiles, 22 original wide-identity profiles pass.
- 450 wider arithmetic executions and 44 compile-only cells pass.
- 32 assembly positives, 112 rejected mutations, 32 rejected
  missing-mode checks; 24 actual split-pipeline executions.
- 82 phase identities and declared-oracle audit (462 directives,
  29 additional assertions) pass.
- 392 historical policy cells: 244 pass, 148 fail. Exactly 40
  recoveries, no new failures; 343 assemblies byte-identical,
  49 changed. Comparison policy unchanged.
- Strength reduction guards now use explicit opt/noopt mode:
  optimized output must perform correct shift/mask operations
  without reconstructing operands; unoptimized output must
  satisfy the general restoring-divider carry and quotient-state
  checks. Not a blanket exemption. The original mixed-type
  sd70 still uses stack reconstruction; its unsigned quotient
  sequence and execution are checked. The identity's out-of-range
  positive hexadecimal LL literal has unsigned type; independent
  signed tests use an explicit minimum value without a signed
  shift into the sign bit.

Manifest:
pdp10-testkit/manifests/PDP10-KCC-WIDE-TERMINAL-REPLAY-20261130-v66b.tsv.
The 40 transitions comprise eight compiler optimization recoveries,
16 optimized correctness/optimization plus policy recoveries, and
16 mode-specific unoptimized policy corrections with semantic
verification. Newly found arithmetic bugs are not subtracted from
the frozen historical runtime cohort.

## Measured application and native size

Optimized PDP-6 assembled text words:

| Fixture | Before | After |
| --- | ---: | ---: |
| Compare registers | 151 | 69 |
| Negative power2 | 330 | 206 |
| Signed wide power2 | 186 | 115 |
| Unsigned wide power2 | 134 | 58 |
| Wide identity | 148 | 98 |

Native image and BSS, decimal 36-bit words:

| Phase | Image | BSS | Total | Delta v66a |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31843 | 3464 | 35307 | 0 |
| KPARSE | 58973 | 3301 | 62274 | +11 |
| KGEN | 59306 | 1400 | 60706 | +31 |
| KOPT | 26064 | 3785 | 29849 | +74 |

Total +116 words, BSS unchanged. All native images link/DXR
validate; full native compiler execution, peak memory and actual
target timing remain unverified. Correctness takes priority over
the 56K target. Size reduction remains suspended.

Remaining historical failures: 280 (148 policy across 60 sources,
10 opt/138 noopt; 132 runtime; zero compilation/link/timeout).
Unsupported 2008 unchanged; full matrix rerun remains outstanding.
Remaining optimized guards: packed internal streaming (4),
cheap optimizer (4), ADJBP helper scratch (1), first-call lifetime (1).

Evidence: $HOME/tmp/kcc-wide-terminal-v66b.TRvj86U3/.
Host package install-v66b/local.tar.gz SHA256:
b4c0921986bd2d4883fd61be007bdd93b137c04121efdb857a34af8e0247ded3.
Compiler SHA256:
5b95efabcc66f3f437f7bd0d8756173ef70639467dc8984b662a0906b7d904a7.
Installed only into isolated prefix-v66b; shared v65q untouched.
