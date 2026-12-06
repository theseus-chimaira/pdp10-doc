# PDP-6/PDP-10 assembler implementation comparison, 2026-12-06 v1

## Scope and reproducibility

This is a completed static source/table comparison, not native runtime
qualification. Fourteen shallow reference clones and exact revisions are
listed in `repositories-v1.tsv`. `assembler-sources-v1/sources-v1.tsv`
records 122 copied source/support/document files, original paths, full
commits and SHA-256 digests. Source bytes were not normalized. DAS is the
existing dirty working tree at c48ba8e, snapshot SHA-256
2679ab2d71c740b4975e6e99213a4ffd50b671c2a1c26372209f100a764dcd5b.
No production code, existing checkout or installed tools changed.

Reproduce the mnemonic comparison from this directory:

    cc -O2 -o opcode-lookup-v1 opcode-lookup-v1.c
    python3 compare-opcodes-v1.py

The harness invokes actual DAS host lookup functions from the frozen source.
It does not assemble or execute the instruction words. The 606 candidate
names include pseudo-ops, monitor calls and conditional names; the 149
missing names are NOT 149 missing hardware opcodes. MACRO table values
below 0100 and at/above 0700 may be dispatch IDs or EXTEND suboperations.
The TSV preserves these raw values, not an asserted hardware encoding.

## Historical source evidence

- PDP-6/nts: reconstructed MIDAS x35/x40/x50 (5578/6197/6530 lines),
  not authenticated original source. x35 is a compact standalone
  implementation; x40/x50 explicitly warn that some TS/list paths may
  not be correct. x35 line 5550: two words plus one shared metadata
  halfword per symbol-table slot (2.5 words). Default SMK=03177 = 1663
  slots, so symbol table incl. third halfword area is 4158 words.
  SQUOZE names, linear probing with wrap, fixed macro/constant areas.
  x35 starts in 1PASS mode; both one- and two-pass machinery exist.
- ITS MIDAS 73 reconstructed; 108 and 308..458 archive versions in
  its-vault. 458 (12012 lines), ST at line 10896 and NRMWPS at line 187:
  three words per ordinary symbol slot; default SYMDSZ 2707 decimal
  means 8121 table words before other allocations. ES at 2911 hashes
  the packed name, fast-paths the first entry, then probes. INITS at
  10925 grows/moves table regions. The initialization code in MACTAB
  is overwritten after initialization. 1PASS exists in later MIDAS too.
- MACRO-10: TENEX DEC %50(272) file is truncated at REQU0, not a full
  comparable implementation. TENEX %50(334) includes BBN adaptations.
  ITS DEC %53A(1152) 1979 and PANDA %53B(1252) 1988 + 2005 edits are
  full comparison candidates. PANDA adds CIRC and date handling.
  ITS source OPTSCH (12088) uses default binary search of opcode names,
  optional OPHSH quadratic probe; 9-bit opcode values pack four per word.
  PURESW separates pure code, KI10/KL10 switches control vocabulary.
  PANDA has PSECT origins beyond 18 bits and KS10 .DIRECTIVE header
  support. These are not per-instruction execution validation.
- FAIL 11 (1975, its-vault fail.143), FAIL 12 (TENEX, ITS fail.200,
  PANDA fail.fai, 1985 edits). FAIL.200 lines 1142..1150: 5-word symbol
  records, SIXBIT name, chain link, flags/block, value/fixup chain and
  flags/polish fixup chain. Four 0101-word hash tables, linked lookup
  macros SRC1/SRC2 and reusable free storage. One-pass source scanning,
  local and REL output fixups. Historical FAIL manual states about
  five times MACRO-10 speed for typical programs, more core, and under
  four CPU minutes on KA10 for Stanford monitor (~2M characters).
  Those are historical claims, not measurements against DAS.
- AS6 (aap/pdp6/tools/as6.c): contemporary host cross-assembler, two
  passes, 4000 fixed symbol slots and linear lookup, dynamic expression
  and literal nodes. Not a native low-RAM comparator.
- MACRO-6: manual and DEC TS-1.4 monitor are known; no verified complete
  MACRO-6 assembler implementation in selected repositories. WAITS,
  FOONEX, TOPS-20AN and Tymcom-X clones retained as OS corpus; no
  independent complete assembler found by filename inventory there.
  TOPS-10 Git repository is a small disk/LFS distribution placeholder.
  PALX sources preserved as cross-assembler references, not PDP-10
  target-ISA alternatives.

## Mnemonic coverage (host lookup)

457 recognized candidate names: 414 ordinary opcode lookups (390 main
+ 24 extras), 35 fixed-AC aliases, 8 I/O functions. Against PANDA
X/XK/XL direct table values in range 0100..0677 excluding listed aliases:
391 of 394 candidates have the same direct value (X 368/370, XK 11/11,
XL 12/13). Three missing direct names: ARG 0320, OR 0434, XHLLI 0501.
ARG and OR are historical synonyms, not missing machine operations.
XHLLI shares HLLI's encoding; missing spelling in DAS.
PANDA XSFM is missing while MIDAS spelling SFM exists in DAS.
EXTEND 0123 is recognized; named EXTEND suboperations such as CVTDBO
and XBLT are missing from the lookup. They are descriptor words, not
normal CPU instructions; a correct implementation needs separate
encoding/relocation rules. MIDAS ERJMP/ERCAL are OS-specific dispatch
aliases, not generic hardware operations. No encoding mismatch among
recognized direct comparison candidates was established.

DAS -B/-K represent the DAIMOS integer base, NOT exact PDP-6/KA10 ISA
selection. JFFO is allowed, early floating-point forms are rejected;
nonzero AC on IBP/XCT is rejected. Default accepts a union including
KI double float, KL EXTEND/G-floating and KS I/O/privileged aliases.
.DIRECTIVE KL10 validates spelling but does not choose a full CPU
legality matrix. DAIMOS object support includes ADDR30, GIW, OWGBP;
correct execution and section model must be validated independently.
The comparison does not imply support for all processor generations.

## RAM and implementation implications

DAS native symbol records: 19 scratch words, 16 name words (4 chars per
word) and 3 metadata words. Native cache: 7 x 21 modeled words + 64
hash heads, bounded spill-backed working set. Long names up to 63 ASCII
characters are a correctness requirement. Historical compact SIXBIT/
SQUOZE records are not a drop-in replacement; do not truncate/hash-only
compare symbols. Historical tables grow resident memory with input;
DAS trades scratch seeks/transfers for bounded residence. Its resident
optimizer is deliberately omitted, host optimizer enabled.

Last documented matched native build (2026-12-01, not this dirty snapshot):
DAS launcher 1405, DAS1 16727, DAS2 15122 total words including 1024
stack each. DAS1 is 343 words above 16384; phase image limits 034000 and
031000 octal still fail. Physical transient EXEC peak is unverified.
Source line counts and file sizes cannot substitute for measured image
or process size, and historical fixed symbol-table allocations alone
cannot be compared with the total DAS process.

Most promising RAM-first work: inspect native image map and generated
code, preserve bounded external storage; evaluate 7-bit scratch-name
packing (five chars per word), short/long exact name representations,
phase-specific temporary lifetimes, compact token/opcode groups, and
MIDAS-like reuse of initialization storage if it lowers actual peak.
Do not trade correctness or identifier length for RAM. Avoid a general
FAIL-style one-pass rewrite unless measured scratch-backed fixups beat
current two phases at equal RAM; forward references and optimizing
relocation/layout remain essential. Keep the existing hard gates.

Further comparison needs a shared semantic corpus, full CPU and
subopcode oracle, native historical executables on matching emulators,
resident image and peak words, instruction counts, scratch I/O counts,
common relocation/output normalization, and output correctness checks.
No new runtime benchmarks or independent native assembler acceptance
are claimed. Missing names are feature/compatibility findings unless a
DAIMOS contract demonstrates an actual bug.
