# DSH parser list compaction (V95)

Private V94-derived C-only optimization. No regular production parser
change, new assembler, reduced language limits or stack reserve change.
Exact V89/V94 parser and dispatch objects reproduced before replacement.

## Implementation

Reduce list construction to a single list-link site, retaining separator
consumption, background-wrapper reservation, stop detection, error order,
and left-associated postfix representation. Share mandatory keyword
acceptance with optional keyword acceptance; a failed mandatory match
still reports the same diagnostic at the current cursor. Cache the token
type within a simple-command iteration. Substitution uses a plain SIXBIT
object rather than a complete token with unused mask lanes. Reserve the
exact record extent and pack the joined text directly, adding the word
tag without mask bits. Existing validation/diagnostic contracts remain.
Tail-return simplifications preserve parser results.

| Private minimal | V94 | V95 |
|---|---:|---:|
| Parser TEXT | 1615 | 1575 |
| Parser DATA/BSS | 0/0 | 0/0 |
| Pinned parser window | 1618 | 1578 |
| Simple-parser local frame | 29 | 24 |
| Resident image octal | 017011 | 017011 |
| Resident BSS octal | 003453 | 003403 |
| Initial VM words | 10564 | 10524 |

Net -40, deficit284 to10240. No resident code increase. Simple-parser
prologue local allocation measured in compiler output; not a whole-shell
peak stack or RAM measurement. Both complete overlay manifest pairs
valid. No additional STRIP objects. Exact replay reproduces all four
original DXR/bundle hashes without original scratch files.

## Qualification

Use the existing V83 actual-validator differential harness and V81
lexer, independent regular reference parser and lowerer. Host166867
cases,32955 parsed;59909 relocated subtrees and362773 negative checks
PASS. Exact status, diagnostic code/token/expect, overlapping/separate
packed output and guards checked. Matched GCC SIMH/AAP PASS. AAP fixture
2083530 (V89/V94) ->2085172 (+0.079%). Small measured regression retained
for 40-word initial and five-word local-frame saving; no whole-shell
speed parity claim. Native KCC compact parser/shell not qualified here.
Full149/149 each on V91 GCC/KCC kernels, both CLEAN. Live PS12288 words,
not peak. No installation or commit.

## Unselected experiments

Reader shared normal/overflow loop 179->171 TEXT, GCC/KCC SIMH/AAP
actual V90 reader fixture PASS. Matched AAP whole fixture GCC147106
->151614 (+3.06%), KCC191129->199934 (+4.61%). Reject for hotpath cost;
retain exact V90 reader, no new libc change. Raw u_s6_find reuse for
assignment, slash and PATH separators: executor4972->4951 TEXT, but
22-word archive member would offset saving before folding. Not linked
or functionally tested. Direct-dirent trial4947 TEXT, canonical unused
payload padding equivalence not proven. Not selected. Trial patches
and rationale were recorded in testkit daimos-dsh-unselected-20261208-v95/ (historical Git contents; no longer an active experiment).
Other parser trials (shared closing-keyword helper, header-local alias
removal) were larger than selected candidate.

Normal DXR 71ce847242b8005baf09aeba27299bc13bb155ac0fd7e141583393eb6eae076c
Normal bundle 2bda7f6afef03968517bf506f6f1b7dead84ff20cab64ff2122e33148431c851
STRIP DXR c509700b1a211ffbf7e54df78db43727a28d9398c9f593b0227a9bfc742f0e88
STRIP bundle a341506516e655ae2ba0f4e14832905fded6cdbe80a8e3c8bc2995f6a742c42e

Testkit tests/experiments/daimos-dsh-parser-list-20261208-v95.c,
daimos-dsh-parser-link-20261208-v95.py,
dsh-v95-replay-20261208 and unselected patches. Evidence
HOME/tmp/dsh-compact-v95.DlrFPa,dsh-parser-link-v95.jqxuo3gv,
dlink-strip-dsh-v76.nvkv44qm,dsh-validator-test-v83.fMl4Hj,
text-shared-read-v95.nYv0Ab,text-shared-read-v95.llUPNl,
dsh-v95-replay.jsw2sx96,dlink-strip-dsh-v76.jmkmwct5,
edcore-dsh-live-v4-gcc-off.TmEIxC,kcc-off.vJ53LG.
Production compact integration, standard/tape/pressure, maximum runtime
RAM and native KCC compact shell remain open. V94 and V95 uncommitted.
