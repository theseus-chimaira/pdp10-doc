# D6 codec historical boot and runtime integration

These qualification records describe the earlier grouped codec and its boot and runtime integration. The later single-format block production cutover is documented in D6CODEC-PRODUCTION.MD. Do not treat earlier grouped-format acceptance as current release qualification.

The original DAIMOS-side design reports are retired from the live
source tree. Their exact bytes remain in DAIMOS commit
`bfab59f3e37b6a3d4224c11330bf194303763601`, under:

- `design/d6codec-full-distribution-v1371.md`
- `design/d6codec-fullboot-v1370.md`
- `design/d6codec-functional-runtime-v1369.md`
- `design/d6codec-kcore-link-v1368.md`
- `design/d6codec-stage1-geometry-v1364.md`
- `design/d6codec-stage1-inline-v1363.md`

These include the full v1368 linked RAM audit and v1370 cold-boot
report, beyond the summaries in this document. The current production
codec contract remains D6CODEC-PRODUCTION.MD.

## Grouped Stage-1 inline decoder

Original report: v1363: direct-linked grouped decoder for all five PDP-6 Stage-1 loaders

Date: 2026-11-08. Status: staged native loader-handoff prototype;
production D6LZ36 images are unchanged.

An audit of the real DSK, DRM, DTC, MTC and PTR Stage-1 code finds
that every loader already reads and stores the **complete** compressed
KINIT payload above the KINIT destination starting at octal 030000.
Stage-1 does not call the existing D6LZ36 resumable core between
input refills: the decoder is only invoked after all compressed
words have been staged. The old decoder was fixed at 000060 because
it is also used by the runtime VFS path, not because Stage-1 needs
resumability.

The smaller staged complete-buffer `d6codec_v053_decode` can instead
be linked and called at its real Stage-1 text address. There is no
decoder-copy BLT to the first 40 low-core words, no 230-word streaming
engine, and no 26-word continuation frame inside Stage-1. The runtime
VFS path still requires bounded source refills and a resumable codec.

The testkit v1363 generates alternate Stage-1 sources *without
editing production*, assembles original and grouped variants with
`das -F -K`, constructs proper read-in artifacts at load base 000060
and checks text/BSS footprints against the stack start at 020000.

| Loader | Original text | Grouped text | Increase | Staged BSS |
|---|---:|---:|---:|---:|
| DSK | 350 | 432 | +82 | 879 |
| DRM | 342 | 424 | +82 | 879 |
| DTC | 140 | 229 | +89 | 0 |
| MTC | 106 | 195 | +89 | 0 |
| PTR | 139 | 224 | +85 | 3 |

The DTC/MTC handoff copies the already-retained compressed length
from AC4 into AC2, then places the uncompressed length in AC4.
AC5 (entry address) and AC13 (output size) are saved across decoding.
PTR saves AC16 (entry). Existing KINIT entry and error behavior is
otherwise preserved. No new Stage-1 BSS is introduced.

Ten native PDP-6 simulations execute the actual generated handoff
code at address 000060: one valid grouped-literal KINIT transfer and
one invalid-control rejection per loader. All ten pass; the valid
cases also check destination value, KINIT stack address, and (for
DSK/DRM) the member count. Malformed input fails without publishing
or jumping into a partially decoded KINIT image.

The test-only native harness does not simulate physical disk, drum,
DECtape, magnetic tape or paper-tape transfers. Before production,
Stage-1 must validate source/output staging geometry prior to media
writes; all grouped KINIT/host producers, runtime VFS/EXEC/PURE/TSFS
consumers and five real Stage-0 boot paths need a synchronized
rebuild and regression acceptance. The production fixed D6LZ36
decoder, compressed images and permanent KCORE size remain unchanged.

### v1364 staged physical-memory preflight

The generated Stage-1 variants now enforce image plus stack reserve
and image plus compressed staging bounds against the configured
physical memory size **before writing payload words**. They add
zero BSS. Twelve native loader-guard tests plus the dedicated
geometry helper regression PASS. PTR also validates Tape 1's first
segment against the declared compressed total before the copy.
Details: `KERNEL/D6CODEC-INTEGRATION.MD#stage-1-physical-geometry`.

## Stage-1 physical geometry

Original report: v1364: PDP-6 boot Stage-1 physical-memory geometry checks

Date: 2026-11-08. Status: accepted test-only grouped Stage-1
implementation; production boot media and D6LZ36 remain unchanged.

### Configuration and admission rule

DAIMOS already defines `BOOT_CORE_WORDS` and
`KINIT_STACK_RESERVE_WORDS` during PDP-6 image production. Default
physical profiles are 32K (`0100000` octal) and 256K (`01000000`
octal), with `0400` words of KINIT stack reserve. The host image
builder checks these limits, but a Stage-1 reader also needs to
reject corrupt or forged lengths **before writing the payload**.

For a decoded KINIT length U, compressed length C, stack reserve S,
and installed memory size M, octal addresses and word counts must
satisfy both:

    030000 + U + S <= M
    030000 + U + C <= M

The first rule leaves at least the configured KINIT stack headroom;
the second guarantees the complete compressed input can reside
directly after the decoded output. Both are full-word PDP-6 checks;
individual 18-bit header lengths are insufficient. `C=0` supports
the existing raw/TSFS-hybrid boot paths. The old header magic,
entry-offset and media-mode checks remain independent.

The staged native assembler helper at
`system/stand/pdp6/common/stage1-geometry-v1364.inc` accepts
AC1=U, AC2=C, AC3=M and AC4=S, returning AC0=0 on acceptance
and -1 on refusal. Input ACs remain unchanged; there is no static
storage. All five generated Stage-1 alternatives call it before
the first payload copy. PTR also checks Tape 1's first segment
against the declared total compressed length *before* that copy.

### Validation and sizes

The testkit v1364 checks the native helper's exact/one-word-short
physical bounds, zero decoded length and register preservation. It
also executes the actual generated pre-write guard from each of five
loaders under both standard profiles (10 native tests), plus DTC
and PTR with 64K core and nondefault `02000`-word reserve (2 more).
All 12 generated native guards and the standalone helper PASS.

Relative to the previously tested v1363 grouped Stage-1 variants,
the v1364 preflight adds transient text words but **no BSS**:

| Loader | +text, 32K | +text, 256K | Added BSS |
|---|---:|---:|---:|
| DSK | 20 | 21 | 0 |
| DRM | 20 | 21 | 0 |
| DTC | 22 | 23 | 0 |
| MTC | 22 | 23 | 0 |
| PTR | 24 | 25 | 0 |

The test generator takes physical core words and stack reserve as
explicit octal parameters. Production integration must propagate
the build's configured values; it must not hard-code the profiles.

The generated Stage-1 images still fit below the 020000 stack origin
and are test artifacts only. There has been no full physical-device
boot using grouped KINIT, no production codec migration, and no
addition to permanently resident KCORE. Further acceptance requires
device read failures, actual boot/rollback tests, and the atomic
KINIT/VFS/EXEC/PURE/TSFS/host-producer format conversion.

### v1365: subsequent actual device boots

The staged grouped v1364 guarded loader and real linked full KINIT
image now PASS all five PDP-6 Stage-0/Stage-1 virtual-controller
boots to KINIT entry. The Type-136 tests also verify refusal of
an oversized header and malformed grouped control without entering
KINIT or writing 030000. See
`archived historical report (V1365)` for these results.
This is not production runtime activation.

## Grouped runtime integration

Original report: v1369: native grouped EXEC, PURE and TSFS integration tests

Date: 2026-11-08. Scope: test-only grouped DXR2 producer and actual
PDP-6 runtime functions linked with controlled VFS/VM providers.
Production compressed media and KCORE remain on D6LZ36.

The grouped runtime frontend from v1367 and the full-KCORE link
measurements from v1368 did not by themselves prove that real
EXEC/PURE/TSFS callers worked with grouped-format files. v1369
addresses those functional gaps before further size optimization.

### Executable production and metadata

`daimos-testkit/tests/validation/d6codec-runtime-exec-v1369`
contains a versioned grouped DXR2 writer that validates a real
uncompressed DXR1/DXR2 binary and preserves its entry, original
flags other than COMPRESSED, image length, BSS size, TX2 text count
and relocation bitmap. It verifies an independent grouped roundtrip
before publishing a new versioned file. It rejects precompressed
inputs and refuses overwriting the original or a legacy-named DXR.

The DXR compressed flag has **no codec identity bit**. D6LZ36 and
grouped DXR2 cannot coexist on production media under the current
format. Final conversion must replace the whole artifact set and
all consumers at once; no permanent dual-codec decoder is planned.

### Real EXEC and PURE native PDP-6 paths

The test uses unchanged production `exec_load_process` and an exact
extraction of `proc_swap_reload_pure` with the staged grouped VFS
adapter, plus deterministic filesystem and VM-allocation stubs.
Two real linked DXR test images PASS:

- An actual PDP-6 C89-compiled two-instruction executable is loaded
  and called in its decoded VM area; it returns octal 012345.
- A 390-word real tape MRES DXR is grouped to 379 compressed words
  and decoded through seven-word short VFS refills, with complete
  word-for-word output comparison.

Both ordinary and PURE-flagged EXEC pass. Evicted PURE text is
reloaded via the actual routine's trusted immutable backing path.
Malformed token and VFS provider failure cases return failure,
destroy the staged VM and refrain from publishing its entry or
attaching swap backing. Corrupt PURE reload is also rejected.
The PURE backing vnode unpacker is stubbed, so its filesystem and
mount lifetime are not demonstrated here.

### Real TSFS restart read/copy/free

The unchanged `tsfs_read_words` consumes a grouped restart extent
of 0400 octal decoded words encoded in 35 compressed words, below
the single-block 0176-word compressed bound. Native tests verify
correct read at logical offset 010, output copy and transient MM
allocation release. A malformed grouped control returns negative
and still frees the buffer without publishing invalid output.

Run:

    DAIMOS_REPO=/path/to/DAIMOS sh \
        tests/validation/d6codec-runtime-exec-v1369/run-v1369.sh

All v1369 tests PASS in native PDP-6 simulation. They are functional
tests of unchanged runtime code but NOT an end-to-end OS boot: real
VFS providers, VM allocation, PURE mount identity, filesystem media
and the complete KINIT/INIT/LOGIN lifecycle are not yet validated
with grouped streams. The v1368 +216/+256-word KCORE RAM overhead
is unchanged. The next gate is a coherent isolated grouped runtime
image and full cold boot, with nested provider stack measurements
and rollback, before considering any production format switch.

### v1370 subsequent full minimal-system cold boot

The complete grouped KCORE, all 27 re-linked MRES packages and an
actual DSK270/D6FS root now boot past KINIT into INIT, grouped
LOGIN and DSH. A grouped ECHO executable runs through the real
VFS/EXEC path and DSH exit returns to LOGIN. The test root has
15 nodes, not the full distribution. See
`archived historical report (V1370)`.

## Grouped full distribution

Original report: v1371: full normal DAIMOS D6FS distribution boots with grouped D6CODEC

Date: 2026-11-08. Status: **native PDP-6 full-distribution boot and
representative grouped command execution PASS**. This is test-only;
the production OS still uses D6LZ36.

The v1370 result proved a grouped KCORE, all 27 linked MRES packages,
the real Stage-0/Stage-1 KINIT boot and an interactive LOGIN/DSH/ECHO
run on a small 15-node D6FS test root. The new v1371 test uses the
**full normal D6FS_ROOT_ARGS manifest** from the current DAIMOS
boot Makefile, not a separately transcribed list of applications.

The current normal root has **29 directories, 237 files, 89 DXR
executable files and 148 binword files**. The 71 executable paths
that normally refer to `.d6lz.dxr` are all rebuilt using the
independently validated grouped DXR2 producer from the corresponding
uncompressed linked binaries. Each is decoded independently to
match its original 36-bit words; entry address, TX2 text metadata
and relocations are preserved. The other 18 DXRs (including INIT,
MOUNTALL and native toolchain bootstraps) remain uncompressed.
No D6LZ36 executable payload is allowed to remain in the imported
DXR list. All sources must exist and all filesystem paths must be
unique. A versioned inventory records a SHA-256 checksum for each
imported file.

The test separately stages the real native DAS executables,
KCC-supplied boot binaries and source/ABI tree, manuals, ASMUTILS
sources and configuration through normal Makefile dependencies.
Its auxiliary Makefile is parsed after the original, while all
outputs remain isolated below `$TMPDIR/d6codec-fulldist-v1371`.
The usual `mkdsk`, `mkd6fs`, `logstore` and `d6fsck` host utilities
construct the full four-member DSK270 root. It checks **CLEAN,
336 FCBs**. The 71 grouped executable artifacts occupy 904704
host bytes including their executable metadata.

### Native full-distribution acceptance

The v1371 runner repeats the v1370 full grouped KCORE/MRES cold-boot
test and independent old-kernel negative control before building
the complete root. It boots that root on native PDP-6 SIMH through
the real Type-760 Stage-0, Type-136 guarded grouped Stage-1, KINIT,
the grouped KCORE and all 27 matching MRES packages, and actual
DSK270/D6FS, VFS, INIT, LOGIN and grouped DSH.

Interactive ROOT authentication succeeds. The following normal
installed grouped commands execute, with guest output verified:

| Command | Acceptance evidence |
|---|---|
| ECHO V1371FULL | Standalone `V1371FULL` output line |
| LS /SYSTEM/EXEC | LOGIN, DSH, GREP, WC and MAKE file entries |
| CAT /CONFIG/FSTAB | Correct DAIMOS FSTAB text header |
| GREP MEMFS /CONFIG/FSTAB | `MEMFS:/TEMP:4096` line |
| WC /CONFIG/FSTAB | `3 7 55` result |
| STAT /SYSTEM/EXEC/DSH | Regular executable, mode 0555 |
| LS /OPTION/BASE/EXEC | DAS, DARC, DLINK, OBJDUMP, KCC entries |
| EXIT | INIT respawns LOGIN successfully |

The checks distinguish guest program output from terminal-echoed
input. The host keeps a pristine CLEAN root image and uses a
separate copy for each native boot, so interrupted/failed boot
transactions cannot contaminate subsequent filesystem checks.
All native v1371 command, login and respawn tests **PASS**.

### Reproduction and remaining work

Run from daimos-testkit:

    DAIMOS_REPO=/path/to/staged/DAIMOS sh \
      tests/validation/d6codec-fulldist-v1371/run-v1371.sh

The grouped KCORE remains the v1367 reserved-low-core variant,
previously measured as **+256 linked text words** versus D6LZ36;
no RAM/code-size optimization occurs in v1371. The production
runtime remains unchanged; the single compressed flag in DXR2
does not encode the codec and cannot support mixed formats.

Important remaining blockers: the uncompressed installed `D6LZ`
utility still creates legacy-format DXR streams, so it needs a
grouped-format replacement or removal in any atomic production
conversion. The native KCC/DAS binaries were listed but not
execution-tested by this regression. Real PURE eviction/reload,
swap, TSFS root/restart media, nested VFS/provider stack watermarks,
and injected device/media fault recovery require separate native
end-to-end tests before enabling a permanent grouped-format build.
