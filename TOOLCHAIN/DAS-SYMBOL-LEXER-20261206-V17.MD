# DAS V16 symbol records and V17 compact lexer

2026-12-06. Native staged DAS only. Host and legacy private
record formats and public DXR/DOBJ formats are unchanged.

V16 keeps the complete 36-bit value in word zero, the exact
name hash in word one, and valid bit, six-bit name length,
five-bit section and 18-bit chain link in word two. The
remaining 16 words hold the existing 9-bit character lanes.
Cache and disk records have the same 19-word representation.
Seven cache entries, 64 buckets and all name and value
limits remain unchanged. Compare full names before unpacking
an aliased query. Three prior five-character ASCII7 packing
experiments would reduce each record to 16 words and the
cache to 112 words, but grow the largest overlay; they are
not adopted. Native number parser reads each digit once.
V16 saves seven resident words and 40 window words.

V17 uses sequential byte pointers for keyword copying,
prefix/case comparisons and trailing whitespace trimming.
Count label bytes during the first scan. Fold ASCII case
only in keyword/letter classification. Use one shift to
pad the directive key, compact whitespace/alpha predicates
and remove duplicate REPT/IRP classification. Names and
quoted data retain exact spelling. No overlay addition,
new load transition, public language change or feature.

| Words | V15 | V16 | V17 |
| --- | ---: | ---: | ---: |
| Resident image | 2466 | 2466 | 2466 |
| BSS incl window | 11082 | 11035 | 10830 |
| Window | 10544 | 10504 | 10299 |
| Protected tail | 273 | 273 | 273 |
| Layout | 10260 | 10230 | 10019 |
| Cold | 10167 | 10138 | 9958 |
| Emit | 10358 | 10329 | 10149 |
| Bundle | 42447 | 42313 | 41672 |
| Stack reservation | 1024 | 1024 | 1024 |
| Logical extent incl origin 16 | 14588 | 14541 | 14336 |
| Allocated user extent | 15360 | 15360 | 14336 |
| Observed direct peak incl U-area 328 | 15688 | 15688 | 14664 |

V17 first reaches the next real allocation boundary.
Layout plus protected tail is 10292, leaving seven words
in the fixed window. The packer build and final verification
now enforce 14336 user words; the V16 pair is independently
rejected by that tighter bound. No changes to the kernel,
EXEC ABI, startup limits, stack reserve or overlay order.
This is not a comprehensive bound for all attributed kernel
buffers, load-time transient allocations or swap conditions.

## Qualification

Stable DAIMOS 5ddb81d3 plus prior packaging, exact kernel
maps and matched native executable/bundle verified in all
completed suites. Host executable byte-identical to installed
V14 host. V16 122/122, V17 126/126. V16 original observed
parallel stress hit the wall-clock timeout after one child
exit; a fresh-media plain SIMH retry passed all 63. Preserve
that failure evidence. V17 all probes pass on first run.

| Suite | V16 | V17 |
| --- | ---: | ---: |
| Expression | 18/18 | 18/18 |
| Mixed expression | 2/2 | 2/2 |
| Standard regression | 21/21 | 21/21 |
| Parallel/depth/cleanup stress | 63/63 | 63/63 |
| Symbol | 4/4 | 4/4 |
| Literal | 4/4 | 4/4 |
| Startup | 10/10 | 10/10 |
| Lexer | - | 4/4 |

Symbol fixture has 31 names including 63-character names,
case distinctions and 24 deliberate bucket/cache collisions;
independent 79 image words and relocation map. Lexer fixture
has mixed-case directives, whitespace before label colons,
explicit number bases and conditional/repetition/iterator
expansion; independent 15 image words and relocation map.
Both formats compare word-exactly with frozen host oracles.

V16 29 observed exits across completed suites, peak 15688,
max stack 1011 (long environment); V17 ten observed standard
regression exits, peak 14664, max stack 727, bad=0. V17
startup, depth, parallel and other suites are plain functional
tests, not additional instrumented peak measurements.
Ten corresponding regression assemblies: 38057843 ->
35895566 executed user instructions (-5.68%); not elapsed
runtime or cycle measurement. The V15/V16 symbol workload
DXR: 22616165 -> 22568041; DOBJ: 22640633 -> 22590191.

Final regular V17 source and stricter gate produce the exact
qualified native pair. Manual, README, TODO and STATUS
updated. No TSFS/DTFS test, kernel change, commit or install.

Evidence: /home/theseus/tmp/das-symbol-pack-20261206-v1.GZvFmn
candidate-v5/build-v5 (V16), candidate-v9/build-v9 (V17),
qualified-v16-v1.txt, qualified-v17-v1.txt,
stress-v16 (timeout), stress-v16-retry, stress-v17,
regression-v16/v17, startup-v16/v17 and other suite directories.
release-build-v17-v1, final-native-v17, final-build-v17.log,
gate-v16-negative-v1.log. Testkit:
tests/validation/das-symbol-pack-20261206-v1.

SHA256:
das.c: 01b7f4afd48a1a3838bcdf45945042db9b94590783bd15d943b6ba1f20531339
das_native_runtime.h: 1100aec451ad109d27d4a63566627b8d08d83d53d327c2da75cb8ae3fb1f9758
Makefile: 23c61cf2d990f7789ca25cd5dcfa330b1fa3e336ddf46b8baf14d7dd0991c50a
/home/theseus/tmp/das-symbol-pack-20261206-v1.GZvFmn/final-native-v17/das.dxr: 40ebce940ce9f8b83d30754cf13f81df3d15a8dc8f39170d434f413b4c54be90
/home/theseus/tmp/das-symbol-pack-20261206-v1.GZvFmn/final-native-v17/DOVL02: 2286bf543dda8a4c4ff82318c66cb18b7a76033c6bf874193d4a33a235095833
