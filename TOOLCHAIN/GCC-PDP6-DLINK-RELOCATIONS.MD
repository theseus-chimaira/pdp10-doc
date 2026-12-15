# PDP-6 GCC: DLINK RELOCATIONS

Historical host assembler/linker research and qualification from 2026-12-05 to 2026-12-06. Original measurements, source identities and qualification scope are preserved. These are historical reports, not a current DAS or DLINK contract. See GCC-CLEANUP.MD, the current DAS documentation and later compiler qualification for subsequent changes.

<a id="lh18"></a>

## GCC PDP-6 G3c1: DXR relocation representability (v149)

The installed host DLINK is built from DAIMOS/tools/host/dlink.c
and dobj.c, not the retired standalone daimos-tools DOBJ1 source.
A clean -O2 host rebuild reproduced the installed binary SHA256
2caa083acf78091cdc20b44703ffa272503008a3996f9271c5126600feafb9c7.
The repair is in the integrated host and native DLINK sources.
DAS and GCC remain unchanged from v148c/v142d.

DOBJ1 supports independent RH18 and LH18 relocations. DXR2 has
only a right-half load-time relocation bit. Base-zero DXR links
previously lost relative LH18 fixups silently. Reject relative
LH18 when the host is emitting a DXR map, and in native DXR
output. Preserve fixed-base and absolute-symbol LH18, RH18
semantics, and the MRES-specific two-bit map implementation.

The current -R CLI writes a DXR companion before the MRES object.
A base-zero paired output requiring relative LH18 must now fail
rather than emit an invalid DXR. The previously accepted pair
was reproduced: its MRES map encoded both halves (code 3) but
its DXR map recorded only RH. No new MRES-only CLI or format is
introduced. A valid RH-only DXR/MRES pair is byte-identical.
The native source uses the existing failed-output cleanup path.

### Qualification

378 old/new link configurations: 3 integer ABI tags (untagged,
71, 72), 2 location sections, 3 halfword combinations, 7 target
classes (local and symbol TEXT/DATA/BSS plus absolute symbol),
and 3 bases (0, 020, 01000). Actual DAS objects and DARC members;
independent symbol resolution, layout, image and relocation
bitmap oracles. All 306 representable configurations produce
identical old/new bytes; 72 previously accepted unrepresentable
links are now rejected without creating an output. Three
fixed-base guest words compared on AAP and SIMH (6 comparisons).

Existing DOBJ/DARC/DLINK integration, 53 DOBJ1 consumer checks,
writer four accepted/six rejected kinds, 58 DOBJ3 checks,
negative RH18 displacement (six profiles) and positive overflow
guard pass. Relocated GCC driver test passes four architecture/ABI
links; the actual dlink search path resolves the private candidate.
80 optional archive configurations (base and PDP6, both ABIs)
pass independent linked-image replay and AAP/SIMH execution;
40 negative archive links rejected. All 20 archive hashes unchanged.
The 72 object hashes are inherited from v148c, not newly compiled.
Two source-bound ledgers are identical; ownership and inventory
audits pass (819 scripts, 673 special entries).

Initial test harness attempted an unsupported DAS CLI ABI flag;
the accepted matrix uses the actual .abi source directive.
Initial ledger expected negative archive logs at every optimization
level; corrected to the existing O0 negative test domain.

### Native storage

Native DLINK built with KCC and linked at 020, both images pass
DXR format validation. Old/new image 6727/6731 words, text
6726/6730, BSS 2803 unchanged. Process totals with the assumed
1024-word stack are 10554/10558 words. No native guest execution,
stack high-water, or cycle qualification. Native DAS1 remains
17639 words with its previous 1255-word excess over the 16K gate.

### G3c2 next: relocation producer identity

Confirmed separate DAS defect. A one-word TEXT followed by DATA
whose first word is ".word .-1" emits a LOCAL_RH18 TEXT relocation
with zero addend. Linking that object at 01000 followed by another
object containing three TEXT words places the first DATA word at
01004; the desired value is 01003, but DLINK receives and emits
01000. The same incorrect target occurs with MOVE, POINT and LH18
forms. Dot's original section identity must be retained across
displacement; review RH18/LH18 addend representability and packed
pointer metadata before changing serialization. This probe is
not repaired by the linker guard.

G3c1 closed only for the DXR LH18 boundary. G3c2 and subsequent
relocation/link review remain open; G4-G7 open. No production
installation or commit. No DAIMOS kernel changes.

Evidence: HOME/tmp/gcc-task-g3-reloc-v149.xMuYerb0.
PDP6-GCC-DLINK-LH18-REPLAY-20261205-V149.json
PDP6-GCC-DLINK-LH18-REBASE-20261205-V149.json

Candidate DLINK SHA256:
4ae1a2cc87ed4bad2cfde45b3255fb613dd98228c05619a7d0f83ddf101f0a35
Rebase SHA256:
6aed89d648547230e3ac5983ddb45324b809e65f7ba5c5f9dc39d7eb8a063fca
source_complete=false, deployment_ready=false.

### Host MRES-only output (2026-12-08, V123)

The qualified v338 host tool correctly rejected three DAIMOS boot rules
requesting an unrepresentable DXR alongside valid MRES. Host `-R package.dobj
-N symbol` without `-o` now explicitly requests only MRES, with optional
`-M` map and existing exports/imports/fold plan. DXR-only flags are rejected;
paired output retains strict DXR relocation validation. No format change.
Tape, MEMFS and D6FS package rules use MRES-only; valid diagnostic companions
for the other rules remain unchanged. Actual MRES and map bytes match the
old valid package outputs (391/1879/2423 words, 1/7/9 LH18 fixups), paired
DXR rejects, 15 package/option checks pass. Full GCC96K image builds with
source-built V123 and boots to DSH; 25 focused guest probes CLEAN. This
candidate is not installed; additional general linker regression/deployment
and legacy tape DXR diagnostic migration remain separate.

### Qualified deployment and complete package extent (V124/V126)

The V123 source-built candidate was independently checked with 126 MRES
outputs covering codes 0,1,2,3, 126 paired outputs, 378 DXR cases with 72
expected rejects and nine option/cleanup cases. Both V124 and V126 rebind
all 2700 qualified image/map pairs and 612 archive dependency links plus
two console links byte-identically. V124 installed atomically. V126 fixes
a separate inherited MRES writer extent flaw: image, map, headers and
export table must together fit the DOBJ DATA halfword. Without exports,
248343 image words fit; 248344 previously returned success with a corrupt
wrapper. Twelve boundary tests for 0/1/32 exports in both modes and the
old malformed-output control pass. V126 now installed, V338 and V124
backups retained; DXR rejection rules remain unchanged. Link-only audits
retain historical object/model identities, not new compiler evidence.
Tape diagnostic consumers read the valid MRES package rather than DXR;
reader129 valid packages and18 malformed mutations pass. Historical
physical replay requires original matching traces/builds. Current host
DLINK SHA256 89bf9d4e4e5acea3921642707c69a092f3717268061e0c77e24571aba310c302.

### DTFS/TSFS package output (2026-12-09, V127)

The DTFS/TSFS boot rule also requests MRES-only output (`-R`, `-N`,
`-M`, no `-o`). The KCC-generated combined provider contains LH18
fixups that a base-zero DXR cannot represent. The installed V126
linker correctly rejected the old paired-output recipe; no linker
or kernel code change is necessary. A fresh KCC package has 2981
image words, 7 BSS words, 6 exports and 10 LH18 fixups. Package and
map match the exact replay of the previously failing inputs.
The new testkit regression `tests/host/daimos-dtfs-mres-only-20261209-v127.py`
passes production linking, exact replay and paired DXR rejection.
Provider PC diagnostics use MRES package extents via the existing
reader rather than a base-zero DXR companion. Historical physical
replay remains unqualified. A full KCC minimal image build passes
the DTFS link and stops at the independent DSH image size limit.

<a id="word36-absolute"></a>

## GCC PDP-6 G3c3a: imported absolute WORD36 constants (v154)

### Correctness

The previous host and resident linkers routed imported absolute WORD36
anchors through address validation. This rejected valid full-width
constants, even though DOBJ3 supports anchor plus addend modulo 2**36.
The repaired paths use the full absolute symbol value. The host adds
the halves with carry; native DLINK uses target-word arithmetic.
Absolute values require no load-time relocation. RH18/LH18 and entry
address checks remain unchanged. Symbol maps preserve all 36 bits of
wide absolute values. Relative WORD36 requires a fixed nonzero base;
DXR and MRES cannot propagate a carry between halves.

Host -A remains an address-only import map; the defined-symbol map
can contain wide constants. No new object format, linker option or
compiler feature. DOBJ3 folding
and extended P10X1 links remain explicitly unsupported.

### Qualification

- 224 host DXR cases, 14 MRES cases, 136 old incorrect results and four
  invalid address/relative controls; all candidate cases pass. Seven
  anchor values, eight addends, four bases, object/archive provider,
  map/no-map and plain/folded assembler modes. MRES bitmap checked.
- 32 independent AAP/SIMH guest result comparisons pass.
- Resident linker source compiled with KCC, optimized and unoptimized,
  executed on PDP-6 with an independent file API harness. 112 positive
  cases and 20 negative cases pass; 64 old failures reproduced. Ordinary
  and short-read modes, full images and maps checked. This is not a
  booted DAIMOS execution of the installed executable. The harness
  required the current libc allocator and versioned memset implementation;
  initial incomplete link attempts were corrected before qualification.
- 378 LH18 cells pass, including the 72 required rejection cases;
  six guest comparisons and existing MRES companion checks pass.
  Historical LH18 fixtures retain their original assembler identity.
- DOBJ1/DOBJ2/DOBJ3, DAS WORD36, DOBJ/DARC/DLINK integration and
  relocated driver suites pass.
- Both BASE and PDP-6 optional archive suites pass 40 positive and 20
  negative configurations each. Independent reconstruction matches
  the new linked images and maps; actual PDP-6 execution passes.
  All 20 shipped archive hashes unchanged. 72 freshly compiled GCC
  objects byte-identical; 201 earlier linker fixture object hashes
  retained from v153 because the assembler is unchanged.
- 1398 previous dot/forward-assignment linked images reconstructed
  independently and byte-identical with v154. Two canonical rebases
  match and bind the actual driver, sources and tools. An earlier
  ledger comparison differed only in manual formatting; the final
  manual was validated and both canonical replays match.

Host DLINK rebuilt privately from source. Native executable
rebuilt independently and validated: 6760 image words, 2803 BSS,
10587 process words including the assumed 1024-word stack. Image
delta +29 words from v149/v153. No stack high-water or cycle claim.
DAS remains v153; size work deferred.

### Status

G3c3a closed in the bounded WORD36 absolute-constant scope.
Remaining G3c3: fold-plan remapping, relocation producer/consumer
inventory and ordinary/optional linker output modes. G4-G7 open.
No production installation, commit, physical hardware qualification or
booted native guest acceptance. source_complete=false,
deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-word36-v154.ZNRxwLRT.
Canonical ledger: PDP6-GCC-DLINK-WORD36-ABSOLUTE-REBASE-20261205-V154.json.
SHA256: 102baf8843a8b3d801c2dc38be8a65cfac59d6c9d5c2976c7dc0c2c643258ed2.

<a id="fold-addend"></a>

## GCC PDP-6 G3c3b: named TEXT relocation remapping (v155)

### Correctness

A named TEXT relocation formerly mapped the defining symbol first,
then added its displacement. Folding can remove intervening words
or map the destination into a different object, making that arithmetic
incorrect. The reproduced imported anchor+5 resolved to 01006,
whereas its equivalent local relocation resolved to 01004.

With an active fold plan, the host linker now combines the original
TEXT symbol offset and signed addend before applying the existing
text_address mapping. The section-end offset is permitted. Targets
outside the original TEXT section are rejected consistently with
local TEXT relocations. Ordinary links and non-TEXT relocations
retain their existing arithmetic. No new native memory or object
format requirements. DOBJ3 fold plans remain unsupported.

### Qualification

- 336 exact-image fold cases covering same/cross-object remapping,
  four defining symbol positions, seven target positions, LH/RH,
  three bases and symbol maps. 160 incorrect old results reproduced.
- 56 exact MRES package/bitmap cases; two out-of-range controls.
- 12 candidate AAP/SIMH result comparisons, including actual target
  dereferences, with old incorrect guest results reproduced.
- Existing P10FOLD/DLINK exact contract and v1141 local identity
  regression pass. The outdated zero-base paired LH/RH test now
  requires rejection, then verifies fixed-base fields and zero map.
- WORD36, LH18, DOBJ1/2/3, archive integration and relocated driver
  regressions pass. 80 positive archive cells and 40 negative links.
- 1398 previous linked images independently reconstructed unchanged,
  72 GCC-generated objects and 20 archive hashes unchanged.
  Two byte-identical source-bound acceptance ledgers.
- Native DLINK executable rebuilt byte-identically to v154.
  No native DAS changes or size optimization.

### Scope

G3c3b closes the named TEXT fold addend repair, not all relocation
and optional output coverage. Remaining producer/consumer inventory,
absolute import maps, optional image modes and G4-G7 remain open.
No production installation, commit or booted native guest acceptance.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-fold-v155.ktvg4o7p.
Ledger: PDP6-GCC-DLINK-FOLD-ADDEND-REBASE-20261205-V155.json.
SHA256: b94d0362c63bf5efad8baea09189ded7e2d85cee1fda9d754ce6e524bb41f6b4.

<a id="absolute-map"></a>

## GCC PDP-6 G3c3c1: absolute address import maps (v156)

### Correctness

Host DLINK -A remains an address-only import map, limited to 18-bit
values. The previous fscanf loop could silently stop on malformed
input and accept the valid prefix of a map. Numeric prefix conversion
also accepted trailing garbage and signed tokens.

The repaired parser consumes complete whitespace-delimited symbol
and unsigned octal address tokens, accepts names of 1 through 63
printable ASCII nonspace characters, and accumulates the address
with an explicit 18-bit limit. Invalid, missing, overlong or
non-ASCII tokens and input errors reject the entire link. Leading
zeroes, whitespace separators (including line breaks), an empty map,
and a final token without a newline remain valid. Duplicate symbols
remain rejected by the existing definition resolver. No 36-bit
absolute-map extension is introduced; DOBJ3 remains the full-width
constant transport. The host defined-symbol map may still contain
wide constants and is not universally an address-only import map.

### Qualification

- 240 valid-map configurations across RH18, LH18, paired halves
  and WORD36, five address values, three bases and four whitespace
  layouts. All original valid images and symbol maps agree.
- 20 exact MRES package cases, all PASS.
- 17 malformed controls, including oversized values and names,
  incomplete records, embedded NUL, non-ASCII, signed and invalid
  octal tokens, duplicate definitions. 12 old incorrect acceptances
  reproduced; all candidate cases reject without image or map.
- Empty and multiple maps, maximum name length and EOF controls PASS.
- Replayed v155 fold, v154 WORD36, v149 LH18, DOBJ1/2/3, DAS WORD36,
  standalone fold contract, v1141 local identity, relocated driver
  and integration suites PASS. Existing XIP v218 contract PASS.
- Both architecture archive suites: 80 positive cells and 40 negative
  links PASS. 1398 previous linked images, 72 GCC objects, and all
  20 archive hashes unchanged. Two byte-identical source-bound rebases.
- Native DLINK executable rebuilt byte-identically to v155; no
  native changes. DAS size optimization remains deferred.

### Scope

G3c3c1 closed in the bounded absolute-map scope. Optional output
modes (PURE, XIP, real-time) and UUO relaxation
still require complete producer/consumer review. The existing XIP
contract is replayed, not a complete cross-product qualification.
G4-G7 open. No production installation or commit.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-absmap-v156.dJs0pscj.
Ledger: PDP6-GCC-DLINK-ABSOLUTE-MAP-REBASE-20261205-V156.json.
SHA256: 0f17219939340f3e6a4de4f687c7c3629cb21099d81fc48ed82c870cf930d7ca.

<a id="dxr-limits"></a>

## GCC PDP-6 G3c3c2c: DXR image extent validation (v160a)

### Correctness

Host DLINK rejects a nonrepresentable 15-bit BSS count and a
fixed-base image plus BSS extending past the 18-bit address
space before opening the output. Native DLINK rejects an empty
stored image. Existing host empty-image rejection is preserved.

The final candidate retains large unmarked non-DAIMOS DXR2
images: the 0300000-word loader limit applies to native DLINK
and host mutable-compressible output, not ordinary host DXR2.
This preserves the existing DXRCHECK/DXRCONVERT interpretation
of the TEXT field for larger unmarked images. Maximum BSS is
077777; exclusive fixed-base extent endpoint is 01000000.
Host extended P10X output is unchanged.

### Qualification

120 host DXR boundary/policy cases, 30 old incorrect acceptances.
All accepted candidate images independently checked word-for-word
and with DXRCHECK. 33 XIP cases, four accepted, verify exact
04000-word raw output, 020 origin, 03760-word instruction limit,
entry, opcode restrictions and incompatible output options.
Native layout boundary checks use synthetic section counts;
small real file cases check flag combinations and empty images
in optimized/unoptimized builds and normal/short reads.

Previous paired UUO host and resident, PURE host and resident,
WORD36 host and resident, LH18, fold, absolute-map, DOBJ1/2/3,
driver, integration and XIP regressions pass. 80 positive archive
cases and 40 negative links pass. 1398 previous linked images,
72 GCC objects and 20 archive hashes unchanged.
Two byte-identical source-bound acceptance ledgers.
Host and native executable rebuilds byte-identical.

Native DLINK: 7050 image words (+3), BSS unchanged 2803,
estimated process 10877 including assumed 1024-word stack.

### Scope

G3c3c2c closes this bounded optional-output audit. The original
v160 host limit was too restrictive; v160a preserves large
legacy host output and all regression replays use v160a.
Native large-count tests exercise layout, not full-sized guest
file output. No booted-system or physical timing qualification.
G3c3d relocation producer/consumer inventory and G4-G7 open.
DAS size optimization deferred. No production install or commit.
source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-dxr-limits-v160.jTqwm7fd.
Ledger: PDP6-GCC-DLINK-DXR-LIMITS-REBASE-20261205-V160A.json.
SHA256: 5977f5aa74396b519aba11cd601fd94211c293f7f54e70a3c732b5308c4e84f8.
