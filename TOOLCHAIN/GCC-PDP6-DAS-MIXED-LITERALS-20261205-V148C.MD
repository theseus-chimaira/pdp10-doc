# GCC PDP-6 G3b2c2: mixed literal fields and macro boundaries (v148c)

## Implementation

Use the existing top-level comma scanner for raw two-word literal
layout and emission, rather than counting raw commas. A leading
instruction or data operator still denotes one word; adjacent
commas still denote a halfword expression. No general multiword
literal grammar is added. A small position bitmap marks actual pair
separators during mutable-symbol canonicalization, including nested
literals, so operator and quoted text spellings are preserved.
The former full-line temporary in literal_image_words is eliminated.

Macro arguments use the existing lexical-span scanner. Macro and
iterator substitutions share the semicolon boundary recognition
with normal line parsing; substitution remains active inside text.
This corrects a further reproduced defect where a semicolon in
SIXBIT data prevented substitution later in a template.

The reader accepts the existing literal operator classifier as an
explicit callback. At a LONG or raw literal field head it preserves
slash-delimited SIXBIT data before C-comment removal. It does not
give this precedence to ordinary instruction operand commas.
The isolated native input tests explicitly pass a null classifier;
the full assembly tests exercise the actual shared classifier.

## Qualification

The first v148 candidate fixed the three pending failures but
incorrectly rejected a symbol named SIXBIT followed by a C comment
in an ordinary instruction operand. v148a restores that distinction
using actual field context, and v148b also repairs macro template
comment boundaries. v148c retains the smaller pointer-based token
scanner from v148a: the alternative indexed scanner grew both
native phases by 80 words.

- 135 valid and 45 invalid source/mode controls pass. In v147e,
  84 valid controls were rejected and 11 produced incorrect words.
  The invalid controls remain rejected.
- 15 independently checked matrix images, 2520 initialized words,
  630 explicit literal relocations. All 63 printable SIXBIT codes
  except the slash delimiter are exercised in raw two-word literals,
  LONG fields and macro-expanded pairs in five output modes.
- 90 actual result comparisons on AAP and SIMH pass. Direct V1
  relocation replay agrees with DXRCONVERT. The initial guest
  fixture used decimal 9 in the octal BLOCK operand; corrected
  to octal 011 without changing the assembler.
- Prior quote, mnemonic, operand and optimizer suites replayed:
  170 quote controls, 1415 words, 315 relocations, 90 comparisons;
  457 mnemonic spellings, 8226 unrestricted comparisons,
  2742 strict checks per version, 457 collision controls, 240
  malformed controls, 45 extra controls and 90 comparisons;
  4495 operand words per version, 145 invalid mode controls,
  six positive controls, 30 guest runs; 230 G3a comparisons.
- Existing DAS fast/full, optimizer, DOBJ/DARC/DLINK integration,
  layout and phase transport suites pass. All 72 GCC -c objects
  and all 20 archives are unchanged. The 47 optimizer functions
  and bounded operand scanner are unchanged. Two source-bound
  rebase/object replays are byte-identical.
- Inventory and ownership audits pass: 817 scripts, 671 suites.

## Native resident storage

All three final native images validate. Sizes in 36-bit words.

| Image | v147e | v148 | v148a | v148b | v148c |
| --- | ---: | ---: | ---: | ---: | ---: |
| DAS | 378 | 378 | 378 | 378 | 378 |
| DAS1 | 15437 | 15649 | 15743 | 15860 | 15780 |
| DAS2 | 13653 | 13834 | 13826 | 13944 | 13864 |

v148c saves 160 image words versus v148b. Relative to v147e the
phase images grow 343 and 211 words. BSS remains 835/637 words.
Process totals including the 1024-word stack are 17639 and 15525.
The DAS1 16K gate is exceeded by 1255 words; strict phase image
ceilings also remain unmet. No native guest execution, stack high
water, or cycle qualification. No memory gate is relaxed.

## Scope closure and next task

G3b2c2 closes the three pending mixed-field defects and the
associated reproduced macro template substitution defect. G3b2
is closed for the bounded compiler-facing encoding audit, not a
proof of every possible DAS macro, iterator or expression grammar.
No general-purpose extension or comprehensive unrelated macro/IRP
audit is implied. Move on to G3c relocation and linker review.
The native memory-budget blocker must be addressed before native
deployment; it does not invalidate the host GCC object replay.

Evidence: HOME/tmp/gcc-task-g3-fields-v148.KlHlcCT7.
Manifests: PDP6-GCC-DAS-{MIXED-REPLAY,MIXED-REBASE,QUOTED-REPLAY,
MNEMONIC-REPLAY,OPERAND-REPLAY,OPTIMIZER-REPLAY}-20261205-V148C.json
in pdp10-testkit/manifests.

DAS source SHA256:
73742f667d220f40da836b9d06e5be993c372828ec5dfd20874e63e0a6677ff2
DAS SHA256:
9ffed89670dc32a22eb8d39080a8c2a5f9b92c49d3b201708f2b55e8e34e01c3
DAS2 SHA256:
a6974489dcf355b5a492c860437441682b633d2d2b53dc3f0b0df64133dd6c6a
Rebase SHA256:
29d06cf0670eaf39fb2cbdccbeaf15dfea5834f6fb9898f0ee617040a23351a9

No production installation, commit, DAIMOS implementation change
or physical hardware qualification.
source_complete=false, deployment_ready=false.
