# DSH contiguous reserve and argument ownership V306-V308

Private C-first experiments on V303 c6bb078f and exact V305 retained
inputs. No new handwritten assembly, feature or resource limit change,
KCORE, compiler or linker change. No production integration.

## V306 contiguous reserve

Move the one-shot initializer's explicit instructions into the last
DATA object, leaving its four implicit literal words in TEXT. Place
reserve in a separate C array as first BSS object. Existing DAS/DLINK
and frame transforms unchanged. Ordinary non-PURE private image only.
Adjacent DATA/BSS boundaries are 10367..10636 and 10637..12072 decimal.
Reclaim 270 startup words, merge through ordinary free/coalescing. A
separate initialization flag replaces the first-reserve-word sentinel:
a merged block can contain that address as payload. V305 gap169;
V306 separate control gap123. Both controls have identical image size
10621 and BSS1650 at reserve1436, initial13311/floor13312. Unretuned
reserve1439 crosses the page (initial13314), not a viable candidate.
V276 existing C two-pool model PASS on SIMH/AAP. Actual registration
and cross-boundary use tested by native guest, not independent proof.
Both adjacent V245 cases11 PASS, BRK13601/external live289/VM14336/
SP13020,888 returns, free199/4 holes/largest138 at peak. Separate
control distinct11 PASS, same BRK, free199/5 holes/largest140.
Adjacent profile57 PASS. No additional peak reduction vs V305.

## V307 individual argv allocations

Replace native128-word argv routines with C ownership of one counted
record per argument. No rebasing, copying entire arenas or backing
compaction. Logical order in index only; partial expansion and alias
slots cleaned before returning. Struct52->25 words. Executor6559->6634
TEXT, actual linked gain63 vs V306. Image10558/BSS1713/initial13311,
reserve1499. Both V245 cases11 PASS, BRK13664/external live352/VM14336/
SP12912,1688 returns. At first peak590 lower free words in38 holes,
largest28. Short-lived argv records interleave with long-lived records;
parser grow52 reaches peak. Profile57 PASS. Reject on RAM objective,
not behavioral failure. Smaller stack and code do not compensate.

## V308 hybrid argv

Keep24 local payload words per frame, bump allocate until full, use
individual heap records thereafter. Erased local holes die with command;
heap records individually released. Native flat word-address comparisons
are target-specific; no hosted portability claim. Struct50 words, remove
native argv128 TEXT, executor6662 TEXT, linked gain35 vs V306. Retuned
reserve1471, reclaimed270, image10586/TEXT10310/DATA276/BSS1685,
initial13311/floor13312. Both independent V245 cases11 PASS, BRK13390,
external live78/VM14336/SP13012,909 stable returns each. At peak26 lower
free words in4 holes, largest11. Profile/startup57 PASS,79 native checks
in total, no invalid observer diagnostics. All ten guest runs across
V306-V308 PASS (248 checks), V276 model both emulators PASS. Exact V306,
V307 and V308 replay byte-identical; V308 DXR SHA256
6eb407671d3f5b49b697cdffe49e575b38d4e38b0fa219e5f2b18e3e796e50dc.

| Variant | Image | Fixed reserve | Reclaimed | BRK peak | Rounded VM |
| --- | ---: | ---: | ---: | ---: | ---: |
| V305 |10619|1439|270|13601|14336|
| V306 |10621|1436|270|13601|14336|
| V307 |10558|1499|270|13664|14336|
| V308 |10586|1471|270|13390|14336|

Best private experimental peak:211 raw words saved vs V305,944 vs
V287; 78 remain to13KW,1102 to12KW. Actual mapped peak still14KW.
At V308 peak combined live1793 (1741-26+78). Code size and peak are
separate objectives; no whole-shell timing or universal memory bound.
V308 uses320 fewer handwritten native words than V303 (192 heap plus
128 argv). Retain as research; V303 source branch unchanged. Existing
Policy coverage of post-init reachability, ordinary mutable image swap
and DATA execution must be established before integration. No new
verifier, PURE admission change, install or merge. Full release,
physical, standard/KCC/overlay, allocation-refusal and swap tests open.

Research source, input hashes, scripts, TSV and SQLite evidence in
DAIMOS tools research/p10super-v306-v308/. Exact evidence directories
HOME/tmp/dsh-contiguous-20261210-v306.Xt8EsI,
HOME/tmp/dsh-per-record-20261210-v307.B1laJm,
HOME/tmp/dsh-inline-record-20261210-v308.QL5D0m.
