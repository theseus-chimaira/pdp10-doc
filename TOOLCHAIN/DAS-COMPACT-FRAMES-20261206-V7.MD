# DAS V7: compact expansion frames and packed record reuse

2026-12-06. P2.1, native PDP-6 SIMH/D6FS. V5 remains the frozen
semantic reference; V6 is the immediate size baseline.

## Design and bounds

Frame header kind (3 bits), four depth fields (4 bits each),
conditional depth (5 bits) and reset flag (1 bit) fit in one
36-bit word. Parser and push bounds are unchanged (8 include,
8 macro, 8 repetition, 18 condition levels). Full-width body
positions, reader state and spill offsets remain unchanged.
KCC generates LDB/DPB accesses; native frame array shrinks
from 400 to 250 words (25 x 10). The output queue continues
to reuse dead layout-frame storage only after layout returns.

The protected overlay tail grows from 208 to 272 words.
Eight paths have word-aligned 26-word rows (104 chars storage,
original 102-character path limit plus NUL unchanged);
64 more words hold the include work buffer. Explicit word-index
addressing reduces generated path code. All stages receive
common window/tail constants. Packer build and verify retain
the layout/cold live-tail bounds.

The 65-word repetition/IR packed buffer is shared with the
64-word phase-line/literal read buffer in staged native DAS.
These uses synchronously encode/write or read/unpack.
The decoded text and output queue remain separate.
Host and legacy reference implementations are not modified.

## Measured linked size (decimal words)

| Component | V5 | V6 | V7 |
| --- | ---: | ---: | ---: |
| Image | 2476 | 2476 | 2476 |
| BSS incl. window | 11775 | 11479 | 11201 |
| Window | 10400 | 10400 | 10400 |
| Stack | 1024 | 1024 | 1024 |
| Origin | 16 | 16 | 16 |
| Logical extent | 15291 | 14995 | 14717 |
| Rounded user allocation | 15360 | 15360 | 15360 |
| Direct owned peak | 15688 | 15688 | 15688 |

V7 BSS reduction: 150 frame words + 64 include-work words
+ 64 packed buffer words = 278. Total -574 vs V5. No rounded
physical allocation reduction yet; need another 381 words.
Layout TEXT 10120, prepare 1905, emit 10379, finish 8562,
cold 10004, setup 1134. Layout/cold bound 10128, margins 8/124.
All overlays TEXT-only. Window base 005336 octal, DOVL01
42132 words, identity 402555313622 octal.

The first candidate exceeded the new layout tail bound by
10 words (10138 > 10128); merely aligning array rows did not
change KCC's emitted code. Explicit word-index addressing
reduced layout to 10120. No gate was relaxed.

## SIMH/D6FS qualification

- Plain stress 63/63: combined maximum nesting, iterators,
  reader resumption, parallel jobs, depth failures and cleanup.
- Instrumented installed command regression 28/28.
- Additional instrumented packed-record mixed test 9/9:
  macro/REPT/IRP in include, long literal, 80 ordinary loads
  crossing the 64-word output queue, exact DXR and DOBJ.
- 18 observed process exits across final observed suites;
  VM 15360, directly owned peak 15688, max stack 778/1024,
  no bad observation. Final regular native pair exactly
  matches tested V7 bytes.

The initial mixed test failed both word comparisons against
the older installed host DAS/DAS2. Extracted output showed only
one different word in each file: SIXBIT /DAS/ was correctly
444163000000 in V7, incorrectly 444163000013 in the old oracle.
V6 native reproduced the exact V7 files. A rebuilt matched host
pair independently assembling manually expanded source matched
both V6 and V7 byte for byte. Historical c48ba8e sixbit_ascii
indexed all six characters beyond the first NUL; 8b6bd4c already
contains the corrected routine. The installed host tools were
not replaced because of concurrent toolchain work. Testkit
now requires a frozen matching host pair and checks SIXBIT
padding independently. This was an oracle failure, not a V7
regression. No new speedup is claimed.

Clean DAIMOS 5ddb81d3 with previous packaging changes; concurrent
DSH changes not qualified here. No KCORE changes, commit or
shared-prefix installation. No TSFS/DTFS tests.

## Evidence

/home/theseus/tmp/das-compact-20261206-v1.72WLvx
stress-v1/guest-v1/run/results.tsv
regression-v1/guest-v1/run/results.tsv
packed-v2/guest-v1/run/results.tsv
packed-v1 and packed-baseline-v1 retain the old-oracle failures.
actual-v6, actual-v7, fresh-host word files preserve the comparisons.
host-oracle-pair-v1 contains the matching host tools.
final-build-v7.log and final-native-v7 contain the published pair.
Testkit: tests/validation/das-compact-20261206-v1.
Named-region inventories: layout-regions-v1, emit-regions-v1,
cold-regions-v1 (static spans, not dynamic cost).
SHA256:
das.c: 0b662c79f05c12ee501b5b4c85ffd01424f0ec2e18dfcc9fc0cddaf0fe9be450
Makefile: 3dda3a8083d69675dc98f96f9ddee247bf83dbb797e244821d8ecd80a1ab60d0
das.dxr: 0fcdb5aee2217bf3b8afc91695e03b5ba9a8d4047f6a63bc4065cd248f2febe7
DOVL01: 4b8a56615ac023aec2dbd2f6a0e3efa7b11c98fdf1f0f8674b6804e089714b42
