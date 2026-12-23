# DAS native overlays and scratch storage

The current native DAS is one process with six overlays and one fixed window. Its matching bundle is `/OPTION/BASE/LIBEXEC/DAS/DOVL`; older DOVL01 and DOVL02 identities are rejected by the current loader. The host assembler retains separate DAS and DAS2 phases using DASCTX; DASLIN is the expanded line stream. See `das/DAS.SIXMD` for the current interface and limits, and [PRODUCTION-SOURCE-NAMES.MD](PRODUCTION-SOURCE-NAMES.MD) for the later format and name migration.

## Shared OVLPACK utility (2026-12-14)

The host-side C OVLPACK utility in daimos-tools replaces the former
DAS Python packer. It uses parameterized manifest/window symbols and
preserves the current DOVL format, order, protected tails, checksums,
SHA-256-derived identity and exact resident relink check. Payloads
are streamed; the complete directory occupies at most 68 words.
The existing DAS and experimental DSH build recipes invoke the
installed utility, including the static and chained dynamic variants.

With the current DAS input-option sources, the original and new
packers produce byte-identical placeholders, all six linked overlay
images/maps, manifest and DOVL. A fresh DAS build without the script
produces the same resident DXR and 39641-word bundle, with the
10048-word window and 14336-word rounded allocation. Two matched
static/dynamic fixture pairs and all 15 original negative controls
pass. The three fresh experimental DSH builds fail at the resident
link with undefined dsh_parse_reader, before packing. The retained
DOVL02 DSH evidence predates the accepted DOVL format and is not a
current format comparison.

The host utility and its Unix manual are installed. The native
OVLPACK command interface, DOBJ symbol/manifest integration, native
MAKE and full self-hosting remain open. OVLPACK.SIXMD is a draft
and is not installed.

### Common packing core and native word I/O (2026-12-15)

The shared ovlpack-core.c implements DXR layout admission, payload
checksums, stream directory construction, payload copy and identity
hashing, bundle checks and exact resident relink comparison. Unix
container I/O and native descriptor I/O are separate adapters. The
native adapter reuses nd_read_exact, nd_write_exact and nd_seek.
Operations stream in 64-word blocks, using one payload buffer and
two buffers for exact image comparison, independent of bundle size.
No new format, verification policy or loader changes.

The host regression reproduces the old Python reference for all six
DAS overlays, manifest and DOVL. The fresh native DAS cross-build
has an identical resident DXR and 39641-word bundle with the same
14336-word allocation. Static/dynamic window tests and all 15
existing negative controls pass.

A KCC-built test program in a real 256K PDP-6 DAIMOS guest packs
65-word and 5-word overlays in reversed stream order, with a
32-word protected tail for the first overlay. The 82-word DOVL
is byte-identical to the host reference, including identity
055352744064. Bundle readback, altered-payload refusal and exact
resident relink comparison pass. The root is CLEAN after HALT.
Test-only MAPSEED supplies the host map octets and generated
layout constants; it is not a production map format. Native
DOBJ symbol lookup, manifest object output and CLI are still open.
The existing host installation was not changed.

### Native fixed-base symbol export and identity arithmetic

SIXBIT text maps cannot preserve lowercase symbols. Native DAIMOS
DLINK now supports -E FILE with a nonzero fixed link base. It emits
an ordinary DOBJ1 containing only absolute definitions (no sections,
relocations or entry). This reuses the existing object symbol
encoding, including case-sensitive ASCII names and full 36-bit
constants. Subsequent fixed-base overlay links import the object
through the ordinary DOBJ input path; no new map format or native
text-map import parser is required.

A KCC-built native DLINK in a 256K PDP-6 guest exports a resident
with case-distinct names and a wide absolute constant, then links
an overlay at octal 0400. Resident DXR, absolute DOBJ and overlay
DXR are byte-identical to independent host references. Relocatable
export and exact input/output path collisions are refused without
creating output or modifying the input. All six probes, including
HALT, pass on CLEAN D6FS. The source-linked SHA-256 identity tests
also pass 44 vectors on PDP-6 and KA10 (KCC/GCC, eleven lengths each).
No changes to the DOVL format or overlay loader. Native OVLPACK
still needs its word-stream backend and symbol-object integration.


### Hosted ILP32 OVLPACK qualification (2026-12-23)

The ARMv7-local change 4aade80 is retained in main by merge e04dbca.
Hosted OVLPACK stores full 36-bit words and identity values in a 64-bit
type, widens the left half before shifting and uses matching numeric
parsing and format conversions. The native core retains unsigned long
(one 36-bit PDP-10 word); SHA-256 compression remains 32-bit arithmetic.
No on-disk format, loader or verification policy changes.

DAIMOS-testkit e382145 extends the existing host and target identity
regression and allows the existing host packer/relink test to run
without a guest boot. On Charybdis and ARMv7, 11/11 host and 44/44
PDP-6/KA10 KCC/GCC identity vectors pass on each host. The 82-word
DOVL construction and exact resident relink verification pass on both,
with byte-identical DOVL and manifest and identity 055352744064.
The corrected x86-64 packer also reproduces the previous x86-64 DOVL,
manifest and both overlays byte for byte. Native OVLPACK core object
compilation passes without warnings; the full guest I/O test was not
rerun. The Charybdis and ARMv7 common-tools builds pass with -Werror
and install with zero compiler warnings.

The records below describe the successive historical experiments, not alternative currently supported formats or installation instructions.

## Single image reference and region analysis

Historical record: DAS single-image reference and native overlay region analysis.

2026-12-06 v1

### Scope and reproducibility

This records completed static region analysis and a non-installable
single-image reference repair, not a working overlay loader. The baseline
was DAS c48ba8e with the existing dirty source (SHA256
2679ab2d71c740b4975e6e99213a4ffd50b671c2a1c26372209f100a764dcd5b).
The final source SHA256 is
484597cb8f0970596019799fd8a26cad940ad3a6c2b6fba968318a78bcdff21f.
Source snapshots, tool hashes, build commands, exact objects, maps,
graphs and test logs are retained at:
`/home/theseus/tmp/das-overlay-analysis-20261206-v1.aVf9Gc`.
The native build used the installed KCC and DLINK, KCC flags
-Pgnu99 -O -x=pdp6 -m=gas, host DAS -F -C, DLINK
--daimos-uuo-relax -b 020. No target execution is implied.

### Single-image repair

The existing das_native.c all-in-one build was broken: emission spill
members and bitmap routines were compiled only for DAS2, and the
internal IR reader only when the optimizer was enabled. Restore native
emission support to every native build with pass 2. Keep the private
inter-program DASIR3 export/import out of the single-image build.
The existing internal IR replay now retains one asmctx across layout and
emission. Native object mode is initialized, DOBJ writer selected, and
relocation scratch opened for DXR or DOBJ as appropriate. Repetition
scratch is closed when the expansion stack has unwound; symbols,
literals and internal IR survive the transition. No phase EXEC or
DASIR3 transfer is needed in this reference.

The target `make native-single-reference-v1` builds an oversized
non-installable DXR and full DAS label map. Ordinary native builds
remain the original three images. The experimental image must not be
deployed before overlay and physical-memory acceptance.

### Static native memory measurements

Decimal 36-bit words, with the historical 1024-word stack reservation.

| Image | Initialized image | BSS | Stack | Total |
| --- | ---: | ---: | ---: | ---: |
| Launcher | 378 | 0 | 1024 | 1402 |
| DAS1 | 16333 | 839 | 1024 | 18196 |
| DAS2 | 14177 | 641 | 1024 | 15842 |
| Single reference | 21147 | 971 | 1024 | 23142 |

The preexisting DAS1 process exceeds 16384 by 1812 words.
Single reference exceeds it by 6758 words. These are not physical
high-water results and omit additional kernel-side/rounding costs.
All four final DXRs pass format validation. The final reference label
map is unchanged by the subsequent host-phase1 guard correction.

### Map-based graph

The testkit analyzer
`daimos-testkit/tools/das-overlay-regions-20261206-v1.py` combines
original KCC assembly, optimized DAS -L symbol offsets and DOBJ
section counts. It reports named address spans, named data/code
references and static PUSHJ/JRST transfer edges. It verifies all
section words are accounted for. The spans can include local tables,
compiler helper code and implicit literals; they are not individually
isolated function sizes. The graph is not a dynamic call or liveness
proof. Six indirect/unclassified PUSHJ sites remain to audit.

| Object | TEXT | DATA | BSS | Named regions | Reference edges |
| --- | ---: | ---: | ---: | ---: | ---: |
| DAS1 | 16160 | 5 | 839 | 227 | 697 |
| DAS2 | 14004 | 5 | 641 | 210 | 582 |
| Single | 20974 | 5 | 971 | 274 | 919 |

The native phase images have 137 same-named text regions, spanning
8018 and 7608 words respectively. Same name does not imply identical
machine code. Static named-reference closure in the single image:

| Root(s) | Text span words |
| --- | ---: |
| pass1_file | 14979 |
| Additional resolve_forward_assignments region | 215 |
| pass2_ir + fill_literals | 12067 |
| output_finish + output_finish_object | 1817 |
| Layout/emission shared closure | 7992 |

A naive complete-layout overlay alone, plus measured other initialized
words (173), BSS (971) and stack (1024), would already model 17147
words, 763 above the cap even before resident orchestration outside
that closure and loader/rounding overhead. It is not a viable split.
Closure sizes are estimates on the current monolithic compiler output;
relinking/partitioning can change code and literal allocation.

The source expansion functions pass1_file, pass1_rept_body,
pass1_macro_invoke and pass1_iter_body contain recursive paths. Cutting
macro/repetition invocation and capture roots from the layout graph
excludes 1536 named-span words, but cannot simply evict their callers.
Avoid overlay switching on every ordinary source statement. A resident
continuation/dispatcher with safe return points or explicit frame
resumption is required. Cold macro/iteration processing is a candidate,
as are post-layout resolution and final output. Share only genuinely
necessary resident code; duplicated disk code is acceptable if RAM
or execution cost improves. Do not equate 7992 shared closure words
with an unconditional resident-core requirement.

### Static data lifetime inventory

The single reference BSS consists of 317 words asmctx, 232 include-path
storage, 65 repetition record, 64 each for include line, line, temp,
output buffer and phase/literal line, 36 file slots and one mode word.
Total 971. DATA is five words. Persistent asmctx includes symbol
heads/cache, literal store, locations, entry and relocation state.
The macro expansion stack, include paths and repetition scratch cease
to be needed when pass1_file returns; the repetition record remains
used by internal IR decoding. The 64-word output queue and literal
line buffer must not alias while emitting. The source callback
pointers and recursive frames require audit before any eviction.
Do not place persistent scratch file handles or symbol state in a
replaceable code window. These are static lifetime observations, not
an instrumented maximum-stack or full alias proof.

### Qualification

The testkit directory
`tests/validation/das-single-reference-20261206-v1` compiles the actual
native C with host mock monitor word-file I/O and independently compiles
the frozen phase pair. The two paths produce byte-identical output in
26 cells: six source families (simple, macro/repetition, forward
assignment, literals, sections, 600-symbol source) times ASCII7/S6REC
times DXR/DOBJ, plus two DOBJ3 WORD36 cells. Successful output leaves
no private scratch files. The first fixture iterations incorrectly
omitted the S6REC type field and used decimal 8 for an octal BLOCK
operand; the final fixtures correct both. No guest or target memory
claim follows from the host mock.

Host fast DAS suite passes on the repaired reference source. Frozen
24-extra-opcode and native literal-buffer, scratch-path and phase-name
checks pass on both baseline and candidate. The historical v1882
host-compiled phase1 membership check exposed an existing invalid
obj_extended access in a configuration without that member; guard the
reset exactly as the member declaration is guarded. All 390 membership
rows now pass. The older v1877 frozen nonbase oracle still fails on
ADJBP (expected base, actual nonbase) on both baseline and candidate;
v144 intentionally changed the strict profile (see
GCC-PDP6-DAS-ENCODING.MD#base-encoding). Do not reinterpret that
historical oracle as a current CPU-policy acceptance gate. Current
policy oracle reconciliation remains open.

The full historical regression matrix, native guest bootstrap, physical
RAM/stack trace, overlay runtime, linker overlay layout and actual
performance are not accepted. No production installation or commit.

## Stage partition

Historical record: DAS native stage partition V1.

2026-12-06

### Completed scope

The native single-image reference now uses a resident job/context and
four explicit sequential stage entry functions: layout, output preparation
(including forward resolution), emission, and finalization. The resident
orchestrator owns the output FILE lifetime, failure deletion and scratch
cleanup. Source expansion returns completely before output preparation.
The native stage build uses the same source, context layout and CLI as
the direct native reference. Stage modules share persistent FILE slots,
symbol/literal/IR state, mode flags and buffers. Resident shared routines
use external linkage only in the stage build; standard-library spellings
are privately prefixed. All overlay payloads are immutable TEXT only.

KCC retains many transitively unreachable static function bodies in a
translation unit. Merely exporting a different entry produced 20K-word
objects. Explicit source stage guards select the required transitive
functions. The guards were initially derived by conservative identifier
reachability in preprocessed C and checked by KCC, independent linking
and host differential tests. This is a source-level partition, not a
general linker GC or a compiler fix; future dependency changes need to
maintain the guards. No compiler or kernel change.

Remove optimizer-only operand fields and preparsing when the native
optimizer is disabled; use the existing phase1 membership tables in the
layout-only stage without changing persistent context ABI. The old
host/legacy native/direct builds remain available. Native phase2
shrinks by 82 initialized words relative to the preceding baseline.

### Final build

`make native-overlay-objects-v1` builds a resident image with placeholder
manifest and four DOBJ stage objects. `make native-overlay-check-v1`
runs the existing strict DOVL01 packer gate. It currently MUST fail,
because layout does not fit. No final executable or installable bundle
is emitted. The ordinary native target and installed command are
unchanged. Use a fresh versioned native build directory for changed
window size or toolchain inputs.

All counts are decimal 36-bit words, measured with KCC -Pgnu99 -O
-x=pdp6 -m=gas, DAS -F -C and DLINK at fixed logical addresses.

| Component | TEXT | DATA | BSS |
| --- | ---: | ---: | ---: |
| Resident stage | 1776 | 17 | 12747 |
| Layout | 14098 | 0 | 0 |
| Output preparation | 1903 | 0 | 0 |
| Encoding | 11643 | 0 | 0 |
| Finalization | 1559 | 0 | 0 |

BSS includes the 11776-word reserved overlay window and 971 words of
persistent state/buffers. Fully linked resident: 2410 image words,
12747 BSS, 1024 reserved stack, 16 low logical words = 16197 before
rounding, 16384 rounded. This is a static upper-bound planning window,
not a physical RAM acceptance result: it leaves no allocated page
for additional attributable kernel/transient costs. Layout exceeds
the window by 2322 words; encoding fits by 133. Reserving one
additional 1024-word page would reduce the planning window to 10752;
layout would exceed it by 3346 and encoding by 891. Rebalance using
physical measurements, not by relaxing the 16K gate.

All four final overlays individually link against the same resident
map and pass DXR validation with TEXT only, no DATA/BSS and zero
runtime relocation bits. Their analysis DXRs are not runnable
standalone executables. The complete packer rejects layout length
14098 outside capacity 11776, as intended.

| Existing native image | Initialized image | BSS | Stack-inclusive words |
| --- | ---: | ---: | ---: |
| Launcher | 378 | 0 | 1402 |
| DAS1 | 16333 | 839 | 18196 |
| DAS2 | 14095 | 641 | 15760 |
| Direct single-image reference | 21132 | 971 | 23127 |

### Qualification

The testkit directory
tests/validation/das-stage-reference-20261206-v1 compiles the original
native phase pair, direct native reference and all five new stage
translation units with a host monitor and stage-dispatch mock.
All 26 DXR/DOBJ/DOBJ3 cells are byte-identical across the three
paths (52 comparisons). ASCII7 and S6REC, macro/iterator, forward
assignment, literals, sections and 600-symbol source are covered.
Successful scratch cleanup passes. The host mock keeps stage code
simultaneously mapped; this is not target overlay execution.

Host fast DAS regression suite passes. Final KCC builds for legacy
native and direct reference, resident placeholder and four stages
succeed. DXR validation passes; complete bundle size gate fails
intentionally. Numeric native diagnostic line codes can move with
source changes; the full native diagnostic/negative matrix is not
yet qualified. No new native guest run, performance, stack or
physical high-water measurement. The previously accepted loader
itself remains unchanged; no installation or commit.

Evidence:
/home/theseus/tmp/das-segment-20261206-v1.rmPRLI
Final native build: final-native-v1.
Host differential evidence: HOME/tmp/das-stage-reference-20261206-v1.dT90jd.
Baseline source SHA256: 484597cb8f0970596019799fd8a26cad940ad3a6c2b6fba968318a78bcdff21f.
Final source SHA256: 7c130b06562d7e0490b9f0d57beef93b68d768c72a5917520c868999b766d5f1.

### Next partition decision

The hot path must not reload the layout overlay for every source
statement. Source closure analysis identifies cold macro materialization,
macro argument/definition parsing, repetition-end scan, iterator
materialization and iteration-value processing as candidates. Their
recursive callers and all live pointers must be audited. Prefer
grouped, coarse calls that return to resident code; if a child overlay
is needed while a parent continuation is live, reload and verify the
parent before returning to its saved PC, or terminate on failed restore.
The existing V1 loader deliberately rejects such nested calls; a
separate bounded child-return design and fault tests would be needed.
Do not enable it implicitly or allow an overwritten code/data pointer
to escape. Do not remove macro semantics or reduce supported limits
merely to satisfy the size gate. Further shared-table and native parser
compaction are also candidates.

## Initial fixed address loader

Historical record: DAS fixed-address overlay loader V1.

2026-12-06

### Completed scope

A standalone, process-private overlay loader and host packer have been
implemented in DAS. The loader is not yet linked into the production
assembler. There is one fixed logical window, reserved in resident BSS.
All overlay calls return to resident code before another overlay may
replace the window. No EXEC chaining, second full staging window, new
syscall, kernel code or new DXR/DOBJ format is required for overlay loading.
The ordinary process remains a private, uncompressed DXR2 image.

Source: das_overlay_v1.c, das_overlay_v1.h, das_overlay_pack_v1.py in DAS.
Build object with make native-overlay-loader-v1. The loader has no
installation target. Existing native DAS1/DAS2 builds and user-facing
manual behavior remain unchanged.

### DOVL01 word-file contract

All offsets/counts are decimal quantities encoded in 36-bit words;
LH and RH are 18-bit fields. Bundle is a native word file, not a DXR.
Host representation is canonical little-endian uint64 per word.

| Word | Meaning |
| --- | --- |
| 0 | SIXBIT DOVL01 (445766542021 octal) |
| 1 | Build identity, 36-bit truncation of SHA-256 of resident map and bundle contents |
| 2 | Logical overlay base,,window capacity |
| 3 | Number of overlays,,total file words |
| 4 + 4*i | Payload file offset for overlay i |
| 5 + 4*i | Payload word count |
| 6 + 4*i | Entry offset within payload |
| 7 + 4*i | 36-bit payload checksum |

Records use zero-based overlay IDs, 1..16 overlays, nonempty contiguous
payloads in the order of directory records. The total bundle is bounded
by 0777777 words; each payload fits the reserved window. There are no
runtime relocations: each input DOBJ is linked by DLINK at the exported
logical window address, with resident symbols from the initial map.
V1 requires TEXT-only overlay images (no DATA/BSS), --pure, no runtime
DXR relocation bits, and an in-range entry. The packer checks exact
DXR2 word count and TEXT extent before extracting payloads. --pure
detects definite TEXT writes only; it is not a proof of arbitrary
indirect accesses. Overlay code is trusted, not sandboxed.

The resident manifest is the same header and directory as the file.
First link with a zero-filled manifest of the exact final size. The
packer verifies that the window belongs to BSS, no other exported
resident symbol overlaps it, the resident has fixed logical origin 020
and a private uncompressed DXR2 representation, and the static rounded
user extent (origin + image + BSS + 1024 stack, rounded to 02000 words)
is at most 040000. The final resident must be relinked with the generated
manifest, then verified with --verify-bundle: every exported address,
every word outside the manifest (including relocation map and headers)
and the exact new manifest are checked. Manifest/window storage must
also be kept disjoint from unexported resident state by the source
layout; the probe uses a real 7168-word array.

Integrity is a non-cryptographic modulo-2^36 rotate/XOR/add checksum
(initial 1; rotate left 5, XOR word, add octal 010001). Neither the
checksum nor the truncated build identity authenticates malicious
input. Use trusted installed bundles. The loader compares disk header
and selected directory records against the resident manifest and holds
one read-only descriptor open across calls. Full provider lifetime
and mutation/rename/unlink behavior still require dedicated guest
tests; modification of a selected payload is checked again on reload.

### Runtime lifecycle

State is five words: manifest pointer, window pointer, descriptor,
active ID+1 (zero means invalid), busy flag. Initialize with
DAS_OVERLAY_INIT_V1. Open verifies actual logical window address,
capacity, header and file length. Before a replacement, verify the
directory entry, bounds and seek. Then invalidate the old active ID.
Read directly into the reserved window in bounded chunks (at most
128 words per call), tolerating positive short reads. Verify payload
checksum before publishing the new ID. On short EOF, invalid count,
I/O error or mismatch after overwrite, no active entry is published.
Pre-write failures can leave the verified former overlay active.
On the same active ID, avoid rereading the file. The caller must not
retain a pointer into evicted code or immutable data. No overlay may
mutate its own code or call a new overlay while a return into the
window is live. Recursive open, call and close are rejected while busy.
Resident code may be called normally from an overlay; overlay-to-overlay
calls need explicit resident safe points/continuations, not raw pointers.

KCC generates an indirect PUSHJ through the logical word address.
The target probe exercises a resident callback, repeated call/cache,
replacement, persistent state and rejection of nested replacement/open/
close. V1 assumes the existing single-threaded user execution model;
no asynchronous user-level callback is permitted during loading.

### Measured sizes and acceptance

Decimal 36-bit words. Loader DOBJ: 429 TEXT, zero DATA/BSS. Runtime
state 5 words, trusted manifest 4 + 4 per overlay. The maximum-window
guest test uses 3 overlays, 16 manifest words and one 7168-word BSS
window. It has 804 initialized image words, 7169 BSS words, 1024
reserved stack words and 16 low logical words: 9013 total before
rounding, 9216 rounded. These are static reservation calculations,
not measured process physical high-water or attributed kernel RAM.

The final bundle is 7205 words. Overlay C occupies the complete
7168-word window, entry offset 7164. The other overlays are separately
KCC-compiled C routines. A, A, B, C, A produce the expected sequence
of persistent data and return values. The test deliberately attempts
invalid ID and recursive loader operations.

- Actual loader C with host mock monitor: short reads, cache, wrong
  magic/identity/length, malformed records, invalid ID, busy state,
  EOF/I/O/invalid-count failure, checksum mismatch and cleanup: PASS.
- Host packer: rejects DATA, BSS, oversized overlay, changed resident
  code, moved resident symbol and corrupted bundle (6/6 PASS).
- PDP-6 SIMH, actual KCC-generated loader and overlays, test-only
  monitor word-file fixture: good full-window execution and 5 negative
  cases (6/6 PASS). The fixture's external backing is simulated by
  words outside the tested user extent; this is not physical RAM proof.
- Complete clean DAIMOS 5ddb81d35269e24a7506a15e7c0d57d9ff178f29 guest
  built without changing any size gate: real file I/O and overlay
  execution including complete-window load PASS, STATUS:0. 256K
  simulator configuration includes OS and other processes; it is not
  the assembler's memory budget.
- Current dirty DAIMOS build is blocked independently by DSH image
  036571 exceeding the existing 036000 image ceiling. No limit was
  relaxed and no DSH source was changed. The clean worktree is a
  separate accepted-revision test, not qualification of current DAIMOS.

The initial standalone CPU fixture mistakenly enabled DAIMOS UUO
relaxation while using mock veneers; correcting the test link to use
ordinary calls resolved it. Real guest links retain UUO relaxation.
No change to the linker or compiler was necessary.

Tests: daimos-testkit/tests/validation/das-overlay-loader-20261206-v1
(build-v1.sh, host-run-v1.sh, cpu-run-v1.py, packer-negative-v1.py,
guest-run-v1.sh). Evidence retained in
/home/theseus/tmp/das-overlay-loader-20261206-v1.eRD8A7.
Final clean guest: build-v3/guest-v1/run/results.tsv and report.md.
CPU fixture: cpu-build-v3. DSH failure: build-v1/guest-v1/build.log.

### Remaining scope

The real assembler is still the oversized single-image reference.
Integrate the loader via safe resident stage boundaries. Extract
layout/emission/finalization code by source-level separation and
actual KCC/DAS/DLINK maps; do not assume the previous 7168-word
window alone can hold the full layout closure. Reduce the layout
working set or introduce explicit continuation boundaries before
enabling the actual DAS overlay build. Preserve GAS/DXR/DOBJ and
the old installation until byte-equivalence and native 16K physical
peak (including transitions, staging and kernel allocations) pass.
Native overlay optimization, current guest rerun, asynchronous
preemption/compaction/swap tests, backing-lifetime fault tests and
full assembler regression are still open. No installation or commit.

## Native overlay assembler

Historical record: DAS native overlay assembler V2.

2026-12-06

### Completed scope

A runnable experimental DAS executable and DOVL01 word-file bundle
now build from the repository. The native process has one resident job
and asmctx, one fixed logical BSS overlay window, four sequential
stages and one cold layout child. No phase EXEC, second window, new
kernel syscall or runtime relocation. The ordinary installed DAS
launcher/phase pair is unchanged. This is native functional acceptance
on a clean DAIMOS reference, not production or physical RAM acceptance.

Build with make native-overlay-bundle-v2 PREFIX=$PDP10_PREFIX.
The versioned output directory is printed by the target. It contains
das-overlay-v2.dxr, the map and overlays/DOVL01. The packer verifies
the static 16K gate, pure fixed-base TEXT payloads, and exact resident
relink. Failed attempts publish no executable/bundle pair. Default
window 11424 words; object directory incorporates the capacity.
The experimental executable opens the matching trusted word file at
/OPTION/BASE/LIBEXEC/DAS/DOVL01. No install rule was added.

### Layout cut and call contract

Layout keeps opcode/macro detection, ordinary line processing and
recursive source traversal. The cold leaf handles macro definitions,
invocation preparation after successful lookup, whole-body macro
materialization, skipped macro bodies, repetition capture/end scanning,
iterator specifications and value traversal, and iterator substitution.
The no-backslash iterator fast path copies the line locally. Ordinary
non-macro, non-iterator statements do not switch overlays. Literal
emission is now part of the final stage; the location consistency
check still follows literal emission before output finalization.

All cold-call blocks are typed stack structures. Source reader state,
FILE table, line buffers, symbol and literal state remain resident
or on the live stack. The three source-reader callbacks (ASCII7,
S6REC and word input) are resident so cold body capture does not
invoke overwritten parent text. Cold code is a leaf with respect to
overlay switching, not necessarily with respect to ordinary C calls.

The explicit das_overlay_child_v1 API permits exactly one live parent
and one leaf child. Ordinary call/open/close still reject a busy loader.
Before returning into the parent, reload and verify its original image
if the child replaced or invalidated it. On a pre-write child error,
the already active parent can remain published. On failed restore,
print OVL and terminate with status 126; never return into a partially
overwritten window. Do not retain pointers into evicted text/constants.
No general arbitrary nested-call support or asynchronous callback
support is claimed. The loader assumes trusted installed code.

### Measured sizes

Decimal 36-bit words, KCC -Pgnu99 -O -x=pdp6 -m=gas, DAS -F -C,
DLINK fixed logical origin 020.

| Component | TEXT | DATA | BSS |
| --- | ---: | ---: | ---: |
| Resident stage | 2076 | 17 | 12395 |
| Loader object | 517 | 0 | 0 |
| Layout | 11292 | 0 | 0 |
| Preparation | 1903 | 0 | 0 |
| Encoding | 11280 | 0 | 0 |
| Finalization | 9068 | 0 | 0 |
| Cold layout | 6390 | 0 | 0 |

Manifest 24 words; bundle 39957 words; window starts at 007315
(octal), capacity 11424. All five overlays fit. Linked executable
2802 initialized words + 971 persistent BSS words + 11424 window +
1024 reserved stack + 16 low logical words = 16237 before rounding,
16384 after rounding. Largest payload has 132 unused window words.
The rounded extent leaves no spare page for attributable kernel
allocations. Physical RAM acceptance, actual stack and transition
high-water are NOT established. No swap/paging exemption.

Legacy native DAS1 now has 16384 initialized words (+51 relative
to the preceding split) and 18247 including BSS and reserved stack.
Direct reference has 21187 initialized words (+55), 971 BSS and
1024 stack. DAS2 remains 14095 initialized, 641 BSS, 1024 stack.
Legacy size regressions are not accepted as production improvements.

### Qualification

- Seven actual PDP-6 SIMH loader CPU fixture cases pass, including
  full-window child replacement, rejected recursive/ordinary calls,
  corrupt payload/directory/header, truncation and deliberately
  corrupted parent backing after the initial transfer (exit 126).
  The CPU fixture uses a mock monitor, not DAIMOS file I/O.
- Legacy host loader failure/publication tests pass with new mock
  exit/writechar veneers. Host fast regression and SIXMD check pass.
- The six separate native translation units with host monitor and
  dispatch mock match the frozen legacy phases and direct reference
  in all 26 cells (52 byte comparisons), including successful scratch
  cleanup. The mock cannot prove replacement or physical memory.
- Clean DAIMOS 5ddb81d3 full guest, actual native overlay load and
  execution with real filesystem I/O: five assembly cells and five
  independent word-for-word file comparisons pass (STATUS:0).
  SIMPLE ASCII7 DXR, MACROS S6REC DXR, LITERALS ASCII7 DOBJ,
  FORWARD S6REC DOBJ, WORD36 S6REC DOBJ3. Writable /TEMP works on
  this reference. The independently rebuilt repository executable
  and bundle are byte-identical to the guest-tested pair.
- No current dirty-DAIMOS guest qualification, full negative
  assembler matrix, worst-depth stack or physical memory trace.
  The previous dirty build was blocked by the DSH image gate.
  That checkout was not changed or qualified here.

Tests: daimos-testkit/tests/validation/das-overlay-child-20261206-v1
and das-overlay-assembler-20261206-v1. The latter includes host
differential, independent fixture generation and guest comparison.
The guest runner accepts OVERLAY_EXE, OVERLAY_BUNDLE, FIXTURES and
WORK explicitly. Existing loader test remains compatible.

### Remaining work

First obtain physical attribution and stack traces, then reduce
both hot overlays and resident state to leave sufficient headroom
(ideally at least one additional 1024-word page, subject to measured
kernel cost). Measure reload counts, disk words and execution time:
cold macro/iterator calls replace and restore a large parent image;
literal-heavy and macro-heavy workload costs need qualification.
Do not enable default installation until the full 16K physical gate,
full native regression matrix, preemption, backing lifetime and
failure cleanup pass. No KCORE change, installation or commit.

Evidence:
/home/theseus/tmp/das-child-overlay-20261206-v1.FaNEQF
Final repository build:
/home/theseus/tmp/das-child-overlay-20261206-v1.FaNEQF/final-native-v2/overlay-v2-11424/bundle-v2.10lvvw
Guest results: candidate-v1/guest-v1/run/results.tsv.
Host differential: host-differential-v1.log.
Host fast: final-fast-v3.log.
CPU loader: cpu-v1.
Final source and image SHA256:
das.c: 057b1dde830b871062a67964ea9ccd8f7db366a0d2d0d1bf2bb8bcd2d887470c
das_native_runtime.h: bda1ecef6b608f3254a1b33ebe4a2dbd0e94ef2718ef668403a8e91f6e7aa464
das_overlay_v1.c: c952376e9327efcabd6606b82dfb2a4e5cfb4a3368b726561c6b555cc82294d0
das-overlay-v2.dxr: a5a02ab79851ad063cd7d88dd0c48ecd8c7a50e897dd733f86efdac8d61516b5
DOVL01: da36180b88b57194110a35a40220b25033d12e167d6ab5c2df444e0b4f1c24fe

## Physical memory and user budget

Historical record: DAS native overlay assembler V3: user budget and measured RAM.

2026-12-06

### Completed scope

The V3 experimental assembler retains one process, one persistent context,
five immutable overlay payloads and one replacement window. SET/EQU
assignment processing and SET-sensitive literal canonicalization now
belong to the cold leaf. The layout, encoding and finalization stages use
typed request blocks. The ordinary literal path is an exact copy if no
SET symbol has yet been defined in layout, or if completed layout had
no SET definitions at all. The staged context retains that whole-layout
fact separately from the replay's reset set_serial. Do not infer this
fact from the replay counter alone. Legacy native and host modes preserve
the original implementation. A cold-load failure must not be interpreted
as a failed literal canonicalization and silently use the original
spelling: the resident gate now terminates on such loader failures.
Fatal failure scratch-file deletion still needs qualification.

Build with make native-overlay-bundle-v3 PREFIX=$PDP10_PREFIX.
The versioned output directory contains das-overlay-v3.dxr and
overlays/DOVL01. The packer now accepts --max-user-words; generic
default stays 16384, V3 explicitly enforces 15360 at initial and
final link. V2 is rejected by the stricter gate. No production
installation or change to KCORE, DAIMOS mount configuration or syscalls.

### Static sizes

Decimal 36-bit words, same KCC/DAS/DLINK flags as V2.

| Component | V2 TEXT | V3 TEXT |
| --- | ---: | ---: |
| Resident stage | 2076 | 2076 |
| Loader object | 517 | 517 |
| Layout | 11292 | 10271 |
| Preparation | 1903 | 1905 |
| Encoding | 11280 | 10379 |
| Finalization | 9068 | 8562 |
| Cold | 6390 | 10004 |

All five overlays are TEXT only and fit a 10512-word window, 133 words
above largest payload. Bundle 41145 words; fixed logical base 007316.
Linked resident 2802 initialized + 972 persistent BSS + 10512 window +
1024 stack + 16 origin = 15326 logical words, rounded to 15360.
Legacy native and direct reference image sizes unchanged from V2.
The 15K gate reserves one allocation quantum for non-user costs.

### Physical allocation and stack evidence

DAIMOS PDP-6 vm_space_create rounds to 02000 words. proc_run allocates
a separate 0510-word (328 decimal) u-area, MM type 3, owner 01000+slot;
the user extent is MM type 1, owner slot. Therefore V2's directly
owned memory was 16712 words, exceeding 16384 before scratch storage.

On clean DAIMOS 5ddb81d3, the standard unmodified installed SIMH
guest passed five V3 assemblies and independent word-file comparisons
using a writable disk-backed /WORK test directory. Trace breakpoints
are after the actual MM insertion commit (verified against linked
machine words). Filter user-mode PC collisions by SIMH USER flag.
85 committed inserts, 318 rejected user PC hits; five 15360-word target
VMs, matching 328-word u-areas, no extra committed extent while target
slot 5 executed. This is measured allocation evidence, not merely
a DXR header calculation.

A separately built test-only SIMH from the working sims source
(264563e, with preexisting dirty CPU changes; exact source hash and
compiler command retained) adds a read-only observation hook at normal
instruction boundaries. It identifies the actual active DAS VM by the
resident manifest identity, samples AC17, and scans MM extents for
VM/u-area ownership. The installed simulator/source is unchanged.
The observer also scans at kernel boundaries, so transient descriptor
copies could conservatively overcount, not establish a general allocator
invariant. In this workload every observed owner peak is exactly 15688.
The independent committed-insert trace confirms no additional allocations
from that slot. Seven assemblies and independent comparisons passed;
101 committed inserts, 318 user-PC collisions filtered. No observer
bad flag. Maximum includes initial argv/env startup occupancy.

| Case | User stack words | User instruction boundaries |
| --- | ---: | ---: |
| SIMPLE ASCII7 DXR | 640 | 662870 |
| MACROS S6REC DXR | 569 | 5518309 |
| LITERALS ASCII7 DOBJ | 638 | 830317 |
| FORWARD S6REC DOBJ | 749 | 4092076 |
| WORD36 S6REC DOBJ3 | 572 | 617046 |
| SETMIX S6REC DXR | 753 | 4373269 |
| SETTEXT S6REC DXR | 753 | 4437618 |

Direct owner peak: 15360+328=15688 words. Remaining budget 696.
Max observed user stack 753/1024, free 271, post-startup growth 705.
The counts are normal instruction boundaries, not complete PDP-6
hardware cycle counts or a V2/V3 runtime comparison. These measurements
do not establish worst-depth nesting, all input sizes, async transitions,
or attribution of every shared preallocated kernel buffer.

### Critical backing constraint

Default FSTAB mounts MEMFS at /TEMP. DAS currently places private
scratch files next to its output, so that path can allocate actual
RAM for scratch and results. The prior V2 guest trace on /TEMP showed
1024-word MEMFS extent insertions (MM owner 011) while the assembler
ran. A single additional such chunk would exceed even the V3 remaining
696-word budget. This is not a cache accounting exemption. V3's measured
15K+u-area result is conditional on disk-backed scratch and output.
The /WORK directory was added only to private test media; no mount,
kernel or production policy was changed. Do not advertise unrestricted
16K acceptance, use RAM-disk spill as a loophole, or retire the legacy
installation yet. Design explicit disk-backed scratch policy, handle
RAM-backed output attribution separately, qualify worst-case input,
backing lifetime, preemption, swap/compaction and failures.

### Tests and reproducibility

34 host native differential cells, 68 byte comparisons, including
SETMIX/SETTEXT across ASCII7/S6REC and DXR/DOBJ. Initial mock failures
were stale window capacity and the mock restricting children to
layout only; corrected fixture, not assembler semantics. Host fast
suite and manual validation pass. Final repository build is byte
identical to tested candidate. Earlier attempt to reuse dirty guest
media failed during boot; fresh private builds pass. The initial
observer build incorrectly parsed shell backticks from the SIMH make
recipe; preserve shell recipe semantics for the successful build.

Testkit tests/validation/das-overlay-physical-20261206-v1 contains
trace-boot-v1.py, verify-trace-v1.py, stack-observer-v1.py, differential
runner, SET fixtures and strict static gate negative control. Existing
overlay guest runner accepts TRACE_MM=1, DAS_GUEST_OUTPUT_DIR=/WORK,
EXTRA_SET_CASES=1 and SIMH_PDP6 for independent observation. The
fixture preparer accepts EXTRA_SET_CASES=1. Use clean DAIMOS reference
and fresh build/media for each run. Current dirty DAIMOS checkout was
not qualified. No installation or commit.

Evidence:
/home/theseus/tmp/das-physical-20261206-v1.5q47XI
Final bundle:
/home/theseus/tmp/das-physical-20261206-v1.5q47XI/final-native-v3/overlay-v3-10512/bundle-v3.eI6M1K
Unmodified SIMH disk guest: candidate-guest-v1/guest-v1/run/.
Instrumented guest: stack-guest-v1/guest-v1/run/.
Stack verification: stack-verify-v1.log.
Host differential: host-test-v3.log; host fast: final-fast-v3.log.
Final SHA256:
das.c: 8adeca5cfa0f33c3fe77a04c63bb8c1d0880492ea33f6ceb1d59950a73486454
das_native_runtime.h: a18817bec417e68802a25a9feb54c98cf17b81e3c0b921b16ed7c3b1d481692b
das_overlay_pack_v1.py: cf26e4e7d0486685646a049176b740ca0d273cbdcc44fd6601025a4045418dd1
das-overlay-v3.dxr: dc7d3f4248889497b93b1523fdcd002f13a77bb35d765d006a6f7b374983eb0b
DOVL01: dd2ebebc282015d9818a60f9dea5a43708df01ca7cf02b080f34da0865c38730

## Configurable scratch location

Historical record: DAS V4: configurable scratch location.

2026-12-06

### Completed scope

Experimental single-process native DAS now accepts -T directory,
then exported DAS_SCRATCH, then /SCRATCH. The selected path is
independent of input and output paths; missing, empty, non-directory,
overlong or unwritable locations fail. No implicit fallback or directory
creation. Counted SIXBIT startup environment records are read directly.
A startup-only overlay (stage 6, payload index 5) owns argument parsing,
scratch selection and store initialization. Existing layout/prepare/
emit/finish/cold payload indices remain unchanged.

The filesystem is deliberately not classified. Read-only TSFS can
supply executable, overlays and source; ordinary writable seekable
word files on other media supply scratch and output. User decision:
MEMFS is outside the minimum-RAM target (96K+ profiles); no special
MEMFS admission or accounting policy is added to DAS. The experimental
mount-provider check was discarded, not installed. No KCORE changes.

Scratch stems use D followed by six octal process-slot digits and one
file-kind letter (Y,T,P,R,O,M). Eight characters fit flat DTFS's
eleven-character bound. No private directory is needed. The stored
file kind is an integer rather than a pointer into evictable overlay
text. Live DAS process slots are distinct; a stale existing name is
refused and never intentionally truncated. Native OPEN lacks an
atomic exclusive-create flag: the STAT/OPEN sequence is not an
adversarial race guarantee. Concurrent native jobs and exceptional
cleanup remain to be qualified. Fatal assembler diagnostics now close
owned scratch stores through resident code; fatal loader restoration
failure and all possible output cleanup paths are not yet qualified.

Host DAS supports explicit -T and DAS_SCRATCH with the same precedence.
Configured spills use exclusive mkstemp and anonymous open/unlink
files; named host phase files are created in the configured directory.
The host cross-tool's unconfigured behavior stays unchanged to avoid
requiring /SCRATCH on Unix hosts. The legacy native phase pair is
unchanged and does not accept -T. DAS.SIXMD documents the distinction.

### Build and size

make native-overlay-bundle-v4 PREFIX=$PDP10_PREFIX

The strict 15360-word user-extent packer gate passes. Default window
10512 words. Decimal 36-bit words:

| Component | TEXT |
| --- | ---: |
| Resident stage | 1742 |
| Layout | 10271 |
| Preparation | 1905 |
| Encoding | 10379 |
| Finalization | 8562 |
| Cold | 10004 |
| Setup | 1136 |

All six overlays are TEXT-only; manifest 28 words. Bundle 42285
words, fixed logical window base 006604 octal. Linked image 2472
words, BSS 11484 (including window), reserved stack 1024, origin 16:
14996 logical words, rounded 15360. Compared with V3, linked image
and logical extent shrink by 330 words. Static user allocation plus
known 328-word U-area is 15688, but V4 physical high-water and stack
have not yet been remeasured. V3's measured values remain historical.

### Qualification

Final repository executable/bundle: strict packer/relink and DXR
validation pass. Clean DAIMOS 5ddb81d3 full guest, 13/13 targeted
probes pass: default, option, exported environment, override of invalid
environment by option; four independent exact word-file comparisons;
invalid environment, non-directory, empty option; clean /SCRATCH and
/WORK directory listings. No scratch files or failed output survived
these cases. Earlier same-stage candidate without the mount-provider
check passed all seven native assembly/reference comparisons. Host
configured DXR/DOBJ, precedence and cleanup passed; host fast suite
and SIXMD validation passed. Final native-source host mock passed 34 differential cells (68 byte
comparisons), explicit selection and stale-file preservation. Final
guest tests use the actual final build. A separate instrumented experimental
guest failed at login before DAS execution; it supplies no qualification.
The previous guest runner was edited while one earlier test was still
running, causing an extraneous shell error after its completed probes;
the final targeted runner and results are unaffected.

### Open

Actual TSFS-root with independent writable DTFS, simultaneous native
jobs, maximum nesting/stack, failure cleanup, and V4 physical
high-water and performance remain open. No production installation
or commit. No MEMFS-specific work item. Tests are in daimos-testkit
tests/validation/das-scratch-20261206-v1; the existing overlay guest
runner accepts EXTRA_SCRATCH_CASES=1 and SCRATCH_ONLY=1.

Evidence:
/home/theseus/tmp/das-scratch-20261206-v1.lDBY5X
Final bundle:
/home/theseus/tmp/das-scratch-20261206-v1.lDBY5X/final-native-v4/overlay-v4-10512/bundle-v4.231X1q
Guest results: guest-final-v4/guest-v1/run/results.tsv.
Host fast: host-fast-v4.log.
Final native differential: native-differential-final-v4.log.
Final SHA256:
das.c: 043d492349691aa5dd40bc3118bb1a990a97111250a1df5fb2790d84b28812da
das-overlay-v4.dxr: 442af0cd7aeec0eeeeeb8b65164c11cd4ef46e83ec53d5f828a1532ec1d7c26b
DOVL01: 1cd27dd7f7ec52b18f9e1e73ab19384e26c18e445bc803b5ef9be6eb58817f58

## Overlay acceptance

Historical record: DAS V5 overlay end acceptance.

2026-12-06. Scope: PDP-6 SIMH, D6FS, native DAS only. TSFS/DTFS
excluded explicitly; MEMFS not a minimum-memory target. Host DAS
phase-pair semantics unchanged. No non-SIMH guest qualification.

### Correctness repairs

V4 opened its overlay before closing inherited stdin/stdout.
Without inherited stdin, OPEN could return descriptor 0, which
setup closed. Both concurrent children failed. Release the two
unused stream slots before acquiring the overlay descriptor.
V4 also exhausted its reserved 1024-word stack at eight nested
macro invocations; separate tests reproduced include exhaustion.
Crash leftovers made subsequent scratch creation fail.

V5 uses a 25-entry explicit expansion frame array (400 words):
main file + eight include + eight macro + eight repetition levels.
A single buffered source reader suspends parent read-ahead by
rewinding only unread words and saves decoder state. Macro and
iterator metadata are bounded arrays. The resident FILE table
grows from 12 to 13 entries. Independent depth test scratch
directories prevent one failing case contaminating the next.
No supported nesting limit is reduced.

### Size (decimal 36-bit words)

Resident stage TEXT 1746; linked image 2476. BSS 11775 including
10400-word overlay window. Stack 1024, origin 16. Logical extent
15291; rounded user extent 15360. Separate U-area 328. Total
directly owned peak 15688; remaining 696 to 16384.
Overlay TEXT: layout 10111, prepare 1905, emit 10379, finish
8562, cold 10004, setup 1134. All overlay DATA/BSS zero.
DOVL01 42123 words, base 007433 octal, identity 211716421274 octal.

### Actual SIMH results

| Suite | Probes | Observed exits | Max stack |
| --- | ---: | ---: | ---: |
| Plain stress | 48/48 | - | - |
| Observed stress | 63/63 | 26 | 643 |
| Observed standard regression | 25/25 | 13 | 777 |
| Installed public command | 28/28 | 14 | 778 |

53 observed process exits, each VM 15360 and direct owned peak
15688, all bad=0. Stack includes startup. Max 778 leaves 246
reserved stack words. Instrumented SIMH is a private read-only
observer build; ordinary simulator also passes. Kernel maps are
byte-identical to the frozen clean DAIMOS 5ddb81d3 guest.
Combined 8 INCLUDE + 8 REPT + 8 macro levels, eight iterators,
18 conditionals, multiple REPT iterations, ASCII7/SIXBIT source
resumption, distinct simultaneous process slots, correct DXR/DOBJ
outputs, controlled depth errors and scratch cleanup passed.
The seven loader CPU tests pass including bad payload/header/
directory, truncation and failed parent restoration. These loader
tests exercise target machine instructions with a test monitor;
they are not full kernel filesystem fault injection.

### Build and installation

make native publishes das.dxr and DOVL01 after strict 15360-word
packer gate and manifest relink verification. The published pair
is byte-identical to the stress-tested V5 pair. DAIMOS D6FS root
packaging installs /OPTION/BASE/EXEC/DAS and the matching read-only
/OPTION/BASE/LIBEXEC/DAS/DOVL01; no native DAS1/DAS2 files. Guest
listing and ordinary PATH command passed. Fresh installation
runner performs actual boot build and compares the installed
build products against the accepted pair. The production source
packaging change is also in the current DAIMOS checkout; its
concurrent DSH changes were not part of this guest qualification.
Legacy native reference build targets and host DAS2 remain.
No shared prefix installation and no git commit by this task.

The native user manual and README describe the new implementation.
SIXMD validation passes. The installation guest used the previously
built manual; updated text was validated on the host, not reread
with MAN in the guest. The process-slot naming scheme is not an
atomic exclusive-create guarantee. Abrupt termination may leave
scratch files. Arbitrary backing mutation, all low-memory startup
and shared/transient allocation costs, compaction/swap and exhaustive
failure injection are not certified by these tests. No claim of
an unconditional global physical bound or measured performance
improvement; runtime profiling and further RAM reduction are
separate engineering tasks.

### Evidence

/home/theseus/tmp/das-acceptance-20261206-v1.9Vn4eJ
Plain stress: iterative-guest-v1/guest-v1/run/results.tsv
Observed stress: iterative-observed-v1/guest-v1/run/results.tsv
Observed regression: iterative-regression-v1/guest-v1/run/results.tsv
Installed command: install-v5/guest-v1/run/results.tsv
Each guest log is in its run/simh.log. Loader: loader-v1.log.
Production pair: native-publish-v1/das.dxr, native-publish-v1/DOVL01.
Testkit: tests/validation/das-acceptance-20261206-v1,
including install-run-v5.sh.
SHA256:
- das.c: aebbc1b5cc03baedaf10d878e19e2dfe0feb943509cab6e377f3757a0cfcf781
- das_native_runtime.h: fd1c47bf6023807616e0e28bf380c2868c2903d344970814bce9c5acf62586c1
- das.dxr: 872daeeaf6fb385848627c259c92a557799d75b82223518095044e8a350c2574
- DOVL01: 25c11778af6d0fb3775c8c028d71651ea951a8a6a4556d9be34ed35393e063e4

## Sequential overlay streaming

Historical record: DAS V8: sequential overlay streaming.

2026-12-06. Native PDP-6, SIMH/D6FS qualification only.
User requirement: prefer sequential overlay processing and fewer
backing accesses for both sequential-media suitability and D6FS.
No TSFS/DTFS tests.

### Format and loader

DOVL02 (magic 0445766542022 octal) has a four-word header followed
by inline four-word records and contiguous payloads. Logical IDs
and resident manifest layout are unchanged. Manifest records give
payload offset, length, entry offset and checksum; disk record
starts at payload offset minus four. Physical order is 5,0,1,2,3,4
(setup, layout, prepare, emit, finish, optional cold).
The packer verifies a permutation of all IDs, exact contiguous
extents, checksums, protected live tails and unchanged resident
addresses. Logical manifest is reconstructed in ID order.
DOVL01 remains the default legacy packer/loader reference mode.

Open checks the exact header and file length with SEEK_END.
Cursor is tracked per process; seek only when it is not at the
inline record. Recheck every loaded record against the trusted
manifest, including repeated loads. Invalidate cursor knowledge
before I/O; after full checked read set it to payload end.
A pre-payload failure retains the old valid image; a destructive
failure invalidates it. Failed parent restoration exits 126.
Short reads and full-window boundary retained. No cache or second
window. No claim of hostile authentication. The two initial seeks
retain exact length checking; do not remove without equivalent
safe descriptor-based validation.

### Actual overlay I/O

Read-only private SIMH observer matches resident manifest identity,
tracks the actual overlay descriptor per process slot, syscall
arguments and results. Handles both DLINK-relaxed inline UUOs and
the SEEK wrapper; records user instruction boundaries and actual
returned counts. Does not modify guest or installed simulator.
Only overlay file operations counted, not source/scratch/output.
Same frozen kernel maps, identical reference outputs.

| Workload | Loads | Cold calls | V7 seeks | V8 seeks | Read words (both) |
| --- | ---: | ---: | ---: | ---: | ---: |
| SIMPLE DXR | 5 | 0 | 11 | 2 | 32124 |
| MACROS DXR | 39 | 17 | 79 | 36 | 374368 |
| SETMIX DXR | 31 | 13 | 63 | 28 | 295653 |
| PUBLIC DXR | 5 | 0 | 11 | 2 | 32124 |
| PACKMIX DXR | 69 | 32 | 139 | 66 | 676348 |
| PACKMIX DOBJ | 69 | 32 | 139 | 66 | 676348 |
| Total | 218 | 94 | 442 | 200 | 2086965 |

Backward seeks 218 -> 100; summed backward logical file distance
5664398 -> 4021597 words. Read calls unchanged at 16702, all
per-load metadata checks retained. Simple execution after initial
positioning reads the five required payloads sequentially with
no further seek. No measured hardware tape motion or elapsed
speedup claim. Repeated cold calls dominate transfer volume.

### Size and qualification

V8 image 2483, BSS 11201, reserved stack 1024, origin 16:
14724 logical words, +7 vs V7. Window 10400, protected tail 272.
Rounded user VM 15360 + U-area 328 = 15688 directly owned words.
Max observed stack 778, no bad observation. 388 more logical
words required for next 14336-word VM boundary. Physical RAM
unchanged; accepted small logical increase for fewer seeks.
Bundle length unchanged 42132 words; base 005345 octal,
identity 564113037057 octal. All payload sizes unchanged.

V8 SIMH 63/63 plain stress (parallel, 8+8+8 mixed depth,
iterators, conditional/depth failures, cleanup), 21/21 installed
regression, 13/13 traced probes. V7 comparison 21/21 and 13/13.
Eight actual target SIMH loader CPU fault cases including
short reads, bad payload/header/record, truncation, full-window
boundary, and failed parent payload/record restoration.
Four host packer negative checks reject wrong permutation and
overlapping live tails. Legacy DOVL01 verification still passes.
Ten V8 exits in standard observed regression and six in traced
suite: peak 15688, max stack 778, bad=0. Final native pair exactly
matches tested V8 bytes. D6FS boot packaging changed to DOVL02;
manual validation passes. No changes to kernel code.
Clean 5ddb81d3 plus packaging; concurrent current DSH/GCC work
not qualified here. No commit or shared-prefix install.

Initial attempt to reboot already-used test media failed ?RT
before DAS; fresh images used. Initial I/O observer missed
relaxed UUOs; corrected observer used for all reported I/O.
Two prepared images initially lacked finished observer executables;
then booted fresh with completed observers. These attempts do
not contribute to qualification. Host and historical loader mode
retained; historical DOVL01 runners require frozen matching build.

### Next

Trace cold operation IDs, reduce reloads with compact shared
routines, phase fusion or bounded batching where semantics permit.
Maintain RAM priority and actual 16K bound, no extra cache.
Evaluate larger direct read requests against provider semantics
and concurrency only with SIMH/D6FS measurements.

### Evidence

/home/theseus/tmp/das-stream-20261206-v1.CsOHGN
io-comparison-v1.tsv; trace-v7, trace-v8 logs and results
baseline-guest-v1, candidate-guest-v1, stress-v8 guest results
loader-v2.log; order-negative and tail-negative logs
final-build-v8.log, final-native-v8
Testkit tests/validation/das-stream-20261206-v1:
io-observer-v2.py, measure-v1.py, guest-run-v1.sh,
guest-io-v2.sh, stress-v1.sh, loader-v2/
SHA256:
das.c: 174dec1890bb0124a7623a6f0b2f05cc354666a4daca3668d02a491306888fa6
das_overlay_v1.c: 125a581689613fc2d8633122bfcf6d3acd11aedc90f6a501e60498a33dc471f4
das_overlay_v1.h: f4b1dae579fd8195f3d661ad7ef237a580c3d273001cb81615595c160a1daa2d
das_overlay_pack_v1.py: 04b07fc24995fb7a7737e141a679ad10b63e9a158a0d6615611c078b60d25233
Makefile: 8660ebe8dc32d8787ac274756154ee00f13182c3e0e3ecc3f952e258531d040b
das.dxr: 2cd6ffad77a61906754969fb23df79db7ba2d62307e994e4b14e4e369326c0f0
DOVL02: a4252708ac88e82f00b73b42b0e13c5e5d035b8f3e1fe3770ce3701e4324ad13

## Dynamic window and chained stream

Historical record: DOVL02: explicit dynamic window contract (v31).

The shared das_overlay_pack_v1.py accepts --dynamic-window and
--manifest-symbol. Default static-BSS window and default manifest
symbol remain compatible with existing DAS and DSH builds. The on-disk
DOVL01/DOVL02 formats and the runtime loader are unchanged.

For dynamic windows derive the base from the matched fixed-base DXR2:
round_up_1024(020 + image_words + bss_words + 1024). This is the initial
EXEC BRK floor, including the stack. The manifest remains within the
resident image. Verify positive capacity, logical address bounds,
no resident symbol in the window, and the rounded end of the optional
window within the selected user budget (16K default). Link the payload
at exactly that base; the existing TEXT-only and relocation checks,
checksum and contiguous payload checks remain mandatory. A final
relink must preserve every address and all non-manifest words. With
multiple manifest regions, replace and verify each in its own relink
step; the verification does not permit unrelated manifest changes.

The packer is not a runtime allocator: the caller must check the actual
initial BRK matches the manifest base, reserve the region before any
ordinary heap allocation, and keep it valid through every live call.
No automatic dynamic-window behavior for existing applications.
The shared loader checks its supplied pointer/capacity against the
manifest, verifies disk header/length, record and checksum as before.

Testkit tests/validation/das-dynamic-window.py exercises
actual DAS/DLINK links of independent static and dynamic manifests,
with two verified staged relinks. Seven rejection cases: changed base,
wrong window mode, changed resident code, zero capacity, overflowing
capacity, rounded budget violation, too-small payload capacity. PASS.
Existing v30 DSH static pair re-verifies and fresh static build succeeds.
DSH v31 integrates the contract experimentally; see
USER/DSH-DYNAMIC-INTERACTIVE-20261207-V31.MD. No production DAS change,
install, or runtime loader modification; no actual tape motion result.

Evidence: HOME/tmp/das-dynamic-window-v31.ku5qi0eo and
HOME/tmp/dsh-dynamic-window-v31.F7D1Ea. The first toy fixture used an
unprefixed octal block count where a decimal count was intended; the
corrected 0o100 block passed. This was a fixture error, not a DAS bug.

### V32 chained stream extension

Optional DAS_OVL_CHAIN_V32 with DAS_OVL_STREAM_V2 supports two separately
verified DOVL02 segments on one descriptor. The combined length is
checked once, transition requires primary segment end and no live frame,
checks the second header, and uses segment-relative cursor plus absolute
origin for seeking. Caller guarantees distinct reserved live windows.
Non-chain loader path unchanged (DSH v31 artifacts byte-identical).
Host chain and original loader tests PASS. See USER/DSH-CHAINED-OVERLAYS-20261207-V32.MD
for measured guest I/O, memory, constraints and evidence.

## Canonical build replay (2026-12-14)

The current DAS checkout has no version-suffixed file or directory
names outside Git metadata, including ignored outputs. The old native
build and stale bytecode were preserved outside the checkout. A fresh
private host build, SIXMD validation and native resident/bundle build
pass. Six overlays, 10048-word window and 39616-word bundle; rounded
user extent 14336 words. Existing fast parser/input/DXR regression
passes. This is build and host qualification, not native guest or
physical peak measurement. No production installation.
