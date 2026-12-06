# GCC PDP-6 G3b2c1: DAS quoted literal and text boundaries (v147e)

## Implementation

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

## Qualification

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

## Native resident storage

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

## Remaining G3b2 work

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
