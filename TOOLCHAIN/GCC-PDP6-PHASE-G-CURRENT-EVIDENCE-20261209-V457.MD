# PDP-6 GCC Phase G current bounded evidence, V457

System compiler remains installed v429, source commit
f268c7a277750d5d088bd3b58afc1484a530913b, cc1 SHA256
a29a058cd279d1f4922ec9b9fb6bfb11fcd248238c0552dcaebc0ed65bf6656f.
All 48 installed deployment files and GCC replay tools match V444.
The independently updated KCC executable is excluded from this
GCC-only rebind; no current KCC qualification is implied.

## Completed evidence

- V448: 924 natural producer profiles, 704380 annotations, 182 final
  code/alternative pairs, 13628 derived, 1404 scalar and 297704 late
  observations. 23 source sites mapped. After code 187 alternative
  renumbering and generated-label normalization, all observed
  annotation, derived, scalar, split and late contexts match.
- V455: 56 final printer profiles, 119955 boundaries, 170 pairs,
  zero length under/overestimates. Exact unmodified compiler relink
  before private instrumentation; enabled/disabled objects match.
  35 independently captured GDB boundary files match exactly.
  The known VLA stack repair explains the one historical object change.
- V450: all 924 natural root objects, independently reconstructed
  linked images and maps identical to the selected qualified results.
  Retain 1848 model outcomes. Aggregate resident words 3447145,
  versus 3466813 historical; AAP steps 193113713 versus 194506488.
  Deltas -19668 words, -1392775 steps. These are corpus sums, not
  peak process RAM or physical elapsed-time measurements.
- V452: 96 current packed/SC images, 1536 marked intervals and 4464
  ordered requests. All independently predicted request sequences
  match; 192 extra/missing-request negative controls rejected.
- V453/V454: 803698 natural-root instruction instances in 1673
  normalized forms. Initially 12 exact words (60 occurrences in
  28 cells) lacked bounded price joins. All now joined: 9 indexed
  MOVEI words and 3 HRLI words, 1161 isolated timing samples and
  identical repeats, 2322 positive guest checks, 32 model outcomes
  including expected negatives, five negative controls. The scan
  concerns natural roots, not all selected archive instructions.
- V456: preserve all 508 original obligations and 450 historical
  static paths (449 current, one retired). Exact current source,
  object, image, report and artifact identities checked. Current
  final annotation/length observations by obligation: dynamic
  49/50 (43 both), semantic 2/10 (1 both). Lowering generators
  are not final printers; their 104 reached roots (103 PDP-6)
  retain separate evidence. Static paths: 95 annotation, 82 length.
  Cell-level co-occurrence with cost/request evidence is not an
  exact instruction-level join.

## Qualification boundary

No new compiler defect, source change or installation in this
checkpoint. Early producer mapping attempts V445-V447 rejected
renumbered generated labels before replay; V448 normalizes labels
and retains source identity. V451 incorrectly parsed fixed-parameter
case names; V452 corrected the harness. V449 GDB replay was stopped
after 34 completed profiles and a 35th boundary file, superseded
by V455. V456 consolidation corrected optional scalar deltas and
distinguished implicit alternatives from the retired DIV path.

All acceptance flags remain open: remaining individual operand,
effective-address, alias, result-preservation, producer, request
and timing/context joins require explicit evidence or justified
supported-domain exclusion. This is not G5 closure, G6 acceptance
or G7 release. No new full PDP-6 sweep; no KA10 work yet.

Manifest: pdp10-testkit/manifests/PDP6-GCC-PHASE-G-CURRENT-EVIDENCE-20261209-V457.json
SHA256 65f46933251d3bd965f43c499a1117f846dc8793d7d4033dffd4fd8b524571ce.
Evidence in HOME/tmp/gcc-phase-g-coeff-v429.qjdCU8Vz.
