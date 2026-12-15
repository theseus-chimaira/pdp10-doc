## Mandatory one-word DTFS volume identity (2026-12-13)

Native DTFS now has one supported media layout. The RBN 0144 directory
magic is SIXBIT DTFS (0446446630000 octal). RBN 0 contains exactly five
used words, followed by 123 zero words:

| Offset | Value |
|---|---|
| 0 | SIXBIT DTVOL (0446466575400) |
| 1 | Nonzero 36-bit volume ID |
| 2 | complement of (magic XOR ID), masked to 36 bits |
| 3 | CLEAN = 0 or WRITE_INTENT = 0552255225522 |
| 4 | complement of (magic XOR ID XOR state XOR 0246134572610) |

Old DTFS01 directories, DTID, six-word 72-bit DTVOL and all-zero RBN0
are not accepted. No compatibility or implicit media migration. The
operator-retention policy and existing raw read/write/readback, state,
exclusive owner, cache and MM lease checks remain in force. Admission
requires physical CLEAN; subsequent writes verify the exact DIRTY
identity, and checked unmount restores CLEAN. One saved identity uses
the existing per-slot shape word. The extent-media slab remains needed
by TSFS and D6FS; no global per-slot slab saving is claimed. PURE and
VFS require a valid admitted DTFS identity rather than a legacy pair.

Host mkdtfs -s SITE -o FILE and native MKFS.DTFS -S SITE DEVICE use
shared volume_id and volume_id_time functions; SITE is decimal 0..63,
assigned by policy. See VOLUME-ID.MD for the four-second UTC uniqueness
contract. No entropy, allocator files or persistent sequence. Host
creation refuses an existing output. Native formatting invalidates RBN0,
writes the directory, then publishes CLEAN using one block buffer.
The device must be unmounted. In-place boot image construction requires
DTFS_SITE when creating a fresh secondary DTFS image. No old --durable
or native -O NATIVE formatter option. FSCK checks the native directory
and CLEAN record. D6FS and TSFS IDs are not yet migrated.

Qualification: new dtfs-format.sh passes independent host time/site
oracle, immutable existing output, bad options, source-linked native
formatter three-write order/failure cases and native probe rejection
of former formats. dtfs-volume-record.sh passes on PDP-6 SIMH and AAP:
actual assembler validator, 128 single-word corruptions, old formats,
raw arm/verify/clean and controlled I/O failures. Initial full guest
attempt exposed an unbalanced register save/restore after eliminating
the second ID argument; corrected all six affected routines. Subsequent
real simulated Type-551 tape-root RW/WRITE_INTENT/repeated DATA/CLEAN,
RO remount and independent cold boot/readback PASS; independent media
comparison confirms unchanged complete CLEAN header, 12 changed bytes
only in expected directory and file data blocks. Final auto-root build
includes the additional PURE one-ID guard and VFS missing-durable-bit
refusal; live native MKFS/FSCK 4/4 PASS, raw header changed to fresh ID,
all other words unchanged on the initially empty tape, D6FS CLEAN seq3.
The tape-root RW/cold boot was run before those final two KCORE guard
changes; full live PURE and fault/replacement replay on final image
remain unqualified. Older source-linked 72-bit-specific test fixtures
and historical fullguest options still need migration/retirement;
not a claim of full testkit replay. No physical hardware or KA10 live
qualification. MRES resident words 2838 -> 2699 (-139), serialized
package words 2995 -> 2848 (-147), fixed KCORE end 022677 unchanged.
Evidence HOME/tmp/dtfs-volume-id.AyiWGGxR,
HOME/tmp/dtfs-volume-record.0xFZ36VK,
HOME/tmp/dtfs-format.g0x9TX58 and
HOME/tmp/daimos-dtfs-v2-operator-v1572.bGZOuS.
The older native layout notes below are historical, not alternatives. The source contract is
DAIMOS system/kernel/fs/dtfs_identity.h and dtfs_intent.h.
The optional random 72-bit and transitional DTID/DTVOL records
are not supported media formats. The exact four early design
reports are cited by Git revision in the historical sections below.

## Native-only DTFS consolidation (2026-12-13)

DTFS supports only the DAIMOS native media layout. TENEX/ITS format
recognition, native MKFS foreign-format branches, foreign directory and
allocation operations, chain-walker/resize alternatives, personality
constants and feature gates are removed from production. Historical
format descriptions below are retained only as history. The TSFS root
provider and physical DECtape driver remain supported and unchanged.
The existing native type flag and optional NATIVE command designation
remain; other type bits and foreign command options are rejected.

DTFSPROBE now has one 128-word reusable block workspace for sequential
native directory and RBN0 validation; the obsolete DEEP argument and
its parent RUN argument construction are removed. FSCK.DTFS still
checks the native directory and volume record, with no claim of a
full chain census. Native physical admission is independently checked
in the kernel. Existing DTID/DTVOL/unstamped native media and 72-bit
identity semantics remain until the coordinated one-word format cutover.

PDP-6 GCC full disk/auto/tape image builds PASS. The original disk-root
mount attempt was invalid: DTFS is not installed for disk-selected
roots even in auto-root images. Real tape-root PID1 physical test
(daimos-dtfs-v2-operator-physical-v1572.sh) now passes both boots:
RW mount, first WRITE_INTENT, subsequent write, exact readback, CLEAN
unmount, RO remount/refusal, cold boot/readback and unchanged replay
media. Independent host physical oracle observes only 12 changed bytes
and unchanged full CLEAN RBN0 identity. SIMH Type-551, not actual
hardware. Fifteen source-linked regression drivers PASS, including
native chain/census (with owner/transaction bits and boundary write),
resize/create/rename/unlink, physical admission, cache loss, mounted
identity, DIRTY/CLEAN and unsafe mutations. New command smoke
(dtfs-native-probe.txt) 8/8 PASS, byte-identical DTC3, D6FS CLEAN seq3.

DXR image/BSS in decimal words: DTFSPROBE 1711/301 before foreign
removal, 1487/301 after initial removal, 1469/173 now. Total 2012->1642
(-370). FSCK.DTFS, MOUNT.DTFS, MOUNT each reduce image by 32 words
relative to initial removal; two U_PATH_WORDS arrays (36 words) no
longer required in temporary RUN construction. KCORE end 022677
unchanged. No installed prefix changes. KA10 full DTFS live matrix and
historical suite not replayed. Evidence HOME/tmp/dtfs-native.ZGxx60fx,
HOME/tmp/dtfs-native-qualification.gOKuodI3 and
HOME/tmp/daimos-dtfs-v2-operator-v1572.c27S3p. Next distinct task:
coordinated 36-bit identity formatter/record/transaction integration.

## Historical transitional DTFS identities (2026-12-13)

DTID (SIXBIT 0446451440000 octal) is the four-word checked volume-ID
record; DTVOL (0446466575400) is the six-word durable record with
state and seal. These replace the old DTVOL1/DTVOL2 identities without
changing record geometry, checksum equations, or the directory schema.
The host formatter defaults to DTID and accepts --durable for DTVOL.
Old identities and the versioned formatter option are not accepted.
The operator-retention policy and exclusive durable mount admission
remain as accepted in v1575: CLEAN permits RO/RW, DIRTY is refused on
fresh admission, writes arm durable intent and unmount seals CLEAN.
DTFS without a persistent ID remains supported because native MKFS
has no trusted fresh-ID issuer; it clears RBN0 instead of retaining an
old identity. Do not remove that path until a policy/issuance decision
preserves native formatting and media identity semantics. The native
directory magic DTFS01 remains unchanged. Historical notes below use
names and constraints of their original revisions.

## 2026-11-14 v1575: DTVOL2 RW and operator-trust discard accepted

The previously documented hardware-interlocked writable-DECtape
requirement is superseded **only** by the explicitly accepted
trusted-operator contract. A writable physical reel remains installed
for the full mount. DTVOL2 writes first commit physical WRITE_INTENT
and perform checked final CLEAN; true partial Type-551 writes remain
WRITE_UNCERTAIN and their DIRTY RBN0 rejects a later cold boot.
The v1531/v1570 private replacement verifier is removed. Root's
poisoned-owner discard still waits for a serialized DTFS provider
lease, invalidates BCACHE and checks process/MM ownership, but reads
no proposed replacement media. Only a subsequent independent MOUNT
verifies the newly installed reel. Physical full-guest and source-
linked negative tests PASS. The optional DTFS MRES shrinks 89 words
with no added fixed RAM. See `STATUS/KCORE-FEATURE-STATE-V1575.MD`.

## 2026-11-14 v1571: DTVOL2 writable media-retention boundary

Physical WRITE_INTENT, full 72-bit RBN0 identity, mandatory
before-each-write physical revalidation, quiesced CLEAN and checked
poisoned-owner replacement cannot guarantee a reel never changes
in the interval between independent Type-551 operations.
An unchanged-production PDP-6 guest mounted V2/CLEAN read-only,
had its DTC3 reel silently exchanged for a different complete
CLEAN V2 identity while it was idle, and subsequently accepted
FSINFO/STAT/CHDIR and UNMOUNT on the old VFS owner. Two physical
boot runs and complete independent old/new reel SHA-256 proofs
PASSed this **negative** safety oracle. Software sees no reason
to mark READ_SUSPECT when no physical operation fails.

Real hardware would need an externally enforceable mechanical
reel-retention and WRITE interlock before lifting production
v1555 DTVOL2 READ-ONLY. Never substitute a software-only lease,
status poll or operator acknowledgement for an atomic mechanism.
P0-B remains OPEN; zero production code/RAM growth in v1571.
See `archived historical report (V1571)` and
`HARDWARE/dectape.md`.

## Historical 2026-11-12 v1520: superseded 72-bit identity

Host native `mkdtfs` now records two random 36-bit ID halves
in previously reserved physical RBN0 with SIXBIT `DTVOL1`
header, complement checksum and zero padding. The existing
RBN0144 directory, file map and native magic remain unchanged.
An all-zero RBN0 still designates legacy DTFS, which is accepted
for initial mount but has NO authenticated volume identity.
Nonempty corrupted identity headers are rejected rather than
silently treated as legacy. Actual userspace DTFSPROBE and
PDP-6 DTFS mount validate RBN0 from raw physical I/O;
the verified ID is stored in otherwise TSFS-only SHAPE/EXTENT
words already allocated for that DTFS mount. No new RAM slab.
Target `MKFS.DTFS`, lacking reliable entropy, clears old RBN0
before creating a legacy native directory, to avoid reusing the
previous volume's ID; it aborts if the clear fails.
Host/C89 source-linked probe/MKFS and native PDP-6 validation,
five unsafe mutations and old DTFS/BCACHE/TSFS regressions PASS.
KCC 256K/GCC 32K tape-root KINIT/MRES link; strict 32K KCORE
size gate remains FAILED. Controlled +46 optional MRES code,
zero new permanent data or fixed KCORE, and zero per-mount
slab growth. **Retaining the ID does NOT implement automatic
live media replacement**: post-error ID comparison, dirty/open
FILE/vnode handling and silent media change remain OPEN.
Details: `archived historical report (V1520)` and DAIMOS
`b79ad83f91953f2fc0a04d717d8e397d6dcbd329:design/kcore-dtfs-volume-id-v1520.md`.

## Historical 2026-11-12 v1519: native DTFS mount-admission verification

The direct DTFS MOUNT_UNIT kernel path previously trusted the
userspace probe and did not independently validate physical media.
It now invalidates old clean BCACHE/directory identities, reads
native directory block 0144 **through real DTC I/O**, checks
native magic, reserved owners for blocks 0/0144, and the three
terminal native allocation tags before publishing VFS/media owner.
The existing raw DTC patch path, workspace and on-media format are
unchanged. Native PDP-6 source-linked source-admission test PASS;
six unsafe source mutations rejected, DTFS/BCACHE regressions PASS.
Isolated GCC 32K and KCC 256K tape-root links PASS; the separate
32K fixed-KCORE size gate still FAILS (`023241` >= `020000` octal).
Cost +27 optional MRES code words, no permanent data or fixed KCORE.
**Format validation does not establish unique tape identity**:
the native DTFS image has magic/owner markers but no unique volume
identifier. Different-media replacement, old open FILE/dirty owners,
and authoritative physical loss detection remain OPEN. See
`archived historical report (V1519)` and DAIMOS
`b79ad83f91953f2fc0a04d717d8e397d6dcbd329:design/kcore-dtfs-native-mount-validation-v1519.md`.

## Historical 2026-11-12 v1518: DTFS I/O error cache invalidation

Source-linked optional DTFS DTC read/write wrappers now clear
`dtfs_cache_mount` and both clean BCACHE identities on negative
physical read. Write failures also clear the directory identity;
every write still invalidates clean BCACHE before raw DTC transfer
without clobbering unit/block/buffer. Native PDP-6 test links
actual DTFS loader and BCACHE, rejects four unsafe source mutants,
and proves an **observed** failure forces a new physical directory
read instead of trusting stale cached metadata. Existing BCACHE,
DTFS and TSFS regression suites PASS. Both 256K KCC and 32K GCC
tape-root KINIT/DTFS-TSFS MRES builds LINK; strict fixed-KCORE
32K size gate still FAILS at `023241` octal. Controlled cost
**+6 optional MRES code words, +0 data, +0 fixed KCORE**.
This is NOT physical tape-removal sensing or safe automatic
replacement-volume recovery. See `archived historical report (V1518)`
and DAIMOS `b79ad83f91953f2fc0a04d717d8e397d6dcbd329:design/kcore-dtfs-io-error-cache-v1518.md`.

## Historical 2026-11-12 v1516: exact physical TSFS root-set membership

The TSFS root may span 1..8 physical DECtapes. Its former eight
3-bit logical-to-physical selectors had trailing zero padding,
indistinguishable from a *genuine physical unit zero*. KINIT now
stores the validated exact eight-unit root membership mask in
unused bits 24..31 of the existing 36-bit per-mount TSFS shape
word, preserving low selector bits and on-media format. The
optional TSFS provider exports `tsfs_root_owns_dtc_unit_v1516`
which checks the actual namespace-root provider, dynamic mount
limit and physical mask; it returns +1 selected, 0 unrelated,
-1 invalid. No new permanent data word or fixed KCORE growth.
Host KINIT roots of 1/2/8 members and native PDP-6 source-linked
membership, four unsafe mutations, and TSFS cross-member readers
PASS. Both isolated 32K GCC and 256K KCC tape-root KINIT/MRES
builds LINK, but the separate **strict 32K KCORE size gate FAILS**
at `023241` octal, required `<020000`. Approximately +25..27
optional tape MRES code words, zero data words. Reliable DTC
removal detection and v1515 fatal dispatch are still OPEN:
ordinary Type-136 read failures and watchdogs do not prove the
selected TSFS-root tape was removed. Non-root DTFS removal remains
nonfatal with checked revalidation. See
`archived historical report (V1516)` and DAIMOS
`b79ad83f91953f2fc0a04d717d8e397d6dcbd329:design/kcore-tsfs-root-member-v1516.md`.

# DECtape filesystem: unified TSFS

**2026-11-09 v1375 memory-policy note:** A swapless tape-root build may
eventually support in-RAM process reclamation by dropping reconstructible
PURE executable text and optionally compressing mutable process RAM.
Neither mechanism was implemented at that historical checkpoint.
RAW PURE is now opt-in and mutable-memory compression (mode3) is
retired. RAW PURE is not process disk swap, BACKSTORE, AUXSTORE,
LOGSTORE or a temporary RAM filesystem; the minimal tape-root
link/exclusion rules remain separate. Read the separate
`KERNEL/SWAPLESS-MEMORY.MD` specification; compare added code, stacks,
scratch and restore headroom before enabling on a 32K machine.

**Design direction: 2026-11-09.** This is the single filesystem-specific
reference for DAIMOS DECtape. The target is one TSFS format, provider and
common reader. A TSFS root is always read-only. Without a separately
configured disk/drum backing device, the tape-root build has no process
swap, backingstore or logstore. Only a non-root one-member volume may be
writable; two through eight members are always read-only. This is a redesign
proposal, NOT an implemented format.
Earlier implementation and design evidence is preserved below as history.

## Unified design: established constraints

- Optimize TWO costs: elapsed tape mechanics/transfer time AND resident
  code/data/stack/scratch consumption. Resident memory is a hard limit;
  optimize tape latency within the verified budget, not at any RAM cost.
- The main tape-root deployment is a 32K-64K-word PDP-6/KA10. Fixed resident
  kernel plus irreducible scratch must still fit below 16K words; measure
  the complete root link, not merely the FS object or source line count.
- One on-media namespace and extent/read representation serves every member
  count. A TSFS root mount is unconditionally RO, including one-member roots.
  Only non-root one-member mounts may be RW; multi-member mounts are RO.
  Neither mount flags nor remount operations may make a TSFS root writable.
- **Build-time auxiliary profile, never hardware auto-detection:** for a
  tape root, select `TAPE_AUX=none|drum|disk` when building the image.
  `none` is the required minimal-machine default; it links no process-swap,
  BACKSTORE, LOGSTORE or AUXSTORE facilities, media reservations, service
  tables, or associated initialization. A `drum` or `disk` profile may
  explicitly include these facilities, independently of whether the TSFS
  root is read-only. The boot code must reject missing configured backing,
  not silently activate other detected hardware or invent RAM backing.
- **Temporary RAM filesystem:** default `TAPE_TMPFS=0`, especially for
  32K-64K machines with `TAPE_AUX=none`. Omit its removable module and
  metadata/storage allocations, not merely its mount command. With a
  configured disk/drum backend, temporary storage may be enabled explicitly;
  it is not a prerequisite for booting or using TSFS. A secondary one-member
  RW tape mount remains independently selectable for persistent user files.
- Prefer `ROOT=tape` for the minimum-memory profile. In a mixed `ROOT=auto`
  image, the set of auxiliary capabilities is still fixed at build time:
  selecting TSFS at runtime may not implicitly enable or disable swap,
  BACKSTORE, LOGSTORE or TMPFS based on device probing. Mixed images must
  account for all compiled-in modules in their resident memory budget.
- No old TSFS/DTFS media-format compatibility, no foreign TENEX/ITS read
  compatibility, and no second resident legacy-format decoder is required.
- Use the canonical **D6 block LZ/RLE codec** for compressed immutable file payloads.
  Single-member mutable files should normally use raw stored extents;
  compress only when verified net elapsed time improves. The codec must be
  shared with other kernel users, not privately linked into TSFS.
- Keep physical metadata pages at one 128-word DECtape block; do NOT require
  all metadata for a writable single member to fit in one such page.
- Prefer host-side layout search, near-file metadata, selectively duplicated
  metadata pages, long sequential payload extents and coarse cross-member
  placement. No round-robin block striping with one shared Type-136 channel.
- No per-member 128-word data buffers, resident full directory or bulk
  preloaded file table. Use the existing shared filesystem workspace/cache
  and small per-member motion/locator state. Boot/mount verification is
  transient; the resident provider trusts a validated compact handoff.
- Independent mechanical prepositioning is a speed goal, not a presently
  validated controller capability. Verify Type-551/555 command semantics,
  reliable stopping/reselection and per-unit motion in the AAP emulator
  before claiming overlap; actual Type-136 transfers remain serialized.
- Prefer one physical provider and one read/lookup/stat implementation.
  A dedicated RO-only tape-root image must exclude writable allocator,
  mutation and metadata-commit code. If that image explicitly supports a
  secondary one-member RW TSFS mount, only then include its write engine;
  the TSFS root itself still cannot write.
- New active identifiers, files, utilities and test entrypoints must have
  stable, unversioned names. Historical revision identifiers and evidence
  paths below describe past artifacts, NOT suggested current API names.

## Proposed lean media and permission model

Shared records are: volume descriptor, compact directory/file entry, optional
extent indirection, and independently checksummed physical metadata page.
The usual small-file case should resolve its directory entry and data locator
with no more than one metadata transfer; an inline-small-file encoding is
worth measuring against the extra decoder words it costs. Arbitrarily large
directories need an extension-page path, not a hard one-block upper bound.

Store a mount-level UID9/GID9, not per-file Unix ownership. A root/system
mount uses owner 0:0; a writable *non-root* user mount uses the mounting user's identity
for its lifetime. A tiny per-file access class (public/private, executable,
and possibly immutable) can synthesize ordinary Unix mode bits for the
existing FILE/VFS access checks. Keep the shared permission checker; do not
fork it into the tape provider. File-level CHOWN is unsupported. A global
mount RO flag always overrides any synthesized write permission.

Metadata relocation, replication and placement hints are optional layout
strategies, not different on-media filesystem formats. RW updates should
modify the same logical entry/extent representation without requiring a
second immutable-filesystem namespace. Avoid extra seeks for synchronous
metadata commits unless the chosen durability guarantee requires them.

## Decisions still requiring explicit closure

1. **RW durability:** guaranteed crash-consistent namespace through an
   on-tape commit scheme, or a smaller buffered-update format repaired by
   offline fsck after interruption? Measure both extra seeks and code words.
2. **Timestamps:** omit for RO root; do writable volumes need a per-file
   modification time for `MAKE`, `TOUCH` and reproducible tool workflows?
3. **Access classes:** confirm that public/private and executable, plus an
   optional immutable bit, cover root and user mounts. Group-specific and
   per-file chown semantics would require more metadata and code.
4. **File types:** begin with regular files and directories. Confirm whether
   symlinks, hard links or special files are essential to a tape-only root;
   do not carry extra encodings on speculation.
5. **RW allocation:** choose the minimum acceptable fragmentation and
   recovery policy. A compact free-extent representation and preferential
   near-head/near-file placement are candidates; measure scattered writes.
6. **Resource ceiling:** set measured limits for resident FS code, persistent
   per-volume/per-drive state, maximum transient allocation, and deepest
   nested kernel stack after a real D6codec boot. No permanent expansion
   without a same-profile before/after report.
7. **Mechanical scheduler:** prove what independent transports can do while
   unselected, including stop-at-target behavior, then choose between simple
   sequential service and small bounded look-ahead/prepositioning.
8. **Degraded sets:** choose fail-closed mounting when a required RO member
   is missing unless deliberate fully redundant placement is actually needed;
   parity, reconstruction and degraded runtime add disproportionate code.

## TSFS-root acceptance gates

- A one-member or multi-member TSFS root is mounted RO, with RW remount
  rejected and no root mutation path reachable.
- For `ROOT=tape TAPE_AUX=none TAPE_TMPFS=0`, neither the final linked
  image nor the boot initialization includes swap, BACKSTORE, LOGSTORE,
  AUXSTORE provisioning or MEMFS/TMPFS modules. A 32K-word root boots without
  disk or drum, and without hidden fallback storage or backed eviction.
- For an explicitly configured `TAPE_AUX=drum` or `TAPE_AUX=disk`, verify
  correct backing initialization, and verify missing configured hardware
  fails clearly rather than changing the selected auxiliary profile.
- With `TAPE_AUX=none`, discovered-but-unconfigured disk/drum hardware must
  not change module selection or available services.
- A separate one-member RW TSFS volume, if configured, uses the common
  namespace/read engine without requiring swap, BACKSTORE or LOGSTORE.
- Compare same-profile permanent code/BSS, scratch, and stack size, including
  any explicitly selected auxiliary, temporary FS, or secondary RW support.

## Performance acceptance

Compare on the same 32K and 64K profiles: resident words (KCORE and MRES),
static words, peak temporary words, maximum kernel stack depth, boot-to-login
elapsed tape time, total distance moved, reversals, Type-136 transfers,
metadata transfer count and application read/write latency. First establish
a no-regression mechanical baseline and a zero-net-permanent-growth target;
improvements must be proven on native PDP-6 and corrected AAP timing, not
estimated from source size or unconstrained simulator acceleration alone.

The historical notes following this section do not supersede the target.

## Reading guide and authority

The v1464 single-block-format production cutover supersedes every
historical D6LZ36 and grouped-codec payload/decoder description below.
Current TSFS uses `d6codec_decode_buffer` in
`system/kernel/core/d6block_vfs_fixed.s`; MKTSFS/TSFSCHECK share
`tools/host/d6block-codec.c`. See D6CODEC-PRODUCTION.MD#block-format-production-cutover.
The older V1/V1.1 descriptions are format history, not instructions to
restore D6LZ36. The unified TSFS redesign remains separate.

- **Implemented:** the existing native DTFS engine and TSFS V1.1 media,
  subject to current DAIMOS source and `PROJECT-STATE.MD`.
- **Historical proposal:** sharded metadata, offline placement and independent
  tape prepositioning; its backward-compatibility requirement is superseded.
- **Deferred:** parity/striping and trace optimizer. TENEX/ITS DTFS
  personalities were removed, not deferred.
- **Hardware:** `../HARDWARE/dectape.md` remains the hardware/emulator timing
  reference and is not folded into this filesystem specification.
- **Boot integration:** `../BOOT/BOOTINFO.MD` and KINIT documentation own
  generic boot contracts; this page owns tape format and tape-specific policy.
- **Tests:** individual historical measurements are dated observations, not
  substitutes for a present-day test run.

The material below is relocated with its original text intact so the first
redesign step is documentation consolidation, not a silent format change.
Original source headings and dates are retained for auditability. Some older
plans explicitly record their historical implementation status; read those
alongside the current-state summary above.


---

## Part 1: Implemented V1 contract and older design record

*Relocated from `KERNEL/DTFS.MD` (original text follows).*

# DECTAPE FILESYSTEMS V1

STATUS: IMPLEMENTED V1 CONTRACT WITH DEFERRED OPTIMIZATION NOTES
SCOPE: DAIMOS PDP-6/KA10 V1, 32K-WORD PDP-6 BASELINE
FILESYSTEMS: NATIVE DTFS PLUS TSFS; TENEX/ITS COMPATIBILITY DISABLED

THIS DOCUMENT COLLECTS THE CURRENT IMPLEMENTED DAIMOS DECTAPE FILESYSTEM
CONTRACT AND EXPLICITLY DEFERRED OPTIMIZATION/FORMAT WORK. IT REPLACES
SEPARATE TAPE-FILESYSTEM NOTES. IN V1, "TAPE FILESYSTEM" MEANS DECTAPE
FILESYSTEM. MTC516 MAGTAPE MAY
CARRY A RAW DAIMOS BOOT BLOCK/BOOT STREAM, INSTALL MEDIA, BACKUPS, DOCUMENT
TRANSFER, AND TAR-LIKE SEQUENTIAL ARCHIVE STRUCTURES, BUT IT DOES NOT GET AN
ORDINARY MOUNTED FILESYSTEM.

SCHEDULE (2026-11-01 V903): TSFS V1.2 SHARDED METADATA AND FORMAT
DEVELOPMENT ARE POST-KCORE, PRE-0.9 TASKS. THEY ARE NOT PART OF THE
ACTIVE KCORE BACKLOG OR ITS FUNCTIONAL FREEZE. KCORE WORK MUST STILL
PRESERVE EXISTING TSFS BOOT COMPATIBILITY.

## TYPE-136 TAPE DATA COMPLETION (2026-11-03 V1089)

DAIMOS'S OPTIONAL TAPE MRES SERVES BOTH TYPE-551 DECTAPE AND TYPE-516
MAGTAPE THROUGH THE SHARED TYPE-136 DATA CHANNEL. THE EXISTING DECTAPE
BLOCK-SEARCH AND MAGTAPE MOTION/CONTROL TIMERS ARE DISTINCT FROM THE
NOW-BOUNDED DATA TRANSFER: NEGATIVE `STORAGE_STATE` IDENTIFIES DTC OR
MTC READ/WRITE, WHILE THE POSITIVE `STORAGE_COUNT` MUST REMAIN THE DMA
WORD COUNT. THEREFORE THE SEARCH-RETRY WORD IS REUSED AS A 60-HZ DATA
TIMEOUT ONCE THE SEARCH HAS FOUND ITS BLOCK, AND ALSO FOR MTC DATA I/O.

DECTAPE DATA TRANSFER TIMEOUT IS 300 APR TICKS (5 SECONDS AT 60 HZ).
MAGTAPE DATA TRANSFER TIMEOUT IS 5400 TICKS (90 SECONDS AT 60 HZ).
KINIT PATCHES THE OPTIONAL `STORAGE_CLOCK_TAPE_JUMP` TO THE MRES
`TAPE_WATCHDOG_TICK_V1089`; THE ABSENT-PROVIDER DEFAULT IS A NO-OP.
EXPIRY STOPS THE CONTROLLER, SETS THE NORMAL ERROR STATE 7, INCREMENTS
THE CORRESPONDING DEVICE ERROR COUNT, INVALIDATES DECTAPE MOTION, AND
WAKES THE ORIGINAL TAPE WAITER. THAT PROCESS RETURNS AN I/O ERROR AND
RELEASES ITS OWN FS PROVIDER LEASE THROUGH THE ORDINARY RETURN PATH.
NO TIMER HANDLER MAY STEAL A FS LOCK OR DISCARD THE PROCESS STACK.

NATIVE PDP-6 SOURCE-LINKED TIMEOUT/NEGATIVE-CONTROL TESTS, ONLINE TYPE-516
RECORD READ/WRITE/CONTROL AND TYPE-551 STREAM/REVERSE TESTS PASS. FULL
256K KCC IMAGE BUILDS AND BOOTS THROUGH DTC/MTC MINIT TO INIT/LOGIN.
THE ADDED KCORE CLOCK CALL COSTS ONE CODE WORD, WITH NO NEW PERSISTENT
TIMER WORD. THE TAPE MRES GROWS FROM 375 TO 405 RESIDENT WORDS (+30),
WITH ITS 15 BSS WORDS UNCHANGED: COMBINED KCORE/TAPE RESIDENCY +31 WORDS.
THIS REQUIRES A WORKING APR CLOCK AND DOES NOT PROVIDE
GENERAL CANCELLATION FOR SOFTWARE-STALLED FILESYSTEM PROVIDERS.

## 1. PURPOSE

DAIMOS HAS TWO DECTAPE FILESYSTEM ENGINES:

'''TEXT
DTFS    SINGLE-DECTAPE READ/WRITE ENGINE FOR DAIMOS-NATIVE MEDIA
TSFS    NATIVE READ-ONLY MULTI-DECTAPE TAPESET FILESYSTEM
'''

DTFS IS THE NORMAL SINGLE-DECTAPE VFS PROVIDER.  THE SUPPORTED PDP-6 BUILD
MOUNTS DAIMOS-NATIVE DTFS MEDIA ONLY.  TENEX/ITS compatibility source is kept
as dormant reference code but is compiled out of the production MRES.

THE 2026-10-16 V21 MOUNT-CAPACITY AUDIT REMOVED THE OPTIONAL FOREIGN
PERSONALITY BRANCH'S FOUR-WORD SELF-MODIFYING XCT TABLE. WHEN TEST-ENABLED,
TENEX/ITS PERSONALITY LOOKUP NOW READS THE EXISTING MM-BACKED PER-MOUNT
MEDIA WORD AFTER VALIDATING ITS ZERO-BASED SLOT AGAINST THE PUBLISHED
VFS MOUNT LIMIT. THERE IS NO SECOND PERSONALITY TABLE OR RAM INCREASE.
THE NORMAL DTFS SPACE SERVICE ALSO USES THAT BOOT-SIZED LIMIT INSTEAD OF A
FIXED FOUR-SLOT CHECK. NATIVE PDP-6 TESTS COVER SLOTS 10/26, INVALID 27,
AND FOREIGN PERSONALITY FLAGS. TENEX/ITS REMAIN **DISABLED** IN THE
SUPPORTED BUILD; THIS IS COMPATIBILITY CODE REPAIR, NOT ITS ENABLEMENT.
IN V22, KINIT SELECTS CAPACITY FROM SUCCESSFULLY PROBED CONTROLLERS AND
VALIDATED TSFS PHYSICAL MEMBER UNITS. AN EIGHT-UNIT DTC CONTROLLER WITH A
ONE-MEMBER TSFS ROOT AND MEMFS REQUIRES NINE SLOTS; AN EIGHT-MEMBER ROOT
LEAVES TWO (ROOT PLUS MEMFS). THE TSFS-ROOT PROFILE DOES NOT INSTALL
D6FS, SO DSK/DRM DEVICES NEVER CONSUME PHANTOM MOUNT SLOTS. THE VFS LIMIT
IS PUBLISHED AFTER ALL SIX MM-BACKED TABLE BASE POINTERS.

TSFS IS THE DAIMOS TAPESET FORMAT: IT SPANS 1 TO 8 DECTAPES AND PRESENTS ONE
READ-ONLY FILESYSTEM FOR RESCUE, INSTALL, OR COMPACT DISTRIBUTION SETS.

## 2. NAMING

USE THESE NAMES CONSISTENTLY:

'''TEXT
DTFS          SINGLE-TAPE VFS PROVIDER
DTFS_NATIVE   DAIMOS NATIVE MEDIA PERSONALITY
DTFS_TENEX    TENEX MEDIA PERSONALITY
DTFS_ITS      ITS MEDIA PERSONALITY
TSFS          NATIVE MULTI-TAPE READ-ONLY DAIMOS DECTAPE TAPESET FILESYSTEM
MKDTFS        SIMPLE DAIMOS-NATIVE DTFS IMAGE BUILDER
MKTSFS        FIRST SIMPLE TSFS IMAGE BUILDER, NO OPTIMIZER
TSPACK        LATER OPTIMIZED TSFS IMAGE BUILDER/PLACEMENT TOOL
D6PACK        LATER DISK FILESYSTEM OPTIMIZER/PACKER
'''

HISTORICAL REFERENCES TO 'DT6FS' OR 'TS6FS' SHOULD BE UPDATED TO 'DTFS' AND
'TSFS' WHEN TOUCHED.

## 3. DECIDED V1 SCOPE

DTFS V1 IS:

'''TEXT
SINGLE-DECTAPE FILESYSTEM ENGINE
DAIMOS-NATIVE MEDIA PERSONALITY ONLY
TENEX/ITS COMPATIBILITY DISABLED IN THE SUPPORTED BUILD
SMALL ENOUGH FOR THE 32K-WORD PDP-6 BASELINE
STREAMING EXEC-CAPABLE AFTER NORMAL READ/OPEN IS STABLE
NO LARGE RAM-DISK STAGING REQUIREMENT
NO JOURNAL IN THE FIRST IMPLEMENTATION
NO ONLINE OPTIMIZER
'''

TSFS V1.1 IS:

'''TEXT
READ-ONLY
IMAGE-BUILT OFFLINE
1..8 DECTAPE MEMBERS
MEMBER COUNT CHOSEN BY THE MANIFEST/IMAGE, NOT BY A DEFAULT
NATIVE DECTAPE BLOCKS AS FILESYSTEM BLOCKS
ALL MEMBERS REQUIRED
NOT A BOOT SOURCE; MAY BE SELECTED AS ROOT AFTER NON-DECTAPE BOOT
UNCOMPRESSED IN THE FIRST IMPLEMENTATION
NO XOR/PARITY IN V1
NO WRITE OVERLAY
NO JOURNAL
NO ALLOCATOR
NO FREE-SPACE MAP
NO ONLINE REPAIR
NO ONLINE OPTIMIZER
NO KERNEL-SIDE IMAGE CONSTRUCTION
IMMUTABLE PER-FILE MODE/UID/GID FROM THE IMAGE MANIFEST
NO PER-FILE TIMESTAMP
'''

THE FIRST IMPLEMENTATION DOES NOT NEED 'TSPACK'. IT NEEDS ONLY A SIMPLE IMAGE
BUILDER, 'MKTSFS', THAT CAN CREATE VALID TEST IMAGES FROM A MANIFEST.

DTFS PERSONALITY SUPPORT IN V1 IS READ/WRITE:

'''TEXT
PROBE NATIVE / TENEX / ITS FORMAT
MOUNT THROUGH THE SAME DTFS VFS PROVIDER
LIST/OPEN/READ/STAT
CREATE/WRITE/TRUNCATE/RENAME/UNLINK WHERE THE MEDIA FORMAT SUPPORTS IT
PRESERVE NATIVE DIRECTORY, ALLOCATION, AND DATA-BLOCK RULES
NO CONVERSION-ON-MOUNT
NO PER-PERSONALITY FULL-BLOCK BUFFER
'''

FORMAT-SPECIFIC NAME/METADATA TRANSLATION MUST STAY SMALL AND PACKED.  DO NOT
STORE LARGE HUMAN-READABLE TRANSLATION TABLES IN KRES.

### VFS OWNERSHIP AND MODE POLICY

DAIMOS USES NINE-BIT UID AND GID VALUES (0..0777).  DTFS DOES NOT WRITE UNIX
OWNERSHIP INTO NATIVE, TENEX, OR ITS MEDIA.  INSTEAD EACH DTFS MOUNT IS OWNED
BY THE PROCESS THAT MOUNTED IT; THE COMPACT UID9,GID9 OWNER IS KEPT ONLY IN
RUNTIME MOUNT STATE AND IS RETURNED BY STAT FOR THE MOUNT ROOT AND EVERY FILE.
A ROOT BOOT/SYSTEM MOUNT THEREFORE NATURALLY APPEARS AS 0:0.  FILE-LEVEL CHOWN
IS NOT REPRESENTABLE ON DTFS MEDIA AND REMAINS UNSUPPORTED.

NATIVE DTFS RETAINS ITS ONE EXECUTABLE PROPERTY: THE VFS MODE IS 0666 PLUS
0111 WHEN THE NATIVE EXECUTE BIT IS SET, AND CHMOD COLLAPSES THE REQUEST TO
THAT EXECUTE PROPERTY.  FOREIGN TENEX/ITS MODES ARE SYNTHETIC (0444 WHEN
READ-ONLY, 0666 WHEN WRITABLE).  NONE OF THESE POLICIES ALTER FOREIGN MEDIA.

DTFS HAS NO MEANINGFUL PER-FILE MTIME IN THE SUPPORTED MEDIA PERSONALITIES,
SO VFS STAT RETURNS MTIME 0.

## 4. BOOT AND SYSTEM ROLE

DECTAPE FILESYSTEMS ARE NOT DAIMOS BOOT MEDIA. DTFS AND TSFS
MUST NOT RESERVE OR INTERPRET A DAIMOS BOOT BLOCK OR BOOTSTREAM. THE KERNEL
NORMALLY COMES FROM DISK, PAPER TAPE CHAIN, OR RAW MAGTAPE BOOT BLOCK/BOOT
STREAM. MAGTAPE CAN ALSO CARRY INSTALL MEDIA, BACKUPS, DOCUMENT-TRANSFER
RECORDS, AND TAR-LIKE SEQUENTIAL ARCHIVES; THOSE ARE STREAM/ARCHIVE FORMATS,
NOT ORDINARY MOUNTED FILESYSTEMS.

DECTAPE FILESYSTEMS CAN STILL BE DAIMOS ROOT FILESYSTEMS. A TSFS TAPESET IS A
VALID READ-ONLY ROOT FILESYSTEM AFTER THE KERNEL AND DTC551 DRIVER ARE RESIDENT.
IN THAT MODE, BOOT LOADS KRES/KINIT FROM NON-DECTAPE MEDIA, THEN ROOT SELECTION
MOUNTS THE TSFS SET.

DESCRIPTOR REPLICAS ARE NOT A BOOT AREA. THEY ARE ONLY MOUNT RELIABILITY DATA.

## 5. CAPACITY AND TAPE COUNT

THERE IS NO TSFS DEFAULT TAPE COUNT.

THE MANIFEST/PROFILE DETERMINES THE NUMBER OF MEMBERS NEEDED, FROM 1 TO 8.
A 6-MEMBER IMAGE MAY BE A COMMON GENERATED PROFILE, BUT IT IS NOT A FILESYSTEM
RULE.

A MISSING MEMBER IS FATAL IN V1 BECAUSE THERE IS NO PARITY/RECONSTRUCTION.

## 6. DECTAPE MODEL

USE THIS MENTAL MODEL:

'''TEXT
DECTAPE = BLOCK-ADDRESSABLE SEQUENTIAL MEDIUM WITH VERY HIGH SEEK COST
'''

DO NOT TREAT IT LIKE A NORMAL DISK FOR LAYOUT. RANDOM ACCESS IS LEGAL, BUT
TSFS IMAGES SHOULD BE PLACED SO COMMON READS ARE MOSTLY SEQUENTIAL OR NEAR EACH
OTHER.

## 7. CONTROLLER PARALLELISM ASSUMPTION

FOR V1, BE CONSERVATIVE:

'''TEXT
SEVERAL DECTAPE UNITS MAY EXIST AND MAY HAVE INDEPENDENT MOTION STATE, BUT THE
CONTROLLER/DATA PATH SHOULD BE TREATED AS ONE ACTIVE TRANSFER STREAM PER
CONTROLLER.
'''

THEREFORE TSFS V1 MUST NOT DEPEND ON TRUE SIMULTANEOUS MULTI-DRIVE DATA READS.
IT MAY STILL BENEFIT FROM SPREADING HOT FILES ACROSS MEMBERS AND FROM LATER
PREPOSITIONING/READ-AHEAD POLICIES.

## 8. PLACEMENT POLICY FOR V1

DO NOT USE MANDATORY BLOCK-LEVEL ROUND-ROBIN STRIPING.

V1 PLACEMENT IS COARSE:

'''TEXT
SMALL FILE          CONTIGUOUS ON ONE MEMBER
NORMAL FILE         ONE OR MORE NORMAL EXTENTS, EACH ON ONE MEMBER
LARGE FILE          MAY HAVE SEVERAL LARGE EXTENTS ON DIFFERENT MEMBERS
METADATA            COMPACT AND EASY TO FIND
'''

ROUND-ROBIN BLOCK PLACEMENT IS DEFERRED. FUTURE LARGE-FILE STRIPING SHOULD BE
PREPARED IN THE EXTENT FORMAT BUT REJECTED BY THE V1 KERNEL.

## 9. FUTURE STRIPING PREPARATION

EXTENT RECORDS MUST INCLUDE AN EXTENT TYPE FIELD.

V1 SUPPORTS ONLY:

'''TEXT
EXT_NORMAL
'''

RESERVE:

'''TEXT
EXT_STRIPED
'''

IF A V1 KERNEL SEES 'EXT_STRIPED', IT MUST REJECT THE FILESYSTEM OR REJECT THE
FILE AS AN UNSUPPORTED TSFS FORMAT. V1 IMAGE BUILDERS MUST EMIT ONLY
'EXT_NORMAL'.

THIS LETS FUTURE 'TSPACK' SPLIT LARGE SEQUENTIAL FILES ACROSS MEMBERS WITHOUT
CHANGING THE BASIC PATHNAME/FILE LAYOUT.

## 10. MEMBER DISCOVERY

TSFS MEMBER PLACEMENT MUST BE DRIVE-INDEPENDENT. OPERATORS SHOULD NOT HAVE TO
INSERT MEMBER 0 INTO A FIXED DRIVE.

MINIT SHOULD SCAN AVAILABLE DECTAPE DRIVES:

'''TEXT
FOR EACH DECTAPE DRIVE:
    READ DESCRIPTOR REPLICAS
    VALIDATE TSFS MAGIC/CHECKSUM/VERSION
    COLLECT TAPESET_ID, GENERATION, MEMBER_COUNT, MEMBER_INDEX

CHOOSE A COMPLETE MATCHING SET:
    SAME TAPESET_ID
    SAME GENERATION
    SAME MEMBER_COUNT
    EXACTLY ONE MEMBER_INDEX IN 0..MEMBER_COUNT-1
'''

MOUNT FAILS ON:

'''TEXT
MISSING MEMBER
DUPLICATE MEMBER_INDEX
WRONG GENERATION
BAD DESCRIPTOR CHECKSUM
UNSUPPORTED FORMAT FLAGS
'''

EXTRA UNRELATED TAPES ARE IGNORED UNLESS THE OPERATOR EXPLICITLY SELECTS THEM.

THE MOUNTED INSTANCE RECORDS:

'''TEXT
TSFS MEMBER INDEX -> PHYSICAL DECTAPE DRIVE
'''

## 11. ON-TAPE STRING AND PATH RULES

USE SIXBIT PATHS AND NAMES, LIKE THE DISK FILESYSTEM.

RULES:

'''TEXT
UPPERCASE ONLY
COUNTED SIXBIT WORDS
NO C STRINGS
NO NUL TERMINATORS
NO VARIABLE IN-CORE POINTER VALUES ON TAPE
'''

EXAMPLE PATHS:

'''TEXT
/SYSTEM/EXEC/SH
/OPTION/BASE/EXEC/LS
/SYSTEM/INIT
/SYSTEM/LIB/RUNTIME
'''

THE SLASH CHARACTER IS STORED AS ITS SIXBIT CODE. PATH VALUES ARE COMPARED AS
PACKED SIXBIT WORD SEQUENCES.

## 12. PATH LOOKUP STRUCTURE

DO NOT USE LINKED LISTS FOR TSFS PATH LOOKUP. TSFS IS READ-ONLY; INSERTION COST
IS IRRELEVANT AND LINKED LISTS WASTE SEEKS.

DO NOT START WITH AN ON-TAPE TREE. IT ADDS CODE AND RECOVERY COMPLEXITY THAT
V1 DOES NOT NEED.

USE:

'''TEXT
SORTED FULL-PATH INDEX
OPTIONAL DIRECTORY RANGE TABLE
'''

LOOKUP:

'''TEXT
BINARY SEARCH COUNTED SIXBIT FULL PATH
'''

DIRECTORY LISTING:

'''TEXT
FIND DIRECTORY RANGE
SCAN IMMEDIATE CHILDREN IN SORTED INDEX
'''

THE DIRECTORY RANGE TABLE IS AN OPTIMIZATION AND SHOULD BE SMALL. IF THE FIRST
IMPLEMENTATION WANTS TO BE EVEN SMALLER, IT CAN DERIVE DIRECTORY LISTINGS BY
PREFIX SCAN AND ADD THE RANGE TABLE LATER.

## 13. MINIMAL FILE FLAGS

TSFS HAS NO BOOT AREA AND NO NORMAL MULTIUSER HIDDEN/SYSTEM VIEW. KEEP FLAGS
MINIMAL.

V1 COMPATIBLE FLAGS:

'''TEXT
TSF_DIR   SYNTHETIC DIRECTORY ENTRY, IF EXPLICIT DIRECTORIES ARE STORED
TSF_EXEC  FILE MAY BE OFFERED TO THE EXEC LOADER
'''

RESERVED OR UNSUPPORTED IN V1:

'''TEXT
TSF_COMPRESSED
TSF_BOOT
TSF_STRIPED_FILE
TSF_SPECIAL
'''

THE OLD 'SYSTEM' AND 'HIDDEN' IDEAS ARE NOT NEEDED FOR V1. THEY CAN REMAIN
RESERVED IF THE FIELD HAS SPARE BITS, BUT THE V1 CODE SHOULD NOT IMPLEMENT
POLICY AROUND THEM.

EXEC RULE:

'''TEXT
TSF_EXEC PERMITS AN EXEC-LOADER ATTEMPT.
THE LOADER MUST STILL VALIDATE THE ACTUAL EXECUTABLE FORMAT.
'''

## 14. DESCRIPTOR CONCEPT

USE A MINIMAL MEMBER DESCRIPTOR, SIMILAR IN SPIRIT TO BLOCKSET/MEDIA
DESCRIPTORS, BUT MUCH SMALLER THAN THE DISK BOOT DESCRIPTOR. IT ONLY IDENTIFIES
THE TAPESET AND POINTS TO THE TABLE DIRECTORY.

DESCRIPTOR REPLICAS SHOULD LIVE AT FIXED BLOCKS ON EVERY MEMBER, FOR EXAMPLE:

'''TEXT
BLOCK 0      PRIMARY DESCRIPTOR
BLOCK 1      BACKUP DESCRIPTOR
LAST BLOCK   OPTIONAL FINAL BACKUP DESCRIPTOR
'''

EXACT REPLICA POSITIONS CAN BE FINALIZED IN THE HEADER, BUT V1 SHOULD USE AT
LEAST TWO DESCRIPTOR COPIES PER MEMBER.

## 15. MEMBER DESCRIPTOR FIELDS

THE IMPLEMENTED PACKED WORD LAYOUT IS DEFINED IN `SYSTEM/KERNEL/FS/TSFS.H`.
ITS DESCRIPTOR CARRIES THESE FIELDS:

'''TEXT
MAGIC
FORMAT_MAJOR
FORMAT_MINOR
FLAGS
TAPESET_ID_HI
TAPESET_ID_LO
GENERATION
MEMBER_COUNT
MEMBER_INDEX
BLOCK_COUNT
TDIR_MEMBER
TDIR_BLOCK
TDIR_BLOCKS
TDIR_CHECKSUM
DESCRIPTOR_CHECKSUM
'''

NOTES:

'''TEXT
MAGIC               SIXBIT TSFS MARKER
MEMBER_COUNT        1..8
MEMBER_INDEX        0..MEMBER_COUNT-1
BLOCK_COUNT         NATIVE BLOCKS ON THIS TAPE
TDIR_MEMBER         MEMBER INDEX HOLDING THE TABLE DIRECTORY
TDIR_BLOCK          NATIVE BLOCK NUMBER OF TABLE DIRECTORY START
TDIR_BLOCKS         TABLE DIRECTORY LENGTH IN NATIVE BLOCKS
TDIR_CHECKSUM       CHECKSUM OF TABLE DIRECTORY WORDS
DESCRIPTOR_CHECKSUM CHECKSUM OF DESCRIPTOR WORDS WITH CHECKSUM FIELD ZEROED
'''

DO NOT CALL THESE 'ROOT BLOCKS'; THEY ARE A TABLE DIRECTORY POINTER, NOT A UNIX
ROOT DIRECTORY.

## 16. TABLE DIRECTORY

THE TABLE DIRECTORY IS THE METADATA ROOT. IT TELLS THE KERNEL WHERE ALL OTHER
STATIC TABLES LIVE.

THE TABLE DIRECTORY SHOULD CONTAIN RECORDS FOR:

'''TEXT
NAME INDEX
SIXBIT PATH POOL
FILE TABLE
EXTENT TABLE
DIRECTORY RANGE TABLE, OPTIONAL
CHECKSUM TABLE OR EXTENT CHECKSUMS
RESERVED FUTURE TABLES
'''

A TABLE DIRECTORY ENTRY SHOULD INCLUDE AT LEAST:

'''TEXT
TABLE_ID
FLAGS
MEMBER_INDEX
START_BLOCK
BLOCK_COUNT
RECORD_WORDS
RECORD_COUNT
CHECKSUM
'''

V1 CAN KEEP ALL MANDATORY METADATA TABLES UNCOMPRESSED AND UNSTRIPED.

## 17. FILE TABLE

TSFS V1.1 KEEPS THE IMPLEMENTED EIGHT-WORD FILE RECORD.  THIS IS DELIBERATE:
EIGHT WORDS GIVE EXACTLY 16 RECORDS PER 0200-WORD DECTAPE BLOCK, SO THE PDP-6
RUNTIME CAN INDEX RECORDS WITH SHIFTS/MASKS INSTEAD OF DIVISION.

THE LOW HALF OF PARENT_FLAGS CARRIES TYPE PLUS MODE: TYPE USES THE LOW TWO
BITS, BITS 2..5 ARE RESERVED ZERO, AND MODE12 OCCUPIES BITS 6..17.  OWNERSHIP
IS ONE COMPACT UID9,GID9 HALFWORD.  DIRECTORY SIZE IS OTHERWISE UNUSED, SO A
DIRECTORY STORES OWNER THERE; REGULAR-FILE AUX IS OTHERWISE UNUSED, SO A
REGULAR FILE STORES OWNER THERE.  DIRECTORY AUX RETAINS FIRST_CHILD,CHILD_COUNT.
THUS PER-FILE MODE/OWNER COSTS NO NINTH RECORD WORD.

MKTSFS MANIFEST ENTRIES MAY SUPPLY THESE IMMUTABLE ATTRIBUTES:

'''TEXT
D /PATH [MODE UID GID]
F /PATH HOST-SOURCE [MODE UID GID]
'''

MODE IS OCTAL; UID/GID ARE DECIMAL 0..511.  OMITTED ATTRIBUTES DEFAULT TO
0555 0 0 FOR DIRECTORIES AND 0444 0 0 FOR REGULAR FILES.  TSFS DOES NOT STORE
PER-FILE MTIME; STAT RETURNS MTIME 0.

'PATH_INDEX' REFERS TO THE SORTED PATH/NAME INDEX ENTRY. THE ACTUAL PATHNAME IS
STORED IN THE SIXBIT PATH POOL.

IF DIRECTORIES ARE EXPLICIT, DIRECTORY RECORDS USE 'TSF_DIR' AND HAVE ZERO
SIZE AND ZERO EXTENTS.

## 18. EXTENT TABLE

A NORMAL V1 EXTENT SHOULD BE ONE CONTIGUOUS RANGE ON ONE MEMBER.

SUGGESTED LOGICAL FIELDS:

'''TEXT
EXTENT_TYPE
FLAGS
FILE_BLOCK_START
FILE_BLOCK_COUNT
MEMBER_INDEX
PHYSICAL_BLOCK
PHYSICAL_COUNT
EXTENT_CHECKSUM
RESERVED
'''

V1 RULES:

'''TEXT
EXTENT_TYPE MUST BE EXT_NORMAL
MEMBER_INDEX MUST BE VALID
PHYSICAL_COUNT MUST MATCH OR COVER FILE_BLOCK_COUNT
RESERVED STRIPING FIELDS MUST BE ZERO
'''

FUTURE STRIPING CAN ADD STRIPE GROUP, CHUNK SIZE, MEMBER MASK, OR AN INDIRECT
STRIPE DESCRIPTOR THROUGH RESERVED FIELDS OR A NEW TABLE TYPE.

## 19. CHECKSUMS

CHECKSUMS ARE MANDATORY FOR TSFS BECAUSE TAPE MEDIA AND DESCRIPTOR MISMATCH
ERRORS MUST BE CAUGHT EARLY.

V1 MUST CHECKSUM:

'''TEXT
MEMBER DESCRIPTORS
TABLE DIRECTORY
METADATA TABLE PAGES
FILE/EXTENT DATA AS DESCRIBED BY EXTENT CHECKSUMS
'''

THE CHECKSUM IS FOR CORRUPTION DETECTION, NOT SECURITY.

RECOMMENDED ALGORITHM FOR FIRST IMPLEMENTATION:

'''TEXT
36-BIT ROTATING ADD/XOR CHECKSUM OVER 36-BIT WORDS
'''

THE EXACT FUNCTION IS SHARED BY THE IMAGE TOOLS AND TRANSIENT METADATA
VALIDATOR.  MEMBER DESCRIPTORS, TABLE DIRECTORY, AND METADATA TABLE PAGES ARE
CHECKED BEFORE THE KERNEL ACCEPTS THE MOUNT HANDOFF.  EXTENT-DATA CHECKSUMS ARE
AUTHORITATIVE OFFLINE-INTEGRITY DATA AND `TSFSCHECK` VALIDATES THEM OVER THE
FULL PHYSICAL EXTENT.  V1 DOES NOT FORCE THE RESIDENT READER TO REREAD AN
ENTIRE TWO-BLOCK STORED RESTART FOR EVERY PARTIAL READ JUST TO RECOMPUTE THAT
WHOLE-EXTENT CHECKSUM; D6LZ STREAM STRUCTURE/LENGTH IS STILL CHECKED during
DECODE.  A FUTURE PER-BLOCK RUNTIME DATA CHECKSUM FORMAT REQUIRES A FORMAT
REVISION RATHER THAN ADDING HIDDEN READ AMPLIFICATION TO V1.

THE CHECKSUM FUNCTION MUST REMAIN SMALL, DETERMINISTIC, AND ENDIAN-INDEPENDENT
AT THE IMAGE LEVEL.

A PRACTICAL RULE:

'''TEXT
CHECKSUM FIELD IS TREATED AS ZERO WHILE CALCULATING ITS CONTAINING OBJECT
'''

XOR/PARITY IS DEFERRED. RESERVE AN INCOMPATIBLE FEATURE FLAG:

'''TEXT
TSFS_F_PARITY
'''

IF SET, V1 REFUSES TO MOUNT.

## 20. COMPRESSION

TSFS REGULAR-FILE PAYLOAD DATA IS COMPRESSED WITH D6LZ36 BY DEFAULT IN NEW
IMAGES.  THIS IS A FILE/EXTENT REPRESENTATION, NOT A TRANSPARENT COMPRESSED
DECTAPE BLOCK DEVICE.

KEEP MEMBER DESCRIPTORS, TABLE DIRECTORY, FILE TABLE, EXTENT TABLE, AND OTHER
MOUNT/PATH METADATA DIRECT AND UNCOMPRESSED.  THIS LETS MEMBER DISCOVERY,
CHECKSUM VALIDATION, LOOKUP, READDIR, AND STAT OPERATE WITHOUT FIRST DECODING A
STREAM AND KEEPS CORRUPTION LOCALITY SIMPLE.

MKTSFS AND TSPACK COMPRESS REGULAR-FILE PAYLOADS OFFLINE.  TSFSCHECK MUST
VALIDATE BOTH STORED EXTENT BOUNDS AND THE D6LZ36 STREAM/EXPECTED LOGICAL WORD
COUNT.  THE FORMAT MUST RECORD ENOUGH PER-FILE/PER-EXTENT INFORMATION TO MAP
LOGICAL FILE OFFSETS TO COMPRESSED EXTENTS WITHOUT SCANNING UNRELATED FILES.

THE KERNEL READ PATH REUSES THE RESIDENT D6LZ36 DECODER.  DECOMPRESSION IS
BOUNDED AND STREAMING: NO WHOLE-FILE INFLATION, NO PER-MOUNT HISTORY COPY, AND
NO SECOND RESIDENT D6LZ IMPLEMENTATION.  RANDOM SEEK MAY RESTART AT A COMPRESSED
EXTENT BOUNDARY; TSPACK SHOULD KEEP RESTARTABLE EXTENTS SMALL ENOUGH FOR
ACCEPTABLE DECTAPE LATENCY WHILE STILL OBTAINING USEFUL COMPRESSION.
MULTI-EXTENT AND CROSS-MEMBER FILES MOVE TO THE NEXT VALIDATED COMPRESSED EXTENT
AND RESTART THE DECODER THERE.

EVERY REGULAR-FILE EXTENT IS EXPLICITLY ENCODED.  `D6LZ` IS USED WHEN IT
REDUCES PHYSICAL DECTAPE BLOCK OCCUPANCY; `STORED` IS THE INCOMPRESSIBLE ESCAPE
REPRESENTATION AND IS NOT A SECOND RAW-FILE ARCHITECTURE.  V1 USES FIXED
0400-WORD RESTART EXTENTS (THE FINAL EXTENT MAY BE SHORTER).  THIS MAKES RANDOM
ACCESS DIRECT: THE RESTART INDEX IS `FILE_WORD_OFFSET / 0400`.

DO NOT IMPLEMENT A TRANSPARENT COMPRESSED DECTAPE BLOCK LAYER FOR TSFS.

## 21. BUFFER AND CACHE POLICY

THE 32K-WORD PDP-6 BASELINE IS AUTHORITATIVE.  THE CURRENT IMPLEMENTATION USES
ONE SHARED 128-WORD FULL-BLOCK WORKSPACE FOR DTFS, D6FS, AND OTHER SERIALIZED
BLOCK-FILESYSTEM OPERATIONS.  THE PLANNED BSTORE/BCACHE CONSOLIDATION IN
`KERNEL/BSTORE.MD` ADDS ONE COMMON CLEAN TWO-BLOCK RAM L1 FOR D6FS AND
DTFS/TSFS WITHOUT A PER-MOUNT PRIVATE DATA CACHE.  DTFS MUST USE THE SMALLEST
COMMON SCRATCH/BUFFER INTERFACE THAT RESULTS RATHER THAN REINTRODUCING A
PERMANENT PRIVATE BLOCK ARRAY.

DTFS PERSONALITIES DO NOT OWN SEPARATE DIRECTORY/DATA BUFFERS.  THEY SHARE THE
COMMON WORKSPACE AND RETAIN ONLY COMPACT PERSONALITY/ALLOCATION STATE THAT
MEASURABLY REDUCES REREADS.

TSFS MUST ALSO START FROM THIS MINIMAL RAM MODEL.  ADDITIONAL METADATA OR
READ-AHEAD BLOCKS ARE OPTIONAL PERFORMANCE FEATURES AND MAY BE ADDED ONLY WHEN
MEASUREMENT DEMONSTRATES THAT THE SPEEDUP JUSTIFIES EACH EXTRA 128-WORD BLOCK.
THE OLD SEVEN-BUFFER/896-WORD DEFAULT IS DELETED.

WHEN AUXSTORE CACHESTORE EXISTS, DTFS/TSFS MAY ALSO USE THE COMMON BCACHE L2.
THE L2 IS DIRECT-MAPPED, CLEAN/DISCARDABLE, AND INTENDED PRIMARILY TO TURN
REPEATED DECTAPE SEEKS INTO DRUM/DISK BLOCK ACCESSES.  IT MUST NOT ALLOCATE A
RESIDENT TAG TABLE OR SHARE PHYSICAL SLOTS WITH AUTHORITATIVE BACKSTORE.

BUFFER OWNERSHIP/INVALIDATION MUST MAKE CROSS-FILESYSTEM REUSE SAFE.  DO NOT
START WITH ONE DATA BUFFER PER MOUNTED TAPE OR MEMBER.

## 22. READ SCHEDULING POLICY

V1 SCHEDULER SHOULD STAY SIMPLE:

'''TEXT
MERGE ADJACENT READS ON THE SAME MEMBER
PREFER CONTINUING A SEQUENTIAL RUN
USE METADATA CACHE BEFORE REREADING TABLES
AVOID COMPLEX ONLINE OPTIMIZATION
'''

DO NOT IMPLEMENT PROFILE-BASED OR TRACE-BASED SCHEDULING IN THE KERNEL.
IMAGE PLACEMENT BELONGS TO 'MKTSFS' FIRST AND LATER TO 'TSPACK'.

## 23. INITIAL IMAGE BUILDER

THE FIRST IMPLEMENTATION DOES NOT REQUIRE 'TSPACK'.

IMPLEMENT 'MKTSFS' FIRST. IT CAN BE A HOST/USERLAND TOOL THAT:

'''TEXT
READS A MANIFEST
PACKS UPPERCASE SIXBIT PATHS
CHOOSES MEMBER COUNT FROM MANIFEST/IMAGE SIZE
PLACES FILES SEQUENTIALLY AS NORMAL EXTENTS
CREATES EXPLICIT DIRECTORY ENTRIES IF NEEDED
BUILDS THE SORTED PATH INDEX
BUILDS FILE AND EXTENT TABLES
BUILDS THE TABLE DIRECTORY
WRITES DESCRIPTOR REPLICAS
WRITES MEMBER IMAGES
CALCULATES CHECKSUMS
'''

NO V1 'MKTSFS' REQUIREMENTS:

'''TEXT
NO TRACE LEARNING
NO ACCESS PROFILE OPTIMIZER
NO COMPRESSION
NO FILE STRIPING
NO PARITY
NO BOOT AREA
'''

'TSPACK' IS DEFERRED. LATER IT MAY ADD OPTIMIZED PLACEMENT, PROFILE SELECTION,
LARGE-FILE STRIPING, COMPRESSION DECISIONS, AND EMULATOR-TRACE-GUIDED LAYOUT.

## 24. EXTERNAL TRACE OPTIMIZER IS DEFERRED

BECAUSE DAIMOS IS EMULATOR-FOCUSED, EXTERNAL DECTAPE ACCESS TRACING COULD BE A
POWERFUL LATER OPTIMIZATION. IT IS NOT REQUIRED FOR THE FILESYSTEM
IMPLEMENTATION.

DEFERRED FUTURE FLOW:

'''TEXT
EMULATOR RECORDS DECTAPE BLOCK ACCESSES
HOST TOOL DECODES ACCESSES AGAINST TSFS MAPS
TSPACK BUILDS BETTER USAGE PROFILES AND MEMBER IMAGES
'''

DO NOT ADD KERNEL TRACING FOR V1 TSFS.

## 25. RUNTIME MOUNT BEHAVIOR

TSFS MINIT OR FILESYSTEM MOUNT CODE SHOULD:

'''TEXT
SCAN DECTAPE DRIVES
READ DESCRIPTOR REPLICAS
VALIDATE DESCRIPTORS
ASSEMBLE A COMPLETE TAPESET
READ AND VALIDATE TABLE DIRECTORY
READ SMALL RESIDENT TABLE INDEXES
REGISTER A READ-ONLY FILESYSTEM INSTANCE
'''

AFTER MOUNT, ORDINARY FILE READS PERFORM:

'''TEXT
PATH LOOKUP IN SORTED SIXBIT PATH INDEX
FILE RECORD LOOKUP
EXTENT LOOKUP
MEMBER/PHYSICAL BLOCK READ
CHECKSUM VERIFICATION AS REQUIRED
RETURN DATA
'''

ALL WRITES MUST FAIL WITH A READ-ONLY ERROR.

## 26. ERROR BEHAVIOR

MOUNT SHOULD FAIL ON:

'''TEXT
NO COMPLETE MATCHING MEMBER SET
BAD DESCRIPTOR CHECKSUM
BAD TABLE DIRECTORY CHECKSUM
UNSUPPORTED INCOMPATIBLE FEATURE FLAG
MISSING REQUIRED TABLE
BAD MEMBER_COUNT OR MEMBER_INDEX
'''

OPEN/READ SHOULD FAIL ON:

'''TEXT
PATH NOT FOUND
UNSUPPORTED FILE/EXTENT FLAG
BAD EXTENT CHECKSUM
OUT-OF-RANGE MEMBER OR BLOCK
UNDERLYING DECTAPE READ ERROR
'''

SINCE THERE IS NO PARITY, TSFS CANNOT RECONSTRUCT MISSING DATA IN V1.

## 27. DTFS MEDIA PERSONALITIES

TSFS IS A SEPARATE READ-ONLY SYSTEM/RESCUE FORMAT.  DTFS IS THE SINGLE-DECTAPE
READ/WRITE ENGINE.  THE SOURCE TREE DEFINES THREE V1 MEDIA PERSONALITIES:

'''TEXT
DAIMOS NATIVE
TENEX
ITS
'''

THE CURRENT SUPPORTED PDP-6 BUILD ENABLES ONLY `DAIMOS NATIVE`; TENEX AND ITS
PERSONALITY SOURCE IS DORMANT REFERENCE/OPTIONAL CODE AND IS COMPILED OUT BY
THE PRODUCTION DTFS FLAGS.  THE FORMAT descriptions below document the
personality design and source semantics, not the current resident build set.

THE COMMON DTFS LAYER OWNS VFS OPERATIONS, DTC BLOCK I/O, THE SHARED FULL-BLOCK
WORKSPACE, BOUNDS CHECKING, AND GENERIC COPY/WORD OPERATIONS.  A PERSONALITY
CONTAINS ONLY FORMAT-SPECIFIC WORK SUCH AS:

'''TEXT
PROBE/VALIDATE MEDIA
DIRECTORY LOCATION/LAYOUT
NAME ENCODE/DECODE
ALLOCATION-MAP INTERPRETATION
FILE BLOCK ORDER/CHAIN RULES
SIZE/TAIL METADATA
FORMAT-SPECIFIC MUTATION RULES
'''

TENEX AND DAIMOS NATIVE SHARE THE 128-WORD BLOCK AND CHAINED-DATA-BLOCK
STRUCTURE WHERE THEIR MEDIA RULES MATCH; THAT FUNCTIONALITY MUST NOT BE
DUPLICATED IN TWO FILESYSTEM IMPLEMENTATIONS.  ITS USES ITS OWN DIRECTORY AND
ALLOCATION-MAP INTERPRETATION WHILE REUSING THE SAME DTFS/VFS/DTC MACHINERY.

MOUNTING A TENEX OR ITS TAPE NEVER CONVERTS IT TO DAIMOS NATIVE DTFS.  WRITES
UPDATE THE FOREIGN FORMAT DIRECTLY.

DO NOT NORMALIZE FOREIGN METADATA BY STORING LARGE STRINGS OR POLICY TABLES IN
KRES.  KEEP KRES NUMERIC/PACKED; USERLAND MAY PRESENT HUMAN-READABLE DETAILS.

## 28. TEST PLAN

HOST/IMAGE TESTS:

'''TEXT
CREATE/READ DTFS IMAGE
CREATE 1-MEMBER IMAGE
CREATE 2-MEMBER IMAGE
CREATE MAX-MEMBER IMAGE
VERIFY DESCRIPTOR REPLICAS
VERIFY TABLE DIRECTORY CHECKSUM
LOOKUP KNOWN PATHS
READ SMALL FILE
READ MULTI-BLOCK FILE
READ FILE WITH MULTIPLE EXTENTS
REJECT MISSING MEMBER
REJECT DUPLICATE MEMBER INDEX
REJECT WRONG GENERATION
REJECT UNSUPPORTED EXT_STRIPED
REJECT UNSUPPORTED COMPRESSION FLAG
MOUNT/READ/WRITE DAIMOS-NATIVE DTFS
MOUNT/READ/WRITE TENEX DECTAPE IMAGE
MOUNT/READ/WRITE ITS DECTAPE IMAGE
VERIFY PERSONALITY AUTODETECTION
VERIFY FOREIGN WRITES PRESERVE NATIVE MEDIA LAYOUT
'''

KERNEL/EMULATOR SMOKE TESTS:

'''TEXT
MOUNT/READ DTFS ON ONE ATTACHED DECTAPE
MINIT SCANS DRIVES AND MOUNTS SET WITH SHUFFLED PHYSICAL UNITS
OPEN /SYSTEM/INIT
OPEN /SYSTEM/EXEC/SH
READ FULL SMALL FILE
READ MULTI-BLOCK FILE
READ MULTI-EXTENT FILE
LIST / AND /SYSTEM/EXEC USING SORTED PATH TABLE
FAIL CLEANLY WITH ONE MEMBER REMOVED
FAIL CLEANLY WITH GENERATION MISMATCH
MOUNT/READ/WRITE ONE TENEX DECTAPE IMAGE
MOUNT/READ/WRITE ONE ITS DECTAPE IMAGE
SWITCH BETWEEN DTFS AND D6FS AND VERIFY SHARED-WORKSPACE INVALIDATION
'''

PERFORMANCE CHECKS AFTER CORRECTNESS:

'''TEXT
MEASURE BOOT/RESCUE FILE OPEN LATENCY
MEASURE SEQUENTIAL READ LATENCY
MEASURE EACH OPTIONAL EXTRA TSFS BUFFER AGAINST THE ONE-WORKSPACE BASELINE
MEASURE METADATA REREADS
MEASURE TAPE SEEK/MOTION COUNT IF EMULATOR EXPOSES IT
'''

## 29. IMPLEMENTATION ORDER

RECOMMENDED FIRST CODING SEQUENCE:

'''TEXT
1. FINISH DTC551 RANDOM BLOCK READ/WRITE/SEARCH RELIABILITY
2. KEEP ONE COMMON DTFS ENGINE AND USE THE CURRENT SHARED WORKSPACE UNTIL THE
   RECLAIMABLE FILESYSTEM BUFFER INTERFACE REPLACES IT
3. COMPLETE DAIMOS-NATIVE DTFS READ/WRITE REGRESSION
4. ADD TENEX PERSONALITY WITH DIRECT READ/WRITE MEDIA SEMANTICS
5. ADD ITS PERSONALITY WITH DIRECT READ/WRITE MEDIA SEMANTICS
6. TEST PERSONALITY AUTODETECTION AND CROSS-FS WORKSPACE INVALIDATION
7. ADD INCLUDE/TSFS.H WITH CONSTANTS AND PACKED LAYOUT DEFINITIONS
8. ADD CHECKSUM HELPER SHARED BY HOST TESTS AND KERNEL WHERE PRACTICAL
9. IMPLEMENT MKTSFS SIMPLE BUILDER
10. IMPLEMENT HOST TSFS IMAGE VERIFIER/READER TESTS
11. IMPLEMENT KERNEL TSFS DESCRIPTOR SCAN AND MEMBER ASSEMBLY
12. IMPLEMENT TSFS TABLE DIRECTORY LOAD/VALIDATE
13. IMPLEMENT TSFS PATH LOOKUP AND FILE OPEN
14. IMPLEMENT TSFS EXTENT READ PATH
15. ADD TSFS EMULATOR MOUNT/READ SMOKE TESTS
16. ADD EXEC-LOADER INTEGRATION ONLY AFTER NORMAL READS ARE SOLID
'''

KEEP THE FIRST KERNEL PATH SMALL AND UNOPTIMIZED. ADD 'TSPACK', COMPRESSION,
TRACE OPTIMIZATION, AND FILE STRIPING LATER.

## 30. HISTORICAL PRE-IMPLEMENTATION CHECKLIST

THIS LIST PREDATES THE CURRENT DTFS/TSFS IMPLEMENTATION.  THE NATIVE DTFS AND
TSFS FORMATS, CHECKSUMS, MOUNT INTERFACES, HOST BUILDERS/CHECKERS, TABLE
GEOMETRY, AND KERNEL READ PATHS ARE NOW DEFINED IN THE CURRENT HEADERS, TOOLS,
AND TESTS.  THE ITEMS BELOW ARE RETAINED ONLY AS DESIGN HISTORY; THEY ARE NOT
OPEN WORK:

'''TEXT
EXACT 36-BIT WORD/HALFWORD LAYOUT FOR THE DESCRIPTOR
EXACT TABLE DIRECTORY ENTRY LAYOUT
EXACT FILE RECORD LAYOUT
EXACT EXTENT RECORD LAYOUT
EXACT SIXBIT PATH POOL LAYOUT
EXACT CHECKSUM ROTATE/ADD/XOR FUNCTION
EXACT MANIFEST SYNTAX FOR MKTSFS
EXACT MOUNT CONFIGURATION INTERFACE
EXACT ERROR CONSTANTS
EXACT DTFS BLOCK/DIRECTORY LAYOUT
EXACT ITS DECTAPE DIRECTORY/FILE MUTATION RULES SUPPORTED BY V1
EXACT TENEX DECTAPE DIRECTORY/FILE MUTATION RULES SUPPORTED BY V1
'''

THE CURRENT IMPLEMENTATION AND ITS TESTS ARE AUTHORITATIVE FOR THOSE DETAILS.
FOREIGN TENEX/ITS PERSONALITY SOURCE ALSO EXISTS, BUT THE SUPPORTED PDP-6 BUILD
CURRENTLY COMPILES FOREIGN PERSONALITIES OUT; THAT BUILD POLICY IS SEPARATE
FROM THIS HISTORICAL CHECKLIST.

## 31. FINAL V1 SUMMARY

V1 DECTAPE FILESYSTEM WORK STARTS WITH DTFS READ SUPPORT, THEN DTFS WRITE
SUPPORT, THEN TSFS. TSFS IS A SMALL, READ-ONLY, IMAGE-BUILT, MULTI-DECTAPE
FILESYSTEM. IT USES NATIVE DECTAPE BLOCKS, COUNTED UPPERCASE SIXBIT PATHS,
STATIC TABLES, MANDATORY CHECKSUMS, DRIVE SCANNING, AND SIMPLE NORMAL EXTENTS.
IT DOES NOT IMPLEMENT WRITES, COMPRESSION, PARITY, BOOT AREAS, ONLINE REPAIR,
ONLINE OPTIMIZATION, OR FILE STRIPING.  TENEX AND ITS PERSONALITY SOURCE USES
THE SAME COMMON DTFS ENGINE, BUT THE CURRENT SUPPORTED PDP-6 BUILD SETS THE
FOREIGN-PERSONALITY FLAGS TO ZERO.  NO ORDINARY MTC516 MAGTAPE FILESYSTEM IS
PLANNED; MAGTAPE REMAINS SEQUENTIAL BOOT/INSTALL/BACKUP/TRANSFER/ARCHIVE MEDIA.


## CURRENT TSFS V1.1 IMPLEMENTATION STATE (2026-10-01)

TSFS V1.1 READ SUPPORT IS COMPLETE.  THE TWO-REPLICA MEMBER DESCRIPTOR,
CHECKSUMMED TABLE DIRECTORY, 8-WORD FILE RECORDS, AND 4-WORD EXTENT RECORDS
REMAIN DIRECT/UNCOMPRESSED.  V1.1 ADDS IMMUTABLE MODE12 AND UID9,GID9 WITHOUT
GROWING THE EIGHT-WORD RECORD; MKTSFS MANIFESTS SUPPLY THE ATTRIBUTES AND
TSFSCHECK VALIDATES THE SAME FORMAT.  THE MINOR-VERSION BUMP PREVENTS V1.0
IMAGES FROM BEING SILENTLY INTERPRETED WITH ZERO MODES.
THE TRANSIENT MOUNT.TSFS HELPER SCANS MEMBERS THROUGH THE BOUNDED READ-ONLY
DTC BLOCK ABI, RECONCILES REPLICAS, VALIDATES SET ID/GENERATION/TABLES AND THE
CANONICAL FIXED-RESTART FILE/EXTENT GEOMETRY, THEN PASSES ONLY COMPACT
TABLE-LOCATOR/MEMBER-MAP STATE TO THE KERNEL.  SCANNER/CHECKSUM WORKSPACE IS
NOT RESIDENT.

REGULAR FILES MAY SPAN MULTIPLE EXTENTS AND LOGICAL DECTAPE MEMBERS.  PAYLOAD
EXTENTS HAVE A FIXED 0400-WORD RESTART GEOMETRY; THE FINAL EXTENT MAY BE
SHORTER.  THE KERNEL COMPUTES THE RESTART RECORD DIRECTLY FROM THE FILE OFFSET
INSTEAD OF WALKING EXTENTS.  EVERY EXTENT IS EXPLICITLY `D6LZ` OR `STORED`.
MKTSFS CHOOSES D6LZ ONLY WHEN HEADER+STREAM REDUCES PHYSICAL BLOCK OCCUPANCY;
OTHERWISE IT EMITS STORED.  TSFSCHECK VALIDATES PHYSICAL BOUNDS/OVERLAP, EXTENT
CHECKSUMS, RESTART GEOMETRY, PADDING, AND EXACT D6LZ DECODE LENGTH.

THE RESIDENT D6LZ PATH READS THE ONE-BLOCK COMPRESSED RESTART INTO THE EXISTING
128-WORD FILESYSTEM WORKSPACE, BORROWS AT MOST 0400 WORDS FROM MANAGED CORE FOR
THE DECODED RESTART, AND PASSES THE ALREADY-RESIDENT COMPRESSED BUFFER TO THE
COMMON D6LZ RUNTIME ADAPTER'S DIRECT-BUFFER ENTRY.  THAT ENTRY SHARES DECODER
AC SAVE/RESTORE, STATE INITIALIZATION, EXACT-CONSUMPTION CHECKS, AND ERROR
NORMALIZATION WITH THE COMPRESSED-EXEC VFS FRONTEND, BUT DOES NOT PERFORM VFS
REFILLS OR COPY THE COMPRESSED SOURCE.  BOTH FRONTENDS CALL THE EXISTING FIXED
LOW-CORE D6LZ36 TOKEN ENGINE.  TSFS THEN COPIES THE REQUESTED SLICE AND
IMMEDIATELY FREES THE BORROWED BUFFER.  THERE IS NO WHOLE-FILE INFLATION,
PER-MOUNT DECODE BUFFER, OR SECOND RESIDENT DECODER.

VALIDATION COVERS HOST MIXED D6LZ/STORED MULTI-MEMBER IMAGES, TRANSIENT SCANNER
HANDOFF/GEOMETRY, PDP-6 CROSS-EXTENT/CROSS-MEMBER READS, PDP-6 D6LZ ALLOCATION/
FREE INTEGRATION, HOST-BUILT V1.1 ATTRIBUTE-BEARING MEDIA, AND THE PRODUCTION
TYPE-551 DTC DRIVER.  CURRENT GLOBAL RESIDENT-SIZE FIGURES ARE MAINTAINED IN
DAIMOS `PROJECT-STATE.MD`; THIS FORMAT DOCUMENT DOES NOT DUPLICATE A STALE
KERNEL-WIDE SIZE SNAPSHOT.


---

## Part 2: Proposed TSFS V1.2 sharded-metadata design

*Relocated from `KERNEL/TSFS.MD` (original text follows).*

# TSFS

## 1. Scope

TSFS is the read-only native DECtape filesystem.  V1.1 remains the current
compatible on-media format.  A set may contain one through eight members,
using the complete three-bit DTC unit namespace.  Mount and boot discovery
validate set identity, generation, member descriptors, table checksums and
extent structure transiently; the resident provider keeps only compact,
validated state.

TSFS V1.2 is a locality and latency optimization for immutable media.  It does
not change filesystem semantics.  The design deliberately spends host CPU,
host RAM and a small amount of tape capacity during image construction to
minimize PDP-6/KA10 runtime RAM, kernel code and mechanical DECtape latency.

The central observation is that a multi-member DECtape set is not merely extra
capacity.  Each physical transport is an independent positioning resource.
Several tapes may move toward useful locations concurrently even though the
shared Type-136 data channel can transfer only one block at a time.

V1.2 therefore treats metadata as a set of one-block physical shards placed
across members and along each tape.  A logical metadata station may require
one or more shards, but every individual shard is exactly one DECtape block.
The number of distinct shard classes depends on the metadata size and the
number of members in the set.  Surplus members and surplus longitudinal
positions are used for staggered replicas.

## 2. Existing V1.1 representation

V1.1 uses 128-word DECtape blocks.  Each member contains redundant member
descriptors.  Canonical metadata consists of a table directory plus fixed-size
file and extent records.  Regular file data uses fixed `0400`-word restart
extents; each extent is STORED or D6LZ36 only when compression saves whole
DECtape blocks.

V1.1 metadata is intentionally direct and simple, but repeated metadata access
can force long seeks back toward the canonical tables.  This is inexpensive in
fast simulators and expensive on mechanically faithful DECtape timing.

V1.2 keeps the V1.1 canonical metadata as the authoritative recovery and
compatibility representation.  The optimized shards are additional derived
metadata and may always be regenerated from the canonical form.

## 3. Design goals

V1.2 shall satisfy the following goals:

- every physical optimized metadata shard is exactly one 128-word block;
- metadata size is structurally bounded and never depends on a probabilistic
  compressor meeting a target ratio;
- the layout adapts to sets containing one through eight members;
- independent tape motion is exploited when several members are present;
- the Type-136 data channel remains globally serialized for actual transfers;
- normal metadata access minimizes mechanical seek distance and reversals;
- common operations should need as few shard transfers as possible;
- the image builder, not the resident kernel, performs expensive optimization;
- permanent kernel RAM growth must be negligible;
- the existing mount syscall size and VFS interface should remain unchanged;
- V1.1 media must continue to mount normally;
- damaged optimized metadata must fall back to another replica or to canonical
  V1.1 metadata without modifying the read-only media.

## 4. Terminology

**Member** is one logical tape in a TSFS set.  A set contains 1..8 members.

**Shard** is one 128-word optimized metadata block.  No shard spans multiple
physical blocks.

**Shard class** is the logical role of a shard, for example A, B or C.  All
replicas of one class encode equivalent logical information.

**Metadata station** is a complete set of one replica from every shard class
required to describe the filesystem.  A station is logical, not necessarily a
contiguous physical object and not necessarily resident on one tape.

**Replica** is another physical copy of a shard class.

**Anchor** is the physical block position associated with a shard replica.
Local physical locations may be encoded as unsigned distances from an anchor.

## 5. Adaptive shard width

Let `M` be the number of members and let `W` be the number of distinct shard
classes needed by the compact metadata.  `W` must satisfy:

    1 <= W <= M <= 8

`mktsfs` constructs the compact logical metadata and chooses the smallest `W`
for which the required information fits in `W * 128` words under the V1.2
structural encoding and policy constraints.

Examples:

    one-member set, metadata <= 128 words:      W=1
    two-member set, metadata <= 128 words:      W=1, second member is replica capacity
    two-member set, metadata <= 256 words:      W=2
    four-member set, metadata <= 256 words:     W=2, two members are replica capacity
    eight-member set, metadata <= 384 words:    W=3, five members are replica capacity

If the compact metadata requires more shard classes than the set has members,
the requested optimized profile cannot be represented.  `mktsfs` must either
choose a less aggressive profile explicitly permitted by the caller or fail
the build.  It must not silently create a multi-block physical shard.

This gives the format a hard physical bound: one optimized metadata read from
one member never exceeds one block.

## 6. Split by function, not by byte range

The compact metadata must not be divided mechanically as words 0..127,
128..255, and so on.  Shard classes are semantic so common operations can
avoid unnecessary transfers.

The preferred ordering is:

### 6.1 Class A: namespace and routing

Class A contains enough information to perform pathname traversal and decide
which additional shard, if any, is needed.  It should include:

- compact directory topology;
- component names in packed variable-length SIXBIT storage;
- file type and immutable mode/owner information where it fits efficiently;
- file size or compact size class information;
- home member/home region or equivalent routing information;
- direct location information for simple files when that avoids an indirect
  metadata access;
- indexes needed to locate exceptional/multi-extent metadata in later classes.

LOOKUP, READDIR, PARENT and many STAT operations should normally need only A.

### 6.2 Class B: data mapping

Class B contains normal extent/data mapping information that does not fit
profitably in A.  Common extent records use implicit information aggressively:

- logical start is implied by the extent ordinal and fixed `0400`-word restart
  size;
- the local member is implicit where possible;
- the physical location is encoded relative to a nearby shard anchor;
- STORED/D6LZ is one bit;
- block count uses only the bits required by the bounded shape;
- the existing 36-bit integrity checksum is retained unless an equivalent
  hierarchical integrity design is separately proven.

The common extent target is two words: one packed location/shape word and one
checksum word.  A one-word extent is permitted only if integrity information
has been preserved elsewhere with equivalent detection guarantees.

### 6.3 Classes C..H: overflow and uncommon structure

Additional classes exist only when metadata cannot fit in A+B.  They contain
overflow names, unusual extent shapes, cross-member exceptions, additional
integrity information, or other infrequent data.  A must indicate whether a
later class is needed so the kernel does not transfer it speculatively unless
the placement/timing model says doing so is beneficial.

`mktsfs` should strongly prefer layouts in which boot-critical and commonly
used files resolve with A alone or A+B.

## 7. Relative physical location encoding

Absolute DECtape block numbers waste bits and ignore the placement guarantee.
V1.2 should encode local data positions as:

    direction bit + unsigned distance from the shard anchor

The magnitude is unsigned.  Forward/backward direction is explicit.  This is
simple on PDP-6 and avoids signed-distance corner cases.

The required magnitude width is determined by the maximum service radius of
the placement class.  For a 578-block DECtape, evenly partitioned regions give
approximately:

    2 stations/member: maximum local radius about 145 blocks -> 8 magnitude bits
    3 stations/member: maximum local radius about  97 blocks -> 7 magnitude bits
    4 stations/member: maximum local radius about  73 blocks -> 7 magnitude bits
    5 stations/member: maximum local radius about  58 blocks -> 6 magnitude bits
    6 stations/member: maximum local radius about  48 blocks -> 6 magnitude bits
    8 stations/member: maximum local radius about  36 blocks -> 6 magnitude bits

More replicas can therefore reduce both mechanical latency and metadata bit
cost.  This positive feedback must be included in the host-side optimizer.

The common local form omits the member number entirely.  Cross-member or
out-of-radius extents use a bounded escape representation containing an
explicit member and wider/absolute position.  The optimizer assigns a strong
cost to escape records so they remain uncommon.

## 8. Placement on one member

For one shard class on one tape, identical replicas that minimize worst-case
distance follow the one-dimensional minimax placement rule: divide the usable
tape into equal service regions and center a replica in each region, adjusted
for reserved blocks and the actual one-block shard extent.

Positions should be derived from a compact placement class rather than stored
as a resident list.  The descriptor/handoff needs only enough information to
reconstruct the chosen geometry, such as replica count and placement class.

## 9. Placement across several members

When `M > W`, surplus member capacity is used for replicas.  Replicas of the
same shard class must be staggered longitudinally rather than aligned at the
same block numbers.  Staggering produces a denser virtual set of service
points when the runtime may choose among transports.

Example for `M=4`, `W=2`:

    member 0: A replicas at phase 0
    member 1: B replicas at phase 0
    member 2: A replicas at phase 1/2
    member 3: B replicas at phase 1/2

A metadata operation may choose the nearest A from member 0 or 2 and the
nearest B from member 1 or 3 independently.  It is not bound to a fixed A/B
pair.

For `M=8`, `W=2`, an image may use four effective A carriers and four effective
B carriers, or a different weighted split when A is accessed substantially
more often than B.  Replica counts are therefore an optimization result, not a
fixed `M/W` rule.

## 10. Parallel seek model

DECtape transports can be useful in parallel even though the shared Type-136
data path cannot transfer from two units simultaneously.

For metadata requiring A+B, the desired operation is:

    choose nearest A replica
    choose nearest B replica
    start both transports positioning concurrently
    wait for both positions
    transfer A through Type-136
    transfer B through Type-136 only if A says B is required

Mechanical latency is therefore approximated by:

    max(seek_A, seek_B, ...)
      + transfer_A
      + transfer_B_if_needed
      + controller/switch overhead

not by the sum of all seek distances.

This is the principal reason the optimal layout depends on member count.

## 11. Current DTC limitation and required driver extension

The current DAIMOS DTC path serializes search and transfer with the global
`storage_state`.  `dtc_read_block()` refuses a new operation while another is
active, so V1.2 cannot yet overlap positioning requests even though per-unit
`dtc_motion[8]` state already exists.

V1.2 should not replace the Type-136 transfer serialization.  Instead the DTC
driver gains a small positioning interface separating mechanical motion from
data-channel ownership.  Conceptually:

    dtc_position(unit, target_block)
        start/continue search or prepositioning for one transport
        do not claim Type-136 for a block transfer

    dtc_position_status(unit)
        report reached/in-progress/error and update dtc_motion[unit]

    dtc_read_positioned(unit, block, dst)
        acquire the shared Type-136 transfer path
        transfer one block once the unit is positioned

The exact assembly ABI may differ, but the architecture must preserve:

- one small per-unit motion/position state;
- one global Type-136 transfer owner;
- ability for several Type-551 transports to be moving toward targets;
- no large per-request buffers;
- correct timeout/error accounting per unit;
- no global stop that unnecessarily destroys useful motion state on unrelated
  units except where the real controller semantics require it.

This DTC work is useful beyond TSFS because it removes the current assumption
that one tape's mechanical search makes every DECtape transport unavailable.

## 12. Speculative positioning

Class A is intentionally authoritative for deciding which later classes are
needed.  Nevertheless the runtime may preposition likely B/C replicas while A
is being sought or transferred.

For a common A+B operation:

1. choose A and probable B using current `dtc_motion` estimates;
2. start both seeks;
3. read A;
4. if A requires B, read the already positioned B;
5. otherwise leave B positioned for possible future use and avoid its block
   transfer.

Rare class C requests should not normally incur transfer cost, but the host
profile may justify speculative positioning when a known boot transition makes
C highly probable.

## 13. Host-side optimization problem

`mktsfs` owns all expensive layout choices.  The optimizer considers at least:

- member count `M`;
- candidate shard width `W`;
- compact metadata word counts per semantic class;
- replica count per class;
- longitudinal replica positions and phase offsets;
- file/data placement around metadata anchors;
- relative-distance bit width and escape-record count;
- tape-distance cost;
- reversal/turnaround cost;
- member-switch/controller cost;
- parallel seek cost using the maximum seek among concurrently positioned
  shards rather than the sum;
- expected transfer count per operation;
- boot/runtime transition weights from an external profile;
- capacity consumed by metadata replicas.

The optimizer should minimize a weighted objective combining runtime latency
and metadata size while obeying hard correctness and capacity constraints.
Because the filesystem is immutable, expensive dynamic programming,
branch-and-bound or other host-only search methods are acceptable.  Runtime
must not reproduce the optimizer.

For small images the builder should seek an exact optimum or prove a tight
bound where practical.  For larger images a deterministic bounded heuristic
may be used, but `mktsfs` must report the resulting measurable properties:

- chosen `W`;
- words used in every shard class;
- replicas per class;
- worst-case nearest-replica distance;
- expected weighted seek cost under the supplied profile;
- escape-record count;
- metadata capacity overhead per member.

## 14. Transition profiles

Workload knowledge must not be hard-coded into `mktsfs`.  The image build may
provide a separate transition/profile input.  A DAIMOS root profile can weight
the normal sequence, for example:

    INIT -> MOUNTALL -> FSTAB -> INITTAB -> LOGIN -> PASSWD -> DSH

The profile may also express access frequencies or probabilities for pathname
components and executable/data transitions.  `mktsfs` uses the profile to
choose file regions, shard replica weights and speculative positioning value.

Without a profile, `mktsfs` uses a deterministic generic objective emphasizing
worst-case metadata seek distance, low escape count and compact placement.

## 15. Integrity and recovery

Every optimized shard carries enough identity to reject a stale or unrelated
replica and has its own checksum.  Set ID, generation, class and replica/layout
identity must be validated before use.

On failure, the runtime tries another replica of the same required class,
preferably the next-lowest predicted latency.  If the optimized representation
cannot provide a complete valid metadata answer, the implementation falls back
to the canonical V1.1 metadata.

TSFS is read-only.  No in-place repair, replica synchronization or mutable
nearest-copy state is required.

## 16. Mount and boot handoff

The current mount ABI already reserves four TSFS-specific words in the 20-word
handoff, including one currently reserved word.  V1.2 should preserve the
syscall size and repack these words to describe:

- the logical-member to physical-DTC-unit map;
- V1.1/V1.2 runtime format selector;
- shard width `W`;
- compact placement/replica class parameters;
- canonical recovery locator as needed.

Exact bit allocation should be chosen only after the compact V1.2 encoder is
prototyped.  The design must prefer derived placement over resident location
arrays.

KINIT performs equivalent transient validation for a TSFS boot root and emits
the same compact runtime description.  KINIT code may grow modestly because it
is transient; permanent KCORE/MRES growth remains the stricter constraint.

## 17. Resident TSFS changes

The resident provider should remain mechanically simple.  Its new work is:

- decode the compact handoff;
- determine which shard class a metadata operation needs;
- choose the lowest-cost replica using `dtc_motion` and the derived placement;
- request prepositioning of multiple units when useful;
- transfer the required one-block shards through the shared Type-136 path;
- decode compact namespace/extent records into existing scratch workspace;
- fall back to another replica or canonical metadata on error.

LOOKUP, READDIR, STAT, PARENT, file reads, VFS semantics and D6LZ payload
decoding should otherwise remain structurally unchanged.

No permanent 256/384-word metadata buffer should be introduced.  Decoding must
operate from the existing block workspace or similarly bounded transient
storage.

## 18. Tool and component responsibilities

### `DAIMOS/tools/host/mktsfs`

Major changes:

- V1.2 compact semantic encoder;
- adaptive shard-width selection;
- relative-location and escape encoding;
- replica-count optimizer;
- staggered one-dimensional placement;
- multi-member parallel-seek cost model;
- data-region layout optimizer;
- optional external transition profile;
- V1.1 canonical metadata generation retained.

### `DAIMOS/tools/host/tsfscheck`

Major changes:

- validate every shard identity/checksum;
- decode V1.2 and compare it logically with canonical V1.1 metadata;
- verify derived placement and non-overlap;
- verify all local relative distances are representable;
- verify escape records and cross-member mappings;
- verify every required shard class has sufficient valid replica coverage;
- report chosen layout/cost properties.

### Userspace `MOUNT.TSFS` / scanner

Moderate changes:

- recognize V1.2 descriptors;
- validate the optimized metadata structure transiently;
- discover all eight possible members;
- construct the compact runtime handoff without retaining metadata tables.

### KINIT TSFS boot scanner

Moderate transient changes equivalent to the userspace scanner.

### DTC driver

Small but important architectural change: separate concurrent mechanical
prepositioning from serialized Type-136 block transfer.

### Resident TSFS provider

Small change relative to host tooling: shard selection, bounded decoding and
fallback.

### VFS and syscall surface

No semantic change and no mount-syscall size increase expected.

## 19. Recommended implementation order

Implementation should proceed in this order so the on-media format is derived
from measured packing rather than guesswork:

1. Add a host-only prototype compact encoder for the current root metadata.
2. Measure exact class A/B/C word counts and prove the minimum feasible `W`
   for 1..8 members.
3. Implement the one-block shard format and decoder in DAIMOS `tools/host` only.
4. Extend `tsfscheck` and require logical equivalence with V1.1 metadata.
5. Implement relative-distance encoding and the escape format.
6. Implement single-member longitudinal replica placement and measure seek
   bounds.
7. Implement multi-member staggered replica optimization using the parallel
   seek `max()` cost model.
8. Add transition-profile support and data placement optimization.
9. Extend userspace `MOUNT.TSFS` validation/handoff.
10. Extend KINIT boot-root validation/handoff.
11. Add DTC preposition/search-only support with per-unit state while retaining
    one global Type-136 transfer owner.
12. Add resident nearest-shard selection and compact decoding.
13. Test 1-, 2-, 3-, 4- and 8-member sets under SIMH and AAP, including damaged
    replicas, reversals, simultaneous positioning and canonical fallback.
14. Measure AAP boot/login latency against V1.1 before making V1.2 the default
    root-image format.

## 20. Acceptance criteria

V1.2 is complete when all of the following hold:

- one through eight members are supported;
- every optimized metadata shard is exactly one physical DECtape block;
- the builder selects `W` from actual packed metadata and available members;
- surplus members are used as staggered replica capacity where beneficial;
- multi-shard positioning can proceed concurrently on independent transports;
- actual Type-136 transfers remain correctly serialized;
- common pathname operations avoid unnecessary B/C shard transfers;
- current-root optimized metadata fits the measured shard plan produced by the
  prototype, with no undocumented size assumption;
- corrupted optimized shards fall back to replicas/canonical metadata;
- V1.1 media remains readable;
- no large permanent metadata buffer is added to the kernel;
- `mktsfs` and `tsfscheck` report enough layout metrics to compare optimizer
  changes objectively;
- SIMH and AAP boot-root regression tests pass;
- AAP demonstrates a material reduction in boot/login seek latency versus V1.1.


## 21. TSFS-root resident module profile (2026-10-12)

An explicit `ROOT=tape` PDP-6 image uses TSFS as its root filesystem.
It never installs D6FS, even if Type-270 disk or Type-236 drum hardware is
present. KINIT omits the D6FS MINIT/MRES entry and will not select a D6FS
root in this profile. The raw DSK/DRM drivers, LOGSTORE, MEMFS, and
auxiliary swap/backing services remain available; excluding D6FS does **not**
remove those physical devices. A TSFS root uses at most one raw auxiliary
DSK/DRM unit and therefore omits BLOCKSET and BADMAP MINIT/MRES packages.
Neither package is involved in direct AUXSTORE access.

In the mixed `ROOT=auto` image, the D6FS MINIT also checks the root selected
by MINIT and declines installation when it is DTC/TSFS. The mixed image still
carries both filesystem packages, and its static worst-case resident size is
not yet within 16K; this is not a claim of auto-root size acceptance.

The separately linked TSFS-only build now uses **15,257 resident words**.
Its highest resident address is **15,304 decimal**, leaving **1,079**
addressable words below octal `040000`. Disabling the unused BADMAP package
saves 65 resident words; BLOCKSET was already omitted from the single-root
resident count but is now absent from the linked image. Disk and drum profiles
continue to retain BLOCKSET/BADMAP.

The compact TSFS-root image no longer creates `/PICTURES` or imports any
staged pictures, while D6FS image deployment remains unchanged. With pictures
removed, the single-member TSFS media image packs successfully in the tested
configuration (approximately 578 KiB) without expanding media capacity.
`daimos-testkit` checks the linked kernel with
`test-daimos-tsfs-root-no-d6fs` and the actual media manifest/image with
`test-daimos-tsfs-root-no-pictures`. The media test uses a diagnostic DSH
size override because the independent production DSH limit remains in force.

Full TSFS boot acceptance is not yet proven: a separate simulator boot reaches
LOGSTORE/MEMFS/DTFS initialization but halts before LOGIN (`MUUO105`). Do not
conflate a successfully packed tape image with a successful root boot.


---

## Part 3: Historical tape-root test reconciliation

*Relocated from `STATUS/DAIMOS-DECTAPE-ROOT-TEST-RECONCILIATION-20261028-V577.MD` (original text follows).*

# DAIMOS native DECtape regression reconciliation, v573–v577

Date: 2026-10-28.

## Root-selected module contract

`module_minit.c:dtfs_minit()` explicitly does not install the DTFS/TSFS
MRES when `root_select_class() != KINIT_ROOT_DTC`. A D6FS disk-root test
cannot demand a successful runtime `MOUNT.DTFS`, even if the kernel's direct
DECtape I/O and userspace `FSCK.DTFS` work. Under an actual tape-selected
root the provider is installed. `MOUNT.TSFS` is not an available executable
in the current userland; historical test fixtures referring to it are stale.

## Accepted regressions

- **v573**: `daimos-dtc-online.sh` (then named with a v1 suffix), two fresh disk-root boots with
  preserved Type-551 media, formatting and native checking on boot one,
  independent `FSCK.DTFS NATIVE OK` on boot two. Both disk-root `MOUNT` and
  `MOUNT.DTFS` reject as specified by root-selected module policy. PASS.
  Testkit `e73ebb7`.
- **v575**: `daimos-tsfs-scan-v2-test.c` validates eight-member direct
  scanner result and metadata, and rejects a ninth member; deleted the
  old `SYS_TSFS_*` mount-handoff ABI assertions, since that ABI was retired.
  PASS, testkit `878657d`.
- **v577**: `daimos-tsfs-root-directory-v577.sh` uses a real tape-selected
  TSFS boot and extended root manifest to validate `/` and nested
  directory lookup, `LS`, regular-file and directory `STAT` on SIMH.
  PASS. Matrix target `test-daimos-tsfs-dir` now uses this supported path
  instead of retired secondary `MOUNT.TSFS`; testkit `8a66c84`.

## The meaning of early `?RT`

`kinit_boot()` emits `?RT` if root mount/validation fails or the selected
root does not contain a regular `/SYSTEM/INIT`. It is **not** a special
second-boot diagnostic. V573 completed a second boot successfully after
restoring the pristine DSK root but retaining formatted Type-551 media.
Reusing mutated media without establishing the state and selected root
can lead to an independent root failure; determine the precise cause from
root-selection and filesystem evidence rather than treating every `?RT`
as a generic DTC error.

A positive secondary native DTFS mount under a tape-selected root is a
separate acceptance objective and is not claimed passed here.


---

## Part 4: Historical tape diagnostics

*Relocated from `STATUS/DAIMOS-DECTAPE-ROW027-RT-DIAGNOSTICS-20261028-V579.MD` (original text follows).*

# DAIMOS DECtape row-027 acceptance and ?RT forensic policy — v579

Date: 2026-10-28.

## Accepted test evidence

All ten row-027 targets have individual passes from matrix-order continuation
runs. This is not yet a single full-matrix strict acceptance run.

- v573 two-boot Type-551 native DTFS persistence, including second-boot
  `FSCK.DTFS -O NATIVE` pass. A disk-selected D6FS root intentionally leaves
  the DTFS mount MRES uninstalled: userland DTFS probe works, mount refuses.
- DECtape streaming and TSFS image tests passed unchanged.
- v575 TSFS scanner host test updated for direct `tsfs_scan_result` API and
  validates eight-member layout, member-7 directory metadata, and rejecting
  a declared ninth member. The old SYS_TSFS handoff ABI no longer exists.
- Eight-member TSFS boot, multiextent, D6LZ all pass.
- v577 true tape-root directory test passes listing root and nested entries
  and STAT for directories/files, replacing retired MOUNT.TSFS fixture.
- v578 **positive** DTFS secondary mount, FSCK, root STAT and unmount
  successfully exercised DTC3 on a DTC-selected root with installed MRES.
- v579 production Type-551 reverse single-block read/write passes.

Testkit commits: `e73ebb7` (v573), `878657d` (v575), `8a66c84`
(v577), `43aba54` (v578). DAIMOS TODO commit `8dddd58`.
No new permanent kernel code or RAM overhead was introduced.

## ?RT is a fatal DAIMOS early-boot diagnostic, not a SIMH reset indication

`kinit_boot()` emits `KINIT_ERR_RT` when the root selected by the
root-select MINIT is not successfully mounted/validated, or the mounted
root lacks a regular `/SYSTEM/INIT`. Its occurrence on a second boot is
**not expected behavior** and does not alone prove a particular cause.

For any recurrence, preserve the exact boot ini, simulator transcript,
KCORE map, selected-root/handoff state, and all mutable attached media.
Determine whether the failure was root selection, filesystem validation,
mounting, or missing/nonregular INIT. Reproduce with the failing image
before building a pristine control image. Never treat a rebuild or replacing
media as the repair; fix DAIMOS if the failure is in its code. A successful
fresh-image boot is useful only as a differential diagnostic.


---

## Part 5: Historical TSFS boot-only acceptance

*Relocated from `STATUS/DAIMOS-TSFS-BOOTROOT-ONLY-20261022-V165.MD` (original text follows).*

# DAIMOS TSFS boot-root-only acceptance contract (V165)

Date: 2026-10-22

TSFS is only usable as the filesystem selected at boot. A later
secondary TSFS mount is explicitly unsupported, even if historical
experiments found a path that appeared to permit it. TSFS images are
created entirely in userspace; media writes use `dd`. Neither the
test suite nor documentation should demand that a D6FS-root kernel
load a dormant TSFS MRES merely to mount an additional tape.

## Obsolete tests removed

- `daimos-tsfs-mount-v1.sh`, which invoked `MOUNT.TSFS`
  after a D6FS-root boot
- `daimos-tsfs-dir-v2.sh`, which relied on that same secondary mount
  for directory/stat checks
- `daimos-tsfs-scan-v1.sh` and its v1 C fixture, which were
  superseded by v2 and still exercised the legacy mount handoff

Their targets have been removed from the Makefile, command coverage
and both active group-027 regression matrix definitions. The v2 scan
fixture retains media scanning, member ordering, eight-member
handling and ninth-member rejection; the obsolete mount-handoff
assertions were dropped. The active v2 scan test passes.

The DAIMOS userspace builder also no longer builds or packages
`MOUNT.TSFS`; its source and standalone SIXMD manual were removed.
The user-level mount syscall stub, its extension dispatch entry and
the userspace mount-handoff builder are also removed, together with
their private metadata validation code. The extension selector now
uses the existing unsupported-operation handler.

KINIT's boot-root path must remain available: `tsfs_boot_mount_root`
invokes `FS_MRES_OP_MOUNT_UNIT` against the resident TSFS provider,
which still calls `tsfs_mount_set`. That operation is **not**
the obsolete `MOUNT.TSFS` user command and was deliberately retained.
The shortened userspace TSFS scanner continues to pass its eight-member
and ninth-member rejection tests. C99 scanner compilation, libc syscall
assembly, manual validation and a production-image dependency preflight
have also passed. A fresh tape-root full boot remains to be retested.

## Remaining group 027

Maintain and validate DECtape block/stream/reverse I/O, TSFS
image creation, scanner correctness, eight-member boot selection,
multi-extent reading and compressed extents. Retest those paths
under KCC and GCC. No secondary TSFS mount acceptance is required.


---

## Part 6: Historical TSFS secondary mount acceptance

*Relocated from `STATUS/DAIMOS-TSFS-SECONDARY-MOUNT-TAPE-ROOT-20261020-V96.MD` (original text follows).*

# DAIMOS secondary TSFS mount on tape-root system — V96

**Historical result, superseded 2026-10-22 (V165):** This experiment
does **not** describe a supported filesystem interface. TSFS is
accessible only as the boot-root filesystem; post-boot MOUNT.TSFS was
retired and its dependent tests were removed. Image creation and
DECtape writes belong in userspace tooling and `dd`. The historical
observations below are preserved for diagnostic provenance only.

## Scope

The non-size functional acceptance of an independently mounted TSFS volume
was reproduced under a 256K PDP-6 SIMH boot. The OS booted from a TSFS
root on DTC0 and attached a separate three-member TSFS set on DTC4–6.
Strict 32K and permanent-size testing were **not** performed and remain
deferred.

The secondary set was built with `mktsfs -n 3 -i 1:2345 -g 7`, using a
small manifest with `/README`, `/DOC/INDEX`, and `/SYSTEM/EXEC/HELLO`.
The bootable root was also generated with `mktsfs`, keeping the normal
DAIMOS userspace programs and adding `/MOUNT/DT0` and `MOUNT.TSFS`.

## Observed result — 3/3 PASS

The v96 SIMH harness successfully executed:

1. `MOUNT.TSFS /DEV/DTC4 /MOUNT/DT0` — PASS; no `MOUNT FAILED` output.
2. `STAT /MOUNT/DT0` — PASS; read-only directory `TYPE 1`, `WORDS 0`,
   `MODE 0555`.
3. `LS /MOUNT/DT0` — PASS; `README` and `DOC` entries present.

The harness's authoritative three-probe report is preserved at
`$TMPDIR/daimos-tsfs-tape-root-v96/report-v96.md`; serial simulator output
is in `$TMPDIR/daimos-tsfs-tape-root-v96/run-v96/dcs0.log`.

## Interpretation and remaining acceptance work

The mount succeeds with the existing tape-root provider, without making
TSFS permanently resident in a disk-root kernel. The original group 027
`test-daimos-tsfs-mount` and `test-daimos-tsfs-dir` fixtures boot from D6FS,
where the optional TSFS provider is not loaded; their failure is **not**
evidence that secondary TSFS mounting on a supported tape-root system is
broken.

V96 verifies mounting, mounted-root metadata, and root-directory listing.
It does not yet replace the complete original directory/stat oracle with
all of its nested-file checks, nor does it establish atomic group-027
acceptance. The reusable tape-root test fixture and full group rerun remain
pending. Other failing non-size functional groups remain separate.


---

## Part 7: Historical DTC runtime acceptance

*Relocated from `STATUS/DAIMOS-GROUP030-DTC-ROOT-RUNTIME-20261022-V178.MD` (original text follows).*

# DAIMOS group 030: root-selected DECtape runtime V178

Date: 2026-10-22

Against immutable DAIMOS commit `40bc094`, testkit
`daimos-simh-dtc-selected-v34.sh` successfully built and booted a
real `BOOT=dtc ROOT=tape` image on the corrected SIMH PDP-6.
The simulator transcript reported `DTC OK`, `DTFS LOADED`, INIT,
ROOT login and DSH. Both external ECHO and PWD probes passed.
Evidence: `$TMPDIR/daimos-dtfs-root-supported-v178.log` and
`$TMPDIR/daimos-simh-dtc-selected-v34-30045/report-v34.md`.

The testkit now exposes this supported configuration through
`test-daimos-dtfs-tape-root-runtime-v178`, included in both
group-030 matrix definitions.

This does **not** replace the older `dtfs-runtime` integration
fixture. That suite still boots from D6FS and demands a secondary
DTFS mount although `dtfs_minit` installs its provider only when
DECtape is selected as the root. The suite's file creation,
overwrite, rename, deletion and reboot-persistence checks must
eventually be reworked into a valid configuration, without making
DTFS/TSFS permanently resident on D6FS boots. Full group-030
KCC/GCC functional acceptance is not yet complete.

---

## Part 8: DAIMOS implementation design records (dated)

These records are implementation evidence, not active redesign requirements.

### Relocated from `DAIMOS/design/dtfs-rename-native-fixture-20261026-v453.md`

# Proposal B v453: native DTFS RENAME fixture recovery

The existing daimos-testkit extracted production `dtfs_rename`
fixture failed to link because its standalone assembly omitted the
shared `kconst_1_1` stack adjustment constant defined by the kernel
in `core/ret.s`. The testkit fixture now supplies that same `1,,1`
word, following the previously repaired DTFS UNLINK fixture pattern.

The native PDP-6 DTFS RENAME test passes its ITS, TENEX,
destination-exists, and cross-mount-rejection cases. This tests the
provider body, not the complete FILE-to-VFS syscall transaction.

No production code, ABI, or persistent RAM changed. Full linked
lowmem baseline remains v452 KCORE 8961, KCORE+MRES 15508,
PERMANENT_LAST 15555. No new size reduction claimed.

FILE RENAME still needs both parent paths validated and kept live;
the provider requires old and new names and the VFS must reject
cross-namespace operations. Do not combine it with one-parent
mutation wrappers until the whole ownership boundary is replaced,
measured and regression-tested. Strict 32K remains deferred.


### Relocated from `DAIMOS/design/dtfs-unlink-testkit-link-contract-20261026-v444.md`

# v444: restore native DTFS UNLINK test linkage

The native standalone `daimos-dtfs-unlink-v1.sh` previously failed
before entering its test code with `dlink: undefined symbol:
kconst_2_2`. Its extracted `dtfs_unlink` procedure now uses the
ordinary shared kernel stack constant from `core/ret.s`, but the test
only linked the extracted procedure and its own stubs.

The testkit fixture now defines `.word 2,,2` under `kconst_2_2`,
matching the real kernel constant. This is a fixture linker dependency
repair, not a workaround or kernel change. With the fixture fixed,
`test-daimos-dtfs-unlink` **PASS** (native/ITS, TENEX chain,
corruption and rollback). The earlier v443 FILE/PIPE, UMASK, OPEN
and provider tests were also PASS.

The v443 VFS mutation consolidation itself was not modified.
Accepted KCORE remains 8982 words. Full mutation syscall-level
validation remains outstanding, as the DTFS test exercises provider
unlink directly rather than the VFS mutation bridge.


### Relocated from `DAIMOS/design/tsfs-readdir-projection-20261026-v430.md`

# Proposal B v430 — READDIR projection experiment

Accepted small MRES reduction. In TSFS READDIR the child record pointer
was redundantly copied into AC5 solely to read type bits and then form
the three-word name source. Using AC1 directly leaves the same type
bits in AC011 and copies the name to the caller-owned dirent before
the next provider operation. It does **not** change the global provider
lock or free the shared 128-word workspace earlier.

Full linked GCC PDP-6 lowmem sizes (v429 baseline -> v430):

- KCORE: 8995 -> 8995 (unchanged)
- KCORE+MRES: 15543 -> 15542 (one word saved)
- PERMANENT_LAST: 15590 -> 15589 (one word saved)

Native TSFS multiextent and D6LZ regression PASS. The v429 source
lease guard and new v430 READDIR projection guard PASS. This is not a
concurrent-filesystem stress test. No additional process storage was
allocated. Strict 32K acceptance remains deferred.


### Relocated from `DAIMOS/design/tsfs-value-record-lease-cost-20261026-v429.md`

# Proposal B v429: value-returning TSFS record lease cost gate

Status: read-only source and testkit analysis PASS; no kernel change or
memory saving accepted.

`tsfs_file_record` returns a pointer into the shared 128-word transfer
workspace, using 16 eight-word records/block. `tsfs_extent_record`
returns a four-word record, 32/block. `tsfs_parent_common` passes the
file record pointer to the parent-name consumer. `tsfs_readdir` reads
a parent record and then fetches a child record, so the first pointer
cannot be assumed valid after the second read. The compressed-word
path also consumes data from `fs_block_workspace` in its decoder.

The proposed value-returning API therefore needs at least eight
additional words of per-call storage per copied file record, or four
per copied extent record, beyond saved registers and call linkage.
Copying only a projected subset may cost fewer words, but requires
per-operation ABI analysis and cannot simply replace the existing
record pointer with an unowned address. Meanwhile sleeping physical
I/O still needs buffer ownership until completion, independent of how
later metadata is represented. A blanket value-copy transformation
does not itself remove the global provider lock and is NOT accepted
without an end-to-end total-RAM reduction.

New `daimos-testkit` guard
`tests/validation/daimos-tsfs-record-lease-v429.py` PASS: verifies
record widths, workspace pointer lifetime, parent/readdir consumers,
and D6LZ input dependence. This is a source-level contract guard,
not a real multi-process race test.

Next action: find an operation-specific projection that is already
copied to a caller-owned result (e.g., stat/name), calculate its full
resident and stack impact, and benchmark a reversible implementation
*with* ownership shortening. Reject code growth without a proven
runtime benefit. Global provider locking remains mandatory.

Reference full linked image: KCORE 8995, KCORE+MRES 15543,
PERMANENT_LAST 15590. Strict 32K acceptance is deferred.

