# PDP-6 GCC: DAS ENCODING

Historical host assembler/linker research and qualification from 2026-12-05 to 2026-12-06. Original measurements, source identities and qualification scope are preserved. These are historical reports, not a current DAS or DLINK contract. See GCC-CLEANUP.MD, the current DAS documentation and later compiler qualification for subsequent changes.

<a id="base-encoding"></a>

## GCC PDP-6 G3b1: DAS base-profile encoding (v144)

### Scope and implementation

The historical DAS strict DAIMOS integer profile (-B/-K) is not an
exact Type 166 ISA description. It intentionally excludes floating
point, even instructions implemented by the 166; it admits the KA10
JFFO spelling. GCC's architecture selection remains separate.

The v143 encoder checked strictness only for standalone ordinary
mnemonics. Fixed-AC aliases bypassed the check, as did instructions
in word expressions and literals. ADJSP and ADJBP also lacked the
nonbase table bit. The v144 repair centralizes the check in
parse_instruction_word, eliminates redundant lookup in pass2_stmt,
and corrects the two table flags.

AAP apr.c and SIMH kx10_cpu.c establish early JRST control-bit
semantics. The early AC field is a bit mask; the later extended
subfunction names do not describe the same operations. Preserve
explicit JRST with any four-bit AC mask, JRSTF/JEN and JFCL aliases.
Reject PORTAL, extended JRST and later paging aliases in strict
mode. Require canonical zero-AC IBP and XCT: later machines give
nonzero fields different semantics. These are strict-profile policy
restrictions, not claims that early hardware traps on those fields.
ADJSP and ADJBP named instructions are outside the base profile.
-K admits standard I/O mnemonics; -B does not. Named instruction
expressions obey the same checks as standalone mnemonics. Raw
numeric data words are intentionally not interpreted as instructions.

No change to the unrestricted opcode values or the 48 G3a
optimizer helper bodies. GCC v142d and its 20 archives are unchanged.

### Qualification

The original v143 encoding tables provide the frozen encoding
oracle, not an independent hardware legality proof. Actual old/new
DOBJ words are checked for direct, indexed, and indexed-indirect
operands, in standalone, WORD and literal contexts.

- 457 spellings: 390 main-table, 24 additional, 35 fixed-AC aliases,
  eight standard I/O mnemonics.
- 8,226 unrestricted word comparisons, all pass.
- 2,742 strict -B/-K checks per assembler version. 520 previous
  acceptances rejected by v144; no old rejection becomes acceptance.
- 342 focused old/new mode controls (DOBJ, direct file and pipe,
  optimized); 27 candidate rejections for ADJBP 0, noncanonical
  IBP and XCT. All 16 explicit JRST masks remain accepted.
- Four raw numeric word controls remain byte-exact.
- G3a replay: all 230 candidate comparisons pass on AAP and SIMH.
- 72 actual GCC -c objects retain the v143 hashes. All 20 runtime
  archives retain v142d hashes.
- Fast/full DAS, optimizer, DOBJ/DARC/DLINK integration, seven
  relative-layout and six phase-name/transport checks pass.
- Two independent source-bound rebase/object replays are identical.
  Ownership and inventory audits pass (809 scripts, 663 suites).

Two initial harness attempts used an incorrect object dictionary
key and then an incorrect assumption about the relocatable literal
placeholder. The accepted test checks the zero Y placeholder and
the explicit local RH18 addend separately.

### Native resident storage

Both native source snapshots build with the same KCC and linker.
All six DXR images pass format validation. Counts are decimal
36-bit words, with process totals including 1024 stack words.

| Image | v143 image | v144 image | BSS | v144 process |
| --- | ---: | ---: | ---: | ---: |
| DAS | 378 | 378 | 0 | 1402 |
| DAS1 | 14856 | 14856 | 835 | 16715 |
| DAS2 | 13386 | 13383 | 637 | 15044 |

DAS2 saves three resident image words. Existing strict image
ceilings (14336/12800 words) remain unmet, and DAS1 still exceeds
the 16384-word process gate by 331 words. No gate was relaxed.
No native guest execution or physical hardware qualification.

### Remaining G3 work

G3b1 complete in the stated encoding and strict-policy domain.
G3b2 must fix confirmed operand parser defects: invalid accumulator
tokens (20, 8, bogus) silently encode AC0, literal suffix (2) loses
the index, and arbitrary trailing literal text is ignored. Investigate
full operand validation, literal and alias resolution, field widths,
POINT and BYTE before G3c relocation/link review. Do not treat
v144's table-spelling probe as qualification of these domains.

Evidence: HOME/tmp/gcc-task-g3-encoding-v144.IEMt626D.
Manifests in pdp10-testkit/manifests:
PDP6-GCC-DAS-BASE-ENCODING-REPLAY-20261205-V144.json
PDP6-GCC-DAS-ENCODING-REBASE-20261205-V144.json
PDP6-GCC-DAS-OPTIMIZER-REPLAY-20261205-V144.json

DAS source SHA256:
f02b4615b5978c0dbc0d70a377cd599494083a6514d507425d450042e690ef84
DAS SHA256:
58dfb9faaf4fa9ea6ff45b70099193963ffd3c1b8f1918723b769ab05955f6eb
DAS2 SHA256:
320d2b4e83ef570bb125ccd185ba9d3c0acb4c1a6b7feed94e63a11dab25c542
Rebase SHA256:
cedafc245f39cadf36813d15c13cd86671b7cbf29e8fed3a0f7a7fb004b9595e

No production installation, commit, or DAIMOS implementation
change. G3b2/G3c and G4-G7 remain open.
source_complete=false, deployment_ready=false.

<a id="operands"></a>

## GCC PDP-6 G3b2a: DAS operand fields and data directives (v145b)

### Implementation

Replace the permissive instruction AC/device reader with the existing
optimizer's bounded octal scanner, generalized to an explicit field
limit. The complete token must be consumed. AC and index fields are
octal 0..17; I/O device codes are octal 0..774 in increments of four.
An arbitrarily long index cannot wrap into a valid field. Preserve
ordinary modular 18-bit effective address arithmetic.

Literal EA parsing now consumes and encodes a valid index suffix,
preserves indirection (including intervening whitespace), and rejects
arbitrary trailing text. DOBJ literal relocation remains a local RH18
relocation with a zero Y placeholder; direct DXR relocation is unchanged.
No literal-plus-offset expression syntax is added.

POINT splits only top-level commas, so an address may contain a
nested instruction literal. The legacy POINT-as-EA spelling validates
all pointer fields before taking its I/X/Y fields; outer indirection
is preserved. POINT retains the raw six-bit S encoding domain and
position -1..35, not a claim that every raw pointer is usable.

BYTE accepts nested parenthesized absolute widths in 1..36 and
requires a value after each width. Empty and trailing fields are
errors. Preserve the existing comma/whitespace field separators and
deliberate low-bit masking of values. Both phases use the same
width-prefix and field-boundary parsers.

### Qualification

Independent bitfield and packing oracles check the actual object words
and explicit relocation entries, not only agreement with v144.

| Matrix | Words per assembler |
| --- | ---: |
| AC/index/indirect combinations | 512 |
| All device codes and I/O functions | 1024 |
| Literal AC/index/indirect combinations, deduplicated literal | 513 |
| POINT raw size/position combinations | 2368 |
| BYTE all widths | 78 |
| Total | 4495 |

The 512 literal instruction occurrences have 512 checked RH18
relocations. The old assembler discards 480 nonzero index fields.
All five candidate matrices pass. Six additional positive encoding
controls pass, including nested POINT and BYTE and outer indirection.
All 145 candidate malformed-source mode controls reject; v144
incorrectly accepted 115 (23 distinct source forms across five
modes). Five modes are DOBJ, folded DOBJ, direct DXR, folded DXR,
and folded pipe DXR.

Both AAP and SIMH execute the indexed and indirect literal fixture:
20 repaired comparisons per model; 10 expected old wrong results
per model across five modes. A second fixture reads the opcode from
a nested instruction literal through POINT: five additional repaired
comparisons per model, with the old assembler rejecting all five
assembly modes. Total: 30 guest runs, 50 correct candidate result
comparisons, 20 reproduced old mismatches. I/O checks are encoding
only; no device execution is implied. The first test attempt used
an incorrect expected top nine bits of a zero-extended octal literal;
the accepted oracle corrects this, not the assembler.

Replayed G3b1: 457 spellings, 8226 unrestricted comparisons,
2742 strict checks per version, 342 focused mode controls and
520 old strict acceptances rejected. G3a: 230 candidate guest
comparisons pass again. All existing fast/full DAS, optimizer,
DOBJ/DARC/DLINK integration, layout and phase transport suites pass.
72 actual GCC -c objects retain the v144 hashes and all 20 archives
retain the v142d hashes. The 47 remaining opt_* function bodies are
unchanged; the former opt_octal_ac is generalized and shared with
the encoder. The exact changed source regions are reconciled and
two independent rebase/object replays are byte-identical. Inventory
and ownership audits pass (811 scripts, 665 special suites).

### Resident storage

The initial v145a shared BYTE field helper grew native DAS1 by 76
words. v145b moves the delimiter check into the existing prefix
parser, preserving the grammar without that helper.

| Image | v144 | v145a | v145b | BSS | v145b process |
| --- | ---: | ---: | ---: | ---: | ---: |
| DAS | 378 | 378 | 378 | 0 | 1402 |
| DAS1 | 14856 | 14932 | 14893 | 835 | 16752 |
| DAS2 | 13383 | 13385 | 13346 | 637 | 15007 |

All candidate native DXR formats validate. v145b reduces both phase
images relative to v145a (39 words each). Compared with v144, DAS1
grows 37 words and DAS2 shrinks 37. These phases do not necessarily
reside simultaneously: the combined image size is unchanged, but
the maximum steady-state process grows 37 words. DAS1 still exceeds
the 16384-word gate, now by 368 words; the existing strict phase
image ceilings also remain unmet. No size gate is relaxed and no
native guest execution or cycle measurements are asserted.

### Remaining G3b2 work

G3b2a is complete within the field/directive scope. G3b2b must fix
confirmed mnemonic recognition and alias/literal resolution defects:
MOV1E, MOVEI1, CONO0 and JRSTF0 silently resolve to real opcodes
because mnemonic key functions discard nonletters. A mutable symbol
named JEN can replace the fixed-AC mnemonic inside [JEN 0123],
causing incorrect literal canonicalization. Preserve valid JCRY0/1
and the legitimate aliases while enforcing exact mnemonic identity.
Review phase-1 and phase-2 membership separately; account for native
image costs. G3c relocation/link review and G4-G7 remain open.

Evidence: HOME/tmp/gcc-task-g3-operands-v145.6tGYkYl1.
Manifests in pdp10-testkit/manifests:
PDP6-GCC-DAS-OPERAND-REPLAY-20261205-V145B.json
PDP6-GCC-DAS-OPERAND-REBASE-20261205-V145B.json
PDP6-GCC-DAS-BASE-ENCODING-REPLAY-20261205-V145B.json
PDP6-GCC-DAS-OPTIMIZER-REPLAY-20261205-V145B.json

DAS source SHA256:
41cf7f6b7997be5e85dc488b23837c7326a66b347bbf7aad6de281ee5ab50278
DAS SHA256:
c8b7a4ae1e8c60fe0ebda7baf15b5ff92cfb39ab45d301a4ea2047b3986a2bed
DAS2 SHA256:
ac787270d14b20176b9877894c4f9939ffe65457ea1cf2163c96b0eb6988625d
Rebase SHA256:
f851d68e46ddcb62d9ac5f88657551802ca288b4b25756e1991a12bbf582a074

No production installation, commit, DAIMOS implementation change
or physical hardware qualification.
source_complete=false, deployment_ready=false.

<a id="mnemonics"></a>

## GCC PDP-6 G3b2b: DAS mnemonic and literal symbol resolution (v146b)

### Implementation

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

### Qualification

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

### Native resident storage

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

### Remaining G3b2 work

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

<a id="quoted-literals"></a>

## GCC PDP-6 G3b2c1: DAS quoted literal and text boundaries (v147e)

### Implementation

The v146b literal collector searched for every opening bracket, even
inside text directives and single-word SIXBIT literal strings. The
line parser interpreted every colon and semicolon as label/comment
syntax. The reader also treated slash-star at a data delimiter as
a C-style comment.

v147e uses shared delimiter recognition in the input reader, literal
scanner, bracket matching, top-level comma splitting, and line-head
parser. The reader tracks statement/literal heads and preserves raw
text at recognized text operators before stripping C comments.
An exact compact keyword scanner avoids duplicate string comparisons
and is available to the native input-only build without libc tables.
Text delimiters close at the first matching delimiter; single/double
quote backslash pairs protect delimiter recognition without decoding
the stored characters. Noncomment trailing text is rejected.

Text directives do not allocate literal entries. A literal SIXBIT
string can contain brackets, colons, commas and semicolons. The existing
single-word SIXBIT encoder is applied after WORD/EXP/LONG wrappers.
Top-level comma recognition is shared by operand splitting and LONG.
Ordinary expression division, simple two-word literals and halfword
pairs remain unchanged. No general new string or literal grammar.

### Qualification

Independent packing/encoding and relocation oracle, five modes:
plain/folded DOBJ, plain/folded file DXR, folded pipe DXR.

- 125 valid mode controls and 45 invalid mode controls pass.
- 95 baseline failures: 66 valid-input rejections, 19 incorrect valid
  images and 10 invalid-input acceptances.
- 15 matrix images: 1415 words and 315 literal RH18 relocations checked.
  All 94 printable ASCII and 63 printable SIXBIT characters other than
  the slash delimiter are represented, the latter also in literals.
- Nine actual guest result words per mode/model: 90 comparisons pass
  on AAP and SIMH. Direct V1 relocation replay and DXRCONVERT agree.
- G3b2b replay: 457 spellings, 8226 unrestricted comparisons,
  2742 strict checks per version, 457 collision controls, 240 invalid
  controls, 45 extra controls and 90 guest comparisons pass.
- G3b2a replay: 4495 matrix words per version, six positive controls,
  145 negative mode controls and 30 guest runs pass.
- G3a replay: 230 candidate comparisons pass.
- 72 actual GCC -c objects retain the v146b hashes; all 20 runtime
  archives retain v142d hashes. All 47 optimizer helper bodies and the
  shared operand scanner are unchanged. Source delta reconciled and
  two independent rebase/object replays are byte-identical.
- Existing fast/full DAS, optimizer, DOBJ/DARC/DLINK integration,
  layout and phase transport suites pass. Native input-only tests
  pass. Ownership/inventory audits pass (815 scripts, 669 suites).

The initial focused guest fixture used invalid octal +8 syntax in an
address; the accepted fixture uses +010. Initial v147c input-only
self-test failed to link because a helper was outside the core build;
v147d/e put the reader's lexical primitives in shared core scope.
No test or memory gate was relaxed.

### Native resident storage

All three final native DXR formats validate. Counts in 36-bit words.

| Image | v146b | v147 (partial) | v147a (partial) | v147b (partial) | v147d | v147e |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DAS | 378 | 378 | 378 | 378 | 378 | 378 |
| DAS1 | 14998 | 15255 | 15329 | 15273 | 15466 | 15437 |
| DAS2 | 13388 | 13661 | 13736 | 13632 | 13648 | 13653 |

v147e's exact compact keyword recognition saves 29 DAS1 words and
adds five DAS2 words versus the first complete, passing v147d build.
v147/v147a/v147b did not repair the raw text/C-comment reader defect.
The final phase images grow by 439 and 265 words versus v146b. BSS is
unchanged (835/637 words); including the existing 1024-word stack the
process totals are 17296 and 15314. DAS1 exceeds the 16384-word gate
by 912 words. The existing strict image gates remain unmet. This is
a correctness checkpoint, not a resident deployment qualification.

### Remaining G3b2 work

G3b2c1 closes only the direct text, named single-word literal and
operand delimiter domain tested here. G3b2c2 remains necessary:

- Macro argument scanner still rejects LOAD [SIXBIT /]/] when LOAD
  is a macro with one operand; its independent quote/bracket logic
  does not recognize slash-delimited data.
- The raw two-word literal MOVE 1,[1,SIXBIT /AB/] is accepted, but
  inserting a quoted comma in the second word (/A,B/) fails. The
  literal size/emission separator and mutable-symbol canonicalization
  must agree on field boundaries.
- LONG 1,SIXBIT /*A/ still fails in the reader, because the text
  operator is in the second field rather than at a statement or
  literal head.

All three remain reproducible in v147e. Review actual shared syntax
and fix these contexts rather than introducing arbitrary new data
forms. G3c relocation/link review and G4-G7 remain open.

Evidence: HOME/tmp/gcc-task-g3-quotes-v147.Mb5I2ldX.
Manifests in pdp10-testkit/manifests:
PDP6-GCC-DAS-QUOTED-REPLAY-20261205-V147E.json
PDP6-GCC-DAS-QUOTED-REBASE-20261205-V147E.json
PDP6-GCC-DAS-MNEMONIC-REPLAY-20261205-V147E.json
PDP6-GCC-DAS-OPERAND-REPLAY-20261205-V147E.json
PDP6-GCC-DAS-OPTIMIZER-REPLAY-20261205-V147E.json

DAS source SHA256:
f41d7af64f292d61a7eab4b142a64c7c9096b4c767026b1bdf2d97dd0b0320c5
DAS SHA256:
beca8f052d1472406ab29c4d9d82653145ee21f8ba0f8382da2f9b680f58c044
DAS2 SHA256:
2d3fb537845e82ca3cc7aaec2b5d5f30956716ec2c3c5886215db27af0eb25bc
Rebase SHA256:
ad567e71d9064dc4750115c632b5222e1e1de8e9c858f0fc7c98f62b363cfa27

No production installation, commit, DAIMOS implementation change,
physical hardware or native guest execution qualification.
source_complete=false, deployment_ready=false.

<a id="mixed-literals"></a>

## GCC PDP-6 G3b2c2: mixed literal fields and macro boundaries (v148c)

### Implementation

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

### Qualification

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

### Native resident storage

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

### Scope closure and next task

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
