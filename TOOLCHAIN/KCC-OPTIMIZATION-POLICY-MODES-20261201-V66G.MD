# KCC optimization policy v66g (2026-12-01)

Compiler e7ee1d7; testkit a97d8fa8. Follows v66f profiling completion.
The requested historical policy replay is complete; no broad semantic
sweep or native size campaign was performed.

## Compiler changes

The late liveness scan recognizes the exact self-TDZA skip operation
when it does not touch the tracked accumulator. This permits testing the
incoming return accumulator instead of copying it to a dead temporary.
SETZB/SETOB retargeting accepts SETM register copies as well as MOVE and
matching constants. Both forms calculate the same effective address
before writing the constant; even for accumulator aliases the only
potential difference is the old result accumulator, which must be dead.
Unknown, skipped, and live-result cases remain guarded.

The parser permits a multi-read ABI argument to die at a direct
single-argument call only after a restricted straight-line prefix of
same-type scalar integer constant compound assignments, with a suffix
proof of no later use and the existing conservative first-call check.
Other multi-read cases retain preserved-AC binding. Only optimized mode
uses the new proof. No KIR or PCODE layout change.

## Test contracts

The packed three-byte field stream writes the full middle byte with
IDPB, not a redundant read/modify/write. The checker verifies the exact
field pointer, ordered accesses through the same register, and boundary
neighbor-bit masks. The shared ADJBPH helper now has a six-word bulk
stack frame; verify one helper, mode-specific call counts, matched frame
adjustments and individual saved/restored scratch registers.

58 legacy sources applied optimized instruction assertions to -n.
Keep their original C bodies and optimized assertions intact. Explicit
codegen-kcc-opt-{require-regex,forbid-regex,check} directives apply to
optimized KCC; corresponding noopt directives apply only to -n.
Generic/ISA checks remain in force. A mode-scoped contract requires an
explicit mode. The unoptimized structural contracts require appropriate
unfused operations, calls, accesses, side effects and representation
checks; they are not whole-program semantic proofs. No unsupported cell
or source body was changed.

## Verification

- Exact selected policy replay: 392/392, zero failures, including all
  244 prior passes. Of 148 recovered cells, five are real optimized
  compiler changes; ten are corrected current lowering checks (five
  optimized and five unoptimized); 133 are explicit unoptimized
  contracts. All unoptimized assembly outputs are byte-identical to
  v66f. Only five optimized outputs changed.
- Focused semantics 46/46, four-phase executions 16/16, direct
  producer/consumer PCODE executions 128/128 on PDP-6, KA10, KI10, KS10.
  Direct tests include skip outcomes, live return words, unknown return
  liveness and effective addresses in accumulator memory.
- 60 source contracts, 673 rejected adversarial mutations or mode
  mismatches. Standard integrated/split byte-identity gate PASS.
- All five native DXRs validate. Image+BSS words:
  KCC/KCPP 35447, KPARSE 63085, KGEN 60764, KOPT 29881.
  Native guest execution, peak memory and 64K fit remain unverified.

Historical KCC ledger: 110 original target-model runtime cases with
separately verified ports; no remaining profiling or policy failures
in this audit. GCC 2236. Not a new full-matrix result.

Isolated install; shared installation unchanged.
Evidence: $HOME/tmp/kcc-policy-v66g.IaP1JOUM.
Compiler SHA256 528d15210763ef07fe8d12f99e1868fd0c0e88faa176e09ac75f592bd8712f1b.
local.tar.gz SHA256 64217a4909af10c521f2f6d08d57d66e19c598e3102e58edef7de912b34b0ba1.
Manifest: pdp10-testkit/manifests/PDP10-POLICY-REPLAY-20261201-v66g.tsv.

## Shared installation and verification (2026-12-01)

KCC e7ee1d7 was rebuilt from a clean source archive and installed under
PDP10_PREFIX=/home/theseus/cross. The compiler SHA256 exactly matches the
previously validated v66g binary. All 70 installed files were verified;
17 changed and 53 were already identical. Matching target headers,
runtime and freestanding libraries were installed; the GCC installation
and native bootstrap were not changed.

The shared installed compiler passed 282/282 policy cells (60 contracts,
673 rejected mutations/mode mismatches) and 132/132 runtime cells (five
native target ports and the instrumentation test). The remaining historical
110 original runtime failures in errors.md represent five target-model
oracles with independently passing ports, not demonstrated compiler defects.
The original evidence and classifications remain unchanged. The current
committed testkit 6d3cb814 schedules 42998 KCC cells across 22 profiles;
22156 are semantic. No full current sweep or new native memory result is
claimed.

Installation backup and logs:
`$HOME/tmp/kcc-install-v66g-20261201-v1.UW7ZPv`.
