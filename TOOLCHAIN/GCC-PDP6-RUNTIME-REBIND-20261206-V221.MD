# PDP-6 GCC runtime and current host DAS rebind (G5, v221)

## Runtime and G3

Unchanged v220b compiler. Two private V4 DAS/phase2 builds are
byte-identical. Rebuild all 20 archives using the original retained
recipes, generated-header and dependency identities. All 220 libgcc
member objects and four archives match exactly; the 16 optional
archives also match exactly (263 total member instances). Six
compiler generated tables and 72 actual G3 driver objects match v205a.
No changed G3 object requires guest execution. All four architecture/
ABI driver selections select the intended private tools and archive.
The V4 fast suite passes 16/16, including phase transport.

## Host provenance and image replay

During the first host audit, concurrent native DAS changes moved the
inherited stdin/stdout closes before acquiring the overlay descriptor.
The strict source check rejected the first run. Compare complete host
and phase2 preprocessed units from exact old/new source snapshots;
both identical. Rebuild both binaries from the new snapshot and match
both prior independent host builds exactly. This establishes host-only
neutrality; no new native acceptance is inferred. V4 scratch path
selection itself is a host-visible change already covered by the new
host build and existing fast suite. No host bypass of changed sources.

Reassemble all 263 runtime objects and compare exact v165 traces;
201 G3 fixture objects match. Reassemble and trace 669 distinct
natural assembly/object pairs (including startup). Independently
resolve and replay all 924 images/maps; the second audit binds each
to the exact selected archive members, image, map and both guest
result logs, using v220b artifacts for the 80 changed cells. Retain
156 F77 historical guest results and 96 v220b F115 results; reassemble
426 roots, independently replay 126 images/maps, both backends match.
Recompile 14 eligible v116 hook objects; same assembly/object/trace
as v219. Do not treat KA10-only hooks as PDP-6 code. Prior 16 natural
trace/384 synthetic hook outcomes unchanged. No new guest runs in v221.

## Current emitted-form inventory

| Classification | Forms |
| --- | ---: |
| Exact prior v217 normalized shape with bounded policy | 2141 |
| Pending v219 shape | 100 |
| New shape | 12 |
| Total | 2253 |

2247 linked/runtime forms plus six additional unlinked hook forms.
Eight former v217 shapes are absent; three of the v219 pending shapes
are absent; twelve shapes are new. Twenty floating and 92 other forms
still require exact price/policy joins. Do not count static linked
instances as executions or equate matching shapes with arbitrary
context timing. The 2141 retained entries preserve existing evidence,
selectors and policy, not new hardware or general-path qualification.
Two independent final join reports are byte-identical.

## Remaining work

Rebind 24 synthetic injection cases, current producer and transaction
observer provenance (especially changed packed transfers). Complete
112 pending shape joins and source-emittable/policy reconciliation.
Review residual code-size regressions; G2/G5, G6/G7 remain open.
Private prefix only; no production installation. Native DAS separate.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-runtime-v221.7VFGSCf8; private prefix prefix-v221.
Use das-v221, das-repeat-v221 and das-v221a exact source snapshots.
Frame evidence: HOME/tmp/gcc-frame-v220.5RpypukQ. Origin build:
HOME/tmp/gcc-task-pointer-wrap-v142d.cFmaKNjs/build-v142d/gcc.
Candidate build: frame-work/build-v220b/gcc. Run the three registered
manual scripts in order: recheck-gcc-pdp6-runtime-v221.py, audit-gcc-pdp6-host-rebind-v221.py, audit-gcc-pdp6-form-rebind-v221.py.
Runtime report runtime-v221.json, host report host-v221.json (host work
host-r2-v221), forms report forms-v221.json. The compressed host
manifest retains the exact uncompressed hash. Final manifest:
PDP6-GCC-RUNTIME-REBIND-FINAL-20261206-V221.json.
SHA256: 12354b44f05eb2544970f2e45576d3e5edfbd36d0e983f6b1ef36b317eb1ea5a.

## Static test ownership follow-up (v221a)

Pre-commit audits found 50 unregistered scripts and 12 unowned test
translation units from earlier G5 work. Register 44 actual manual
entrypoints, assign six GDB/generator helpers to their real callers,
and assign 12 companion sources to the original registered suites.
No test execution or source-bound compiler change. Both static audits
pass: 1003 scripts, zero ownership issues; 2706 matrix sources, 851
unique special entries, 101 companions, zero inventory errors.
Preserve the v221 original registry hash and record the new registry
and ownership hashes in PDP6-GCC-TEST-OWNERSHIP-20261206-V221A.json.
A source checkpoint is not a production release; parallel native DAS
and unrelated DAIMOS application work are excluded.
