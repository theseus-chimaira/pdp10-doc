# PDP-6 GCC Phase G current context evidence, V510

The installed compiler remains V489, source commit
`5c706d2ccbffec9c92a7ae10364e445cc937263b`, cc1 SHA256
`85ca282cf72c0f0b3c4f6e7b41f220090bb3a046111a4216bcce172c0cf81dd5`.
No production code or installed tool was changed in this checkpoint.

## Current evidence

- V495: eight narrow/width profiles, 856 printer cases, 324 exact guest
  relinks from retained roots and 648 retained outcomes (104 expected
  negatives); 16 natural configurations, 32 fresh passing outcomes,
  identical objects. Historical roots were not reassembled here.
- V496/V497: six exact residual printer profiles; 50 regenerated,
  reassembled and relinked sources/images/maps; nine residual paths,
  100 retained outcomes, 5620 positive checks and 32 expected negatives.
- V498/V499: 82 exact historical static profiles, four expected retired
  DIV recognition failures; corrected integer profiles have 540 surviving
  cases and 24 retired-form rejections. All 450 static path dispositions
  remain accounted for (440 bounded, four retired guards, five source,
  one retired DIV).
- V500/V503: 48 dynamic profiles, 5104 accepted and 80 rejected cases;
  68 regenerated/reassembled/relinked guest cases, 136 retained outcomes.
- V501: exact compiler relink followed by final-boundary instrumentation;
  56 profiles, 119955 calls, no length mismatch.
- V502: current producer traces for the 16 changed packed profiles;
  76940 annotations, all 16 have derived/annotation/late deltas against
  historical traces, no split/scalar delta, exact emitted objects.
  The 908 unchanged-object intermediate producer traces remain historical.
- V506: fresh final annotations on all 924 profiles, 703420 annotations,
  182 code/alternative combinations, 16 changed profiles against V429;
  current lowering final annotations: 39761.

## Halfword execution and requests

V504 exposed duplicate local LBPL labels and a harness marker disagreement
(DATA+2 versus V468 DATA+16). V505 corrected these harness defects. Of its
180 groups, 132 passed including 24 negative groups, and 48 were refused
by the image-extent safety check. V507 split just those 48 groups into
96 smaller groups; all passed. Combined: 624 executable contexts, 10944
watched intervals, 62208 ordered requests, 21888 positive checks, 456
model outcomes including 48 expected negatives, 204 positive observer
runs. The watched domain is data and pointer core words, not stack,
instruction fetch, literal pool or physical timing. The 48 force-printed
stack cases containing unresolved <ap> still need actual final stack
witnesses; they are not excluded from the supported domain.

## Cost and acceptance status

V508 traced the 16 changed packed roots and merged the 908 exact old
rows. Current natural roots contain 802618 instruction instances and
1673 normalized forms. There are 68 unresolved exact words (158
occurrences): nine ADDM (272), 59 HLLM (502), indexed effective-unknown.
Twelve changed profiles require cost review; four have no such gaps.
Corpus resident-word sum 3447145 -> 3446021 (-1124); AAP step sum
193113713 -> 193085149 (-28564). These are aggregate corpus metrics,
not single-application peak RAM or physical elapsed time.

V509 binds exact current printer profiles to retained evidence with
unchanged tool/model identities. All 508 obligations remain explicit.
Of 4432 dynamic printer contexts, 1468 have bounded positive guest
membership, 1320 have concrete ordered-request evidence; 672 elisions
and 80 rejects are accounted for separately. No acceptance flag is
promoted. Current generator reach and unchanged-object intermediate
producer evidence remain open; historical V429 reach is not a current
observer result. Remaining operand/EA/cost joins, the 48 stack witnesses,
68 exact timing-word gaps, G6 and G7 remain open. No KA10 transition.

Evidence manifest: `PDP6-GCC-PHASE-G-CURRENT-CONTEXT-20261209-V510.json`
(SHA256 `b143c075c1b94ff254ac1d1b9aedd95b5d5cf40372abd2d72920662108e6343d`).
Testkit ownership check: 1512 scripts, zero issues.
