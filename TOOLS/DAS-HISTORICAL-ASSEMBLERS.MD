# Historical PDP-6 and PDP-10 assembler comparison

Historical source comparison, not a proposal for a new dialect or current build contract.

## Source comparison and storage design

Historical record: Historical PDP-6/PDP-10 assembler implementation comparison, V1.

### Scope and reproducibility

Static source comparison, 2026-12-06. The objective is smaller native DAS
resident images and working memory, then execution speed. This is not a
proposal to replace GAS syntax or add historical dialect compatibility.
No DAS code, installation, or acceptance threshold was changed.

Reference collection: `~/git/assembler-reference-20261206-v1/`.
`assembler-sources-v1/REPOSITORIES-v1.tsv` pins 18 external checkouts and
the existing DAS and PDP-6 emulator checkouts. `MANIFEST-v1.tsv` identifies
128 extracted files, including supporting documents and duplicate versions,
by original path and raw/CRLF-normalized SHA-256. `DAS-WORKTREE-v1.diff`
preserves the uncommitted DAS changes relative to c48ba8ed7f6c133ffa50587a97f9dec2c326341.
The DAS reference is the working tree, not the clean commit alone.

### Reference implementations

| Family | Reference (relative to collection root) | Main file LF count | Status |
| --- | --- | ---: | --- |
| MIDAS X35 | nts/syseng/midas.x35 | 5578 | reconstructed |
| MIDAS X40 | nts/syseng/midas.x40 | 6197 | reconstructed |
| MIDAS X50 | nts/syseng/midas.x50 | 6530 | reconstructed |
| MIDAS 73 | its/src/midas/midas.73 | 8242 | reconstructed |
| MIDAS 108 | its-vault/files/syseng/midas.108 | 10030 | archived source |
| MIDAS 324 | its/src/midas/midas.324 | 13506 | archived source |
| MIDAS 458 | its/src/midas/midas.458 | 12012 | archived source |
| MACRO 50(272) | tenex/deccusps/macro.mac | 5141 | truncated at REQU0, not complete |
| MACRO 50(334) | tenex/cusps/macro.mac | 10571 | BBN changes, 1975 |
| MACRO 53A(1152) | its/src/decsys/macro.mac | 14531 | 1979 |
| MACRO 53B(1247) | assembler-sources-v1/tops10-tapes/extracted-704-v1/macro.mac | 15300 | DEC TOPS-10 7.04 distribution |
| MACRO 53B(1252) | panda/files/sources/macro.mac | 15354 | 1988 base, 2005 Panda changes |
| FAIL 11 | its-vault/files/sail/fail.143 | 12827 | 1975 |
| FAIL 12 | tenex/cusps/fail.fai | 13788 | TENEX archive |
| FAIL 12 | its/src/sail/fail.200 | 13906 | changes through 1985 |
| AS6 | ../pdp6/tools/as6.c | 2410 | modern host C cross-assembler |
| DAS | ../das/das.c | 13716 | native/host shared source |

Counts include comments, conditional and target-specific code and are not
executable sizes. The MIDAS archive includes versions 308, 323, 332, 343,
352, 400, 412, 421, 433, 455, 458 and SAIL variants, including incomplete
MIDAS.333 (no ST/ES labels detected). These are not independent designs.
Panda FAIL and ITS FAIL.200 differ only in CRLF and terminal NUL padding;
Panda MIDAS and MIDAS.458 have one additional internal textual difference
in the FASAT area plus terminal padding. Preserve source bytes unchanged.
PDP-6/pdp6-programs contains MIDAS binaries and a disassembly, not a
verified original source. MACRO-6 original source is not located.

The TOPS-10 MACRO source was extracted with simh/simtools BACKUP from
`tops10-tapes/mandatory/cuspbinsrc_2of2_bb-fp63b-sb.tap`; original tape hash,
directory name, extractor commit and command are recorded in
`TOPS10-TAPE-PROVENANCE-v1.txt`. The TOPS-10 wrapper and TOPS-20AN archives
are principally tape/disk distributions; their presence is not proof of a
separate implementation. The WAITS monitor repositories were checked out,
but no separate FAIL source was found by filename in their checked trees.
The original FAIL source is present in the ITS, TENEX and Panda archives.

### Implementation comparison

#### MACRO: sorted compact symbol table, two source passes

50(334) `SRCH`/`INSERT` (lines 10030/10053), 53A `SRCH`/`INSERT`
(13805/13836), 53B(1247) (14565/14598), Panda (14619/14652) implement
the same general structure. Symbol search halves the search stride over
sorted entries; insertion shifts entries with BLT. A typical entry is
two words: SIXBIT name and flags,,18-bit value. Full 36-bit values and
special external relocation need additional cells. Permanent opcode
lookup also has a separately selected hash implementation (OPHSH).
PSECT and universal search add scope and import semantics. Literal
handling is at STOLIT; pass 1 counts, pass 2 can compare stored words.
The 50(272) partial file cannot establish the complete implementation.

This favors dense resident data and cheap lookup, but insertion can move
many words. Directly moving a scratch-backed DAS table on every insertion
would be a poor trade on early disk/drum hardware. Do not copy the six-
character identity restriction. Native DAS requires exact 63-byte names.

#### MIDAS: open-addressed compact symbol table, shared assembly engine

X35/X40/X50 and 73 use two full words and a separate packed halfword
per entry: ST plus 3RDWRD. X35 lines 3253 onward implement hash, linear
probing, wraparound and lookup of block levels. Lines 5550-5553 define
the two-word array and packed third halfword. X35 default SMK=03177
(1663 entries), implying 4158 words for these arrays alone. Reconstruction
status and build switches matter; this is not a measured image size.
X35 also compacts macro storage (lines 1223 onward). X40/X50 comments
explicitly flag potentially broken reconstructed build options.

108 and later complete inspected versions use three full words (ST at
9169 in 108, 12397 in 324, 10896 in 458). The 458 ES routine (2911)
has an immediate-match fast path then probes by WPSTE and tracks deleted
slots and block shadowing; the earlier 108 ES routine starts at 2203.
458 PS1/PS2 (4434/4443) use the same ASSEM1 engine; ordinary assembly
defaults to two passes with optional one-pass mode. The table, literal
and macro areas can move as capacity grows; initialization areas can
be reused. Normal 458 symbol-table default 2707 decimal entries implies
8121 words before other state; other configurations select other sizes.
The source's leading .SYMTAB directive configures assembly of MIDAS
itself, not necessarily the runtime table for every target.

#### FAIL: one pass, hash chains and forward fixups

FAIL.200 documents its tables at lines 1070-1151. User symbols, opcodes,
macros and literal pointers have separate hash tables; HASH is 101
decimal. Entries contain a SIXBIT name and halfword link. A normal user
entry has five words (name, link, flags/block, value or fixup chain,
relocation flags or Polish fixup chain); ordinary opcodes may use two.
SRC1/SRC2 search chains. GFST allocates free storage. CCFIX (6517 onward)
and PFIX (7048 onward) resolve forward references and recycle storage;
unresolved expressions may emit loader fixups. Macro text encodes
argument references in the definition itself. FAIL's own manual (ITS
doc/sail/fail.manual, 1011-1032) explains its speed/storage tradeoff:
one pass saves re-reading but requires additional storage. This is not
an automatically superior architecture for DAS's resident-memory goal.
DXR must be fully resolved; DOBJ/DLINK has a distinct relocation contract.

#### AS6: modern host baseline, not a native historical implementation

AS6 uses a 4000-entry fixed host symbol array, linear lookup (findsym,
445), SIXBIT names, heap-allocated expression ASTs and literal lists.
main (1840) assembles twice via a temporary source stream and writes
DEC REL. Its smaller C source is useful for studying syntax, expression
and emission boundaries, not evidence that it fits a 16K PDP-6 process.
Its fixed table, linear lookup and fixed a.tmp pathname should not be
imported into DAS.

#### DAS working tree baseline

Normal DXR uses separate sequential DAS1/DAS2 phases linked by DASIR3;
native optimizer excluded, host supports optional optimization. DAS
emits DXR or DOBJ, with exact 63-character identity and bounded resident
scratch stores. In das.c 1889-1953: 64 native hash heads, seven direct
cache slots, 1536 parser-work words, 32 input-buffer words; each symbol
scratch record has 3 metadata + 16 name words (four 9-bit slots per word,
seven significant ASCII bits each). Cache-slot modeled cost is 21
words. The fixed modeled total is 1779 words, not complete process RAM.
sym_hash, sym_record_pack/unpack (3025-3069), find_sym_hashed and
add_sym_hashed (3262 onward) use scratch-linked chains with exact name
comparison. Long identifiers must not be replaced by hash-only identity.
Literal lookup (4046 onward) scans all text records, unpacks and
recalculates image size; add_lit_text deduplicates before appending.
For many unique literals this produces quadratic total scan work.

Latest documented native measurements in DAS STATUS.md are from
2026-12-01, not a fresh measurement of the dirty 2026-12-05 source:
DAS1 process 16727 words, DAS2 15122, driver 1405. The 16384-word
process gate was not met by DAS1 (343-word excess), and the strict image
gates remain open. No concurrent EXEC physical peak is certified.

### Candidate experiments, in memory-first order

1. Study phase-live storage, shared parser/dispatch and compact native
   opcode representation before adding caches. MIDAS shares ASSEM1 and
   reuses initialization/macro areas. DAS already separates its phases;
   compare emitted native code and liveness rather than source line
   totals. Keep host optimizer and public language semantics unchanged.
2. Measure exact-name storage with packed 7-bit text (five characters
   per word). A 63-character name needs 13 words instead of 16, so a
   fixed record with the existing three metadata words would be 16
   instead of 19. This saves three scratch words per record (15.8%) and
   potentially cache/temporary words if actually represented packed in
   RAM; merely changing scratch packing does not guarantee RAM savings.
   Consider variable-length records only after measuring length
   distributions and designing checked offsets, namespace markers,
   cache lookup and phase versioning. The existing ordinal-reference
   chain cannot just be reused as a variable-length offset chain.
3. Study numeric literal identity and relocation tags from MIDAS
   CONTAB/CONBIT and MACRO STOLIT. A minimal candidate is to persist
   literal image word count and offset in the record and avoid decoding
   unrelated bodies. A bounded disk-backed index may reduce the scan
   cost, but must beat the RAM/code-size cost and preserve forward
   references, SET snapshots, local scope and relocation distinctions.
   Keep numeric/text identities distinct unless proved equivalent.
4. Evaluate FAIL-style compact fixup records for existing forward
   assignment and relocation paths, not a wholesale one-pass rewrite.
   Source-order visibility, multiple assignments, nested literal
   references and relocatable expressions must remain correct. A
   single-pass experiment needs independently measured memory and I/O.

Acceptance for any candidate: measure image/BSS/stack and physical peak
separately, retain strict 034000/031000 image and 040000 process gates,
compare DXR/DOBJ output, count symbol/literal scratch accesses and
execution instructions on PDP-6 models. Tests belong in the testkit,
not this documentation repository. Do not claim improvement from an
unbuilt static proposal. Historical sources may carry redistribution
restrictions: use them for study, not unreviewed verbatim transplantation.

### Limitations

This is a static architectural comparison, not a measured cross-assembler
benchmark. No historical assembler was built or executed. MACRO-6 source
and earliest complete MACRO-10 remain open archival questions. No new DAS
compiler or assembler bug has been reproduced; no implementation change
was justified. Full Git history and all OS tape submodules were not
downloaded: checkouts are shallow, with separate source/tape repositories
and precise commit provenance. Further historical version-level studies
should distinguish true changes from duplicates and partial scans.
