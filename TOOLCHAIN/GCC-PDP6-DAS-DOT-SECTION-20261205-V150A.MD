# GCC PDP-6 G3c2a: DAS dot section identity (v150a)

The location counter is now associated with the actual current
section before evaluating expressions. This includes pass 1 and
pass 2 statements, conditional/repeat expressions, zero-width
assignments at section ends and TEXT literal-pool emission.

The former deferred dot section marker allowed relocation emission
to infer the target section from the displaced value. This is
incorrect when independently linked section bases change. The
relocation algebra now compares the explicit original identities.
The obsolete deferred-marker handling in ADDR30 and WORD36 is
removed. The existing flattened assignment fallback is not yet
fully repaired.

The expanded test also exposed an independent defect: raw data
words beginning with a dot lost that character before expression
evaluation. LONG and literal-pool expressions such as .-4 or .1
were therefore interpreted as absolute constants. v150a keeps
the original expression pointer separate from the operator parser.
The existing bare-dot full-word restriction is not extended.

The v149 multi-object reproduction now emits DATA with addend -1
and links to 01003 instead of 01000.

## Qualification

- 242 plain/folded object cases and 246 relocation records.
  186 old failures: 26 valid-input rejections, 160 incorrect
  objects. Tests include TEXT/DATA displacement, instruction and
  POINT operands, LH/RH fields, LONG, SET/EQU across TEXT/DATA/BSS,
  literal and nested literal references, conditionals, repetitions
  and numeric local labels.
- 1186 independently reconstructed linked images at bases 020
  and 01000, both object orders, plus eligible base-zero cases.
  Six cross-section cancellation controls rejected.
- Fifteen unaffected direct V1 mode controls byte-identical.
- Five output modes on AAP and SIMH, six result words each:
  60 candidate comparisons pass, 42 old result mismatches.
  Direct DXR replay agrees with DXRCONVERT.
- Prior G3a/G3b replays and existing fast/full, optimizer, link,
  phase, layout, DOBJ1 and DOBJ3 suites pass.
- All 201 v149 link fixture objects and 72 actual GCC -c objects
  byte-identical. All 20 runtime archives unchanged.
- Complete reviewed source delta reconciled. All 47 optimizer
  functions and the bounded operand scanner unchanged. Two
  source-bound rebase/object replays identical.
- Inventory and ownership audits pass: 821 scripts, 675 entries.

## Native resident storage

All three final native images validate. Sizes in 36-bit words.

| Image | v148c/v149 | v150 | v150a |
| --- | ---: | ---: | ---: |
| DAS | 378 | 378 | 378 |
| DAS1 | 15780 | 15735 | 15735 |
| DAS2 | 13864 | 13793 | 13799 |

The explicit expression section costs one BSS word per phase;
BSS is now 836/638. With the assumed 1024-word stack, process
sizes are 17595 and 15461, saving 44 and 64 words respectively
versus v148c. The raw expression-prefix repair adds six DAS2
image words relative to v150. DAS1 remains 1211 words over
the 16384-word gate. No gate relaxation or native guest execution.

## Remaining G3c2 work

G3c2a closes the bounded dot identity/prefix defect.
G3c2b addend representability remains open. Actual v150a probes:

- MOVE 1,start+01000000 and POINT 9,start+01000000,35
  serialize an RH18 addend of zero. Explicit RH halfword
  expressions also lose the higher bits.
- MOVE 1,start-0400001 and .word start-0400001,,0123
  serialize positive 0377777 instead of diagnosing the
  unrepresentable signed addend. Do not confuse these with
  intentional packed left-half metadata in a full data word.
- .equ X,external+1 followed by .word X emits LOCAL_RH18
  TEXT+1, losing external symbol identity. DAS_SEC_REL fallback
  must not be used to guess an object's relocation base.
  Review assignment metadata and phase replay separately.

Remaining G3c relocation/link transformations and G4-G7 open.
No production installation, commit, physical hardware qualification
or DAIMOS implementation change this step.

Evidence: HOME/tmp/gcc-task-g3-dot-v150.y0LcNrwW.
Manifests: PDP6-GCC-DAS-{DOT-REPLAY,DOT-REBASE,MIXED-REPLAY,
QUOTED-REPLAY,MNEMONIC-REPLAY,OPERAND-REPLAY,OPTIMIZER-REPLAY}
-20261205-V150A.json in pdp10-testkit/manifests.

DAS source SHA256:
f47f2db255c63550889d03c6de42ffd2e9c64d4e08c36207d273d5be07cfbdde
DAS SHA256:
85d1ff60ef7841d1c07d4f38c1977d87e17a9378dd3fda94a5771a2767e87cd8
DAS2 SHA256:
ff81fd995d9f2e43d86458f01fd92136a8a032fa5d02a40102a22664115013db
Rebase SHA256:
cd748e4944e87fbf6a98b9416e52bfb39aa588fcef06f1fff333897f4cd9714c
source_complete=false, deployment_ready=false.
