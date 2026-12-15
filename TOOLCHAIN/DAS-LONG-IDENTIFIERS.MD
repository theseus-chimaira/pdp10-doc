# DAS long symbol identity

Current DAS supports symbol names through 63 ASCII characters. DASCTX is the current host phase-state identity; historical DASIR3 names below refer to the original repair. See `das/DAS.SIXMD` for the current contract.

## Symbol length repair and qualification

Historical record: DAS 63-character symbol identity, DASIR3 (2026-12-01).

DAS 0be5de8; pdp10-testkit 1e4818d5.

### Repair

GCC emits distinct 63-character internal identifiers intact; DAS formerly
truncated definitions at 39 and collided before execution. DOBJ and DLINK
already support the six-bit length limit of 63. Match that limit in DAS,
with 64 character slots including NUL. Preserve full spelling in lookup,
cache, scratch, optimizer labels, global names and entry selection.
Reject overlength definitions before optimization/insertion, reject
long expressions and entry names, never silently truncate. The macro
internal prefix reserves one character, leaving 62 user characters.

DASIR3 SIXBIT magic 0444163516223 replaces DASIR2 0444163516222.
Fixed symbol records: 3 metadata + 16 name words (previously 3 + 10).
Length field unchanged. Old private streams rejected; DOBJ/DXR public
formats unchanged. Install matching das/das2 and native DAS1/DAS2.
Host cache remains 55 slots (825 -> 1155 modeled words), native seven
slots (105 -> 147). Symbol capacity remains spill-backed.

### Verification

Unchanged C99 test: GCC 44/44 pass, formerly 44 raw run_fail assembly
collisions. KCC 22/22 compile_fail unchanged (identifier truncation
before assembly). Concurrent GCC installation changed fingerprints,
but all 44 original/replay GCC assembly artifacts match byte-for-byte.
Exact delta and identity manifests in pdp10-testkit:
PDP10-C99-DAS-LONG-IDENTIFIERS-20261201-v1.tsv and
PDP10-C99-DAS-ASSEMBLY-IDENTITY-20261201-v1.tsv.
Independent test checks final-character identity, cache eviction, nonzero
entry, file/pipe identity, external names and exact DOBJ/DLINK relocation
values, 12 rejection cases and two invalid streams. Native source-linked
mock verifies full names and distinct global IDs after cache invalidation.
Fast/streaming (120000 words, 12000 symbols, 2500 literals; modeled peak
10665 words), optimizer phase IR/transport, DOBJ/DARC/DLINK, WORD36,
BYTE, native relocation mock and real stage1 host phase pair pass.
KCC policy 282/282, 60 contracts and 673 rejected controls.
Merged inventory/ownership clean. No compiler implementation changes.

### Native footprint and remaining limits

Baseline d7e24b5 and candidate built with matching installed KCC,
DAIMOS source and flags. Decimal words; 1024 reserved stack words:

| Image | Baseline image | New image | Baseline BSS | New BSS | Baseline process | New process |
|---|---:|---:|---:|---:|---:|---:|
| DAS | 381 | 381 | 0 | 0 | 1405 | 1405 |
| DAS1 | 14824 | 14868 | 787 | 835 | 16635 | 16727 |
| DAS2 | 13437 | 13461 | 589 | 637 | 15050 | 15122 |

All three DXRs validate structurally. The unchanged native chain gate
fails on DAS1 image 035024 octal > 034000; DAS1 total exceeds 16384 by
343 words (baseline already exceeded by 251). DAS2 image also exceeds
its historical 031000 ceiling. No memory gates relaxed. Native guest
execution and transient physical EXEC peak unverified. Further RAM
reduction remains necessary.

Host staged installation: six binaries, alias and manual, matching tested
pair; shared prefix not modified. SHA256 das
68143d981d67ade9e0a56e5255acf96681def12b749d3f64a85c3d64ca928ceb;
das2 cbc72e582522e2cf627e5a6d86c66f73f9542553c10adffbdd44810890c3ffa1.
Local evidence: $HOME/tmp/das-long-identifiers-20261201-v1.sFyY9h.

### Installed host pair (2026-12-01)

DAS/DAS2 0be5de8 installed with matching KCC 8c89974. Both binary
fingerprints match the tested staged pair. Existing GCC assembler
alias preserved. Installed long identifier gate passes (12 rejection
cases, two bad streams), and KCC separate-unit linkage 22/22 passes.
No change to the recorded native memory gate failures. See installed
v66q checkpoint in KCC-FREESTANDING-C99-20261201-V1.MD.

### Installed GCC replay (2026-12-01)

The installed host DAS 0be5de8 and GCC 1a5f5a25 combination
passes all 44 unchanged GCC C99 long-identifier cells.
Every generated assembly artifact matches the original failing
baseline byte for byte. The original 44 raw assembly failures
are resolved; no further DAS or GCC source change is required
for this cohort. Native DAS memory gates remain separate.
Evidence: pdp10-testkit/manifests/
PDP10-GCC-DAS-INSTALLED-IDENTIFIERS-20261201-v1.tsv.
