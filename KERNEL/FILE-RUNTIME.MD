# FILE runtime: descriptor and ownership contract

The current FILE table has sixteen process-local two-word descriptors.
The first word contains the canonical vnode with the entire six-bit
mount ID, restricted three-bit provider and local-kind fields, and
FILE metadata in otherwise unused positions. The second word is the
complete 36-bit offset for ordinary descriptors. The explicitly shared
regular-file cursor uses the second word as a kernel cursor address;
its lifetime and allocation rules are described in the shared-position
section below. No descriptor mount-extension bitmap or duplication-family
token is used by FILE.

FLOCK is process-local, vnode-wide and advisory. The regular/lock state
is updated for descriptors matching the full canonical vnode, including
the complete mount identity; separate OPENs of the same vnode inherit
that state. This is not a cross-process locking service. Ordinary DUP,
DUP2 and RUN copy independent offsets unless the descriptor has been
explicitly promoted to a shared cursor. A mount cannot be retired while
a stable process u-area still owns a FILE or cwd reference to it.

Source authority: DAIMOS system/kernel/fs/file.h and file_runtime.s.
This contract supersedes the older FILE mount-extension-map design.
Do not confuse the retired FILE bitmap with separate PURE backing state.

## Historical implementation evidence

The direct-mount cutover (v417, 2026-10-26) saved 110 linked permanent
words in its matched PDP-6 lowmem configuration, without reducing the
allocated u-area. Focused native FILE, path-walk, directmount (2/26/63),
PIPE/TSFS identity, UMASK and source-contract checks passed. The v419
process-lifecycle and sixteen-failure RUN rollback guests passed;
v422 completed the disk, drum and tape root-login matrix. The v423
mount-unlock change saved one further word, and v424's common FLOCK
state table saved three more. Those measurements belong to the recorded
historical source, not the current image.

The earlier v18/v19 extension map and v400 design-only proposal are
superseded. The v442 FILE/VFS opcode-wrapper experiment was rejected:
it added three linked permanent words. It was reverted, and no runtime
acceptance is claimed for that experiment.

Original reports (exact DAIMOS Git snapshot `33720649fc7a7ffb65d085473c80cf5778c1d83c`):

- `design/file-mount-packing-20261016-v18.md`
- `design/file-descriptor-mount-redesign-20261026-v400.md`
- `design/file-direct-mount-cutover-20261026-v417.md`
- `design/file-direct-mount-lifecycle-validation-20261026-v419.md`
- `design/file-direct-mount-root-login-validation-20261026-v422.md`
- `design/file-unlock-mount-live-word-20261026-v423.md`
- `design/file-flock-mode-table-20261026-v424.md`
- `design/file-vfs-direct-op-cutover-20261026-v442.md`

### Earlier FILE/VFS dispatch consolidation

The October 26-27 scoped optimization sequence established the
OPEN flag normalization (v436, all 262144 18-bit inputs), compact
directory projection (v441, all 64 type inputs), common provider
completion (v431), and shared CREATE/SYMLINK request marshalling
(v447). The latter retains a zero E argument for SYMLINK.
The v449 shared TRUNCATE/WRITE guard retains distinct operation
numbers, read-only and executable-backing checks, four-argument
restore, and the separate PIPE fast path. The current source still
uses this guard. RENAME's v472 three-word frame is historical:
the current vfs_rename uses two read-only probes and a combined
provider/mount comparison without that older frame.

The v431 fast-path experiment initially grew the image; its accepted
correction saved three linked words and retained provider lease
release. v436/v441/v447 saved one word each, v449 saved six and v472
saved two in their respective historical linked baselines. Do not
add these deltas to current image measurements. The v473 CREATE
fallthrough experiment was reverted despite passing focused tests
because the fully linked image did not shrink. Original focused
test coverage and limitations remain in the reports. No new runtime
or timing qualification is claimed here.

Original historical reports (DAIMOS Git snapshot `eaa064894b253456ca3e94c40077fdca6cb7e38a`):

- `design/open-directory-projection-20261026-v441.md`
- `design/open-flag-register-abi-20261026-v436.md`
- `design/provider-bridge-no-service-unification-20261026-v431.md`
- `design/vfs-create-fallthrough-size-experiment-20261027-v473.md`
- `design/vfs-rename-ac4-stack-20261027-v472.md`
- `design/vfs-symlink-provider-e-20261026-v447.md`
- `design/vfs-write-truncate-guard-20261026-v449.md`

The remaining dated sections preserve scoped historical results and
are not independent current worklists.

## V20261211.33 - Shared mapped word I/O and blocking read frame

Ordinary mapped READ/WRITE and bounded record append share the
argument handoff and mapped return, preserving each count/flag
contract. The fixed leaf selector survives VM translation in AC5.
TTY and PIPE blocking reads allocate precisely 21 or eight staging
words and restore the saved original pushdown pointer. The maximum
local frame depth remains 27 or 14 words, respectively. Mapping is
released before the provider call and acquired again for result
copying. The pathname lookup return also shares hold release and
normalizes failure to zero. Syscall dispatcher TEXT 655 -> 637;
fixed KCORE -18 (9476/9492), KINIT/MRES/DATA/BSS unchanged. All six
builds, 83 native syscall cases on both CPUs and two minimal 32K
guest repetitions pass. Native cases exercise controlled relocation
while reading, not real live swap pressure. Runner log/exit race
corrected without weakening completion or exit checks. Full PIPE
contention, KA10 guest, timing and stack watermark remain open.

## V20261211.28 - Smaller FILE mount-owner scan

Scan all stable u-areas, cwd and occupied FILE records using only
AC1..7, no four-word callee-saved frame. The full mount identity,
process bounds and stable-u-area ownership remain unchanged.
Native v1523 including seven negative controls and v1531 including
four negative controls pass, as do the current native FILE and
minimal 32K guest. FILE TEXT 1202 -> 1189; across V28 fixed KCORE
-27 words (9678/9694), MRES/KINIT unchanged. Full contention and
stack watermark not requalified.

## V20261211.27 - Shared parent mutation and create frame

Parent resolution plus write/search admission is one common leaf for
both RENAME parents, create operations and UNLINK/RMDIR. SYMLINK
retains its counted-target validation and joins the MKDIR/MKFIFO
selected-provider frame. Preserve each caller's lookup/access failure
normalization and exact provider return. The existing STAT/TRUNCATE
return frame, UID9/GID9 packing and access-result sequence are shorter;
FILE lock relies on the existing AC2-preserving descriptor lookup.
FILE runtime TEXT 1229 -> 1202, fixed KCORE -27 (9705/9721), unchanged
KINIT/MRES/DATA/BSS. Six links, real minimal 32K guest, native FILE
creation/rename/permission and integrated FILE/VFS RENAME pass.
The parent walk has two additional transient stack words; SYMLINK
also saves AC10. Full live mutation, KA10 guest, shared-cursor pressure,
timing and stack watermark remain open.

## V20261211.26 - Register-preserving VFS read-only admission

Internal read-only probe uses AC7 as vnode/scratch and AC0 as boolean,
keeping all six request registers. Public query still returns AC1,
preserves AC0/4..7, and uses AC2/3 as scratch. CREATE, SYMLINK, RENAME
and UNLINK/SETATTR no longer need register-save frames for admission;
TRUNCATE/WRITE share their existing request/PURE ownership frame.
MOUNT restores the four saved arguments with BLT and constructs its
vnode by DPB. Provider free-lease admission excludes caught bits in a
single ANDCAM and retains the distinct recursive and foreign-owner
rules. No change to storage representation or policy. VFS TEXT
933 -> 913, fs_mres TEXT 212 -> 210; fixed linked KCORE -20 words
(9732/9748), unchanged MRES/KINIT/DATA/BSS. Native mutation and STAT
frame regressions, provider lease and fatal-event controls, DTFS/PURE
ownership tests, all six builds and actual minimal 32K guest pass.
The public read-only wrapper adds one transient call word; mutation
frames shrink. Full live mutation, contention, KA10 guest, timing
and stack-watermark qualification remain open.

## V20261210.23 - Shared VFS and mapped syscall frames

Provider LOOKUP and PARENT inherit the original six-bit mount identity
through the same LDB/DPB helper. CREATE uses direct bitfield extraction
and insertion; only LOOKUP substitutes mounted targets. Parent and
parent-name lookup share mount-slot bounds and root crossing, preserving
AC2/3. Native first/second/two-pointer mapping wrappers invoke a fixed
kernel leaf selected in AC6, with the original mapping hold and release
contract. Record append reuses the bounded span helper. VFS CHOWN and
UTIME reuse the CHMOD mutation frame. No resident state change.

VFS TEXT 946 -> 933, syscall dispatch TEXT 685 -> 655. Fixed KCORE
9916/9932 (43 words saved), KINIT/MRES unchanged. All six links, real
minimal 32K D6FS TTY/MonitorFS guest, 74 native syscall ABI cases and
selected parent/lookup/owner regressions pass. Historical integrated
RENAME/SYMLINK fixtures blocked by stale dependencies. Full live
mutation, record-media, timing and stack-watermark qualification open.

## V20261210.22 - Shared FILE/PIPE operations

NEW and DUP use one first-free descriptor scan with the existing
sixteen-entry limit and mount-owner admission before publication.
SEEK shares the WORD I/O cursor-release epilogue. Descriptor cloning
and RUN inheritance use the exact packed PIPE vnode test in
pipe_add_ref; full mount bits still participate. PIPE read/write
share entry validation, frame, wakeup and exit, retaining RH read
count and write LH modifier, separate EOF/EPIPE and wait semantics,
eight native-word ring and transactional last-reference MM release.
Some non-PIPE descriptor cloning/inheritance now incurs a short
rejecting call. No representation or persistent-state change.

PIPE TEXT 338 -> 315 and FILE runtime TEXT 1238 -> 1229. Linked fixed
KCORE -36 words (PDP-6 9959, KA10 GCC/KCC 9975), MRES/KINIT unchanged.
Native FILE table-full/hole, PIPE ring wrap/short transfer, typed
final-close and interrupted FIFO OPEN rollback tests pass, as do
mount identity/inheritance and owner/barrier regressions. Real
minimal 32K D6FS TTY/MonitorFS guest passes with 112 words beyond
the unchanged stack reservation. Full live FIFO/shared-cursor pressure,
KA10 guest and timing/watermark qualification remain open.

## V20261210.21 - Shared pathname syscall frames

CHMOD/UTIME resolve a pathname and check ownership through a shared
leaf returning the exact vnode or zero. CHOWN/MEMFS MOUNT use one
root-checked path/two-scalar frame and an explicit kernel leaf selector.
Preserve mode truncation, full TIME36, full-width scalar arguments,
provider return codes and mapping release before provider mutation.
No resident data or interface change. Native 64-case syscall ABI test
passes including ownership/refusal and mapping lifetime. Actual minimal
32K D6FS TTY/MonitorFS guest passes. Full live mutation/MEMFS mount and
stack/timing qualification remain open. Across V21, fixed KCORE saves
11 words, PDP-6 9995 and KA10 10011; MRES and KINIT unchanged.

## V20261210.16 - Shared FILE admission and MonitorFS namespace ownership

Character and word I/O share descriptor lookup, non-directory/append
classification, requested permission and cursor acquisition. Character
read/write share their completion frame, retaining read EOF and error
semantics and incrementing the exact offset only on success. Bulk
record/pipe modifiers retain separate checks. The native word syscall
preflight preserves buffer/fd/count in AC2/6/7 without redundant stack
saves across the AC1-only FILE lookup and vnode-mask leaves.

The existing pinned MonitorFS MRES owns synthetic parent and component
names, synthetic root/MONITOR lookup and readdir, and their shared name
table. VFS retains mount crossing, generic provider fallback and raw
readdir. New MFS exports 8..11 replace the old external format-slot
binding; the formatter remains internal. Necessary MINIT binding only.
Native FILE read/write and path tests, and an actual minimal 32K D6FS
boot with cooked TTY plus root/MONITOR enumeration, provider fallback,
CTY/process chdir/getcwd and parent checks pass. Full live cursor
pressure and timing remain unmeasured. MFS grows 185 resident words;
combined configured lowmem fixed+MRES shrinks 70 across the V16 pass.

## 2026-12-08 V149: explicit nonfatal word-pipe control write

WRITE_WORDS count LH=1 (SYS_WRITE_PIPE_NOEVENT, 01000000U) opts into
returning -1 on a broken word-pipe reader instead of issuing PIPE.
Positive RH count required; other LH values, nonpipe descriptors and
nonwritable endpoints reject. Native staging still copies at most eight
words and preserves modifier through a full-pipe wait. Ordinary LH=0
writes retain original fatal PIPE semantics. No descriptor or persistent
state growth; pipe +4 TEXT, dispatcher +8 TEXT. DSH uses only for group
control transfers. Native GCC96K test includes valid short transfers,
invalid requests, already closed reader, ordinary fatal writer and
blocked writer woken by close; 7/7 CLEAN. Integrated source. KCC and
full pressure acceptance open.

## 2026-12-08 V145: explicit shared regular-file position

The existing two-word FILE descriptor retains its full inline 36-bit
position by default. Ordinary DUP/DUP2 and RUN keep the V400/V417
independent-offset contract. Explicit DUP2(fd, fd | 0400000) requests
self-promotion to a shared regular-file cursor; invalid FD16 and
mismatched or extra flag bits still fail. Nonregular descriptors require
no cursor. Promotion allocation failure leaves the source intact.
LH040 denotes a shared cursor address in the second descriptor word;
canonical vnode and existing metadata remain unchanged. A cursor is
three MM KERNEL_DYNAMIC words, owner015: offset, refcount, unlocked
wait event. No new static BSS or process u-area words. DUP increments
the shared reference; RUN publishes references only at the existing
all-mappings-validated commit boundary. READ/WRITE/SEEK hold the cursor
lease over provider calls; wait is interruptible. CLOSE retains its
entry on sync or last-reference MM refusal; last successful release
frees the cursor. Explicit poisoned-volume FD abandonment drops the
same reference. DSH promotes opened redirection files and duplicated
sources, preserving the old ABI for other callers.
Integrated source FILE baseline +29 cases pass GCC/KCC on SIMH/AAP;
K02 source-linked RUN/PIPE checks and two mutants pass. Real GCC96K
D6FS7/7 and DSH31/31 CLEAN (two concurrent writers, 160 reuse cycles).
Remaining qualification: real provider/MM refusal, held-cursor
STOP/CONT/termination, KCC kernel and pressure. No installation.

## v1100: preserve display-list MM failure through replacement rollback

The DPY FILE close (`WRITE_WORDS` count zero) already preserved the
allocator's -4/-5 on STOP failure. Replacement with a pinned or
misowned previous display list was different: after freeing the
unpublished new list, `dpy_write_words` incorrectly returned generic
-1. It now saves the original old-list `mm_free` result in an existing
stack local and restores that exact status after successful rollback.
All published display-list ownership, refresh state and IOWD remain
unchanged on refusal. Native source-linked PDP-6 v1100 checks both
-4 and -5, later recovery and two unsafe failure-path mutations.
No permanent RAM or additional ownership word is required.

## 2026-11-04 v1099: typed final PIPE/FIFO close rejection

The final PIPE/FIFO `file_close_entry_v865` delegates to
`pipe_close_ref`, which must not remove a descriptor, publish the
reader/writer reference decrement or lose a named FIFO when the last
owned MM extent cannot be freed. The preexisting v870/v899/v900
transaction already retained those owners after a failed `mm_free`.
The failure return, however, was collapsed to generic -1.

v1099 preserves the actual `MM_ERR_BUSY` (-5, physical pin) or
`MM_ERR_INVAL` (-4, invalid type/owner) through PIPE -> FILE close.
Anonymous PIPE failure returns without changing its counts. Named
FIFO failure reinserts the same object into the active list using
scratch AC3, leaving the original MM return in AC1. Invalid *PIPE
arguments* still take the generic error path; successful last and
nonfinal close publication and hardware behavior are unchanged.
Neither failure classification grants permission to free another
owner's extent, recycle an FD or fabricate a successful close.

Native PDP-6 v1099 links the actual production FILE entry, PIPE close
and FIFO unlink against deterministic typed failure returns. Both
failed descriptor/reference/list owners survive and are subsequently
released exactly once. Four deliberately unsafe variants are rejected:
collapsing either error, losing FIFO list ownership and publishing
references before final MM free. The v1096 P0-D component matrix and
v1087 transitive no-allocation plus 11 negative mutations PASS. The
full 256K production KCC image builds at unchanged KCORE endpoint
`023162` octal; no new static state or ABI fields are introduced.
The real-MM v899 and v900 booted pin/unpin acceptance tests remain
independent evidence for the underlying physical ownership protocol.

## 2026-11-01 v902: legacy PIPE integration acceptance

THE UNCHANGED HISTORICAL ANONYMOUS-PIPE GUEST TEST NOW PASSES AFTER
THE v901 CHARACTER-DISPATCH FIX. A VERSIONED HEADLESS PDP-6 HARNESS
RUNS CREATE, READCHAR/WRITECHAR, EOF, EPIPE, DUPLICATE FILE REFS,
RUN-INHERITED PIPE REFS, BLOCKING WAKEUP AND NORMAL HALT. THIS IS AN
INDEPENDENT FULL-SYSTEM REGRESSION, WITH NO PRODUCTION CHANGES.

## 2026-11-01 v901: PIPE READCHAR/WRITECHAR dispatch

NATIVE PIPE AND FIFO STREAM VNODE `070001` SUPPORTS CHARACTER I/O
USING THE SAME RING AS THE WORD-I/O SYSCALLS. EACH CHARACTER IS ONE
COMPLETE WORD IN THE PIPE STREAM. READCHAR REPORTS ONE SUCCESSFUL
WORD OR ZERO ON EOF; THE FILE LAYER TRANSLATES ZERO TO -2 AND
RETURNS THE CHARACTER. WRITECHAR CONVERTS A ONE-WORD WRITE RESULT
TO ZERO SUCCESS, PRESERVING BROKEN-PIPE ERRORS AND WAKEUP POLICY.
MFSDEV CHARACTER HANDLING IS UNCHANGED. NO NEW STREAM STORAGE OR
PRIVATE PIPE CHARACTER BUFFER IS ALLOCATED.

THE PRE-v901 NATIVE CODE FAILS WRITECHAR ON PIPE DESCRIPTORS. THE
NEW NATIVE TEST AND A BOOTED 256K PDP-6 USER SYSCALL TEST BOTH PASS,
INCLUDING INTEROPERABILITY OF CHARACTER AND WORD OPERATIONS,
EOF AFTER FINAL WRITER CLOSE, AND STABLE FILE-SLOT ACCOUNTING.
THE v899/v900 REAL-MM CLOSE/RETRY TESTS ARE SEPARATE AND STILL PASS.

## 2026-11-01 v900: named FIFO linked-list restoration on MM_BUSY

THE FINAL REFERENCE TO A NAMED FIFO MUST NOT DROP ITS FILE OR
LIST MEMBERSHIP WHEN THE EXACT PHYSICAL PIPE EXTENT CANNOT BE FREED.
A FULL 256K PDP-6 GUEST PROVES THIS WITH THE REAL MM ALLOCATOR:
ONE TEST-ONLY PHYSICAL PIN CAUSES MM_ERR_BUSY AFTER THE FIFO IS
UNLINKED FROM THE ACTIVE LIST. THE NORMAL v870 FAILURE BRANCH
REINSERTS THE SAME OBJECT. A SECOND OPEN JOINS THE RETAINED STREAM,
WHICH IS VERIFIED THROUGH CROSS-DESCRIPTOR WORD I/O. UNPINNING
PERMITS FINAL CLOSE, AND NEW OPEN/CLOSE SUCCEEDS. ONE PIN, ONE
BUSY RELEASE, ONE UNPIN, ZERO ERRORS, NORMAL HALT.
NO PRODUCTION CODE OR PERMANENT DATA CHANGED. PERMANENTLY FAILING
PROVIDERS STILL REQUIRE SAFE REPAIR, NOT FORCED RECLAIM.

## 2026-11-01 v899: verified PIPE final CLOSE under real MM_BUSY

A full 256K PDP-6 guest now verifies the native PIPE last-reference
transaction against the real MM allocator. A disposable test-only
kernel pins the exact anonymous PIPE extent at the last CLOSE.
Physical `mm_free` refuses it with MM_ERR_BUSY. The descriptor and
reader count remain owned; the pipe can still deliver EOF via its
word-read interface. A second CLOSE unpins and frees the extent;
the descriptor disappears and a new PIPE operates normally.
SIMH PASS: one pin, one rejected MM release, one unpin, zero errors,
and normal HALT. This validates transient provider rollback, not a
right to force-close or reclaim a permanently pinned/invalid owner.
No production code or ABI changed.

## Historical pre-cutover FILE lock mount identity (v321)

Before the direct-mount cutover, the FILE runtime checked FLOCK conflicts
using canonical vnode identity, descriptor owner, regular-file lock state
and two high mount-identity bits stored in the u-area extension. That
encoding is historical and no longer used by FILE.
The high mount bits must participate in both the conflict scan and
state-update scan. Otherwise distinct mounts with matching low vnode
fields could interfere with one another.

As of DAIMOS commit ac8e5ab (2026-10-25), the two scanning paths use
one private assembly leaf, `file_lock_mount_ext_v319`. It takes the
current descriptor-pair address in AC2, returns the two-bit mount
extension in AC0, and preserves AC4, which holds the packed descriptor
word. The public descriptor layout, vnode representation, lock ABI,
provider dispatch and lock semantics do not change. No new resident
storage or provider interface is introduced.

Full GCC lowmem disk-root links comparing committed pre-change source
with the new source: KCORE 024764 -> 024756 octal (10740 -> 10734
decimal words); KCORE+MRES 036520 -> 036512 octal (15696 -> 15690
decimal words); PERMANENT_LAST 036577 -> 036571 octal. Total saved:
six permanent words. MRES component sizes are unchanged.

The daimos-testkit GCC fixtures `target-file-pdp6`,
`target-file-walk-pdp6`, `test-daimos-vfs-stat-frame`, and
`test-daimos-pre-dsh-fs-closure` passed. Lock fixture coverage includes
shared/exclusive conflicts and unlock operations. At that stage, a dedicated colliding-low-vnode test remained
open. The later v417/v424 directmount acceptance covered mount
isolation, including IDs 2, 26 and 63. Strict 32K acceptance remains deferred.

## VFS CREATE request-mode staging (v322, 2026-10-25)

The shared CREATE/MKDIR/MKFIFO staging routine now moves the masked
creation mode straight from AC6 to request AC4 rather than taking an
unnecessary step through AC3. The mode's umask processing, existing
stack-passed node-result argument and provider ABI are unchanged.
The GCC lowmem full link saves one additional permanent word:
KCORE 024756 -> 024755 octal (10734 -> 10733 decimal),
KCORE+MRES 036512 -> 036511 octal. The four targeted file and VFS
regressions passed; strict 32K acceptance remains deferred.

## Provider service index normalization (v324, 2026-10-25)

The KCORE register gateway normalizes public provider numbers 4..7 to
service-table indices 0..3 immediately upon entry. MEMFS index zero
continues directly without taking the physical-provider lock. For DTFS,
D6FS and TSFS, the seven saved request registers now contain the table
index; the lock acquisition, sleeping wait, complete provider call,
release and wakeup sequence remain unchanged. There is no second
provider-index subtraction after restoring registers. Invalid IDs still
select the no-service return. This is private implementation staging,
not a change to the register provider ABI or MRES service jump table.

Measured full GCC lowmem disk-root link versus v322: KCORE 024755 ->
024752 octal, KCORE+MRES 036511 -> 036506 octal (three decimal words
saved), PERMANENT_LAST 036570 -> 036565 octal. Existing file and VFS
regressions passed. Additional multi-process contention tests remain
appropriate; strict 32K acceptance is deferred.

## Provider lock contract gate (v325, 2026-10-25)

The testkit now provides `make test-daimos-provider-lock-contract-v325`.
It checks source-level invariants of the resident provider bridge:
private AC1..AC7 preservation through wait/retry, MEMFS's direct route,
physical-provider serialization, completion unlock and wakeup, and
restoration of the provider result. This static gate passes for v324.
It is not evidence of correct scheduling under simultaneous requests;
a native multi-process contention test is still required before
changing the lock lifecycle. No additional RAM reduction was made.

## PDP-6 provider-lock register recovery probe (v326, 2026-10-25)

`daimos-testkit` provides `make test-daimos-provider-lock-native-v326`,
which extracts and executes the production `fs_provider_reg_call`
sequence on a native PDP-6 instruction simulator. A test-controlled
lock wait deliberately overwrites request registers before it returns;
the gateway must restore its process-private saved request, call the
correct provider, preserve its return and release the lock. The probe
also verifies the non-serialized MEMFS route. Native fixture PASS.
This is a simulated wait oracle, not simultaneous process execution or
physical-device I/O; real scheduler contention remains unverified.
No production change or permanent memory reduction was made in v326.

## Provider gateway dispatch extension (v327, 2026-10-25)

`daimos-testkit` now runs `test-daimos-provider-lock-native-v327`,
including the existing simulated lock-wait and register-recovery test,
plus D6FS/TSFS service-jump selection and invalid provider-ID rejection.
The extracted production gateway passes on the PDP-6 simulator. The
fixture uses controlled wait/wakeup and service oracles, not real
concurrent processes or physical filesystem I/O. Such a contention
regression remains outstanding. No production changes or RAM savings
were introduced.

## File removal type decision consolidation (v328, 2026-10-25)

The resident `file_remove` path shared by UNLINK and RMDIR now
normalizes the target `vfs_stat` type to a directory boolean and
compares it with the existing operation's desired directory status.
UNLINK still rejects directories, while RMDIR still rejects
non-directories. The vnode lookup, parent access, busy-store protection,
FIFO detach and provider calls are unchanged. GCC lowmem full image:
KCORE 024752 -> 024747 octal, KCORE+MRES 036506 -> 036503 octal,
a saving of three permanent words. Four targeted testkit suites passed;
a dedicated UNLINK/RMDIR type matrix remains a useful follow-up.
Strict 32K acceptance remains deferred.

## Explicit descriptor-table close for fatal-other termination (v865, 2026-10-31)

The PDP-6 fatal-event path formerly replaced the process-global
`file_table` pointer with the victim's descriptor table while calling
`file_close_all`. A provider SYNC call may wait for serialization and
schedule another process, exposing the wrong descriptor table globally.

The resident FILE runtime now has a shared `file_close_entry_v865`
helper, which accepts a descriptor-entry address, and
`file_close_all_at_v865`, which walks a specified stable u-area
descriptor table. Ordinary `file_close(fd)` and `file_close_all`
remain public wrappers with their previous semantics. Fatal-other
event delivery passes the target's table explicitly and never swaps
the current process's `file_table` pointer. The new helper has no
new persistent state or dynamically allocated scratch space.

Native PDP-6 testkit `daimos-file-close-target-v865.sh` executes
production FILE leaves and fatal-other dispatch with instrumented
provider SYNC and process finalization; PASS. Existing direct-mount
v417 PASS on both baseline and changed source. The older v19 check
fails identically before and after this change because it still checks
an obsolete mount-extension position. The linked lowmem KCORE endpoint
improved from 021306 to 021301 octal, saving five words; the separate
020000 endpoint gate still fails.

This fixes cross-process FILE table isolation; it does **not** yet
establish a fully allocation-free OOM kill/reap path. In particular,
provider-lock ownership, failed closes, and teardown of a process that
is holding an I/O lease still require resolution before OOM killing
can be enabled.

## Provider owner visibility for bounded OOM selection (v866, 2026-10-31)

The physical-provider serializer in resident `fs_mres.s` now records
the holder of its lease in the **existing** `fs_provider_ready` word.
An unlocked word has a nonzero RH. A locked word contains
`owner_slot+1,,0`, permitting slot zero to be distinguished from an
unknown owner (zero). Unlock still sets -1 and wakes waiting processes.
The gateway tests RH for availability, so a nonzero LH owner value
cannot make a busy provider appear unlocked.

The KCORE `proc_oom_select_v863` selector excludes the recorded holder
and refuses selection when a busy provider has no known holder. This
prevents OOM from attempting synchronous descriptor cleanup against a
victim known to own that same serialization lease. It does not protect
against other, as-yet unaudited resource locks.

Native PDP-6 provider-lock v326/v327/v866 tests, OOM selector
v863/v866 tests, and the updated static v325 gate PASS. Lowmem KCORE
end increases from 021301 to 021313 octal (10 executable words) with
zero new persistent data words. OOM termination is still disabled
pending full cleanup and fault-injection acceptance.

## Shared CREATE/SYMLINK output publication (v329, 2026-10-25)

`vfs_create_store_result` publishes the canonical returned vnode
through the caller's output pointer saved at `(17)`. A single PDP-6
indirect `MOVEM 3,@(17)` now replaces a pointer load and separate
store. The operation result check, inherited mount ID, provider request
ABI and stack lifetime are unchanged. Full linked GCC lowmem disk-root
image: KCORE 024747 -> 024746 octal, KCORE+MRES 036503 -> 036502
octal, saving one permanent word. Four file/VFS target suites passed.
Strict 32K acceptance remains deferred.
