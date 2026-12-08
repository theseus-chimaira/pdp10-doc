# PDP-6 GCC Boolean register/immediate and SI halfword semantics v257

## New word proofs

Private compiler v252, retained V8 DAS, v256 semantic ledger.
Thirty current alternatives: codes 262/2, 262/3, 267/3, 268, 269,
270, 288/0, 296/0, 296/1, 296/2, 296/3, 303/0 (12 Boolean);
31, 33-40, 55/0, 55/1, 58/0, 62/0, 62/1, 63/1, 64/1, 65/1
(17 halfword); 429 (TSC, swapped-half XOR). Unqualified
alternative numbers are alt0. Exact source-tree evaluator reduces
each destination bit to its input-bit dependencies, then exhausts
all combinations of at most two old input bits. Independent opcode
model selects source and destination halves, preserved/zero/one/
sign fill, and destination class. Three indexed XOR masks reuse
the exact modulo-address reduction. 2814 algebraic bit checks.
No claim of all HI/ QI subregister/layout semantics, address UNSPEC
semantics, CPU flags, traps, timing or general producer lowering.

1096 actual strict recognizer/constraint/printer cases across base
and PDP6, native71 and raw72. Ordinary/volatile MEM, direct/indexed,
including AC-index overlap, identical register operands where the
specified alternative wins, signed 18-bit displacement, and legal
I/P constants. Independently compare every assembled 36-bit word.
13536 positive fixture cases on each of AAP and SIMH, 27072 model
result checks; 448 model runs including 120 deliberate wrong-result
controls. Check all ACs, SP, target and adjacent memory. Ordinary
core memory, not AC-address aliases, I/O or indirect chains. The
halfword S form with AC0 suppresses the extra AC destination.

## Physical core requests

172 marked memory witnesses per profile, 688 total, include all
tested direct/indexed ordinary/volatile printer placements at one
selected nontrivial word pair each. AAP read-only request observer
matches v202a source and model identity; fresh binary hash bound.
320 read-only requests, 368 combined read/write requests. 16
additional model runs / 1376 positive model-result checks, eight
observer runs and eight extra-read negative traces. These do not
establish permission to merge independent volatile C accesses.

## Retained raw72 XOR repair

Close one additional obligation, code274, by revalidating the
exact v252 RTL, constraints, guard and two-word output. The mask
2^36*m+m for a zero-extended 36-bit m occupies two disjoint word
fields; both XORs use the original mask because earlyclobber
forbids overlap. Eight bit cases (two halves, four Boolean input
combinations). Recheck all 48 prior strict cases including 24
current cases (four accepts, eight overlap rejects, 12 native71
exclusions), all 24 prior guest outcomes, and six natural C cells
with 12 disjoint emitted XOR pairs. No new runs counted for
this retained evidence. No repair or code-size change in v257.

## Consolidation and test development

Initial strict probe selected L instead of P for the XOR constant
with all low 18 bits set in its complemented encoding; the final
EQVI cases choose a constant not satisfying the earlier L class.
ORCA takes precedence over ORCM when the two tied register
placements coincide; exclude this placement only from ORCM's
strict printer cases. Both algebraic proofs include the equal
operand cases. Independent TSC opcode transcription 650 corrected
to 651 after the assembler comparison. No compiler defect inferred
from these test errors, and no failed tests counted as passes.

Three final audits: all test, source-bound proof and ledger results
identical. The first-to-second report delta is exclusively the live
DSH Makefile observation (679d070f... -> fc28d950...); retained
source identity unchanged. Second and third reports byte-identical.
Concurrent DAIMOS work preserved. Five new ledger/proof negatives
(omitted/duplicate group, false closure, incorrect sign fill and
incorrect destination half) reject.

76/283 original semantic groups / 76/285 current paths reviewed.
207 original groups / 209 current paths open. All obligations
in code range 254-307 reviewed at the bounded word/sequence level;
not general Boolean lowering, timing or exhaustive operand domain
qualification. All 379 static candidate witnesses remain current.
121 dynamic and 104 lowering roots, timing, live DAS/KCC
reconciliation and G6/G7 remain. Next: HI/QI memory layout and
subreg semantics, address UNSPEC and narrow extension contracts.

Work: /home/theseus/tmp/gcc-boolean-v257.XQo66WTi.
Manifest: PDP6-GCC-SEMANTIC-LEDGER-FINAL-20261207-V257.json.
SHA256: 7b695f7565d6d486e603319a66c9665fed79d5609190dff9d90d834d91910e41.
Three tools registered; three reports published.
source_complete=false, deployment_ready=false.
No installation or commit.
