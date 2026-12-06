# GCC PDP-6 G3b2b: DAS mnemonic and literal symbol resolution (v146b)

## Implementation

The previous mnemonic keys discarded nonletters and truncated long
names, accepting misspellings such as MOV1E, MOVEI1, CONO0 and JRSTF0.
The new common key scanner preserves exact case-insensitive spelling,
with distinct digit codes for the JCRY0/JCRY1 aliases. No ordinary
instruction encoding changes. Directive keys reject arbitrary suffixes;
the existing SECTION/WARNING names and historical six-letter
abbreviations remain accepted.

Fixed-AC alias membership was absent from literal classification and
native phase 1. This could substitute a mutable symbol for a named
instruction, for example .set JEN,3 followed by MOVE 1,[JEN 0123].
Both phases now use one compact alias table. Each of its 35 entries
contains a five-bit-letter key, a two-bit opcode group (254, 255,
701 or 702 octal), and a four-bit AC in one 36-bit word. The table
also covers JCRY, JCRY0 and JCRY1. Macro names cannot shadow any
recognized ordinary opcode, I/O mnemonic or fixed-AC alias.

Literal canonicalization distinguishes operator positions from data
symbols, including nested instruction literals and word wrappers.
A bare mutable symbol named MOVE is snapshotted at its source
position, not mistaken for an instruction. Exact data operator
boundaries keep symbols such as POINTVALUE from being parsed as
POINT directives.

Slash-quoted single-word SIXBIT literal text is not subject to
mutable symbol substitution. The encoder now pads short strings
without reading beyond the terminator, requires both slash
delimiters, rejects trailing text and rejects more than six
characters in a single-word literal. The standalone multiword
SIXBIT directive remains unchanged.

## Qualification

The frozen v145b spelling inventory and independent compact alias
decoding establish the same 457 named encodings. Tests check actual
DOBJ words and relocations, not just successful assembly.

- 8226 unrestricted comparisons across direct, indexed and indirect
  EAs, standalone/WORD/literal contexts and old/new assemblers.
  Candidate spellings are lower case.
- 2742 strict-profile checks per assembler version. No change in
  accepted strict-mode instruction domain.
- 457 mutable-symbol/instruction collision checks. The old assembler
  fails all 35 fixed-AC alias cases; all candidate cases pass.
- 240 malformed mnemonic mode checks reject. The old assembler
  accepted 180 of those cases.
- 45 additional directive, SIXBIT and macro mode controls pass.
- A separate old bare-opcode-symbol control demonstrates the
  source-order snapshot defect and its corrected object words.
- Nine results in each of five direct/pipe/object modes, executed
  on both AAP and SIMH: 90 correct candidate comparisons. The
  old assembler rejects the fixture in all five modes. Aliases
  are read as data; no privileged instruction is executed.
- G3b2a operand replay and G3a optimizer replay pass again.
  Existing fast/full DAS, optimizer, DOBJ/DARC/DLINK integration,
  layout and phase transport suites pass.
- 72 actual GCC -c objects retain the v145b hashes. All 20 runtime
  archives retain v142d hashes. The 47 opt_* decision bodies and
  shared bounded octal operand scanner are unchanged. Exact source
  intervals are reconciled; two final rebase/object replays match
  byte-for-byte. Inventory and ownership audits pass (813 scripts,
  667 special suites).

## Native resident storage

All native images build with the same KCC and linker and validate
as DXR. Decimal image sizes in 36-bit words:

| Image | v145b | v146 | v146a | v146b |
| --- | ---: | ---: | ---: | ---: |
| DAS | 378 | 378 | 378 | 378 |
| DAS1 | 14893 | 15145 | 15053 | 14998 |
| DAS2 | 13346 | 13524 | 13434 | 13388 |

The final implementation shares the key scanner and directive
classifier and avoids a duplicate literal token buffer. It saves
283 image words versus the first v146 candidate, while adding
105 DAS1 words and 42 DAS2 words versus v145b. These are separate
phase images, not simultaneous resident storage.

With BSS (835 and 637 words) and the existing 1024-word stack,
DAS1 and DAS2 process sizes are 16857 and 15049 words. The existing
DAS1 16384-word gate is exceeded by 473 words. The strict phase
image ceilings remain unmet. No size gate is relaxed. Native guest
execution, physical hardware and cycle counts are not qualified.

## Remaining G3b2 work

G3b2b closes the bounded mnemonic and symbol resolution obligation.
G3b2c is necessary before claiming complete literal encoding review:
the bracket scanner is not quote-aware. Confirmed .ascii /[123]/
emits an unwanted extra literal word (octal 123), and a bracket
inside a single-word SIXBIT string can cause assembly failure.
The WORD-wrapped SIXBIT data form also fails. Review actual
documented literal grammar and shared phase scanning, including
quoted delimiters and multiword literal boundaries. Avoid changing
unrelated syntax or weakening layout protection. G3c relocation
and linker review, G4-G7 remain open.

Evidence: HOME/tmp/gcc-task-g3-mnemonic-v146.ctgBrzkt.
Manifests in pdp10-testkit/manifests:
PDP6-GCC-DAS-MNEMONIC-REPLAY-20261205-V146B.json
PDP6-GCC-DAS-MNEMONIC-REBASE-20261205-V146B.json
PDP6-GCC-DAS-OPERAND-REPLAY-20261205-V146B.json
PDP6-GCC-DAS-OPTIMIZER-REPLAY-20261205-V146B.json

DAS source SHA256:
5b0c2756e06ca09099292fec328187218e5e5e237be00b6484171e868dc464a6
DAS SHA256:
0908f7fd75bc922adcf7f8b3d5ee471d68031ff3ca9c305b6e5c42115d15a93f
DAS2 SHA256:
782f8a84a9c5b1dbd793e7cfcd2bea71119b03903b422f47769bf156d022505b
Rebase SHA256:
932e36a4d9126239faef752cdb14b0fb282087a36e9e1342cee30deb7eb7709a

No production installation, commit, DAIMOS implementation change
or physical hardware qualification.
source_complete=false, deployment_ready=false.
