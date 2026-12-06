# GCC PDP-6 indexed and indirect HRRZM pricing (G5a3d1, v179b)

The v178a compiler prices direct-symbol HI-to-SI zero-extending
stores (HRRZM) but leaves ordinary indexed and indirect forms
unknown in both cost hooks. V179a extends the existing shared
scalar store helper in pdp10.c, preserving the direct-symbol
restriction for narrow-mode QI MOVEM and HI HRRM. No MD or
instruction selection change. HRRZM uses ordinary word address
printing and a binary-read destination cycle, not the MOVEM
write request schedule.

New address scope: plain registers including AC0 indirection,
register plus bounded integer displacement, and single ordinary
MEM-held indirect word with a register or integer-indexed
address. Existing aligned word, packed-byte exclusion,
side-effect and address guards remain. Symbol-indexed addends,
absolute constants and encoded byte-pointer forms are not
newly priced. Indirection assumes a plain local address in the
fetched pointer word. All numerical estimates assume core
destination, Type 162 fast ACs and a single noninterleaved bank.

| HRRZM form | Nominal ticks |
|---|---:|
| Direct symbol, register or AC0 indirect | 8216 |
| Indexed +1 or -1 carry bound | 8296 |
| Indexed +2 | 8276 |
| Indexed +4 | 8256 |
| Indexed +8 | 8236 |
| Indexed +16 | 8216 |
| Single core indirect, plain/indexed pointer location | 12916 |

The existing core-bank overlap model uses a request delay of
480 ticks (AC read), not 781 (MOVEM write). Known-displacement
carry bounds include all 36 bits. Some maximum carry paths
resolve to fast ACs rather than core, so indexed estimates are
conservative envelopes, not exact dynamic timing. Independent
word model: 62496 samples validated; five representative exact
schedule witnesses and 224 extra indexed/indirect bounds checked.

## Qualification

1512 recognition/price probes per compiler: 14 address forms,
three attribute variants, three store forms, twelve profiles.
40 corrected results, 1472 unchanged. Only HRRZM ordinary
address forms receive new prices. Both hooks checked.
The initial v179a probe harness mistakenly created bare
unaligned MEMs that GCC canonicalized to default alignment.
V179b constructs an explicit offset attribute and verifies
nine-bit alignment in GDB. The corrected probe harness passes
without changing the v179a compiler binary.

120 semantic regression links and 240 AAP/SIMH runs PASS.
All 120 prior assembly/object/image/map identities retained.
All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
568 MD definitions, 563 generated rows, 64 profile states and
six generated tables unchanged. Two retained-evidence audits
match each price, semantic and G3-rebase manifest. No new
dedicated guest fixture for every newly priced EA shape;
recognizer probes and independent timing models establish
the bounded cost domain, not complete natural reachability.

No measured speed or RAM improvement. Remaining narrow and
field-store indexed prices, symbolic indexed offsets, ambiguous
metadata, other indirect chains and fallback provenance open.
Other G2/G5 domains and G6-G7 open. No production installation
or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-index-store-v179.k6AtUcWc/prefix-v179a
Saved old backend: before-v179-pdp10.c in the same work root.
Final manifest: PDP6-GCC-INDEX-STORE-FINAL-20261205-V179B.json.
SHA256: a387fab69ff49c3e5e9e71396644f410502f95c63e92e5feaba7e67b44803027.
