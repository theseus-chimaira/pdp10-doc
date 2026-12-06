# DAS fixed-address overlay loader V1
2026-12-06

## Completed scope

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

## DOVL01 word-file contract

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

## Runtime lifecycle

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

## Measured sizes and acceptance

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

## Remaining scope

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
