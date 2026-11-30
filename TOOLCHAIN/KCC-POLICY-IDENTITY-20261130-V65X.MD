# KCC v65x: verified assembly policy identity corrections

Compiler unchanged: KCC 0bbdb40 (v65w).
PDP10-testkit 5b66a56f, ledger 9c8069ac.
Branch kcc-repair-20261130-v65s.

The historical policy cohort initially contains 252 failed cells.
This increment repairs three classes of false-negative assembly
assertions, without altering compiler output or excluding tests.

## Corrected policies

- Shared fixed epilogue: recognize the private GAS function label
  ($multi_return), preserving symbol identity and the function boundary.
  Require exactly one return and three distinct conditional paths to
  the actual epilogue label, excluding the final fallthrough path.
  Duplicate unoptimized jumps cannot satisfy a missing conditional path.
  Eight cells recovered.
- Packed static POINT: recognize the actual private backing object,
  require its definition, reject external/exported linkage and require
  a one-bit POINT initializer at offset 5 targeting that exact object.
  Two fixtures, four cells recovered. Existing initialized-object
  execution and new tentative-object execution check the relocation
  and packed data access.
- Preserved BLT: accept leading octal zeros in AC spelling and legal
  PDP-6 equal-half ADD/SUB stack adjustment as well as ADJSP.
  Check ordered save/restore triples with the exact source/destination
  spans and frame sizes, and reject redundant individual AC saves.
  Two cells recovered. New execution fixture checks original bodies
  with independently observable callees and live caller arguments.

## Verification

- 392 guard assemblies byte-identical to v65w.
- 154 policy passes, 238 failures, exactly 14 previously failing
  identities recovered. No new failure identities.
- 54 relevant semantic executions pass, including original fixtures
  and two new registered companion fixtures.
- Eight actual assembly positives and 40 negative mutations pass.
  The initial epilogue mutation exposed a weak count of return paths
  in unoptimized code; the final check excludes the last computation
  and counts distinct preceding blocks.
- Declared-oracle audit: 465 directives, 29 additional assertions,
  runner mutation checks pass.

Manifest:
pdp10-testkit/manifests/PDP10-KCC-POLICY-IDENTITY-REPLAY-20261130-v65x.tsv.
Evidence: $HOME/tmp/kcc-policy-v65x.zyg7sucW/.

## Remaining work

| CPU | Optimized failures | Unoptimized failures |
| --- | ---: | ---: |
| PDP-6 | 16 | 68 |
| KA10 | 14 | 42 |
| KI10 | 13 | 38 |
| KS10 | 13 | 34 |
| Total | 56 | 182 |

238 policy failures across 72 source files; 132 other runtime failures.
Total 370 actionable historical failures. Compilation, link and timeout
cohorts remain cleared; unsupported 2008 entries unchanged.
No full matrix rerun. No blanket relaxation of unoptimized policies.
The next increment must investigate genuine optimization deficiencies
as well as obsolete instruction-form or scope assumptions. In particular
the indirect-call stack snapshot and wide arithmetic code costs remain
unresolved; correct execution alone does not establish optimal code.

No compiler source, native phase, or installed binary change. Compiler
image+BSS words remain 35315/62173/60641/29798. Size reduction remains
suspended until a clean correctness baseline.
