## Raw overlapping 32K DSK bootstrap (V20261210.5 candidate)

The PDP-6 lowmem disk-root candidate supports a raw DAIMON stream whose
third word is `000000016000`. Its LH is zero (not compressed) and its
RH selects the alternate image origin 016000. The legacy third word
zero retains origin 030000; compressed streams retain their previous
format. The DSK Stage1 rejects other alternate origins and compressed
payloads with an alternate origin. Its temporary stack starts at 010000,
below both load windows. No disk descriptor or filesystem ABI changes.

The image prefix holds MINIT entries, padding for the conservative MRES
placement bound, and the initialized KCORE source. The KINIT entry saves
the bounded MINIT table on its bootstrap stack, then copies KCORE forward
from the higher source to its final low address. Source/destination may
overlap because the destination precedes the source. KCORE BSS is cleared
after the copy. Only after these operations may MM clear its extent table
and expose the contiguous free prefix above KCORE and the extent table.
KINIT text and MRES package sources remain above that prefix; MRES placement
and late reclamation otherwise retain their original semantics.

The candidate is selected explicitly by
`KINIT_OVERLAP_BOOT_V20261210_5=1` with PDP-6, LOWMEM, DSK, disk root,
and `BOOT_CORE_WORDS=0100000`. It is not a new default or a qualification
of tape/drum boot. The unchanged stack-safe image check remains mandatory.

Measured GCC candidate: image origin 016000, prefix end 044750, image
end 077100, stack reserve 0400. The preceding image end was 107611;
the new layout recovers 4425 decimal words, leaving 192 beyond the
reserved stack. KCORE is byte-identical to the preceding candidate
(fixed span 11303 words, end 026131); its strict 8K gate still fails.

Native PDP-6 SIMH reached `proc_boot_init`, `vm_enter_initial_user` and
executed the real INIT V1 banner at 32K on newly formatted D6FS media.
The instrumented image ended 077161, measured stack high-water 0337
(223 decimal words), and retained 33 stack words of margin. The legacy
030000 raw layout also reached INIT V1 at 64K. The repeatable test is
`daimos-testkit` validation `daimos-kinit-overlap-boot-v20261210_5.sh`;
it freshly builds INIT and uses disposable media for both cases. This
qualifies boot through first-user execution, not login/DSH or the complete
userspace inventory. Candidate and documentation remain unmerged.

### AUXSTORE conversion of explicit-zero DBOOT (v1194)

The one-member disposable auxiliary-drum precursor uses a clean
DBOOT D6FS descriptor with no bootstream, LOGSTORE or BADMAP blocks.
When `mkdsk` produces the v1192 explicit flag `1` in octal word
`020`, `mkauxstore --convert-dboot` now recognizes it alongside
historical flag `0`, but retains its strict exact-header check.
All other DBOOT metadata words must be zero before destructive
conversion. Unknown or high-bit flags, unrecognized layout metadata
and an incorrect D6FS base/size/superblock/tail are refused without
modifying the image. The original D6FS partition data survives a
successful AUXST1 conversion. Testkit v638/v636 cover positive,
legacy, dry-run, negative and immutable-failure cases.

## D6FSR2 explicit reserved-layout presence (v1192)

The historical SIXBIT `D6FSR2` DBOOT extension is retained for
existing disk images. Its reserved-region data uses octal words
`006` (magic), `007` (base/usable blocks), `010`/`011` (superblocks),
`012` (swap tail), `013` (bootstream blocks), `014`/`015`
(LOGSTORE start/blocks), and `016`/`017` (BADMAP start/blocks).
**Word `020` now carries the reserved-layout presence flag:**

- `0`: historical descriptor. Nonzero range fields retain the old
  explicit-layout interpretation; if all bootstream/LOGSTORE/BADMAP
  fields are zero, host readers retain the legacy inferred ranges.
- `1`: all ranges are explicitly encoded, including the valid case
  where the bootstream, LOGSTORE and BADMAP reservations are zero.
- All other 36-bit values are invalid; mixed flag values between
  members of the same root set are rejected.

`mkdsk --d6fs-layout` emits flag 1 for all newly created sets.
`mkd6fs`, `d6fsck`, and the KINIT BLOCKSET DBOOT decoder accept the
explicit-zero encoding without confusing it with a legacy image.
The old zero-flag image remains readable and the legacy warning is
retained for that historical case. This avoids unnecessary warnings
when formatting the transient auxiliary-drum D6FS precursor prior
to AUXSTORE conversion; AUXSTORE itself remains the filesystem-
independent backing layout. The v1192 daimos-testkit regression
checks explicit-zero, legacy, unknown/high-bit and mixed-member flags.

# PDP-6 STAGE1 COMPRESSED BOOT AND DSK/DRM DBOOT V1

STATUS: CURRENT IMPLEMENTATION SUMMARY.  SOURCE OF TRUTH:
`SYSTEM/STAND/PDP6/DSK/STAGE1.S`, `SYSTEM/STAND/PDP6/DRM/STAGE1.S`,
`SYSTEM/STAND/PDP6/DTC/STAGE1.S`, `SYSTEM/STAND/PDP6/MTC/STAGE1.S`,
`SYSTEM/STAND/PDP6/PTR/STAGE1.S`,
`SYSTEM/KERNEL/STORAGE/BLOCKSET_LAYOUT.H`, AND THE CURRENT DAIMOS `TOOLS/HOST`
BOOTSET IMAGE BUILDER.  THE OLD BOOTINFO HEADER IS NOT PART OF THE CURRENT ABI.

## BOOT PATH

The current production compressed-image contract is shared by all implemented
PDP-6 Stage1 transports.  DSK/DRM add DBOOT member discovery around it:

'''TEXT
STAGE0 PAPER TAPE/RIM PROXY
  -> DEVICE STAGE1 (DSK270, DRM236, DTC551, MTC516, OR PTR)
  -> DEVICE-SPECIFIC STREAM DISCOVERY/TRANSFER
  -> READ THE THREE-WORD COMPRESSED DAIMON STREAM HEADER
  -> STAGE THE BLOCK LZ/RLE PAYLOAD ABOVE THE FINAL UNCOMPRESSED IMAGE
  -> INSTALL THE COMMON 53-WORD BLOCK DECODER AT 000062
  -> EXPAND THE IMAGE DIRECTLY TO 030000
  -> ENTER KINIT AT 030000 + ENTRY_OFFSET
'''

`000020..000057` remains architectural PDP-6 low memory. Since v1961,
`000060..000061` is reserved for the KA10 unassigned-instruction trap.
On PDP-6, v1962 reuses those cells for the APR shadow and idle-stack base
after KINIT clears them. The initial paper-tape
Stage1 read-in still loads at `000060`; the decoder is installed only
from the late, safe handoff above `000146`.
KCORE links the same 53-word block decoder first at `000062` (52
instructions and one inline byte pointer). Stage1 copies exactly those
words, whose internal transfers use `000062+offset`. The runtime VFS
adapter uses a 32-word refill window and calls the same fixed decoder.
No duplicate resident code or extra decoder state is required.

The KA10 hardware read-in test v1963 reached KINIT using the unchanged
DTC Stage1, a counted paper tape (`dxrconvert --ka10-readin -b 060`),
and the Type 136/551 controller. The counted stream is IOWD, relocated
Stage1 words, and a final JRST included in the count. It is not the
PDP-6 executable read-in stream. v1964 builds and boots the native
KA10 image with:

    make -C system/boot/pdp6 DAIMOS_MACHINE=ka10 image

The default KA10 profile is 64K ONESEG, MAOFF disabled, LOWMEM hybrid
TSFS on DECtape, counted paper tape, and existing PDP-6 user binaries.
It reaches INIT; complete interactive operation remains unqualified.
The KA10 simulator configuration disables RH10 controllers because
address 270 is reserved for Type 270 in this configuration.

Since v1967 the KA10 LOWMEM build also accepts a Type 270 D6FS root:

    make -C system/boot/pdp6 DAIMOS_MACHINE=ka10 ROOT=disk BUILD=build/ka10-disk image

Use separate build directories for the two root profiles. The initial
paper-tape read-in selects the existing disk Stage1, with no change to
the DSK controller or driver. Both TSFS and D6FS without a drum reached
INIT on a native 64K KA10; VFS provider readbacks were respectively 7
and 6. The D6FS root supplied 1024 BACKSTORE blocks, TSFS none. Stopping
a writable D6FS guest at INIT leaves DIRTY media; the normal CLEAN-only
mount rule still applies. Use copied clean media for boot tests.
RM10-present profiles are required for K17 but not yet implemented.
The v1464 block-format cutover superseded D6LZ36.

Stage1 still treats the expanded KINIT/KCORE image as opaque.  It does not
parse KINIT, MINIT, MRES, D6FS, or module metadata.  KINIT continues to own
those responsibilities after decompression.

### Compressed stream header

The normal full-profile Stage1 stream is:

'''TEXT
0  SIXBIT DAIMON
1  UNCOMPRESSED_WORDS18 ! KINIT_ENTRY_OFFSET18
2  COMPRESSED_WORDS18   ! 0
3+ BLOCK LZ/RLE PAYLOAD
'''

The compressed source is staged at `030000 + UNCOMPRESSED_WORDS`.  The image
builder rejects a stream when source plus destination cannot fit the configured
boot core.  The forward decoder therefore cannot overwrite unread source.
Stage1 requires both decoder success and exact consumption of the declared
compressed-word count.  The staging range is dead after expansion and becomes
the KINIT stack area.

DTC and MTC consume this stream sequentially from one medium.  PTR preserves
its operator-friendly two-tape handoff: Tape 1 carries a count followed by the
three-word DAIMON header and the first compressed segment; after `TAPE2`, Tape
2 carries a count followed by the remaining compressed segment.  The two PTR
segments are staged contiguously before the same decoder is invoked.  Type-516
MTC boot media is split into records no larger than the simulator/controller
32-KiB record buffer.  Stage1 treats EOR as a record boundary, restarts READ on
the next record, and continues until the declared compressed-word count is
satisfied; the count, not EOR, remains the image-termination oracle.

The sequential Stage1 loaders use a temporary pushdown list below the KINIT
load window while reading and expanding the stream.  Immediately before KINIT
entry they move AC17 to the first word after the expanded image, matching the
DSK/DRM handoff contract.  This is required because both the expanded KINIT
image and the subsequent KCORE low-memory copy can overwrite a fixed Stage1
stack.  Post-decode fatal paths likewise remain above the installed
`000062..000146` decoder image.

Historical pre-v1464 D6LZ36 measurement: 23202 uncompressed payload
words and 21756 compressed words. This does not describe the current
block codec; compression ratio is not part of the boot ABI.

### 32K KINIT profile

The low-memory profile remains governed by `BOOT_PROFILE=lowmem`,
`BOOT_CORE_WORDS=0100000`, and the configured KINIT stack reserve.  It writes a
zero `compressed_words` header and streams the raw KINIT image directly to
030000; this avoids simultaneous final-image plus compressed-staging storage on
a 32K machine.  The full profile uses block LZ/RLE compressed boot.

## BOOT FLOW

The DSK Stage1 probes DSK0..DSK3 and the DRM Stage1 probes DRM0..DRM3.  Both
validate the same member descriptors, construct the same logical member map,
and read the selected bootstream in logical round-robin order while skipping
recorded bad runs.  The metadata and stream machinery are intentionally shared
by design; only raw media address formation and controller I/O are device
specific.  DRM maps one 128-word DAIMOS block to the Type-236 controller as
`unit<<16 | block<<3` and performs a polled Type-167/236 DMA transfer.

After reading and validating the stream header, a nonzero `compressed_words`
field selects the normal compressed path: Stage1 stages exactly that payload,
installs the shared decoder at 000062, expands to 030000, and jumps to KINIT.
A zero field selects the LOWMEM raw path and streams the declared uncompressed
image directly to 030000 before entering KINIT.
KINIT then reopens the selected boot medium and performs normal DAIMOS boot
initialization.

DTC also implements raw LOWMEM and TSFS in-place hybrid raw boot.
MTC and PTR use the compressed stream. DSK/DRM retain their raw paths.

Stage1 is not a filesystem reader, module linker, or rescue OS.

## MEDIA RECORDS

THE SECTOR SIZE IS 128 PDP-10 WORDS.  STAGE1 SCANS UP TO 128 SECTORS FOR A
VALID DESCRIPTOR.

- 'DBC': COMPACT ONE-SECTOR DESCRIPTOR FOR CLEAN/EMULATOR MEDIA.
- 'DB0': BAD-RUN DIRECTORY FOR MEDIA WITH BAD SECTORS.
- 'DB1': OPTIONAL HEADERLESS BAD-RUN CONTINUATION SECTOR.
- 'DBX': DESCRIPTOR FOLLOWING THE LAST BAD-RUN SECTOR AT THE NEXT GOOD SECTOR.

DB0 WORD 000 HAS SIXBIT 'DB0' IN THE LEFT HALF.  THE CURRENT DB0 VERSION IS 1.
ITS RIGHT HALF IS:

'''TEXT
17..15  VERSION3
14..09  DB0_RUN_COUNT6
08..00  DB1_RUN_COUNT9
'''

DB0 WORDS 001..020 CONTAIN UP TO 32 BAD-RUN HALFWORDS, LEFT HALF FIRST.
WORD 021 CONTAINS THE PHYSICAL DB1 SECTOR WHEN DB1_RUN_COUNT IS NONZERO.
WORDS 022..177 ARE RESERVED.  DB1_RUN_COUNT=0 MEANS THAT DB1 IS ABSENT; THERE
IS NO SEPARATE HAS-DB1 FLAG.

DB1 HAS NO HEADER, MAGIC, VERSION, COUNT, OR NEXT-SECTOR POINTER.  ITS
128 WORDS ARE ENTIRELY BAD-RUN STORAGE, PROVIDING UP TO 256 ADDITIONAL
BAD-RUN HALFWORDS.  DB1 DOES NOT CHAIN.  DB0 PLUS DB1 THEREFORE REPRESENT
UP TO 288 BAD RUNS PER MEMBER.

EACH 18-BIT BAD-RUN HALFWORD IS:

'''TEXT
17..08  START_SECTOR10
07..00  RUN_LENGTH_MINUS_ONE8
'''

START_SECTOR COVERS THE CURRENT 02000-SECTOR BOOTSET IMAGE PROFILE.  THIS
10-BIT FIELD DOES NOT COVER THE FULL 45056-SECTOR RAW DSK270 GEOMETRY; A
FULL-SIZE REAL-MEDIA PROFILE REQUIRES A WIDER COMPATIBLE BAD-RUN DESCRIPTOR
BEFORE THAT PROFILE IS FROZEN.  RUN LENGTH IS 1..0400
SECTORS; A LONGER CONTIGUOUS DEFECT IS SPLIT INTO MULTIPLE RUNS.  PACKED
HALFWORDS ARE STORED LEFT HALF FIRST, THEN RIGHT HALF.

DBC AND DBX USE DESCRIPTOR VERSION 2.  THE CURRENT DBX/DBC SECTOR CONTAINS:

'''TEXT
000  HEADER: MAGIC ! VERSION=2 ! RESERVED COUNT ! FLAGS
001  CHECKSUM
002  GENERATION
003  BLOCKSET UUID WORD 0
004  BLOCKSET UUID WORD 1
005  MEMBER WORD: MASK16 ! INDEX4 ! DISK_COUNT4 ! FLAGS12
006  KICFG0: BOOT MODE, CONSOLE MODULE/UNIT, ROOT POLICY, INITCONF, FLAGS
012  MEMBER-LOCAL BOOTSTREAM PHYSICAL START/COUNT
013..067  KERNEL/MODULE CONFIGURATION RESERVED FOR KINIT POLICY
070..177  RESERVED
'''

THERE IS NO S1CONF IN THE CURRENT BOOT PATH.  COMPATIBILITY OPTIONS THAT TRY TO
EMIT S1CONF OR THE OLD INITFS0 FALLBACK BUNDLE ARE REJECTED BY THE IMAGE
GENERATOR.

## DAIMON HEADER

The current Stage1-facing DAIMON stream header is the three-word compressed
header documented under **Compressed stream header** above.  Older four-word
KRES/init-stream header descriptions are historical and are not the current
Stage1 ABI.

## BLOCKSETS

EVERY MEMBER RECORDS A BLOCKSET UUID, GENERATION, MEMBER MASK, MEMBER INDEX, AND
DISK COUNT.  LOGICAL MEMBER INDICES MAY BE SPARSE; MEMBER MASK IS AUTHORITATIVE
AND DISK COUNT IS THE NUMBER OF SET BITS IN THAT MASK.  FOR EXAMPLE, MASK 0013
WITH DISK COUNT 3 NAMES LOGICAL MEMBERS 0, 1, AND 3.  STAGE1 ACCEPTS A BLOCKSET
ONLY WHEN ALL REQUIRED MEMBERS WITH THE SAME UUID, GENERATION, AND MASK ARE
PRESENT.

THE BOOTSTREAM ROUND-ROBIN VISITS PRESENT LOGICAL MEMBER INDICES IN ASCENDING
ORDER AND WRAPS FROM THE HIGHEST PRESENT INDEX TO THE LOWEST.

BOOTSTREAM DATA IS READ FROM CONTIGUOUS MEMBER-LOCAL CONTRIBUTIONS RECORDED IN
DBC OR DBX. THE CURRENT BOOTSET READER INTERLEAVES MEMBERS WITH ONE 128-WORD
SECTOR PER TURN, BUT THIS IS BOOT MEDIA LAYOUT POLICY, NOT GENERAL STRIPING OR
RAW DSK270 DRIVER SCOPE. THE INSTALLER MUST ALLOCATE A CONTIGUOUS PHYSICAL
CONTRIBUTION ON EVERY MEMBER AND RECORD THAT MEMBER-LOCAL START/COUNT IN DBC OR
DBX.

BAD PHYSICAL SECTORS ARE NOT D6FS OBJECTS.  DB0/DB1 BAD RUNS ARE BOOT-TIME
MEMBER/MEDIA METADATA USED BY STAGE1/KINIT TO REACH DESCRIPTORS AND BOOTSTREAM
DATA AROUND KNOWN DEFECTS.  THEY ARE NOT THE GENERAL RUNTIME BAD-MEDIA ABI.
THE NORMAL STORAGE-SET LAYER USES STABLE SOURCE->SPARE EXCEPTION REMAPS SO A
NEW DEFECT NEVER SHIFTS EXISTING LOGICAL BLOCK NUMBERS.  D6FS NEVER CREATES
HIDDEN BAD-BLOCK FCBS.  SEE 'KERNEL/BLOCKSET.MD'.

## STAGE1 DIAGNOSTICS

The size-reduced DSK and DRM Stage1 loaders no longer carry packed SIXBIT
fatal strings.
Failure is reported as an AC1 numeric reason followed by HALT:

'''TEXT
1  no readable selected device (DSK or DRM)
2  no complete selected set
3  invalid compressed-image header
4  bootstream read failure
5  Block decompression or exact-consumption failure
'''

This keeps failure causes machine-readable while avoiding duplicate text-output
code in the paper-tape loader.

## KINIT DSK ROOT DISCOVERY

KINIT MUST EVALUATE D6FS ROOT SETS INCREMENTALLY WHILE SCANNING PHYSICAL DSK
UNITS.  AS SOON AS ALL MEMBERS OF THE REQUESTED ROOT ORDINAL HAVE BEEN FOUND,
DISCOVERY STOPS.  THIS MATCHES STAGE1 AND AVOIDS ISSUING MEDIA TRANSFERS TO
UNNEEDED TRAILING UNITS.  IN PARTICULAR, THE NORMAL SINGLE-MEMBER DSK0 ROOT
MUST NOT PROBE UNATTACHED DSK1-3 BEFORE MOUNTING D6FS.  MULTI-MEMBER ROOTS AND
LATER ORDINALS CONTINUE SCANNING ONLY UNTIL THEIR REQUIRED MEMBERS ARE COMPLETE.
