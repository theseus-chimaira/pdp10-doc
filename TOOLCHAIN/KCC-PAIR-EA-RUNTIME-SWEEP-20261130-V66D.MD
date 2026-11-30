# KCC v66d: native double-transfer effective addresses

KCC f470d41; PDP10-testkit 0fadb0fe; DAIMOS-testkit c0cc002;
parent 70bd446. Branch kcc-repair-20261130-v65s.

## Correctness

The finalized pair matcher combined adjacent indexed MOVE/MOVEM
instructions into native DMOVE/DMOVEM. With an arbitrary index
the effective address can be in accumulator memory. A forward
scalar load can overwrite the second source; a reversed pair
can overwrite the first source; a scalar store can change a later
source or index. Native double transfers do not preserve those
scalar read/write dependencies.

Actual KOPT streams and simulator executions reproduce all three
wrong-result forms on KI10 and KS10, six optimized executions.
Unoptimized output is correct. The repair retains native pair
fusion for direct object symbols and valid SP-relative slots
(the producer's ordinary storage and stack ABI contract) and
absolute pairs entirely within ordinary local memory, excluding
address wrap. Arbitrary indexed pairs remain scalar on native
double-transfer targets. Existing register-copy overlap checks
and PDP-6/KA10 ordered scalar expansion remain unchanged.
No record layout or storage allocation change. This is a local
address proof, not a proof of arbitrary symbolic assembly equates
or invalid stack pointers. More advanced index provenance can
recover safe arbitrary-index fusions later, if warranted.

## Verification

- 64 actual KOPT/simulator execution cells on v66d, eight cases,
  two optimization modes and four CPUs, all pass.
- Same 64 cells on archived v66c source; six expected optimized
  wrong-result controls reproduced; remaining cases pass.
- Three historical direct matcher fixtures pass on each revision,
  with version-specific expected native address behavior.
- 402 affected native KI10/KS10 optimized semantic cells:
  395 pass, six compile-only, one preexisting runtime failure.
  All statuses identical to baseline. 396 assemblies identical;
  six changed passing assemblies in three runtime sources.
  Each changed assembly replaces a native double store with two
  scalar stores. No target execution cycle measurements.
- 392 historical policy guard assemblies identical (244 pass,
  148 fail). 82 standard integrated/split identities pass.
- All five native DXRs link and validate.

## Broader runtime audit

Fresh v66c baseline on 484 selected source paths in semantic
regression/base/runtime: 7842 cells, 6767 successful executions,
1056 compile_only, 19 run_fail; no compilation, link, timeout
or other failure statuses. The full semantic matrix contains
22068 cells; it was not run in full. Candidate replay covers
the 402 affected native optimized cells and both failing sources
(40 cells, 21 pass/19 fail, exact same failure identities).

| Source | Failures | Isolated optimization stage |
| --- | ---: | --- |
| byteptr_struct_ptr_member_more.c | 9 | object |
| kcc-gnu-align-void-pointer-v35e.c | 10 | gen |

The former fails at fail_id=1 on PDP-6 (got octal 022, expected
decimal 141). The latter exits 4 on PDP-6, in the pointer subtraction
or cast comparison. Seven combinations of parse/gen/object flags
per source establish the independent responsible stages:
the struct-member source fails if object enabled, the void-pointer
source fails if gen enabled. No specific root-cause repair yet.
Next prioritize these two runtime defects before policy work.

Historical raw ledger 280 unchanged (132 runtime/148 policy);
19 additional runtime failure identities are tracked separately.
299 distinct raw failures across the audited subsets, not a full
current matrix count. 110 historical runtime target obligations
verified by prior ports; 22 profiling cells feature-dependent.
The newly discovered six pair-transfer wrong-result executions
are repaired, not deducted from the frozen historical ledger.
Unsupported 2008 unchanged.

## Native footprint and installation

| Phase | Image | BSS | Total | Delta v66c |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31843 | 3464 | 35307 | 0 |
| KPARSE | 59556 | 3301 | 62857 | 0 |
| KGEN | 59306 | 1400 | 60706 | 0 |
| KOPT | 26096 | 3785 | 29881 | +32 |

Correctness takes priority over size. Native guest self-host
execution, peak dynamic RAM and target timing remain unverified.

Evidence: $HOME/tmp/kcc-runtime-sweep-v66d.WpYUAr92/.
Exact manifests in pdp10-testkit/manifests:
PDP10-KCC-RUNTIME-SWEEP-20261130-v66d.tsv and
PDP10-KCC-PAIR-EA-DIFF-20261130-v66d.tsv.
Compiler-only archive install-v66d/local.tar.gz SHA256:
85e85d5e87f8390d2040ee6b9e715c0ef88664f7b6dfce9dd7daabb2781af1e6.
Compiler SHA256:
65017c4066a7b0aa275c837f09f2d7e5957b94bcaa9435a12c9119e9488109d3.
Isolated prefix-v66d only; shared v65q untouched.
