## 2026-12-14 - Native MM registry and APR regression names

The current native registry runners preserve the independent append and
middle-insertion fixtures; both exercise 32 descriptors. The capacity
runner also passes octal 030 and 0210 runtime descriptor capacities.
The APR handoff and user-fetch tests initially failed because their
older runqueue extraction lacked current constants and runtime context.
They now share daimos-mm-apr-relocation.sh and link the actual return
library. Both original cases pass, including the user-mode breakpoint
at logical 0102 and mapped MOVEM result at physical 020200. The unused
APR-only reclaim entries are fail-stop fixtures, not a pressure model.

Native pinned grow/shrink/transfer, failure matrix, exhaustion class,
compact dispatch, pin lifetime and three pinned PI mutation cases pass.
The original two exhaustion and three PI negative controls pass. All
11 canonical runners replayed; four Make targets syntax-checked and
make check passes. No whole acceptance replay or production changes.

## Current MM and process layout (source audit 2026-12-14)

Current source owners: DAIMOS/system/kernel/mm/mm.h and mm_boot.c,
proc/proc.h, proc_boot.c, proc_swap.h, proc_swap_boot.c,
proc_storage_map.h and proc_packed.h. The following counts are target
36-bit words, not host sizeof values or historical linked sizes.

- Sorted two-word MM extents, implicit free gaps, up to three arenas;
  18-bit physical base, size and owner, three-bit type and eight-bit
  pin count. The bootstrap default capacity is 32; actual KINIT
  descriptor capacity is twice the selected slot count plus eight.
- The process table has three words per configured slot. Boot policy
  selects 8 slots at 32K, two more per additional complete 8K bank,
  capped at 64. Slot 0 and the two highest reserved root slots are
  included. The 256-slot format capacity is not allocated at boot.
- One swap/backing-record word per configured slot plus a packed
  two-bit storage map (ceil(slots/18) words). The BACKSTORE bitmap
  is separate and depends on configured backing blocks; a no-backing
  boot still needs the records and map.
- FREE=0, SIDL=1, SRUN=2, SLEEP=3, ZOMB=4, STOP=6; scheduler state
  5 is not defined. Storage states are RESIDENT=0, DISK=1, PACKED=2;
  no live mode3 and no separate SSWAP scheduler state.
- A live u-area reserves 0510 octal (328 decimal) words including
  its 0415 octal (269 decimal) private executive stack. Stack base
  070, last push 0505, backing 0506, BRK 0507 (octal). Do not add
  the stack reservation a second time in total RAM accounting.
  The u-area stays resident across swap and user-image relocation.

| Installed RAM | Configured slots | MM table words | Process table words | Backing records | Storage map words |
| --- | ---: | ---: | ---: | ---: | ---: |
| 32K | 8 | 48 | 24 | 8 | 1 |
| 48K | 12 | 64 | 36 | 12 | 1 |
| 64K | 16 | 80 | 48 | 16 | 1 |
| 96K | 24 | 112 | 72 | 24 | 2 |
| 128K | 32 | 144 | 96 | 32 | 2 |
| 256K | 64 | 272 | 192 | 64 | 4 |

Current executable backing identity is defined by proc/proc_swap.h.
The one-word resident record packs 18 vnode-index bits, four low
zero-based mount-slot bits and fourteen PURE-text-length bits. The
owning stable credential word holds mount-slot bit 4 at bit 27 and
original provider in bits 28..30. Before a SIDL child owns a u-area,
scheduler RH bit 0 and bits 2..4 temporarily hold that identity; bit 1
retains its rollback meaning. RUN transfers the staged identity to
the new u-area rather than inheriting the parent's backing identity.
Restore must use the owning u-area and verify the original provider
against the live mount; this is not authority to reuse a mount slot.
No additional per-process record word is required. The v20 historical
mount extension predates retention of the original provider; see
DAIMOS Git `b79ad83f91953f2fc0a04d717d8e397d6dcbd329:design/pure-backing-mount26-20261016-v20.md`.

These are source-derived reservations, not new boot measurements.
They exclude fixed globals, arena words, backing bitmap, alignment,
active u-areas, user VMs and other allocations. MM capacity is a
metadata ceiling, not simultaneous process residency. Preserve
ordinary word-granular allocation and 02000-octal APR granularity
as distinct requirements. Use actual current link/boot evidence
for whole-machine RAM and stack qualification.

## 2026-12-14 - Native MM lifecycle suite replaces retired host model

The original MM/swap regression cases have been migrated to source-linked
native tests. `make mm-core` now runs nine targets: MM boot, compaction,
relocation, process-slot policy, scheduler policy, BACKSTORE allocator,
PURE/non-PURE swap, pressure chain and staged VM retirement. All pass.
The original host test source remains byte-identical in
`tests/system/mm-legacy-model`; its retired mm.c build is no longer used.
The slot-policy check remains host-compiled against the production policy;
the scheduler policy runs on PDP-6 and KA10, other native tests on PDP-6.

The native swap fixture now links actual backstore.s allocation/free and
bitmap verification, actual MM compaction, VM relocation/destruction,
MRES reclaim/service/terminal leaves and current scheduler. The original
multi-victim fragmented allocation frees both sleepers before the
06000-word request succeeds; payload and independent backing ownership
are checked. The original overlap-slide case satisfies its request with
no disk write. Equal-priority nonresident selection restores the exact
scheduler winner and consumes READY_ONCE. CONT uses the actual nonfatal
event path, clears stale CPU/sleep age, and performs no read until the
slot-zero service restores the image. VM destruction after resident
allocation refusal or nonresident read refusal releases the correct
owner, and repeated destruction does not free it twice. KINIT's actual
proc_swap_boot_init allocates eight records plus bitmap and packed mode
word, verifies zero initialization, and uses the real reserve/first-fit
allocator. These cases pass on mounts 1 and 26; PURE verifier control
halts at linked PC 002041, distinct from restore-lost 002050.

The existing staged VM retirement regression now links actual storage
mode lookup and VM XIP dispatch leaves, and retains its exact release and
retry assertions plus the original negative control. The underlying MM
and provider outcomes for that isolated retirement test remain controlled
fixtures. Physical sector/provider callbacks, installed-entry aliases,
and excluded fatal-event/exchange paths in the lifecycle fixture do not
qualify guest MINIT, physical media, or the two-owner exchange service.

Seven paths and 31 fixture-private labels normalized. No production
source changes. Full guest scheduler/RT, physical media and historic
matched-source runqueue interleave qualification remain open.

## 2026-12-14 - Native disk-swap ownership and DEVICE gateway replay

The current native PURE/non-PURE swap fixture now checks complete restored
text and writable-tail contents for raw and compressed DXR, all whole-image
non-PURE words, exact sector-derived transfer lengths, sleep/nice state,
finite backing capacity, write refusal, read refusal and successful retry.
The allocator, pin, owner proof, attach, swap-out/in and detach leaves
are actual production sources. In-memory backing and executable providers
model storage, not real media. Both mount 1 and mount 26 pass. The original
PURE verifier control halts at its intended contract violation (linked
PC 002064, object offset 000350); the restore-lost HALT is distinct.

The legacy vm_space_can_swap declaration has no current implementation.
The old victim ranking and physical pin exclusion assertions now execute
against actual proc_swap_victim.s and proc_swap_out: long sleeper,
positive nice, current-owner exclusion, held mapping and pin. The pinned
swap-out leaves the resident owner, pin, mode and payload unchanged.
Original legacy source retained; multi-victim reclaim, equal-priority
nonresident winner/service, swapped CONT and nonresident destruction
still require explicit coverage mapping or native migration.

The older DEVICE-gateway test expected returned errors from a previously
resident transfer implementation. It now reuses the actual SWAP MRES
backstore_io.s body and fixed configuration/mapper leaves through
shared tests/lib/backing_source.py (installed-entry aliases in the test,
not a MINIT installation proof). Eight sectors transfer correctly. First
and third-sector critical losses halt at the exact BACKSTORE leaf, retain
the published backing counts, and do not return to the scheduler; no
wrong buffer progression accepted. The independent real swap transaction
continues to test returned-error rollback and its three existing negative
controls. This follows the accepted critical-media fail-stop policy, not
a new policy or a relaxation of the transaction checks.

The native BACKSTORE fail-stop matrix passes all 17 cases and six original
negative controls. Both gateway runners reuse its exact HALT check. The
BLOCKSET real-map and shared ROOT/BACKSTORE native matrices also pass
with their existing negative controls (shared-root runner now uses the
canonical HALT symbols). Their simulated controller endpoints do not
qualify physical multi-member VOLUME, overlapping PI or guest MINIT.
Eleven canonical test/report/helper paths and 32 private pin/fail-stop
symbols normalized. Historical generated transaction evidence names remain
where the DEVICE runner consumes them. No production source edits.

## 2026-12-14 - Native relocation state and PI6 regression consolidation

The current native compaction suite uses the real MM allocation and
relocation, VM movement, FS overlap-safe copy, runqueue and shared return
leaves. Three previously independent runners share one extraction and link
runner (test-daimos-mm-compaction); all three original assembly fixtures
retain their assertion bodies. A fourth fixture migrates 46 original
host-model relocation assertion sites: full image contents, runqueue
membership, active-owner refusal, multi-move placement, pipe/WAIT sleep,
job stop, duplicate file descriptors, mapping-held and pinned islands.
All four native fixtures pass. The mapping-held island expects the current
typed hard refusal MM_ERR_BUSY rather than the historical fragmentation
result, consistent with the accepted hard-refusal policy below. The old
vm_space_can_swap assertion is retained only in the legacy source and not
claimed migrated. Disk swap and external reclaim are not qualified here.

The native MM relocation descriptor rollback test passes, as do the
capacity and no-fit rollback controls. The obsolete pin-race injector
used mach_pi_disable; its current successor injects at the actual PI6
closure. The old assertion instructions were verified as an ordered
subsequence of the new ones, including the original pin-guard control.
The canonical daimos-k01-relocate-pin-race.sh also verifies preservation
of PI3/PI5 and four negative controls. The older duplicate runner was
removed. Canonical capacity/rollback/pin-race paths replace the old names
in native acceptance. No full guest acceptance replay. The remaining
legacy MM host integration and disk-swap assertions are open; the
26 deterministic scheduler assertion sites now pass natively (see
SCHEDULER.MD).

## 2026-12-14 - Native MM boot and no-partner regression consolidation

Fifty original boot, arena, permanent-MRES reservation, descriptor
exhaustion, allocation preference and pin/free assertion sites were
ported verbatim from the old host MM suite to the source-linked PDP-6
native test `make test-daimos-mm-boot`. It uses current mm_boot.c, the
actual slot-count policy and native allocator/MM leaves. External
pressure callbacks model the absence of reclaimable storage; unexpected
relocation halts. The original host source and helper remain byte-identical
in tests/system/mm-legacy-model. Its remaining scheduler, relocation,
process and swap assertions still require native migration; the old
mm-core target remains blocked on retired mm.c and older interfaces.
The existing slot-policy test also passes.

The native no-partner tests use the current packed storage-mode map
and the shared scheduler retry leaf. The real-MM test retains its
pressure and backing checks, 63 ticks holding the cooldown, expiry on
64, actual free and restore, and six existing executable negative
controls. Both canonical Make targets pass: test-daimos-swap-no-partner
and test-daimos-swap-real-mm-no-partner. Mode publication and scheduler
selection use actual production assembly, while disk transfer and
external reclamation remain controlled fixtures. No physical guest
qualification or new production implementation.

## V20261211.30 - Compact mandatory RUN/EXEC and VM startup

RUN copies contiguous startup results and FILE descriptor pairs with
BLT, retains validated packed counts and exact ownership checks.
VM startup uses the existing AC3-preserving fs_copy_words contract
instead of a per-record stack save; normal argv/env metadata and
logical stack output are unchanged. XIP with either nonzero count
still refuses and zero-count startup never writes the pinned extent.
EXEC removes a tautological BSS bound after masking. All mandatory
loader/VM rollback mechanisms stay fixed. Linked KCORE -21 words
(9622/9638), no KINIT/MRES/DATA/BSS change. Both native CPUs pass
mixed argv/env, env-only, XIP refusal and no-write startup with
controlled provider admission. RUN/EXEC native regressions and
minimal 32K guest pass. Full DSH-dependent XIP, compressed executable
and RT guest tests are blocked by the application size limit;
full pressure, timing and watermark remain open.

## V20261211.28 - Smaller PURE owner scan

The shared backing/mount scan saves three scratch registers instead
of five callee-saved registers. Native LDB/DPB implement packed key,
SIDL state, fifth mount bit and text-length extraction. Preserve
AC0/4..7 and callee-saved registers, including the live AC6 provider
operation. Stack reservations, staged missing-table refusal and
resident versus stable-uarea saved records retain their existing
ownership rules. Native v1563 32 cases and seven negative controls
pass both CPUs, including register preservation. proc_swap TEXT
411 -> 397; total fixed KCORE -27 (9678/9694), MRES/KINIT unchanged.
Minimal 32K guest passes. Historical MEMFS v1938 fixture lacks the
current storage-mode leaf; full media contention/timing remain open.

## MonitorFS residency

The kernel and PDP-6 boot Makefiles select MONITORFS_MRES_ENABLED=1
with override, not an optional production resident/MRES choice.
Fixed MonitorFS dispatch entries refuse before the pinned package
is installed. The historical extraction experiment's 1030-word
package and initial INIT-without-LOGIN result are not current
measurements or blockers. Its original design and experimental
scope remain available in DAIMOS Git
`b79ad83f91953f2fc0a04d717d8e397d6dcbd329:design/monitorfs-mres-extraction-v13.md`.
Measure fixed KCORE, the installed MRES and total permanent RAM
separately; relocating code is not necessarily a RAM reduction.

## V20261210.24 - MonitorFS-owned teardown diagnostics

Read-only GETTEARDOWN classification and FILE/MM diagnostic formatting
now reside in the pinned MonitorFS MRES, export 12. The fixed gateway
refuses before installation. Preserve the diagnostic ABI, FILE/PREVM/
post-VM stage precedence and witness encoding. All actual process/MM
teardown, retry ownership and exact MM probes remain fixed. No new
resident state. Fixed KCORE PDP-6 9789, KA10 GCC/KCC 9805 (127 words
saved); MFS +129, combined resident configuration +2. All six links,
seven native teardown/MM regressions and actual minimal 32K guest
with installed GETTEARDOWN pass. Only 15 words beyond unchanged boot
stack reservation; no new timing/watermark or full fatal pressure tests.

## V20261210.18 - Shared VM and storage-mode operations

The independent two-bit storage map retains RESIDENT, DISK and RAW
PACKED across temporarily inconsistent VM transition metadata. A
single validated lookup serves mode expectation and VM destruction;
invalid slots, absent map and retired mode 3 refuse. Publication uses
one XORM of the old/new mode difference under the existing transition
lock, preserving neighboring slots and rejecting negative new modes.
Mapping hold/release share atomic control-word bit updates. BRK uses
MM's exact-base search, rejects a missing stable u-area base, and
shares relocated-tail zeroing. MEMFS XIP query/release marshalling
is shared without changing release/rollback order.

Fixed PDP-6 10153, KA10 GCC/KCC 10169 (21 decimal words saved); MRES,
KINIT and resident data unchanged. Configured lowmem fixed+MRES 18053,
full 24299. Actual minimal 32K D6FS TTY/MonitorFS guest passes with
103 words beyond unchanged boot stack reserve. Native storage-map,
mapping, BRK/OOM, RAW terminal/service and swap transaction tests and
their exercised negative controls pass. Full live pressure/relocation,
KA10 guest, timing and stack watermark remain open qualifications.

## V20261210.17 - Compact fixed MM allocator

Exact-base lookup, allocation and upward relocation share the sorted
lower-bound scan. Exact lookup retains the extent_count miss result.
Removal shifts the allocated two-word descriptors down with a forward
BLT (destination below source); insertion shifts pairs backward.
The fit scan reuses its current extent address and base rather than
rereading them after gap selection. Arena alignment mask is invariant
within the feasibility scan. Shared retry and PI epilogues preserve
typed results, ownership, pins, low/high preference, bounded reclaim,
and the distinct PI6-only versus global PI exclusion contracts.
No changes to persistent representation, MRES, capacity or KINIT.

MM TEXT shrinks 748 -> 702 decimal words; DATA/BSS unchanged. Fixed
PDP-6 10174 and KA10 GCC/KCC 10190 (46 words saved). Configured lowmem
fixed+MRES 18074, full 24320. Real minimal 32K D6FS/TTY/MonitorFS guest
passes with 82 words beyond the unchanged boot stack reserve. Native
19 selected allocator, compaction, ownership and PI regressions pass,
including payload relocation and rollback/publication fault controls.
Additional transient search/retry call word; no new timing/watermark,
full physical pressure or KA10 guest acceptance.

## V20261210.12 - Shared pinned-process transaction

The fixed MM verify, transfer, shrink and grow entries share a single
argument check, exact physical extent lookup, process type, owner and
sole-pin validation and PI-protected transaction. Verify returns 0/-1;
mutations retain 0/-4/-5, with grow returning -1 for insufficient gap.
Shrink cannot increase the size; grow retains the existing no-op and
containing-arena/successor boundaries. Ownership and length publication
remain under the same global PI exclusion. The prior global PI state
is restored, not unconditionally enabled. AC10 is saved across the
operation selector, AC11 is untouched. No new persistent state.

Native verify/transfer/shrink/grow, exact swap owner and restore,
register preservation, PI mutation/snapshot negative controls and
source-linked swap-in/rollback tests pass. The MM text shrinks from
863 to 748 decimal words; actual fixed KCORE saves 113 on both CPUs.
PDP-6 fixed span 10644, KA10 GCC/KCC 10660. MRES sizes unchanged.
32K normal image end 077177, 129 words beyond its stack reserve; a
minimal D6FS cooked TTY guest passes. KINIT unchanged. No new full
live swap-exchange or timing qualification. Older exchange fixtures
with stale source dependencies remain separate test maintenance.
This is an isolated candidate measurement, not release acceptance.

## 2026-12-02: interrupt-safe executive stack ownership

The CPU mode is not a sufficient test of AC17 ownership. A user
monitor UUO changes to executive mode before the handler executes
its stack-selection instructions. The same issue exists during
return to user mode. A physical PDP-6 simulator instruction trace
from the native KCC self-build proved that PI6 interrupted the
monitor entry in this window. The clock handler pushed a return
address through the still-logical AC17 into resident KCORE text.
Subsequent execution of corrupted VM startup and teardown code
explains the observed invalid process descriptor and deferred
cleanup stalls. Stack capacity was not exhausted in the captured
failure: the watermark was 197 of 269 private words.

`mach_stack_state` (historically `mach_stack_state_v1`) is one resident packed word. Its low bit
represents logical AC17 (or the empty-stack transition), and bits
1 through 7 record the interrupted ownership of PI levels 1 through
7. Ordinary PI entry selects `mach_kernel_sp` before clearing the
logical bit and setting the level's saved bit in a single XORM.
The common PI return restores logical ownership before restoring
AC17. A higher-priority interrupt in either intermediate window
can safely use the empty physical private stack. A nested interrupt
of an established executive frame instead retains its physical AC17.

Monitor entry, KA10 unassigned-instruction entry, monitor return,
initial user entry and committed EXEC maintain the same ordering.
PI6 user/kernel/idle context selection replaces the PI6 saved bit
with the selected context's ownership. APR user-fault redirection
clears it before returning to the physical cleanup stack. Executive
transitions with logical ownership are not suspendable executive
contexts. The separate stackless DPY PI7 completion path retains
its existing scheduler exclusion contract.

KCORE full256 watermark-enabled image/BSS increased from
025245/0417 to 025337/0420 octal words: 58 image words and one BSS
word, no additional per-process allocation. The stack remains
0415 words. Native regressions in
`daimos-testkit/tests/validation/pi-stack-state-v1` pass PDP-6 and
KA10 ordinary and nested PI entry/return, forced transition-window
interrupts, and real monitor-UUO entry/return; both CPUs reject the
old prologue. A full256 exact-input KCPP link replay passes all
29 probes including normal command return and exact native CMP.
The output matches the host-linked 35235-word DXR. The previously
corrupted `vm_space_destroy` and `vm_space_startup` instruction
ranges are unchanged in the post-replay snapshot, with no invalid
UUO and watermark 197/269. D6FS offline validation reports only
the dirty shutdown state. These results validate the captured
failure and focused boundaries, not every possible interrupt or
the complete native toolchain self-build.

## 2026-12-02: private executive stack capacity

The per-process private executive stack now has 0415 octal words
(269 decimal), formerly 0315 (205). The stable u-area allocation is
0510 octal words (328 decimal), formerly 0410. The stack base is 070,
last legal push 0505, backing record 0506 and BRK record 0507.
The permanent idle stack remains 0400. KCORE image and BSS sizes are
unchanged. The extra 0100 words are allocated only with live u-areas;
24 such allocations cost 1536 additional words. The production
RUN, EXEC, swap, BRK, SYSINFO and PURE code share the new geometry.

Native regression acceptance: v1239 exact watermark bounds and
negative controls; v1243 RUN canaries protecting tail metadata;
v1999 PDP-6 and KA10 watermark gap/bounds; K01 v1696 BRK reclaim;
K02 v1720 low-memory EXEC ownership; v956 u-area ownership; v1260
impossible BRK. Full 256K PDP-6 disk/drum native DLINK replay passes
all eight probes with correct exit status and exact KCPP comparison.
The old stack also passed one replay after earlier saturation and
intermittent executive faults. The larger stack provides headroom;
this evidence alone does not establish a unique cause or prove all
intermittent failures eliminated. No swap format change.

## 2026-11-20 v1730: K02 process-resource cleanup CLOSED

DAIMOS v1730 closes K02's failure-safe process lifetime for
MM/VM, FILE, anonymous PIPE, named FIFO and executable/backing
ownership across EXIT, EXEC and failed/unpublished RUN. The final
testkit matrix passed nine source-linked PDP-6 regressions and
four physical 256K PDP-6 guests (post-MM-free backing refusal,
concurrent RUN owners, permanent D6FS/session HUP with fatal EXEC,
and named FIFO pinned close). No production kernel source changes
or persistent/per-process RAM additions occurred after v1720.

This historical sign-off did not qualify the strict 32K
permanent-address gate. K03/K04 were then open; their later bounded
closure and requester-only BRK OOM policy are recorded in
[KCORE-K01-K04-CLOSURE.MD](KCORE-K01-K04-CLOSURE.MD).
Full K02 behavior, counters and source baselines remain in DAIMOS Git
`33720649fc7a7ffb65d085473c80cf5778c1d83c:design/kcore-k02-closure-v1730.md`.
The K01 v1718 sign-off below remains valid and independent.

## 2026-11-20 v1718: K01 permanent-MM failure handling CLOSED

The final `daimos-k01-integrated-acceptance-v1717.sh` acceptance gate
was rerun on the completed physical PDP-6 guest evidence for the
accepted v1716 production kernel; all six independent checks passed.
The **clean** 256K F07 guest passed v1336 independent owner release,
v1303 no-partner swap/cooldown and v1349 exact owner lifecycle. It
completed 34 swap-outs and 34 swap-ins, released all independent
physical owners and left no BACKSTORE allocation. The separate
**faulted** F07 guest passed v1713: one real bitmap-refusal injection,
two deferred TERM events, exact repair and no leaked backing; 16
negative verifier mutations were rejected. Both guests reached HALT.

The same integrated gate accepted 33 distinct source-linked native
PDP-6 MM/VM/swap/PI/provider regression tests and v1716's audit of
all 26 direct `mm_free` callers in 12 production assembler files,
including five rejected unsafe changes. Earlier v1703 physical guests
also proved permanent busy (-5), wrong-owner (-4), quarantined WAIT
and independent provider leases. The v1704 physical mixed provider,
VM and u-area guest demonstrated an initial refusal followed by one
accepted release after unpin, while PI6 and a separate user advanced.

The accepted operating contract is to **preserve exact physical MM
ownership** on refused release, pin, relocation or restore; retain
diagnostics and quarantine; retry safely with a bounded 16..512-tick
backoff; and require controlled offline repair/restart for ownership
that cannot be proved. Do not force-unpin, force-free or publish a
false successful transition. No persistent KCORE RAM or new recovery
table was added at sign-off. Acceptance does not exhaust every possible
interrupt interleaving.

**K01 is CLOSED at v1718.** This does not close separate K02 process
resource cleanup, K03 OOM policy or unrelated KCORE feature work.
The detailed checksums, revision stamps and source-linked evidence are
recorded in testkit `archived historical report (V1718)` and
DAIMOS `archived historical report (V1678)`. Older dated OPEN notes
below remain as historical stage reports, superseded by this sign-off.

## 2026-11-20 v1713-v1716: F07 fault recovery and native K01 gates

The v1713 **fault-specific** 256K PDP-6 F07 guest passed the original
18-child RUN workload, the v1203/v1207 process/VM ownership checks,
the independent v1349 owner-lifecycle postflight and the v1160 D6FS
physical-media release checks. The guest reached a real HALT with
two failed swap-in restores, two properly deferred TERM events, three
checked BACKSTORE release calls, one exact bitmap repair and zero
final BACKSTORE blocks in use. Independent source-linked inspection
validated eight original resident PROCESS extents and the final MM
owner relationships. The fault verifier rejected sixteen unsafe
mutations. The **unfaulted** clean v1336/v1349 F07 profile is still
a separate acceptance gate and has not been relaxed to accept faults.

The v1715 consolidated native K01 source-linked acceptance suite
passed all 33 PDP-6 cases. It retained per-case logs with the DAIMOS
and testkit revisions and explicitly excludes full-guest acceptance.
The v1716 structural audit checked all 26 direct mm_free call sites
in 12 production assembler files for their reviewed typed refusal
branches, rejecting four deleted guards and an extra unreviewed
caller. This source-level canary complements, but cannot replace,
the existing full-guest and negative-mutation tests.

No new KCORE RAM or production MM code was added in v1713-v1716.
K01 is not signed off until the clean F07 guest and final integrated
ownership review are accepted.

## 2026-11-20 v1714: repaired transactional PIPE-close regression

The historical `daimos-pipe-close-v870.sh` native PDP-6 test had
started failing to link after a later DTFS administrative-abandon
routine was added adjacent to `file_close_entry_v865`. The v870
source extraction included both functions through the subsequent
`file_dup` heading and therefore incorrectly required DTFS-only
`file_find` and poisoned-slot dependencies, although the test
exercises only PIPE/FIFO close, release refusal, and retry.

The testkit extraction now stops at the intervening DTFS-abandon
heading, preserving the real production FILE-close leaf without
fabricating any missing DTFS runtime service. The native PDP-6 v870
transactional final PIPE close / failed-MM retry regression passes.
No production KCORE code or permanent RAM changed. The independent
physical v1713 F07 swap-refusal acceptance remains a separate gate.

## 2026-11-20 v1712: corrected F07 swap TERM diagnostic stack slot

The strict v1494 physical swap-in BACKSTORE bitmap-fault test had an
independent test-only stack-witness defect. The scheduler service's
pending slot is saved before `PUSHJ`; the witness pushes AC4, AC5 and
AC6 before reading it. The slot therefore resides at -4(17), not
-3(17). The production swap service and MM owner state were not
changed by this correction.

`daimos-k01-f07-term-stack-v1712.sh` injects the real v1494 diagnostic
leaf into a disposable source copy, extracts its TERM witness and
runs it in native PDP-6 with the exact simulated service call stack.
It checks matching slot, TRANSITION, PREVM and disk-run identity,
rejection of an unrelated slot, and reporting of a genuinely missing
PREVM marker. The unsafe -3(17) mutant fails.

This validates the test witness only. The separate complete physical
F07 run still failed strict acceptance with two TERM events and five
diagnostic errors; none of these counters are reclassified or ignored.
The extended v1495 diagnostic run is required before deciding whether
any remaining discrepancy is a kernel fault or test assumption.

## 2026-11-20 v1710: do not compact the currently executing PROCESS

`mm_compact` previously tried to relocate every unpinned PROCESS
extent, including the process whose APR mapping and instruction stream
were active. The genuine `vm_extent_move` helper correctly refused the
active owner with `MM_ERR_BUSY (-5)`, but the compactor remembered this
expected immovability as a hard failure. Fragmented allocations could
then refuse instead of proceeding to the existing bounded swap-reclaim
stage, even if the remaining MM ownership was valid.

The compactor now excludes the nonzero `proc_current_slot` before
calling `mm_move_extent`. All other PROCESS candidates preserve their
existing exact checked relocation; a genuine different-owner `-5`
still fails closed. No persistent RAM or per-owner retry state is
added. Native PDP-6 `daimos-k01-compact-current-v1710.sh` verifies the
active-owner skip, a hard refusal from another owner and a successful
movable owner, rejecting a mutant without the skip. Source-linked
allocator/pressure and VM compaction regressions also pass, and both
KCC KCORE PURE build modes pass with this change present.

The subsequent diagnostic full PDP-6 F07 workload admitted and reaped
all 18 children, up from the prior 6/18 failure, and used actual
swap-out/swap-in. This does not constitute the strict F07 bitmap fault
acceptance: that run's v1494 verifier observed two TERM events instead
of the required one and five additional diagnostic errors. Exact
failure semantics are being investigated separately, without weakening
the verifier or claiming the complete guest passed.

## 2026-11-20 v1711: atomic swap-victim advisory MM pin lookup

`mm_is_pinned` is the physical pin preflight used while selecting a
possible process swap victim. It previously matched an MM extent by
base, then read the selected descriptor's pin count with global PI
enabled. An interrupt-side mutation between these instructions could
produce a stale or mixed-time advisory decision.

The source-linked PDP-6 leaf now saves the previous PI state, excludes
global PI from `mm_find_base` through the pin field inspection, and
restores the caller's original state on every exit. Its boolean 0/1
result, including missing-base behavior, stays unchanged. No permanent
KCORE RAM or new MM metadata is added. This is one atomic advisory
snapshot, not a pin lease: the later swap-out path still must pin and
verify exact physical ownership before using the image.

The native `daimos-k01-is-pinned-pi.sh` regression injects a
conflicting MM pin immediately after base lookup if PI is enabled.
The protected leaf preserves the original descriptor; an unsafe mutant
without PI exclusion fails. Pinned, unpinned, missing-base, and both
prior PI states are checked. Native v1698 atomic pin updates and the
v1710 compactor-current-owner test pass alongside this regression.

## 2026-11-20 v1707: fail-closed temporary PIPE/D6FS/TSFS MM releases

The K01 source-wide `mm_free` caller audit found four more routines
which could silently abandon the physical base of an extent that MM
explicitly refused to free. Each owned the physical buffer only in a
temporary stack word or scratch accumulator, rather than a durable
filesystem or process descriptor:

* `pipe_create_free`: rollback of an unpublished anonymous PIPE object
  after FILE descriptor creation fails (MM owner 5).
* `d6fs_mount_free`: rollback of an uninstalled read-only D6FS reader
  after mount registration refuses (MM owner 010 octal).
* `tsfs_read_words` successful compressed decode: release of the local
  decoder buffer (TSFS decoder MM owner).
* `tsfs_read_block_free`: decoder-error cleanup of that same buffer.

Previously each discarded the ephemeral allocation pointer without
checking `mm_free` for `MM_ERR_INVAL (-4)` or `MM_ERR_BUSY (-5)`.
Returning would falsely imply the extent was retired while its only
owning reference no longer existed. These four paths now enter the
existing resident `proc_swap_storage_invariant_v30` HALT if release is
refused. They do not try to force an unpin or free, and do not create a
new persistent quarantine table. Successful frees retain their exact
original control flow; permanent KCORE RAM consumption is unchanged.

The source-linked native PDP-6
`daimos-k01-temp-owner-free-v1707.sh` regression verifies all four
production leaves with accepted release and independent wrong-owner
(-4) and pinned (-5) refusals. It checks expected owner/type/base,
normal return versus invariant stop, and rejects an unsafe mutant for
each of the four branches. Both KCC KCORE builds, with PURE verification
enabled and disabled, pass. A separate legacy v870 pipe-close test
currently fails at linking because its extraction omits a later VFS
dependency; it is not counted as passing acceptance. The strict F07
physical swap-in bitmap-refusal test remains unaccepted after its
independent RUN-admission failure at 6 of 18 children.

The v1707a follow-up corrected the test-only TSFS decoder owner value
to the real octal 011, asserted against the production constant. The
legacy v1538 source-linked TSFS I/O fixture now supplies a distinct
unreachable MM invariant-HALT stub because the production decoder
references the KCORE fail-stop entry. All v1538 root/auxiliary I/O
cases and four mutants pass. The separate v899 full physical PDP-6
PIPE test also passes with a retained pinned FILE owner, checked -5
refusal, unpin and valid later release, without errors.

## 2026-11-20 v1705-v1706: swap fault-gate audit and EXEC MM release

### v1705: correct the test-only F07 swap-failure injection point

The strict v1494 physical swap-in BACKSTORE bitmap-fault injector was
still anchored to the old `proc_swap_service_failed` TERM sequence.
Production v1507 records an owner-specific swap retry epoch first and
only then applies TERM at `proc_swap_service_failed_event_v1507`.
The v1494 instrument now records its read-only TERM witness at the
current event boundary, preserving that retry state. The testkit's
`daimos-k01-swap-restore-injection-v1705.sh` verifies the v1494 and
v1495 disposable source transformations and rejects a stale-event
mutation. Seven native K01 swap/restore tests and twelve v1494
final-owner verifier negative controls pass.

The physical 256K PDP-6 F07 guest booted but **did not pass**. Its
original v1207 workload stopped at 6 of 18 expected RUN child
acknowledgments (`fail('n')`) before the bitmap-fault injection armed.
The live sampler observed 10 swap-outs and 3 swap-ins, but the test
counter was `v1494_armed=0` and `v1494_faults=0`. Final BACKSTORE
usage was nonzero because the full workload stopped early. Neither
v1494 physical restore-refusal nor original F07 acceptance is claimed.
The 18-child admission failure requires separate investigation.

### v1706: fail closed if destructive EXEC cannot release its copy

The PDP-6 low-memory destructive EXEC path allocates a temporary
kernel-dynamic copy of its validated launch block under MM owner 013.
`exec_lowmem_free` formerly discarded a failed `mm_free` result and
returned the EXEC completion status, despite owning no persistent
reference after its stack frame was dropped. This could abandon a
still-owned physical MM extent after exact -4 (invalid owner/type) or
-5 (pinned) refusal.

The cleanup now transfers any refused release to the existing
`proc_swap_storage_invariant_v30` HALT instead of reporting a false
EXEC success or fatal-after-commit completion. Accepted release still
returns the unchanged original result. No force-unpin, invented owner
or permanent RAM is added. This is a fail-closed check, not a new
general process teardown/recovery mechanism.

The native PDP-6 source-linked
`daimos-k01-exec-launch-free-v1706.sh` validates ordinary cleanup,
the exact -4/-5 refusal paths, and rejection of a mutant returning
from an unproven free. Existing v200 EXEC rollback, v1 ABI and v20
PURE tests pass; both KCC KCORE PURE build variants pass. K01 remains
open for the F07 restore fault gate and residual physical owner paths.

## 2026-11-20 v1704: full-guest transient MM recovery with live PI6

The v997/v1106/v1153 physical recovery injector previously patched an
obsolete `mm_free` success tail ending directly in `POPJ 17,`.
Production v1697 moved the successful physical release through
`mm_free_restore_pi_v1697` to restore the caller's global PI state.
The test-only injection code now preserves the actual return path at
both VM and mixed-DPY hook sites; no production KCORE source was
modified for this stage.

`daimos-k01-recovery-injection-v1704.sh` verifies the source-linked
test transformations in base, VM, integrated PIPE/VM and mixed
PIPE/DPY/VM/u-area modes, rejecting an intentionally obsolete POPJ
mutation. All injection-only cases pass on v1703 DAIMOS source.

The v1153 **real 256K PDP-6 guest** then passed its full physical
PIPE/DPY/VM/u-area MM recovery matrix, including v997/v1103/v1106/
v1117/v1144/v1153 assertions. Each of the four distinct MM owners
underwent one pinned refusal and one accepted checked release after a
matching unpin. Process VM recorded two MM free attempts, one exact
MM_BUSY refusal, one accepted free and one backing detach; its own
pin/unpin counts were 1/1. FILE/PIPE/DPY were released before VM,
u-area released after VM, and ZOMB/WAIT published only after valid
completion. All diagnostic error counters remained zero.

Real PI6 clock advanced **55 ticks** while a separate user made three
recorded progress steps; the bystander counter reached 36, and
48 stale WAIT/PID/event refusal checks passed without MM/slot growth.
The guest used a disposable injected kernel, retained the original
foreign FS provider lease, and reached its explicit HALT.

This validates transient physical MM refusal followed by exactly-once
recovery and continued PI6/user progress. It does not prove every
asynchronous interleaving. K01 remains open for physical swap-in/
restore MM refusal coverage, final cross-subsystem source audit and
release sign-off; no additional permanent RAM or forced release was
introduced by v1704.

## 2026-11-20 v1703: physical PDP-6 permanent-MM refusal acceptance

Three disposable 256K PDP-6 full-system guests were booted against
DAIMOS f7e8450a (v1702) to verify permanent MM ownership refusal,
reaper backoff and continued independent process progress. No
production kernel checkout or authoritative MM owner was force-edited
at runtime: tests injected a real physical pin or a wrong-owner
descriptor only in a disposable fault-injection guest copy.

* v909: 7 actual u-area MM frees rejected with `MM_ERR_BUSY` (-5), one
  physical pin retained, 6 reaper attempts, unreaped WAIT, runnable
  bystander and zero witness errors.
* v1101: 7 actual u-area MM frees rejected with `MM_ERR_INVAL` (-4),
  one wrong-owner descriptor retained, correct diagnostic owner code
  0402, 6 reaper attempts, live bystander and zero witness errors.
* v1125: the v1101 wrong-owner scenario plus an independently held
  filesystem-provider lease, preserved across 80 observed provider
  waits and the final MM-refusal inspection. The original u-area and
  independent runnable process remained intact; zero errors.

`daimos-k01-physical-owner-gate-v1703.sh` is the versioned testkit
selection/report driver for these guests. Its single-case `invalid`
and `foreign` selectors passed; the original v909 full-guest runner
passed `busy` before the wrapper was finalized. These are three
separate successful guest executions, not a claim that the combined
`all` selector was run. Source-linked native v1098/v1102 bounded
reaper-backoff and v887 GETTEARDOWN tests also passed.

K01 retains the existing allocation-free, 16..512-tick capped retry
clock and the controlled offline-repair/restart policy when ownership
cannot be established. No new resident recovery table or forced MM
release was added. Full-guest transient VM/u-area refusal followed by
real completion, qualified PI6 interleavings and the final integrated
cross-subsystem owner/refusal audit remain outstanding for K01.

## 2026-11-20 v1702: atomic MM gap selection and extent insertion

The PDP-6 `mm_alloc_aligned_noreclaim` routine used to search the
sorted physical MM extent table for a free aligned gap, determine its
insertion index and publish a new owner without excluding global PI.
An interrupt-side allocator or release could invalidate the chosen
gap before the new descriptor was inserted, risking overlapping
physical owners.

After argument validation, the allocator now excludes global PI
through both `mm_find_fit` and `mm_extent_insert`. It restores the
caller's previous PI enable state for ordinary no-memory (-1),
fragmentation (-2), descriptor capacity (-3) and success; invalid
arguments (-4) never acquire the lock. No permanent RAM words, MM
descriptors or owner policies are added. One additional **temporary
stack word** holds the saved PI state at -011(17), outside the seven
saved AC10..AC16 words at -010(17)..-2(17).

The source-linked native PDP-6 `daimos-k01-alloc-publish-pi-v1702`
regression injects an overlapping allocation at the insert boundary,
verifies exact physical owner and descriptor count, all relevant
refusals, both initial PI states, and preserved caller AC16. Two
negative mutations are rejected: disabled PI exclusion and corruption
of the saved AC16 stack word. The first implementation did mistakenly
place the PI snapshot in saved AC16; full-path v545 immediately found
that error. It was corrected before commit. Native v545/v548/v538
MM-compaction/VM tests and KCC KCORE builds in both PURE modes pass.

### Reviewed existing bounded recovery contract

No new automatic or root-triggered MM owner release was introduced.
The existing slot-0 `proc_finish_service_v881` and
`proc_finish_backoff_advance_v885` provide bounded **retry frequency**
(16, 32, 64, up to 512 clock ticks), preserving quarantined owners
until verified release succeeds. Native v1098/v1102 tests pass. This
does not guarantee finite completion under permanent owner corruption.
The existing `archived historical report (V1185)` operator policy
requires offline repair and controlled restart when exact ownership
cannot be re-established, explicitly prohibiting fabricated completion
or forced unpin/free. Full physical guest PI6/fault injection and the
remaining K01 cross-subsystem audit are still outstanding.

## 2026-11-20 v1701: coherent GETTEARDOWN u-area MM diagnostic

`mm_uarea_probe_v887` implements the read-only physical MM detail for
`GETTEARDOWN(pid|0400)`. It finds the u-area extent by its physical
base and then reads the slot's type, process owner and pin count.
Previously, global PI was enabled between the descriptor lookup and
metadata read. An interrupt-side release, move or owner change could
invalidate the slot and produce misleading diagnostic information
during permanent-MM failure investigation.

The probe now saves the caller's previous PI state and excludes PI
from MM lookup through its final owner/type/pin comparison. All
existing diagnostic codes are preserved: 0..255 live pins, 0400 missing
extent, 0401 wrong type, 0402 wrong owner. The previous PI state is
restored on every exit. No permanent RAM or new owner/recovery state
is added. This guarantees a coherent MM snapshot, not an indefinite
lock on the process control query after the probe returns.

The source-linked native PDP-6
`daimos-k01-uarea-probe-pi-v1701.sh` injects an owner change precisely
after lookup and before the metadata read if PI is enabled. It checks
unchanged valid metadata, the exact live pin count, wrong type/owner,
missing base, zero pins, restoration of both initial PI states, and
rejection of an unsafe mutant without PI exclusion. Existing v887,
v886 and v894 GETTEARDOWN diagnostic tests, v888 MM error, v955 MM
failure matrix and v956 u-area lifetime tests pass. KCORE builds in
both PURE verification configurations pass. Full physical guest PI6
fault injection and bounded recovery still prevent K01 closure.

## 2026-11-20 v1700: atomic pinned PROCESS verifier snapshot

`mm_process_verify_pinned_v792` is used by swap-out, swap-in and
process exchange to confirm the exact PROCESS owner, physical length
and one pin. Its earlier implementation compared the extent length and
then owner/type/pin words without excluding PI. A concurrent
interrupt-side MM mutation between those two reads could make a
mixed-time descriptor appear valid when no single descriptor actually
matched the whole request.

The v1700 verifier disables global PI from descriptor lookup through
all length, owner, type and pin checks, then restores the caller's
original enable state on success or refusal. Invalid argument checks
still fail immediately. Return values (0 or -1), AC10/AC11 preservation
and RAM footprint remain unchanged. The check establishes one atomic
snapshot, not an indefinite lease: swap callers still retain their
existing physical pin and TRANSITION protocol after verification.

The source-linked native PDP-6 `daimos-k01-verify-pi-v1700` test
injects an extent-length change between length and metadata reads
when PI is enabled. It confirms no such change while protected,
preservation of both initial PI states and AC10/AC11, and the existing
wrong-size, wrong-owner and multiple-pin refusals. A mutant omitting
the PI exclusion fails. Native v792 and v1682 verifier regressions and
both KCC KCORE PURE build configurations also pass. Full physical
guest PI6 fault injection and bounded K01 recovery remain open.

## 2026-11-20 v1699: pinned PROCESS transfer and extent-size PI exclusion

The PDP-6 `mm_process_transfer_pinned`, `mm_process_shrink_pinned` and
`mm_process_grow_pinned` helpers validated their sole physical pin,
PROCESS type and owner with global PI enabled. Transfer and shrink
could therefore overwrite a descriptor modified by an interrupt-side
pin or release; grow could use an already-obsolete next-extent gap
while publishing a larger physical span. v1697-v1698 fixed core MM
free/pin updates, but these three leaves had their own check-to-store
windows.

All three now save the previous global PI state and exclude interrupts
through their full descriptor-validation and publication sequences.
Grow includes the containing-arena and successor extent checks under
the same exclusion and preserves its required AC10/AC11 registers.
The previous PI state and original typed error are preserved on exit.
No persistent RAM, additional owner table or automatic recovery state
is introduced.

`daimos-k01-pinned-mutate-pi` source-links all three real MM
leaves to native PDP-6 fixtures. It injects a conflicting pin before
owner-transfer and shrink stores, and a neighbor intruding into grow's
gap before the new length is published. Removing PI disable from each
routine is detected by a separate unsafe mutant. Existing native
v767/v768/v769 transfer/shrink/grow and v1684 register preservation
tests remain valid. Complete guest PI6 fault-pressure and bounded
administrative owner recovery are still outstanding for K01.

## 2026-11-20 v1698: atomic PDP-6 MM pin and unpin updates

`mm_pin_adjust` historically read a physical MM descriptor, verified
the count and wrote the incremented or decremented pin field while
global PI was enabled. An interrupt-side MM free between lookup and
pin publication could leave a pin in a freed MM slot; an interrupt-side
extra pin between a read and an unpin store could be overwritten by
the old zero-count result. The v1697 free-side lock alone did not
close the reverse pin-side interrupt window.

The v1698 pin-adjust routine now uses a short inline `CONI/CONO PI`
critical section around descriptor lookup, pin validation and count
publication. It restores precisely the caller's previous global PI
state after success, missing/underflow `MM_ERR_INVAL` (-4) or saturated
pin `MM_ERR_BUSY` (-5). This introduces no permanent RAM, process
fields, alternative owner representation or additional helper calls.

The source-linked native PDP-6 `daimos-k01-mm-pin-pi-v1698` regression
tests sequential pins and unpins, exhausted and missing pins, a
simulated free at the pin-store boundary, a second pin at the unpin
store, and restoration of both initially enabled and disabled global
PI states using actual simulator PI instructions. Removing the PI
disable is rejected by an unsafe mutant. Earlier K01 pin/restore and
MM/TTY/DPY/FIFO/DTFS tests remain regression coverage. Full physical
guest PI6 fault injection and K01 bounded recovery remain open.

## 2026-11-20 v1697: serialize physical MM free with interrupt-side pins

The PDP-6 KCORE `mm_free` previously checked the matching MM extent's
type, owner and zero pin count before calling `mm_delete`, all with
global PI enabled. A pin acquired by a device interrupt between the
zero-pin check and descriptor deletion could be discarded while the
physical consumer still owned the image. The extent would then appear
free to a subsequent allocation.

`mm_free` now brackets the complete MM find/type/owner/pin/delete
transaction with the existing global PI disable and restore helpers.
It preserves the exact previous PI enable state and the original
success, `MM_ERR_INVAL` (-4) or `MM_ERR_BUSY` (-5) return. No extra
permanent kernel RAM, bitmap or owner table is introduced, and no
refused physical owner is force-released.

The native source-linked PDP-6 `daimos-k01-mm-free-pi-v1697` regression
checks wrong-owner and pinned refusal, a pin arriving at lock entry,
a simulated interrupt at the delete boundary, PI balance and normal
release. Deleting the exclusion fails a deliberate mutant. The historical
v1697 entry point was retired in v328; its current successor is
`daimos-k01-mm-free-pi6-20261207-v39.sh`. The successor tests PI6-only
exclusion, typed refusals, descriptor shifts and exact PI restoration,
and rejects three unsafe mutants. Fresh replay in v328 passed. Related
swap, TTY, u-area, FIFO, DPY and DTFS scratch tests link the actual
production PI routines; the legacy source-linked pin test's extraction
was tightened to avoid unrelated allocation/rebase code. KCC builds
with PURE verification on/off pass. Full-guest interrupt injection and
the independent `mm_pin_adjust` race audit remain open under K01.

## 2026-11-20 v1696: stop early BRK pressure on a hard MM refusal

The PDP-6 `vm_space_brk_current` rebase path tries adjacent in-place
growth and a downward-in-gap move before asking `proc_swap_reclaim`
for one bounded victim-reclamation pass. The old BRK code ignored that
call's typed result and rescanned MM regardless. Yet the production
reclaim service deliberately preserves `MM_ERR_INVAL` (-4) or
`MM_ERR_BUSY` (-5) when compaction cannot prove process ownership.
Ignoring a hard refusal could enter subsequent full-image allocation,
compaction and swap pressure despite that earlier ownership failure.

BRK now returns immediately for a typed hard MM refusal, reporting the
exact cause in AC2 and the existing syscall failure in AC1. It restores
the previous PI enable state and leaves the current physical process
extent, VM descriptor and BRK value intact. Ordinary no-victim `-1`
still takes the existing bounded full-allocation fallback. No added
persistent state, new recovery table or policy change is involved.

`daimos-k01-brk-reclaim-v1696` source-links the production BRK and MM
arena-feasibility leaves on the native PDP-6, forcing early reclaim
with physical neighbors on both sides. -4 and -5 do not invoke a later
allocator, move or free; -1 invokes the bounded allocator fallback.
The unsafe refusal-guard removal fails. The earlier v1074 BRK MM
rollback and v1260 impossible-extent tests also pass. Both KCC KCORE
PURE verification configurations build; full-guest fault injection
and K01 administrative recovery are not yet complete.

## 2026-11-20 v1695: independent MM and backing teardown checkpoints

The PDP-6 `vm_space_destroy` non-XIP path performed a typed physical
MM release before calling `proc_swap_detach`. On a backing-detach
refusal, it returned -1 while retaining the old process VM base.
The MM extent had nevertheless been freed and could have been
reallocated. Repeating PREVM teardown could free the same base again,
or keep a stale VM owner record for already-released physical memory.

After a successful `mm_free`, the normal destructor now commits the
full `VM_SPACE_NONE` sentinel before invoking the separately fallible
backing detach. An MM refusal leaves both VM and backing ownership
intact. A subsequent detach refusal retains only backing ownership,
allowing retry without repeating physical MM free; the full VM_NONE
sentinel is already the existing idempotent no-physical-owner marker.
The MEMFS XIP detach-before-unpin v1471 path and DISK-mode teardown
remain unchanged. No new permanent RAM or process fields are needed.

`daimos-k01-vm-retire.sh` runs the actual VM destructor on the
native PDP-6 with MM refusal, accepted physical release, refused
backing detach and successful retry. It verifies exact MM/free and
backing call counts, unchanged resident VM on MM refusal, VM_NONE
after accepted MM free, and an unsafe early-publication deletion
mutant. Related v880 DISK retry, v1129 VM_NONE, v1094/v1471 MEMFS XIP
release tests and both KCC KCORE source-build configurations pass.
Full guest pressure/fault injection and K01 bounded recovery remain
separate acceptance requirements.

## 2026-11-20 v1694: atomic PI exclusion before relocation ownership check

In the PDP-6 MM compactor, the candidate's type and pin count were
examined with PI enabled. `mm_move_extent` then captured its source MM
descriptor before calling `mach_pi_disable`. A pin acquired between
those operations could be lost when relocation later restored the
original, stale descriptor, or the pinned image could be copied and
reallocated despite an outstanding physical user.

The v1694 relocation leaf now disables global PI **before** reading
the descriptor. It validates the table count and capacity, nonnegative
source slot, PROCESS type and zero pin count within the protected
critical section. Invalid table/type/slot returns `MM_ERR_INVAL` (-4);
an extent pinned at the boundary returns `MM_ERR_BUSY` (-5). Refusal
leaves descriptor count, base, type, pins and process image untouched,
then restores the previous PI state. Successful moves retain the same
descriptor publication and fail-stop contract. No persistent words
were added.

The historical v1694 pin-race driver (superseded by
`daimos-k01-relocate-pin-race.sh`) executes the real MM relocation
leaf on the native PDP-6 with an interrupt-side pin injected at the
PI-disable boundary. The test checks exact pin ownership, balanced PI,
no VM mutation and rejection of an unsafe pin-check removal, plus
invalid-type and negative-slot refusal and normal rollback/success.
Existing relocation rollback, publication, capacity and VM full-path
native cases and KCC KCORE builds with PURE verification on/off pass.
This is a source-linked test, not yet a full guest PI6 fault injection.

## 2026-11-20 v1693: require exact resident VM length for relocation

The PDP-6 MM compactor supplies a physical source base, process owner
and extent word count to `vm_extent_move`. Even after the v1687 source
base and v1692 owner-slot checks, a corrupt MM extent length could
copy too many words into another owner's physical memory, or publish
an incomplete process image after copying too few words.

The VM relocation leaf now compares the requested extent word count
with the resident process table's VM-state left half before any STOP_MM,
TRANSITION, runqueue, memory-copy or VM-base publication. A mismatch
returns `MM_ERR_BUSY`, leaving MM descriptor rollback to the existing
compaction transaction. The matching case is unchanged. No permanent
RAM words are added.

`daimos-k01-relocate-length-v1693` source-links the real VM/FS copy
code on the native PDP-6, checks that a mismatched length cannot move
or publish memory, checks a matching-length move, and rejects an
unsafe mutation bypassing the guard. Related native fixtures now
initialize the true resident length. K01 is still open; this is not
full physical guest fault-injection acceptance.

## 2026-11-20 v1692: bound MM relocation owners by runtime process slots

In the PDP-6 KCORE relocation path, `mm_move_extent` supplies a process
owner from an MM descriptor. Before v1692, `vm_extent_move` used this
owner to index the runtime-allocated process table before testing the
old physical base against the descriptor. A corrupted owner could read
past that table, and a forged neighboring record could make the source
base appear valid. The source-base guard alone was insufficient.

The production VM leaf now rejects any owner greater than or equal to
`proc_slots` before computing the process-record address. For a valid
slot it retains the existing source-base, transition, current-process,
mapping-hold, runqueue and physical-move protections. Refusal returns
`MM_ERR_BUSY` without touching the owner or destination. No additional
permanent data words are required.

The source-linked native PDP-6 `daimos-k01-relocate-slot-v1692` test
constructs a matching process-shaped record just beyond a two-slot
table. The invalid owner must not copy or publish anything; a legal
owner must still move. The guard-removal mutant is rejected. The
affected relocation/compaction fixtures and KCC KCORE builds in both
PURE verification configurations pass. The legacy v541 user-HALT test
was repaired to stop at a mapped logical user-mode breakpoint; v548
was corrected to link the actual arena-fit helper. These are native
source-linked validations, **not** full physical guest fault acceptance.
K01 recovery/teardown auditing remains open in DAIMOS `kcore-todo.md`.

## 2026-11-09 v1375: swapless-only process-memory reclamation plan

The old opt-in compressed **disk-swap** design (decision 5) is
retired; keep raw disk/drum swapping and PURE-sector omission exactly
as implemented. The replacement is limited to systems with no swap
backing: dropping reconstructible PURE text while retaining mutable
state in RAM, and independently permitting opt-in lossless in-RAM
compression of that mutable state. Neither new mode is implemented.

On PDP-6 the APR maps a single 02000-octal aligned process extent,
with no independent shared-text/private-data mapping or text
write-protection. A quiesced process must move to a guarded inactive
RAM representation; on wake it must restore a complete contiguous APR
extent, reload PURE from the original immutable executable and restore
every mutable word before being made runnable. Preserve source vnode
holds, MM ownership, PID/WAIT and rollback across failure. A RAM
compressed image is not disk swap, and an opt-in flag is not evidence
that a compressed representation was successfully published.

The current `proc_swap_reload_pure` disk-swap loader may be reused after
validation, but it is not a working swapless lifecycle. Legacy
`proc_packed_*` files are inactive experiments, not new production
integration. Authoritative requirements and native acceptance:
`KERNEL/SWAPLESS-MEMORY.MD`. The remaining historical sections below
describe their original implementations and test results.

## 2026-11-06 v1260: physical APR arena-capacity preflight

PDP-6 process APR extents must be contiguous and satisfy their requested
alignment *within one managed MM arena*.  Reclaiming every sleeping
process cannot make an extent larger than the maximum aligned interval
of every arena.  The F07 256K guest exposed this overlooked limit:
its single arena had physical base `047445` and length `0730333`
octal words, allowing no more than `0730000` octal words from a
`02000`-aligned start.  The real requester asked BRK for `0776000`
octal words.  Before v1260 this could trigger expensive filesystem
reclamation, process swaps and compaction despite having no possible
success state.  The extended earlier guest visibly entered BRK but
did not return before its diagnostic cutoff.

`mm_arena_fits_v1260(words, alignment)` inspects each arena's first
aligned base and exclusive end without allocating or changing MM state.
`mm_alloc_aligned` uses the predicate after normal typed allocator
validation and before any pressure-induced reclamation.  The PDP-6
BRK implementation also checks before its earlier adjacent-gap reclaim,
which precedes the general allocator.  An impossible request returns
`MM_ERR_NOMEM` (`-1`) immediately; invalid requests and descriptor
exhaustion retain their existing typed causes.  Valid but temporarily
blocked allocations still use normal bounded reclaim.  No permanent
data fields or queues were added.

Both native PDP-6 source-linked tests pass, covering the original
arena, exact alignment boundaries, additional feasible arenas, the
full BRK call preserving the VM descriptor and saved break, the
physical `-1/-1` result, and rejection of negative mutants.  Existing
native MM descriptor-capacity, exhaustion-class, VM_NONE and swap
transaction tests also pass.  The fresh v1260 256K guest has admitted
all 18 additional RUN children and printed `&=D`: actual requester
BRK entry, successful return, and the expected disabled-OOM result.
Full WAIT/reap and post-release MM acceptance is still pending.
Production OOM therefore stays OFF; F07/E13/F11 are not closed by
the BRK fix alone.

## v1087: bounded transitive fatal teardown (P0-A closed)

The source-linked fatal-release graph now verifies FILE/VFS-SYNC,
PIPE/FIFO and DPY close, session HUP and deferred fatal event delivery,
TTY canonical line, VM/XIP, disk-swap bitmap, stable u-area and parent
CHLD notification as a single nonallocating cleanup path. D6FS SYNC
is currently a no-op; DTFS SYNC validates the vnode; other providers
do not enter CLOSE-SYNC. Failure to close leaves the actual FILE owner
until retry, and all later MM/backing error stages preserve a marked
process owner rather than silently clearing the descriptor or extent.
Eleven negative source mutations are rejected, native PDP-6 leaf/HUP/
provider/MM retry tests PASS, and v1077 full physical 256K guest PASS.
No production source, KCORE, MRES or permanent data changed (KCORE
low end remains `023126` octal). P0-A closed, P0-B/D/E/F remain open.
P0-B still requires the foreign in-flight provider lifetime contract:
this audit does not promise recovery from a provider which never
returns. The production OOM gate stays off.

## v1086: PI6-safe slot-0 finalizer boundary

The P0-C audit found that private-stack session HUP preparation could
be repeated after `proc_exit_current` disabled PI6 and entered the
permanent idle stack. v1086 publishes the existing PREVM+FINALIZE
marker and TRANSITION bit atomically under disabled global PI before
switching stacks; the marked finalizer skips HUP. Immediate self-fatal
signals use the existing private owner FILE/HUP retry instead of
calling idle-stack EXIT without a preflight.

Both periodic SIDL/PREVM and immediate EXIT slot-0 callbacks now have
an executable, fail-closed source contract: checked TTY MM free,
MEMFS direct XIP/MM unpin, `vm_space_destroy`/MM free, in-memory swap
bitmap verifier/detach, u-area MM free and resident process-table
notifications. No sleeping provider, device I/O or clock wait is
reachable with PI6 inhibited. Real PDP-6 native and booted 256K OOM,
session/HUP and process-events acceptance PASS; seven deliberately
unsafe source mutations are rejected. KCORE +7 instruction words
(`023117` to `023126` octal), no permanent memory growth. P0-C closed;
the other OOM safety gates remain open.

## v1085: uncommitted RUN TTY/MM refusal before VM destruction

PDP-6 `proc_slot_discard` now checks `proc_tty_release_session` before
destroying VM of a SIDL/unpublished RUN child. A failed canonical-line
MM release preserves its process descriptor, executable VM and u-area
in the existing SIDL rollback retry stage. Once the TTY release is
accepted, VM and u-area are released once, with no session EXIT/HUP
or child WAIT publication. Native source-linked v1085 positive and
old-source negative regression, v892/v894 RUN teardown, v1081 TTY
pre-VM owner, and full v969 pinned TTY guest PASS. KCORE +1 word,
no new permanent data or reaper state.

The hardware APR clock is assumed operational. Software-induced PI6
inhibition during a callback that needs clock progress remains an
OOM readiness P0. Permanent provider refusal requires retained live
ownership or explicit verified subsystem recovery, never a blind MM
force-free. Full transitive teardown and concurrency coverage remain
incomplete; automatic OOM kill stays disabled.

## v1084: failure-atomic interrupted FIFO OPEN on MM refusal

A named FIFO waiting for its peer may be interrupted while its FILE
descriptor is still provisional. `pipe_close_ref` correctly refuses
to drop the last counted PIPE reference when its MM extent is pinned,
but `pipe_fifo_open` previously suppressed this refusal and caused
`file_open` to forget the only FD capable of retrying the free.
v1084 makes an unrollbackable OPEN commit the original FD instead;
ordinary successful rollback still reports the interrupt. Source-
linked PDP-6 real-MM pin/unpin/close acceptance and the old-source
negative test pass. Only a JRST->JUMPE replacement was needed: no
KCORE or permanent RAM growth (`023116` octal). No new reaper or
unsafe force-free policy was introduced. Automatic OOM kill stays off.

## v1083: audited direct fatal teardown without allocator recursion

The PDP-6 direct release leaves used by fatal FILE/VM/TTY cleanup
contain no call to `mm_alloc`, `mm_alloc_aligned` or `backstore_alloc`.
The check covers checked PIPE final free, DPY zero-length STOP (not
the positive-length replacement allocator), TTY canonical line,
stable process U-area, MEMFS XIP unpin, and `proc_swap_detach` after
bitmap verification. v870, v904, v912 and v957 regressions PASS.
Source contract and test grouping live in daimos-testkit v1083; no
production RAM words changed. This does not certify transitive HUP
cleanup, provider liveness or the rare provisional FIFO-OPEN abort on
refused `mm_free` as safe. OOM auto-kill stays disabled.

## 2026-11-03 V1065: FINAL KCORE BRANCH-TIP RECONCILIATION

THE LAST DIVERGENT DAIMOS KCORE BRANCH TIPS, `B2F92FD8` (SELECTIVE
MRES) AND `BAFE9FD8` (RESIDENT STARTUP SNAPSHOTS), ARE NOW REACHABLE
AS `MAIN` ANCESTORS. THEIR OBSOLETE BRANCH NAMES WERE DELETED. THESE
WERE HISTORY-ONLY `OURS` MERGES: NO KCORE OR MRES PRODUCTION SOURCE
WAS REPLAYED. THE ORIGINAL DETAILED AUDIT IS PRESERVED IN DAIMOS GIT
`ea8da78917f81e9aa40c7162b53a21688a06f00d`, PATH
`design/FINAL-KCORE-TIPS-AUDIT-V1065.md` (HISTORICAL).

THE SELECTIVE DISK/DRUM MRES EXPERIMENT WAS REJECTED IN V1038 BECAUSE
IT ADDED ONE TOTAL PERMANENT WORD WITH BOTH DEVICES INSTALLED. THE
VFS PARENT AC3 CORRECTION WAS RECOVERED SEPARATELY; ITS V1037 PDP-6
REGRESSION PASSES. THE COLD MONITORFS SWAP READER REMAINS GCC-COMPILED:
ITS V1033 MRES LINK WAS 003070 OCTAL WORDS VERSUS 003265 FOR KCC.
THE CURRENT COMPILER-SELECTION TEST PASSES WITH BOTH KCC AND GCC
KERNEL BUILDS. THE UNACCEPTED DISPATCH-TAIL FOLDING IS PRESERVED
IN HISTORY FOR AN EXPLICIT FUTURE KCORE OPTIMIZATION PHASE.

THE ORIGINAL V102 BACKSTORE ALLOCATOR RELOCATION SAVED 98 KCORE
WORDS ON ITS HISTORICAL LINK. CURRENT MAIN USES THE LATER V484
BACKSTORE ENTRY IN SWAP MRES INSTEAD. ITS WORD COUNTS CANNOT BE
REUSED AS A CURRENT TOTAL RAM SAVING. THE V72 SWAPPED STARTUP-RECORD
SNAPSHOT AND OPTIONAL SYSINFO MRES INTERFACES ARE ABSENT FROM CURRENT
MAIN AND WERE NOT REINTRODUCED. THAT RECONCILIATION DID NOT RUN 32K
TESTS. CURRENT ACCEPTANCE SCOPE IS IN STATUS/SCOPE.MD: 32K KERNEL-ONLY
TESTING IS REQUIRED; FULL 32K LOGIN/DSH IS DEFERRED.

THE REPAIRED OUTER SWAP BUILD DEPENDENCIES AND NATIVE FILE TEST
FIXTURE CHANGE ONLY BUILD INVALIDATION AND TEST MEMORY RESERVATION,
NOT KCORE EXECUTABLE TEXT OR BSS.

## V1062: HISTORICAL NATIVE VM AND SWAP TEST CONSOLIDATION (2026-11-03)

THE FIVE ORIGINAL `MERGE/NATIVE-KCC-VM-20261008-V1` COMMITS AND THE
SINGLE `NATIVE` COMPACT PROCESS-TEARDOWN COMMIT WERE ALL PATCH-
EQUIVALENT TO CURRENT DAIMOS MAIN. THEIR ORIGINAL COMMITS ARE NOW
REACHABLE AS MAIN ANCESTORS. NO VM, MEMORY-MANAGEMENT OR KCORE SOURCE
CHANGED THROUGH THESE HISTORY-ONLY MERGES.

THE OCTOBER BACKUP/SHRINK CHECKPOINTS AND UNPROVEN KCC SWAP-IN
INSTRUMENTATION WERE RETAINED IN MAIN'S HISTORICAL MERGE ANCESTRY
WITH AUDIT DESCRIPTIONS. A HISTORICAL `0400001` TERMINATION DID NOT
PROVE A SWAP-IN BUG. THE NEWER NATIVE MAKE LAZY-SCRATCH CHECKS DO
NOT ESTABLISH THAT FULL MAKE ALL SELF-HOSTING NOW WORKS.

THE RESTORED TESTKIT V1060 PURE SWAP TARGET COVERS ACTUAL NATIVE
OUT/IN AND BACKING OWNERSHIP THROUGH DETACH FOR MOUNT IDS 1 AND 26.
ITS NORMAL AND PURE-INTEGRITY MODES PASS ON PDP-6. NO NEW 32K BOOT
OR KCORE OPTIMIZATION WAS PERFORMED. THE TWO DEFERRED KCORE BRANCHES
AND CORRESPONDING TESTKIT STARTUP-SNAPSHOT BRANCH WERE NOT REPLAYED.

## V1038: OPTIONAL STORAGE DISPATCH AND VFS PARENT RAM AUDIT (2026-11-03)

THE HISTORICAL TYPE-270 DISK AND TYPE-167/236 DRUM MRES EXTRACTION
WAS REBUILT AGAINST CURRENT FULL-PROFILE KCC KCORE AND MINIT. IT
RELOCATED ADDRESS VALIDATION AND CONVERSION TO OPTIONAL DRIVERS,
BUT WAS NOT MERGED: THE WORST CASE WITH BOTH DEVICES INSTALLED
INCREASED TOTAL PERMANENT CODE BY ONE PDP-6 WORD, EVEN AFTER
AN ADDITIONAL THREE-WORD MRES OPTIMIZATION.

LINKED IMAGE TEXT COUNTS (OCTAL WORDS; BSS UNCHANGED):

    CONFIGURATION          KCORE     DSK MRES  DRM MRES
    CURRENT BASELINE       022403    000312    000174
    HISTORICAL EXTRACTION  022344    000335    000214
    REDUCED EXTRACTION     022344    000334    000212

THE REDUCED EXPERIMENT MOVED 31 DECIMAL WORDS FROM KCORE WHILE
ADDING 18 TO DISK MRES AND 14 TO DRUM MRES. WITH BOTH MODULES
LOADED IT THEREFORE ADDED ONE RESIDENT WORD. MISSING OPTIONAL
HARDWARE WOULD ALLOW SAVINGS, SO THE UNDERLYING DESIGN REMAINS
POTENTIALLY USEFUL, BUT NO WORST-CASE RAM SAVING WAS PROVEN.
NO HARDWARE DRIVER OR MINIT PRODUCTION CHANGE WAS ACCEPTED.

INSTEAD, HISTORICAL VFS PARENT-PATH OPTIMIZATION V1037 WAS ACCEPTED.
`VFS_PARENT_MOUNT` NOW EXTRACTS ITS MOUNT SLOT DIRECTLY INTO AC4,
PRESERVING THE CALLER'S AC3 AND ELIMINATING ONE REGISTER MOVE.
FULL-PROFILE KCORE TEXT CHANGED FROM `022403` TO `022402` OCTAL
WORDS WITH BSS STILL `000415`. NATIVE PDP-6 NEGATIVE CONTROL ON
THE OLD CODE FAILED WITH EXIT 3 (AC3 CLOBBERED), WHILE NEW CODE
PASSES. THE VFS MOUNT-MUTATION AND MM-SLAB/CACHE AUDITS ALSO PASS.
THE OLD NATIVE MOUNT-MUTATION TEST WAS REPAIRED TO EXTRACT THE
ACTUAL `VFS_READONLY` IMPLEMENTATION INSTEAD OF USING A TEST STUB.

THE OLDER SELECTIVE-MRES BRANCH IS STILL RETAINED FOR ITS DISTINCT
SYSCALL-DISPATCH FOLDING CANDIDATE; THIS AUDIT DOES NOT VALIDATE THAT
CHANGE. 32K-SPECIFIC ACCEPTANCE WAS DEFERRED AT THIS HISTORICAL CHECKPOINT.

## V1033: MONITORFS SWAP READER COMPILER AND MRES FOOTPRINT

THE COLD `MONITORFS_SWAP_V63.C` ROUTINE EXPOSES A PDP-6 ASSEMBLY-CALL
BOUNDARY USING AC1..AC4 AND THE NORMAL AC17 PUSHDOWN STACK. IT IS
DELIBERATELY GCC-BUILT EVEN WHEN DAIMOS KCORE USES KCC. COPYING THE
OLDER BRANCH'S SELECTED-COMPILER BUILD RULE WOULD INCREASE PINNED
MONITORFS MRES STORAGE WITHOUT AN ESTABLISHED FUNCTIONAL BENEFIT.

MEASURED ON ONE IDENTICAL KCC KCORE LINKER MAP (2026-11-03):

- GCC READER: MONITORFS MRES IMAGE = OCTAL `003070` WORDS.
- KCC READER: MONITORFS MRES IMAGE = OCTAL `003265` WORDS.
- DIFFERENCE: OCTAL `0175` = 125 DECIMAL WORDS IN FAVOR OF GCC.

THE CURRENT BOOT MAKEFILE RETAINS THE GCC READER, NOW USES `-ISYSTEM`
FOR TARGET SYSTEM HEADERS TO AVOID DUPLICATE-INCLUDE WARNINGS, AND
TRACKS THE GCC COMPILER AS AN OBJECT DEPENDENCY. THE VERSIONED TESTKIT
`TEST-DAIMOS-MONITORFS-COMPILER-V1033` PASSES FOR BOTH KCC AND GCC
KERNEL BUILD SELECTIONS AND CHECKS THE GCC INVOCATION AND BINARY
OBJECT IDENTITY. BOTH FULL-PROFILE MONITORFS MRES LINKS ALSO PASS;
THE LINKED IMAGE REMAINS OCTAL `003070` IN BOTH CONFIGURATIONS.

THIS IS A RAM-NEUTRAL BUILD REPAIR, NOT A NEW GUEST SWAP-READER
RUNTIME ACCEPTANCE. 32K TESTING WAS DEFERRED AT THIS CHECKPOINT.

## V1030: NATIVE MM DESCRIPTOR CAPACITY TEST RECOVERED (2026-11-03)

THE HISTORICAL V125 BOOT-SELECTED DESCRIPTOR CEILING IS ALREADY
IMPLEMENTED IN CURRENT DAIMOS: `KCORE_END.S` DEFINES `MM_EXTENTS`
AT THE EXCLUSIVE KCORE END, KINIT RESERVES AND INITIALIZES
`2 * MM_EXTENT_CAPACITY` WORDS BEFORE PUBLISHING LOW-CORE ARENAS,
AND THE NATIVE `MM_PDP6.S` ENFORCES THE CHOSEN DESCRIPTOR LIMIT.

DAIMOS-TESTKIT NOW INCLUDES
`TEST-DAIMOS-MM-DESCRIPTOR-CAPACITY-V1030`, RECOVERED FROM THE
HISTORICAL V125 BRANCH AND EXECUTED SUCCESSFULLY UNDER NATIVE PDP-6.
ITS STANDALONE FIXTURE PROVIDES A 32-DESCRIPTOR ARRAY, BECAUSE THE
PRODUCTION KCORE NO LONGER OWNS A STATIC ARRAY. THE TEST USES A
SYNTHETIC **256K** CORE CEILING AND CHECKS THE 31/32/31 DESCRIPTOR
BOUNDARY, INCLUDING REJECTION WITHOUT DISTURBING THE CALLER'S
OUTPUT OR CHANGING THE EXISTING TABLE.

THIS RECOVERS A CORRECTNESS REGRESSION AND A HISTORICAL DESIGN GATE;
IT ADDS NO PERMANENT KCORE WORDS AND DEMONSTRATES NO NEW RAM SAVING.
BOOT-TIME RESERVATION AND 32K-SPECIFIC ACCEPTANCE WERE NOT REPEATED.
THE OLD V125 BRANCH IS SUPERSEDED BY CURRENT CODE AND TESTKIT MAIN.

# v925 - Saved executive return protects the wakeup handoff

The v924 two-bit scheduler wait-class guard was necessary but not
sufficient. On parent wakeup `proc_notify_parent_wake` clears
`PROC_WAIT_LH_MASK` before its saved executive continuation resumes.
During that noncurrent runnable handoff the process still owns its
private kernel stack, even though the wait-class bits are zero.

The PDP-6 scheduler saves the PI return address in the stable u-area
`CTX_PC` word 020. The return has LH 010000 set for user mode; a saved
executive continuation lacks that bit. All three remote-destructive
entry points now reject a noncurrent target without a saved user
return: read-only OOM selection, remote fatal delivery before FILE close,
and direct `proc_finish_slot` before VM or u-area release. The existing
full wait-class guards remain intact. A self-exiting process is still
allowed to use its own stack. No new resident data or per-process
metadata are allocated; twelve assembly instructions are added.

New v925 native negative controls against the old source reproduce the
unsafe selection (exit 010), remote fatal attempt (032) and direct
finalization (034). The corrected kernel passes those tests, including
ordinary saved user-mode returns and the previous CHILD/INTR paths.
Historical teardown/FILE/RT/deferred-owner tests pass after their
synthetic process fixtures initialize user-mode saved return contexts.
The v921 source audit now requires both the wait mask and CTX_PC guard.

The existing booted 256K PDP-6 v924 provider/CHLD scenario also passes
against v925 KCORE: three real fatal refusals (one WAIT_CHILD), unchanged
serialized FS lease `4,,0`, 73 runnable bystander cycles, zero errors,
and controlled HALT. That is a full-system nonregression, not a direct
booted injection of the wakeup handoff itself.

Cooperative deferred TERM remains a separate problem: a fatal event
refused while the owner is inside its executive continuation is not
queued by v925. Neither a permanently nonreturning provider nor an
allocation-free OOM killer is solved. Do not forcibly release leases;
automatic OOM termination remains disabled.

# v924 - All private wait classes protect live executive stacks

The v918/v920 guards initially tested `PROC_WAIT_EVENT_LH` (020000)
only. Native fault tests established that `proc_wait_child` instead
sleeps with `PROC_WAIT_CHILD_LH` (040000), even though its private
kernel stack remains live. The old OOM selector could select this
victim; remote TERM and direct noncurrent `proc_finish_slot` could
attempt teardown on its still-suspended continuation.

All three production guards now use the full existing
`PROC_WAIT_LH_MASK` (060000), covering EVENT (020000), CHILD (040000)
and interruptible waits (060000). This is an operand substitution,
not an added instruction: no new KCORE code words, data words, per-slot
state or syscall ABI changes. A self-exiting process still uses its
own stack and is not blocked by the foreign-target check.

Three new native PDP-6 regressions each rejected the pre-fix kernel:
OOM selected the CHILD waiter (test exit 010), remote fatal delivery
attempted its cleanup (032), and direct finalization attempted VM/u-area
release (033). They now pass for both CHILD and INTR, while the prior
EVENT and normal-fatal tests remain accepted. Historical leaf-assembly
fixtures now define the complete wait mask; v921's source audit asserts
all three guard sites and all wait-class encodings.

The booted 256K PDP-6 v924 test exercises a real `dsys_wait` parent,
a separate living child, a serialized FS lease owner, its blocked
waiter, and a runnable bystander. Three remote TERM requests reach and
are refused by the real fatal guard, including exactly one WAIT_CHILD
refusal. FS lease ownership remains `4,,0` throughout, the bystander
advances 72 sleep cycles, and the guest reaches controlled HALT with
zero errors.

Refusing a fatal request is not deferred signal delivery: callers see
failure and may retry after the target's private wait ends. An owner
whose filesystem provider never returns remains quarantined, not
forcibly unlocked or reclaimed. A bounded cancellation protocol and
allocation-free OOM termination remain open; automatic OOM killing OFF.

# v923 - Repeated FILE SYNC refusal preserves descriptor ownership

A native PDP-6 test extends the original v867 explicit-target FILE close
fixture to two consecutive remote fatal-delivery failures. Each failed
SYNC leaves its original descriptor live; an independently successful
close stays cleared and is not dispatched again on later retries.
The remote operation does not replace the calling process's global
`file_table`. When SYNC finally succeeds, only the surviving descriptor
is closed and fatal slot finalization runs once.

Native v923 and historical v867, v865 and v885 tests PASS. This verifies
partial FILE-close retry behavior without changing production KCORE,
resident RAM or ABI. A provider that never completes or refuses forever
is still not recoverable through forced descriptor disposal. Automatic
OOM termination remains disabled until bounded teardown is proven.

# v922 - Repeated partial session-HUP refusal retains ownership

The existing v905 session-teardown logic does not consider a member
fully delivered until it sees TRANSITION, VM_NONE and FINALIZE together.
A new native PDP-6 test repeats the second member's refused HUP while
the first member has already committed VM destruction but still holds
a pending u-area MM release. Across both failures the first member is
not signaled twice, its ownership marker is unchanged, and the session
TTY remains attached. Once the second member succeeds, the TTY is
released. The test also rejects a deliberately restored pre-v905
implementation (negative control: nonzero test exit 023).

Native v905, v875 and v918 regression tests PASS, as does the v921
OOM teardown source audit. No production KCORE, resident RAM or ABI
change in v922. Session HUP retry is covered for this failure sequence;
permanently nonreturning filesystem providers and allocation-free OOM
termination remain unproven. Automatic OOM killing stays disabled.

# v921 - OOM teardown call-chain audit (termination remains disabled)

An executable static audit in daimos-testkit now tracks the PDP-6
termination path and guards against silently treating the OOM selector
as a killer. The resident `proc_oom_select_v863` remains read-only.

The existing noncurrent fatal path attempts FILE closure through
`file_close_all_at_v865` -> `file_close_entry_v865` -> `vfs_sync`.
The provider may sleep or fail while retaining a FILE descriptor.
`proc_finish_slot` can deliver session HUPs, which may partially commit
before another member refuses. VM teardown calls the MEMFS XIP provider,
`mm_free`, and `proc_swap_detach`; the latter verifies and releases
nonresident backing. `proc_uarea_release` calls the in-place MM free.

The v918/v920 wait-state guards protect live private executive
continuations, and v917/v919 booted tests establish bystander progress
and remote fatal refusal. None demonstrates bounded release when an
owner never resumes, transitive allocation-freedom of all provider and
session callbacks, or failure-atomic closure of the entire chain.

v921 is a source-backed safety inventory, not a proof of OOM-kill
readiness. No production code, resident RAM, or ABI changes were made.
Automatic OOM victim termination remains disabled.

# v920 - Guard direct noncurrent process finalization

`proc_finish_slot` can destroy a process VM directly, even when its caller
does not go through the v918 fatal-event guard. The v920 PDP-6 path now
refuses a noncurrent target marked `PROC_WAIT_EVENT_LH` before taking the
transition lock or touching its FILE/VM/u-area ownership. Current-process
exit is unaffected: it runs on its own executive stack.

A native PDP-6 regression confirms direct refusal with no VM or u-area
release, followed by successful existing fatal lifecycle when the wait
state clears. Native v883, v918 OOM/fatal, and v868 regressions PASS.
Nine assembly lines added, no new resident words or syscall ABI changes.
This prevents unsafe stack reclamation, not recovery of a permanently
stalled filesystem provider. Automatic OOM killing remains disabled.

# v919 - Booted remote fatal refusal during private provider waits

The 256K PDP-6 full-system test v919 has three independent jobs:
a holder suspended inside the serialized filesystem gateway, a foreign
waiter sleeping on the gateway event, and a runnable bystander. INIT
sends TERM to both suspended jobs after the wait states are established.
The real non-current fatal-delivery guard refuses both requests using
existing `PROC_WAIT_EVENT_LH` state. Test-only probes in a disposable
kernel record exactly two guard-path refusals, no error, and unchanged
provider ownership (`4,,0`) at acquisition, contention and controlled
HALT. The bystander completed 72 scheduler sleep cycles.

No production code or resident memory changed in v919. The test proves
remote fatal refusal with a live private executive continuation; it
does not establish resource reclamation after a permanently stalled
provider. Automatic OOM victim termination remains disabled.

# v918 - Protect suspended kernel-event continuations

A process marked with `PROC_WAIT_EVENT_LH` may be suspended on its
private executive stack, including inside an FS provider or MM call.
Non-current fatal delivery now refuses to close its FILEs or destroy
its VM until the continuation has unwound. The read-only OOM candidate
selector likewise excludes such a process. Both checks use existing
resident scheduler state; no additional RAM or syscall ABI changes.

Native PDP-6 v918 verifies no remote close or VM destroy on a private
event waiter, then normal fatal lifecycle after the wait state clears.
A separate native v918 OOM test verifies candidate exclusion. Native
v866, v883, v879, v868, v867, v865 and v885 regressions also pass.
OOM termination remains disabled: this prevents unsafe reclamation but
does not free resources held by a permanently stalled continuation.

# v917 - Independent filesystem provider wait event

The serialized filesystem gateway previously used the owner-encoded
lock word as the scheduler wait event. The actual scheduler tests the
entire event word, including its nonzero owner field. Consequently a
foreign waiter retried continuously instead of sleeping.

The corrected gateway uses one separate resident event word: zero while
held and signaled on unlock. The existing lock word still identifies
its owner. Slot zero refuses to wait on a held foreign lease.

Booted 256K PDP-6 acceptance confirms one suspended holder, one blocked
waiter, unchanged owner encoding (4,,0), 72 independent bystander cycles,
zero errors and controlled HALT. Native v917 and earlier provider-lock
regressions pass. No syscall ABI changes. This does not establish
recovery of permanently held resources.

# v916 - Foreign provider-lock waiter retains owner until real release

The FS serialized gateway's lease in `fs_provider_ready` is a live
ownership contract. A second process must not steal the lease, dispatch
into the shared workspace, or force-unlock an owner still inside the
provider. Native PDP-6 testkit v916 holds a foreign owner across four
repeated waiter attempts, verifies that the lock is preserved and no
provider call occurs while occupied, then permits a fifth attempt to
observe release and complete with the original seven-register ABI and
stack frame. The v915 same-owner refusal path remains accepted.

No production change or extra KCORE RAM in v916. This is simulated
native wait/retry coverage, not a full-system test in which a provider
never returns. No bounded recovery from a permanently stalled foreign
owner is claimed, and OOM victim termination remains disabled until
allocation-free teardown and progress are proved.

# v915 - Provider lock rejects same-owner recursive deadlock

The DTFS/D6FS/TSFS serialized provider gateway stores the owning
process slot plus one in the existing `fs_provider_ready` lock word's
left half. An attempted nested provider call by the same owner formerly
entered `proc_wait_event` and could sleep permanently awaiting its own
lease. v915 tests the encoded owner before entering that wait: the
nested invocation returns -5, restores the saved ACs and seven-word
request stack frame, and *does not release the caller's existing lease*.
Other processes still wait and resume after the owner unlocks. The
bypassed MEMFS provider is unaffected. Nine resident KCORE instructions
are added; no extra BSS, process metadata or ABI change.

Native PDP-6 v915 self-owner and independent-waiter assertions PASS,
alongside v866/v326/v327 owner/ABI regression tests. This is local
self-deadlock protection, not a solution for a provider stalled while
another process owns the lease. Full booted provider lock and safe
allocation-free OOM victim retirement still require acceptance.

Post-change full 256K PDP-6 v914 APR-fault/FATAL-FILE regression also
PASSes against the final nine-instruction v915 gateway: 11 permanent
provider errors, 11 retained FD checks, bounded 512-tick sleep retry,
zero errors and a runnable bystander until controlled test HALT. This
is an integration regression, not a booted nested-lock injection.

# v914 - Permanent invalid FILE-provider error retains its owner

A booted 256K PDP-6 extends the existing v891 APR-fatal FILE test to
one permanently refusing VFS provider returning -4 (invalid-provider
class), rather than -5 (busy). The copied-kernel injection applies only
to the faulting process's FD 0 VFS_SYNC call. Eleven consecutive rejects
leave that descriptor allocated, its private executive continuation
asleep, and its u-area error witness intact. GETTEARDOWN reports FILE
stage and the actual class-4 diagnostic. Eleven owner-stack retries
reach the 512-tick delay cap, zero exits/forced releases occur, and
another user remains runnable before the controlled test HALT.

This is further FILE error-class containment coverage without a kernel
change. MM invalid/missing extent repair, provider lock handling and
allocation-free OOM retirement remain separate unresolved issues.
Native v888, v909 and v885 regressions PASS; automatic OOM killing stays
OFF. No changes to production KCORE, RAM, MRES or ABI.

# v913 - Booted Type-340 confirms physical double-refusal ownership

A 256K booted PDP-6 with live PI6/PI7 executes raw display-list
replacement while a disposable test-only kernel pins the genuine
owner-014 MM extent for the old list and the newly allocated list.
Both release attempts reject with MM_BUSY. An additional WRITE_WORDS
and CLOSE also reject before any third extent can be allocated. The
observed old MM base 19760 decimal remains `dpy_list_base`, and the
new MM base 19792 remains `dpy_list_orphan_v912`. The guest counts four
refused frees, two pins, no unpins, 18 raw PI6 refreshes, 18 PI7 frame
completions (12 refreshes after first refusal), zero errors and normal
HALT. FILE/process slot counts remain stable across the rejection.

Native v912, v874 and v904 regressions PASS. This is the full-system
PI7/double-free acceptance missing after v912, not a claim that a
permanently pinned provider will eventually release RAM. All fault
hooks remain outside production in daimos-testkit. No new production
code, data, ABI or KCORE size; fatal FILE teardown and safe automatic
OOM victim retirement still require separate proof.

# v912 - Type-340 replacement preserves both owners on double MM refusal

The DPY native-program replacement can hold two MM owner-014 extents:
the published old list and the unpublished new allocation. If release
of both fails, the former driver executed HALT because the new extent
could not be tracked. v912 records the unpublished extent in one
optional DPY-MRES BSS word, `dpy_list_orphan_v912`, while retaining the
old published list and its PI6/PI7 replay state. Any subsequent DPY
WRITE_WORDS or STOP first retries release of this pending extent; if
MM refuses, the syscall returns an error without any new allocation
or old-list mutation. Once MM releases it, the pointer is cleared and
the requested operation proceeds. No forced free, main KCORE BSS or
syscall ABI change is introduced.

Native PDP-6 v912 tests both rejected frees, tracked owner, no third
allocation while blocked, release-and-retry success and original v874
replacement/STOP. The v871/v874/v904 and PI7 policy tests PASS. One
extra word of *optional DPY-MRES* BSS is required. Permanently pinned
owners remain allocated until their provider releases them. Full
booted double-fault/PI7 acceptance and fatal FILE/MM cleanup remain
open; automatic OOM termination remains disabled.

# v911 - SYS_MEMINFO FILE count survives the shared request buffer

The resident PDP-6 SYS_MEMINFO syscall uses the caller's nine-word
result structure as a temporary seven-word filesystem MRES request.
The initialization BLT for words 2..8 previously occurred *after* the
FILE descriptor scan had stored its count in result word 7; the BLT
therefore erased the count. This was unrelated to actual descriptor
allocation, which already used the entire FILE_NFILE=16 u-area table.
The SYS_MEMINFO scan and reported file_slots_total were additionally
limited to octal 015 (13), not octal 020 (16).

The production correction moves the unchanged FILE scan after MEMFS
request completion and uses octal 020 for both limits. The syscall
record layout, FILE lifecycle, process accounting, resident BSS and
instruction count are unchanged. On the 256K PDP-6, a C89 guest
repeatedly DUPs a live CTY descriptor, checks file_slots_used after
each operation through final FD 15, fills all 16 FILE slots, and
returns to the initial count by CLOSE. Guest <F, normal HALT: PASS.
The independent old-capacity negative fails at !1; the independent
old-ordering negative fails at !4. Both are real booted test images
with disposable source modifications in daimos-testkit v911.

The v910 permanent-DPY-refusal full-system test was rerun against
corrected SYS_MEMINFO and still PASSes: three real MM_BUSY returns,
one physical pin, no unpin, 18 raw PI6/PI7 frames, 12 after the first
refusal, zero errors, stable populated FILE/process counters. The
original v910 counter comparison did not independently establish
positive FILE occupancy before v911, because both old samples were
overwritten. Permanent provider refusal remains a retained owner;
this correction is not OOM or forced-release support.

# v910 - Permanent DPY MM_BUSY retains the same physical owner

The full-system 256K PDP-6 v910 acceptance uses a headless but present
Type-340 with live PI6/PI7, not a stubbed DPY driver. Its disposable
kernel hooks the ordinary MM free path, pins the exact owner-014 dynamic
raw-list extent (physical base 19732 decimal), and deliberately never
unpins it. Three successive FILE CLOSE requests all receive real
MM_BUSY (-5). `dpy_list_stop` restores the published raw-list base on
each rejected free; FILE_CLOSE retains the descriptor. FILE and process
slot counts measured after the original OPEN remain stable through all
three refusals. The raw program continues to refresh: 18 PI6 starts,
18 PI7 frame completions and 12 additional frames after the first busy.
There are three rejected frees, one pin, zero unpins and zero test
errors. The guest HALTs normally. v871/v874/v904 and PI7 policy tests
also PASS. No permanent kernel text, BSS or ABI is added.

The pinned extent deliberately remains in use at test HALT: v910 proves
failure containment and ownership preservation, not reclamation under
permanent refusal. Replacement rollback double faults, locked-provider
cleanup and allocation-free OOM process retirement remain unaccepted.
The OOM killer stays disabled, and new TSFS v1.2 work is post-KCORE.

# v909 - Permanent MM refusal has bounded idle retry and correct stage

A 256K booted PDP-6 test permanently pins the actual executive u-area
of a child terminated by the APR protection-fault path. No fake MM
return is used: the real allocator rejects every free of that extent.
Before v909, timer-driven scheduler admission enforced the shared
exponential delay, but an already-running slot-0 idle loop ignored it
and retried on every clock tick: 1,281 refused frees and 1,280 reaper
passes over 02400 octal observed ticks. The new idle-loop elapsed-time
guard uses the existing packed last-attempt epoch and capped interval,
with modular subtraction across timer wrap. No new persistent state.

The same guest also caught a stale fatal-FILE-close phase bit after
FILE closure and VM destruction. On the post-VM MM-deferred path the
kernel now clears only that expired bit, preserving TRANSITION,
VM_SPACE_NONE, FINALIZE and the pinned MM owner. `GETTEARDOWN` then
reports MM stage and 512-tick backoff; its detail query reports one
physical MM pin. Nonblocking WAIT cannot reap the victim, and a
second process continues to run. Corrected counters: seven failed
MM frees, six idle-reaper passes, one pin, zero unexpected errors.
Native v909 validates the FILE-to-MM phase transition and a pre-fix
negative control; v881/v885/v886/v888 regressions remain applicable.
This proves bounded safe retention, not eventual recovery from a
permanently failing provider. Automatic OOM killing remains disabled.

# v908 - Booted PDP-6 confirms DPY PI7 replay across MM_BUSY

The Type-340 raw display list's final CLOSE is now accepted with actual
physical MM pin/refusal/unpin/free on a running 256K PDP-6. The
instrumented kernel is disposable; normal driver `dpy_list_stop`
and FILE_CLOSE code are unchanged. The test confirms `DPY OK`, native
raw WRITE_WORDS, PI6 clock refresh, PI7 BLKO frame completion and
replay *after* the first MM_BUSY (-5). The failed CLOSE leaves the
original FILE descriptor and MM owner live, not leaked or discarded.
After physical unpin the same descriptor closes normally; another
program opens/writes/closes and process/FILE accounting is unchanged.
Observed MM base 19730 decimal, three tracked free attempts, one
pin/unpin, one busy, 18 raw refresh/PI7 completion cycles, six
refreshes after failure before unpin, zero errors, normal HALT.
Existing native v709/v871/v874/v904 and PI7 policy tests PASS.
This proves bounded recoverable MM_BUSY, not indefinite provider
refusal or safe automatic OOM termination. No production RAM change.

# v907 - Full-system physical u-area HUP partial-commit acceptance

The production v905 session-HUP retry is validated on a booted 256K
PDP-6 using the genuine MM extent table. A disposable test kernel
pins the first member's u-area before its fatal HUP. VM destruction
commits, but u-area free returns MM_BUSY and retains a stable
TRANSITION+VM_NONE+FINALIZE owner. A second member refuses its first
HUP; the controlling TTY remains attached. Parent-initiated PROCCTL
HUP retry skips the committed first child, delivers the second HUP,
and reaches the TTY-detach commit. The test unpins the exact extent
only after verifying the deferred owner. The parent waits for all
children and reattaches the TTY; guest HALT is normal.

Measured counters: first child slot 3, leader 2, u-area physical base
20020 decimal, one pin/unpin, one injected refusal, one later member
HUP delivery, zero duplicate first-member HUPs, one pending-owner
verification, zero errors. Kernel instrumentation is isolated in
daimos-testkit; the production syscall ABI and code are unchanged.
Persistent FILE/MM provider refusal and safe automatic OOM termination
still require separate recovery proof.

# v905 - Session HUP retries must skip only committed fatal exits

A session leader may deliver HUP to child A, whose VM destruction
commits but whose u-area MM free remains pending, then fail to HUP
child B. A retry formerly attempted another HUP on child A, which is
TRANSITION and rejected by `proc_event_apply`, indefinitely preventing
control-TTY release even when child B recovered.

The session scanner now tests three independent pieces of evidence:
TRANSITION in the process descriptor, VM_SPACE_NONE, and a finalize
marker in the still-owned u-area. Only the complete committed fatal
exit is skipped. A partially transitioning living member continues
to block teardown, rather than being silently bypassed. No provider
resources are forcibly discarded. Native PDP-6 positive and isolated
pre-v905 negative tests cover both members, retry, TTY ownership and
partial-marker cases. The older v875 regression also passes.
Full-system injected partial-provider failure remains to be tested;
automatic OOM termination remains disabled.

# v904 - DPY STOP quiesces hardware before unpublishing its raw list

The raw Type-340 STOP path previously cleared `dpy_list_base` before
`CONO 0130,000100` disabled the controller/PI7. An interrupt at that
point could classify the still-running raw BLKO completion as a
retained-text frame. The two existing operations are reordered:
first quiesce the controller, then clear the published base and
refresh state, and attempt MM release. A refused release still restores
ownership and retries through the existing FILE close path.
Native PDP-6 v904 executes real MM free/unpin with a pinned and then
wrong-owner descriptor; both reject close without losing ownership.
A corrected owner frees the exact extent; absent-list close succeeds.
The pre-v904 order fails an isolated source-order negative control.
v709/v871/v874 regressions PASS; live device-interrupt injection
remains pending. No added code instructions or permanent data.

# v896 - RUN startup cannot leave an unowned u-area MM extent

For a newly claimed SIDL RUN child, the PDP-6 constructor now records
the base and PROC_F_UAREA bit immediately after zeroing its successfully
allocated private u-area. `vm_space_startup` follows this publication.
If it rejects startup, `proc_slot_discard` sees the real MM owner and
can release it, or defer cleanup using the v892/v894 pending markers
if a provider refuses. This does not publish a runnable child, change
the three-word descriptor or add resident state. Ordinary startup
currently returns success; the full-system test injects a rejection
at the unpublished RUN call site rather than disrupting boot-time
INIT startup. The real MM extent probe returns MISSING for the exact
u-area base after rollback; a subsequent RUN/WAIT succeeds. An
isolated negative control restores the earlier publication ordering
and observes one leaked extent even though the child slot is FREE.
Full-system tests PASS; native deferred cleanup tests remain green.
There is no added permanent RAM or kernel code: same-profile GCC
KCORE 9,426, KCORE+MRES 15,912, endpoint 15,959 words. The remaining
provider-failure and automatic OOM-kill restrictions are unchanged.

# v895 - booted PDP-6 confirms real pre-VM RUN MM_BUSY recovery

The v894 unpublished-RUN VM retry now passes full-system 256K PDP-6
acceptance using actual MM allocator operations rather than mocked
VM failure return codes. After RUN loads a child process VM and fails
an invalid fourth FD mapping, a test-only copied-kernel hook pins
the exact child VM extent before `vm_space_destroy`. The normal
destructor consequently receives two genuine MM_ERR_BUSY (-5)
responses. The SIDL+TRANSITION and scheduler-bit-02 ownership marker
remain intact and readable through `GETTEARDOWN` stage 3.

The slot-zero reaper dispatches twice, the test unpins the real VM
before its third release attempt, and the unpublished child is
discarded without a zombie, session HUP or parent WAIT report.
An independent user process runs and exits normally. Guest SIMH
counters PASS: target 3, pins 1, VM release calls 3, busy 2,
unpins 1, reaper 2, errors 0. CTY `<RFBP` and normal HALT PASS.

Instrumentation and counters exist only in the disposable copied
kernel; production code, syscall ABI, resident data and image size
are unchanged. Last GCC lowmem disk-root KCORE remains 9,426 words.
Permanent provider refusal, complete allocation-free OOM policy
and the 8,192-word resident target remain outstanding.

# v894 - retry unpublished RUN VM release before u-area existence

Before v894, failed `vm_space_destroy` in `proc_slot_discard` left
an unpublished RUN child in SIDL, still owning its VM, without a
retryable finalizer. The v892 post-VM u-area marker was not usable
because the child might not yet have an allocated u-area.

The resident PDP-6 rollback now retains TRANSITION and marks
unused SIDL scheduler RH bit 1 (`PROC_SIDL_DISCARD_VM_PENDING=02`).
The existing slot-zero deferred-cleanup service recognizes this
specific combination and retries VM destruction without allocating
another stack or descriptor. Once the VM is actually destroyed,
the marker is removed; any subsequent failed u-area release uses
the independent v892 FINALIZE|DISCARD marker in word 067.
The pre-VM marker does not overlap SIDL PURE mount-extension bit 0
or live runnable-queue links. No forced MM unpin or provider bypass
is performed, and permanently failing owners remain protected.

`PROCCTL(GETTEARDOWN)` exposes read-only stage 3 RUN_VM plus the
existing shared MM retry interval even for a child with no u-area.
The previous NONE/FILE/MM stages and detail flag are unchanged.
Native PDP-6 tests verify two failed VM releases each for a no-uarea
and with-uarea child, then successful VM destruction, a separate
u-area MM refusal and eventual exact-once FREE without a zombie,
HUP or WAIT. The old v893 source fails the new negative control;
v881/v883/v885/v886/v887/v892 regressions PASS.

Identical GCC lowmem disk-root KCORE 9,381 -> 9,426 words (+45),
KCORE+MRES 15,867 -> 15,912, and permanent endpoint 15,914 ->
15,959. Static RAM, per-process descriptor and syscall slots are
unchanged. A full booted guest with real pinned process VM and
recovered pre-VM rollback remains to be accepted before OOM work.

# v893 - full-system real-MM recovery for unpublished RUN rollback

The v892 post-VM RUN discard retry now has booted PDP-6 acceptance,
not just an isolated native assembly fixture. A valid user-mode RUN
allocates a child VM and u-area, then fails its fourth file-descriptor
mapping. After production VM destruction, a temporary test-only
kernel hook pins the child's physical u-area, so the normal MM
allocator rejects the first two frees with genuine MM_ERR_BUSY (-5).
The existing slot-zero reaper retries until a test-only unpin enables
the third free. The unpublished child becomes FREE, never a zombie.

In the 256K full-system PDP-6 guest, an independent child runs and
exits normally; the parent observes no WAIT event for the rejected
RUN child. The test records target PID 3, one pin, three release
calls, two MM_ERR_BUSY, one unpin, two reaper dispatches, zero
errors, console `<RFBP` and normal HALT: PASS.

All instrumentation stays in a disposable copied-kernel build.
Production source, ABI, static allocation and KCORE size are
unchanged in v893; the same-profile v892 lowmem measurement remains
9,381 words. Permanent provider refusal, failed pre-VM rollback,
and automatic OOM process termination remain separate open gates.

# v892 - unpublished RUN rollback retries failed post-VM u-area release

In resident PDP-6 `proc_slot_discard`, a failed u-area `mm_free` after
successful VM teardown formerly left an uncommitted RUN child in
TRANSITION/VM_NONE without the marker required by slot-0 cleanup.
The allocation could stay owned indefinitely even after its provider
became able to release it.

The v892 fix uses two bits in existing u-area word 067: FINALIZE and
DISCARD (`0600000` octal in the left half). The existing deferred-MM
reaper distinguishes this unpublished child from the ordinary EXIT
FINALIZE marker and retries only its u-area release. On success it
publishes FREE, not a zombie, and does not notify a parent or repeat
VM/session/TTY teardown. Retry delays and scheduling rules are shared
with the v881-v885 service, without allocating any additional RAM.

Native PDP-6 fault injection PASS: first two releases reject, a third
succeeds, VM and TTY teardown occur once, and neither HUP nor WAIT
publication happens. The pre-v892 source FAILS the same fixture at
the missing marker; v881/v883/v885 regression tests remain PASS. The
full-system PDP-6 RUN v197 regression also PASSes 16 ordinary post-VM
fdmap rollback failures, but does not inject a rejected MM release.
Same-configuration GCC lowmem disk-root package link reports KCORE
9,351 -> 9,381 words (+30 code), KCORE+MRES 15,837 -> 15,867,
and permanent endpoint 15,884 -> 15,914; static RAM is unchanged.
Full-system injection of RUN u-area pinning is still pending.
Permanent provider refusal and safe automatic OOM termination are
not resolved by this change.

# v891 - indefinitely refusing FILE provider under scheduler load

A booted PDP-6 test now demonstrates the conservative fatal FILE
ownership policy when a provider *never* accepts close. The isolated
guest's VFS-sync hook returns -5 on every FD-0 close of a genuine
APR-faulted process. A separate user process continues running.
The victim retains its private kernel stack, FILE entry and recorded
real provider-error witness; the user-visible
`GETTEARDOWN(pid|0400)` call continues to show stage FILE, FD 0,
ERR 5. A saturated retry interval is not permission to discard
any of these resources.

Full-system native PDP-6 testkit v891 PASS after 02400 octal ticks:
11 refused VFS operations, 11 owner-stack retries and sleeps,
exponential backoff reaching the 01000 octal (512 decimal) tick
cap, 11 owned-descriptor checks, independent process progress,
no descriptor or word-067 witness loss, no victim EXIT and zero
test assertion failures. The test-only HALT is for inspection,
not a claim that the still-owned process was reaped.

The production kernel is unchanged at KCORE 022124 octal
(9,300 words, +1,108 above the 8,192-word goal); no additional
persistent RAM, API or recovery privilege is introduced. Permanent
provider failure remains a resource-lifetime problem needing
provider-specific diagnosis and repair. Malformed MM allocation
metadata, guaranteed recovery and automatic OOM victim termination
remain unresolved. Do not force release or automatically kill an
owner based solely on elapsed retries.

# v890 - full-system low-memory EXEC fatal recovery

v890 verifies that the existing fatal FILE owner-stack
continuation is also safe after an irreversible EXEC commit.
An actual user-mode `dsys_exec` submits a valid launch
record. A disposable PDP-6 kernel returns test-only
`EXEC_LOAD_NOMEM` at the staged-load boundary so that the
production `exec_replace_current_lowmem` fallback really
destroys the old VM, including normal swap detachment.
The guest confirms `VM_SPACE_NONE` and only then makes
the replacement loader return failure. The kernel propagates
`EXEC_REPLACE_FATAL` through `native_sys_exec`, without
restoring the destroyed user image.

The unchanged `proc_fatal_close_current_v879` owns all
remaining FILE descriptors and the original private
executive stack. The isolated VFS provider rejects two
FD-0 closes with -5. The process yields for 1 and 2
clock ticks while retaining its FILE descriptor and error
witness (the existing `GETTEARDOWN` ERR class is 5).
The third close succeeds; the descriptor and u-area
word-067 witness clear, and the parent receives exactly
one fatal EXEC exit status 1 through `WAIT`.

Full-system SIMH PASS: one staged NOMEM, one real VM
destroy, one failed replacement loader, three close
passes, two rejections, two sleeps, preserved ownership,
one final exit, correct `<EH`/HALT and no test errors.
Prior native fatal EXEC/provider/MM regressions PASS.
No production kernel source or persistent-memory changes:
KCORE `022124` octal = 9,300 words, 1,108 above the
8,192-word goal.

Both APR-fatal (v889) and low-memory EXEC-fatal (v890)
transient FILE refusal are accepted in full-system tests.
Indefinite provider refusal still has unbounded ownership
lifetime; automatic OOM killing remains disabled.

# v889 - real APR-fatal user with transient FILE-provider refusal

The private-stack fatal FILE retry policy is now exercised in
a full booted PDP-6 guest. The test program accesses a virtual
address outside its mapped APR range; the real CLK PI6 APR
fault handling redirects to `proc_fatal_close_current_v879`.
No synthetic EXEC fatal return is used. The guest's copied
test kernel intercepts `vfs_sync` for the faulting process's
FD 0 only and returns -5 twice before allowing ordinary
VFS synchronization. No production VFS or kernel changes.

For the rejected calls the descriptor remains owned and the
existing `GETTEARDOWN(pid|0400)` reports FILE stage 1,
error class 5. The owner-stack continuation yields for 1 and
then 2 clock ticks. A successful third VFS call clears
the descriptor and u-area word-067 witness before the
process exits. The parent receives the expected fault
termination through WAIT; subsequent user execution and
final HALT are normal.

Full-system SIMH counters PASS: one actual APR fault, three
VFS-sync calls/two -5 results, three fatal-close passes,
two clock sleeps, two retained-FD checks, one successful
release, one witness clear, one exit, zero unexpected errors.
The native fatal-EXEC/backoff and provider tests still PASS.
No source or data modifications in production KCORE:
`022124` octal = 9,300 resident words, unchanged from v888.
Full-system post-commit EXEC fatal injection and indefinite
provider refusal remain unverified recovery cases; OOM
victim killing remains disabled.

# v888 - capture the first real fatal FILE-close provider failure

On a fatal APR or post-commit EXEC private-stack continuation,
`file_close_all_at_v865` now captures the first genuinely
rejected descriptor and the return value from its actual
FILE provider. This is stored in the owner's previously
unused u-area word 067 while the FILE fatal-close bit is set.
LH holds a valid witness marker (octal 040) and FD 0..017;
RH stores the provider's signed 18-bit return. Retries replace
the witness. On successful closure of all entries it is
cleared, allowing the existing post-VM MM finalizer to reuse
word 067 for its own unrelated high-bit marker and exit status.
An ordinary/nonfatal bulk close never writes this record.

The `GETTEARDOWN(pid|0400)` detail response adds FILE
error classification in bits 15..17: 0 not recorded,
1..5 the real negative return -1..-5, 6 another nonzero
result. Existing stage, count, first descriptor and VFS/
PIPE/DPY fields are unchanged, as is the operation-041
UUO dispatch. `ps` prints the class in numeric `ERR`.
This reports the boundary error but not necessarily the
root cause inside a filesystem or device provider.

MM free still distinguishes -5 (physical pin) from -4
(no exact matching extent, wrong type or wrong owner);
v887's existing exact-extent snapshot offers current
owner/type/pin evidence without adding a second failure
record. A detail snapshot is not an atomic history of
the preceding MM operation.

Native PDP-6 tests PASS first actual provider error/FD,
changing errors on later close passes, retained descriptors,
successful clearing, and no nonfatal witness. Pre-v888
source FAILs the negative control as expected. Previous
fatal-close and teardown-query tests PASS. The separate
native `daimos-mm-release-cause-v888.sh` runs production
`mm_free` and `mm_unpin`: it proves exact -5 for physical
pins, -4 for missing/type/owner metadata errors without
discarding the extent, and successful free after unpin.
Full-system ordinary session HUP and TTY detach/reattach
PASS with the changed FILE runtime; actual injected fatal
FILE provider refusal in a booted guest remains untested.
KCORE
`022124` octal = 9,300 words (+26 over v887),
no new permanent RAM. Automatic OOM killing is disabled.

# v887 - on-demand FILE and MM owner detail

The v886 `GETTEARDOWN(pid)` query remains ABI-compatible.
For more specific diagnosis, set `SYS_TEARDOWN_DETAIL_FLAG`
(octal 0400) in the process PID argument. Only the low eight
bits select a PID; additional bits beyond the detail flag are
rejected. The query remains read-only and requires no new
permanent state or syscall selector.

When stage is fatal FILE-close, the detail result packs the
number of live entries in the process's existing 16-descriptor
table, the first remaining FD (020 means no descriptors) and
its provider class: VFS=0, PIPE=1 or DPY raw list=2. All
fields are derived from the stable u-area, not a global current
FILE pointer; no vnode, private address or kernel pointer leaves
the query. A remaining descriptor is not proof that its provider
is permanently unavailable.

When stage is deferred post-VM MM-release, the detail result
reports the actual pin count (0..255) of the exact u-area MM
extent, after checking type MM_TYPE_KERNEL_DYNAMIC and owner
01000+PID. The sentinels 0400 (no extent), 0401 (wrong type)
and 0402 (wrong owner) distinguish an invalid extent from
an ordinary pin. These values are returned shifted left two
bits and combined with stage 2. A pin count of zero can mean
the next cleanup attempt will succeed; it does not prove that
a previous busy result was wrong.

Native PDP-6 detail and v886 compatibility tests PASS.
The pre-v887 source FAILs the native negative control. A
full-system PDP-6 guest PASSes a live MM detail snapshot (one
physical pin), two actual MM_ERR_BUSY release failures, later
unpin and successful final reaping, an independently runnable
process and normal HUP/TTY/PIPE completion. The `ps` program
adds a numeric `DETAIL` column alongside TD and RETRY.
Production KCORE `022072` octal = 9,274 words, +72
resident words from v886, no new permanent data. The
interface provides diagnosis, not arbitrary forced resource
release. OOM termination remains disabled.

# v886 - read-only teardown-owner diagnostics

Persistent FILE and MM providers may refuse release indefinitely.
v885 reduces retry frequency but cannot safely prove that a live
provider handle or pin is abandoned. v886 therefore exposes
the **existing ownership state**, not a forced reclaim mechanism.

The already resident `procctl` UUO 077 gains sub-operation
`SYS_PROCCTL_GETTEARDOWN` (octal 041), which takes one process
slot/PID and returns a nonnegative diagnostic:

Sub-op 020 is already the UUO-077 PIPE extension; 041 is the
first available selector correctly forwarded to PROCCTL. This
preserves all preexisting extension operations.

- 0: normal process or completed zombie (no active teardown)
- 1: fatal APR/post-EXEC FILE-close owner, with private stack intact
- `(ticks << 2)|2`: deferred post-VM u-area MM release owner,
  with the current shared reaper retry interval in 60 Hz ticks.

Invalid and FREE user slots return -1. The MM state is recognized
only when TRANSITION, VM_SPACE_NONE, a stable u-area and its
word-067 finalize marker all agree. FILE ownership is recognized
by the existing `PROC_FATAL_CLOSE_BIT`. The low two result
bits form the stage; the upper bits provide the **shared** MM
backoff (16..512), not a per-process provider-failure count.
The FILE stack's current private delay is not exported. Neither
query exposes raw MM/FILE pointers, kernel addresses or user data.

`ps` reports `TD` and `RETRY` numeric columns using this
query. An operator can locate the stuck process and investigate
the provider's I/O completion, reference ownership or MM pin;
if the provider can legitimately release the reference, normal
background cleanup finishes the process. There is no unsafe
forced-close or arbitrary MM unpin operation in this interface.

Native PDP-6 query tests PASS for normal, FILE, deferred MM,
invalid/FREE, stale-marker and zombie cases. PS target C
compilation and KCORE link PASS. Resident KCORE ends at
`021762` octal (9,202 words; +37 from v885, including four
packed dispatch-table words), with no
permanent-data growth. Automated OOM termination remains disabled.
The full-system native-UUO query also PASSes: ordinary and invalid
PID results, exact MM-pending state during two real MM_BUSY
release failures, then normal finalizer and session HUP/TTY
completion while a separate user keeps running. The early
op-020 experiment failed because it collided with PIPE creation;
the corrected op 041 preserves PIPE and other older ABI calls.

# v885 - resource-preserving capped teardown retry intervals

In PDP-6 fatal APR and post-commit EXEC teardown, a FILE provider
can reject close without releasing its handle. The process must
retain its private executive continuation and original exit status
until every FILE descriptor is actually closed. v885 stores a
retry delay in one word on the existing private kernel stack and
backs off unsuccessful attempts from 1 tick up to 01000 octal
(512) ticks, or about 8.5 seconds at 60 Hz. Repeated rejection
never authorizes kernel-forced release.

The deferred post-VM u-area finalizer similarly treats a failed
MM free as resource ownership, not as successful reclamation.
The existing single resident word `proc_finish_last_tick_v881`
now combines pending (high LH bit), a capped 020..01000-octal
tick shared retry delay (remaining LH), and the last service tick
(low 17 RH bits). Reaper service increases the interval after
continued rejection and clears it once no owner remains pending.
A newly deferred owner resets the interval for prompt first
retry; an older pending owner does not reset it each pass.
Normal runnable-user and RT/swap priority rules remain those
accepted in v884.

Native PDP-6 FILE cap, MM shared interval and ownership/retry
tests PASS. The unchanged pre-v885 FILE-close code fails the
negative-control acceptance. The full-system PDP-6 session HUP
test with a continuously runnable companion, real MM pin and
two MM_ERR_BUSY results before eventual successful release still
PASSes. KCORE exclusive end `021715` octal: 9,165 words,
30 above v884, no new static data word.

Persistent provider failure can retain a process slot, FILE
handle or MM extent indefinitely despite the reduced retry CPU
overhead. Releasing such resources by timeout would violate the
ownership invariant. There is no automatic forced reclaim and
OOM victim termination remains disabled.

# v884 - deferred u-area reaper scheduling under sustained load

The v881-v883 deferred finalizer originally ran only while slot 0
was idle. Another permanently runnable user could prevent that idle
loop from executing, so even a transient MM pin could leave an
already-dead process's u-area quarantined indefinitely.

v884 repurposes the high bit of the existing resident
`proc_finish_last_tick_v881` word as a pending-finalization flag;
the low 17 bits retain the last MM service tick. A failed u-area
free arms this flag. The slot-0 reaper clears it before processing,
and any still-failing finalizer re-arms it. No new data word or
process-table field is required.

At a normal PI6 quantum, pending deferred cleanup overdue by
020 octal ticks is granted one slot-0 service turn, even when an
ordinary process remains runnable. The service finishes by
requesting ordinary scheduling immediately, so it does not hold
the CPU for a further clock quantum. Runnable real-time ownership
and outstanding disk-swap service retain priority. A sleeping or
stopped RT lease does not prevent maintenance. Time comparison
uses the 17-bit modular clock, handling epoch wrap. Without
pending cleanup, slot 0 skips MM scanning.

Native PDP-6 maintenance throttle, runnable-user scheduling,
RT/disk priority, dormant-RT handling and timer-wrap fixtures
PASS. Pre-v884 scheduler code FAILs the new negative control as
expected. Full-system PDP-6 MM pin/unpin fault injection with a
separate continuously spinning user PASSes; its guest records two
reaper turns while the run queue is nonempty, two actual MM_ERR_BUSY
results followed by a successful release, and normal session
HUP/TTY completion. Production KCORE links at `021657` octal
(9,135 words), +39 resident text over v883, no new static data.

This proves normal-user fairness, not a hard guarantee under an
indefinitely running real-time owner or permanently refusing MM
and FILE providers. Automatic OOM termination remains disabled.

# v883 - non-current fatal HUP commit versus deferred MM release

After an external fatal event closes a process's FILE entries,
VM destruction is irreversible. If MM cannot immediately release
the now-dead process's stable u-area, v881 retains it quarantined
under TRANSITION, VM_SPACE_NONE and the per-u-area word-067 marker.
Before v883 this committed delivery still returned -1 to a
session leader: the HUP appeared to fail, but re-delivery would
correctly be refused because the target was already transitioning.

`proc_event_apply` now returns success for this precisely
identified post-VM pending state. Pre-VM or failed FILE-close
operations continue to return an error, and duplicate fatal
events are rejected. Slot-0 idle reaping owns the eventual
MM release, parent notification and zombie publication.
The C policy fallback matches the native PDP-6 branch.

The native PDP-6 integrated event/finalizer test PASSes for
precommit VM-destroy rejection, committed delivery, retry,
duplicate-event exclusion and exactly
one parent notification. The pre-v883 negative control FAILs
as expected. KCORE link PASS: `021610` octal (9,096 words),
+17 resident words over v882, no permanent-data increase.
Full-system non-current MM pin acceptance also PASSes using the
testkit-only `daimos-noncurrent-uarea-pin-v883.sh`: target
slot 2, 3 release attempts, two real MM_ERR_BUSY responses,
one pin/unpin each, zero errors and normal session HUP/TTY HALT.
The v882 current-EXIT injection still PASSes. Continuously
runnable companion fairness and permanent-MM-failure policy
remain separate acceptance gates.

# v882 - full-system pinned u-area finalization validated (2026-10-31)

An isolated, test-only PDP-6 boot image exercises the production
`proc_exit_finish`, `proc_uarea_release`, `mm_pin`, `mm_free`
and `mm_unpin` with an actual pinned stable u-area. The harness
pins the first process executing its own EXIT, releases its pin
on the third attempted free, and inspects guest MM counters after
HALT. The selected exiting slot varies with scheduling (1/2
across runs); it observes three release attempts, two actual
`MM_ERR_BUSY` returns, one pin and unpin each, and no hook errors.
The original session HUP and TTY detach/reattach integration also
finishes normally. This confirms the v881 idle finalizer can
recover from transient MM pinning in a booted guest.

The harness changes only an ephemeral kernel source copy under
`$TMPDIR`. Production KCORE remains `021567` octal (9,079
words); no permanent data or code was introduced for the test.
The non-current fatal-termination path can return a transient
failure to its caller, and permanent MM failure or sustained-load
reaper fairness remain unverified. OOM killing stays disabled.

# v881 - deferred MM release after VM teardown (2026-10-31)

Process EXIT switches away from the target's private kernel stack
before destroying VM and its final stable u-area. If MM rejects
the last u-area free after VM_SPACE_NONE is published, an immediate
retry from the shared permanent stack must not block other runnable
processes. Before v881 this case returned failure and HALTed EXIT.

The finalizer now leaves TRANSITION and the u-area owner intact, and
records a pending marker with the original low-18-bit exit status
in the preallocated unused u-area word 067. The session/domain/event
control word is not changed (its bit 010 is part of session ID, not
a spare flag). Slot 0 scans for these marked VM_NONE processes
at most once per timer tick, with scheduler PI6 inhibited during
shared MM and process-table updates. A successful retry follows
only the last release, run-queue, adoption and zombie/free commit
stages, without repeating session HUP or VM destruction.

The C fallback validates the same marker, TRANSITION and VM_NONE.
`proc_exit_finish` now returns to idle when this specific deferred
owner exists, and continues reporting other failed finalizations.
One permanent last-retry-tick word is added, with no change in
process-descriptor or u-area size. Native fault-injected finalizer
and compiled KCC EXIT handoff tests PASS; older FILE/VM tests PASS.
KCORE links at `021567` octal (9,079 words, +100 from v880).

The idle-only scan is neither a progress guarantee for permanently
failing MM nor a full-system injected-MM acceptance test. OOM victim
killing remains disabled pending PI6 and failure recovery proof.
The ordinary headless full-system session HUP and TTY lifecycle
regression PASSes with v881. It does not inject a failed MM free.

# v880 - error-preserving DISK swap detach and VM ownership (2026-10-31)

Before v880, `proc_swap_detach` returned void and discarded a disk
process's swap record even if `backstore_free` silently rejected
the recorded block range. `vm_space_destroy` then published
VM_SPACE_NONE, severing the owner from unreleased backing storage.

The detach operation now validates every block of the allocation
before releasing the backing bitmap and modifying the process swap
record or counters. If the block range, occupancy, or process block
counter is invalid, it returns -1 without publishing any changes.
`vm_space_destroy` checks this error and retains the previous VM
state, making ownership retryable instead of silently lost.

Validation reuses the existing read-only bitmap verifier in SWAP MRES
via a new export `backstore_mres_verify_allocated_v880` at index 6.
MINIT patches a single resident entry, which fails safely when
the module is unavailable. There is no duplicate verifier and no
new permanent bitmap or descriptor table. The SWAP MRES link
and its new export PASS.

Native VM destroy error/retry and real C detach bitmap fault
injection tests PASS; pre-v880 VM error propagation FAILs the
negative control as expected. Existing backing verifier and range
checks PASS. KCORE link PASS at `021423` octal (8,979 words),
16 words over v879 `021403`. Errors after VM destruction,
especially u-area MM release from the permanent slot-0 stack,
remain unresolved; this change does not enable OOM killing.
The post-v880 full-system headless session teardown regression PASSes
with the updated SWAP MRES installed. It does not inject an invalid
backing bitmap during actual guest execution.

# v879 - owner-stack fatal cleanup and VM-less executive retry (2026-10-31)

User-origin APR faults and post-commit fatal EXEC now enter the common
resident `proc_fatal_close_current_v879` continuation *before* moving
onto the permanent slot-0 stack. The process's exit status remains on
its stable private executive stack while `file_close_all` runs.
Rejected closes retain their FILE entries; the continuation sleeps
one clock tick with `proc_sleep_ticks`, then retries when scheduled.
Successful closure alone permits irreversible `proc_exit_current`.
This does not allocate new heap, swap, or permanent descriptor storage.

The previously spare low bit 2 in the per-u-area control word now
marks an active fatal-close continuation. A second event (including
STOP/CONT) cannot destroy or suspend its sleeping executive stack.
Already-transitioning and u-area-less targets are rejected by event
delivery. OOM and ordinary swap-out selection exclude such a process.
The C event/swap/scheduler fallbacks implement the corresponding
policy.

After post-commit EXEC failure there may be no valid user VM at all.
A tagged fatal-close kernel continuation may nevertheless be selected
and resumed without a swap-in request, including when owned by a
real-time process. Executive-context restore skips APR activation
for a tagged VM_SPACE_NONE (-1) or zero-base state. The native
scheduler now distinguishes VM_SPACE_NONE from actual resident base
and genuine zero-base swapped processes; untagged destroyed processes
are excluded even with an RT lease or ready-once selection. Generic
`VM_SPACE_ACTIVE` and the C scheduler fallback also exclude
VM_SPACE_NONE instead of treating its all-ones RH as a live VM.
Direct native swap-out and exchange-pair preflight now reject the
fatal-close flag, preventing MM from evicting that private stack.

Native PDP-6 v879 tests check repeated failed closes, timer yields,
descriptor ownership, duplicate-event exclusion, status retention,
successful exit, VM-less selection, RT dispatch and APR-safe restore:
PASS. Updated EXEC/FILE/EXIT/session/RT/OOM selector native suites
PASS. The native swap guard test covers flagged owners, mapping hold,
transition and normal admission: PASS. Pre-v879 swap-out FAILs the
negative-control fixture as expected. Lowmem KCORE link PASS,
exclusive end `021403` octal (8,963 words), 108 words above v878 and
771 words above the strict 020000
octal resident target; no new persistent data words.

Final-source full-system ordinary session-leader HUP and TTY
detach/reattach PASS in a headless simulator. This does not include a
rejected provider close, PI6 continuation replay under fault, or
bounded fatal cleanup recovery.

This does not guarantee the overall FILE release eventually succeeds
or that a blocking provider returns. Full-system PI6/timer retry
under actual failing I/O, errors after VM destruction and automatic
OOM termination remain unaccepted; OOM killing stays disabled.

# v878 - post-commit fatal EXEC closes FILE descriptors (2026-10-31)

The PDP-6 low-core EXEC replacement can report
`EXEC_REPLACE_FATAL` after the old user VM has been removed. The
`native_sys_exec` handler formerly jumped immediately to
`proc_exit_current`, bypassing `file_close_all`. The finalizer's
required live-FILE guard then rejected the process even when its
descriptors could have been closed normally.

The post-commit fatal branch now closes the stable process-private
FILE table before entering nonreturning slot-0 EXIT. A rejected close
retains the descriptor for ownership accounting; the finalizer must
not release that u-area. Since the old VM is gone, a persistent
close failure cannot safely return to EXEC and still requires a
deferred cleanup design. This change adds no permanent memory.

Native PDP-6 v878 tests fatal EXEC with successful and rejected
FILE close, normal EXEC, pre-commit failure and failed mapping:
PASS. The pre-v878 negative control FAILs as expected. Earlier
FILE, EXIT, session and finalizer regressions PASS. KCORE links at
exclusive end `021227` octal (+1 word against v877). Full-system
post-commit fault injection and automatic OOM termination remain
unverified.

# v877 - post-v876 full-system session HUP PASS (2026-10-31)

The ordinary full-system `daimos-session-teardown-v1.sh` guest PASSes
with v875/v876 source: session-leader exit HUPs running and stopped
jobs, detaches the controlling TTY, and allows reattachment. The
test uses headless Type 340 and disables unrelated graphical
WCNSLS/OCNSLS devices; the unisolated simulator had previously
crashed in SDL before INIT with exit 139. This does not alter kernel
semantics or hide the session workload. Native failed-HUP and failed
VM-destroy probes remain separate passing tests. Neither provider
failure injection inside the full-system guest nor nonreturning
APR/EXEC/OOM termination has passed. No production code or size
change in v877; KCORE endpoint remains `021226` octal.

# v876 - RT ownership survives failed HUP and VM cleanup (2026-10-31)

Previously `proc_finish_slot` revoked real-time ownership before
session-HUP callbacks and only marked the target TRANSITION afterward.
Because a member's FILE/provider cleanup can sleep or fail, the target
could be selected for execution during its own teardown, or retain a
live descriptor/u-area without its original RT owner lease.

The PDP-6 resident finalizer and C fallback now reject an already
TRANSITIONing target, mark TRANSITION after successful FILE preflight
but before HUP, and restore that state on failed HUP or failed VM
destruction. RT ownership is revoked only when VM destruction succeeds.
There are no new persistent data words. Later release errors *after*
VM removal remain nonrecoverable through normal user scheduling.

Native v876 checks the transition preflight, RT ownership through
failed HUP and failed VM destroy, retry and eventual zombie commit:
PASS. The same test FAILs against pre-v876 source. A lowmem KCORE
link PASSes at exclusive end `021226` octal, four words above v875.
The full-system session-teardown regression PASSed after v875 and
again on post-v876 source using CTY with graphical backends disabled.
Automatic OOM killing is still disabled.

# v875 - session HUP teardown retains TTY on failure (2026-10-31)

The session leader formerly detached its controlling TTY before
delivering fatal HUP to members. When a member's FILE close failed,
the leader's cleanup aborted but the TTY was already detached, leaving
a partially terminated session without its original TTY association.

The resident PDP-6 `proc_session_teardown` now waits until all member
HUP calls succeed before clearing the TTY state. The old output route
remains preserved. A failed HUP keeps the original record intact, and
subsequent cleanup may retry. One additional saved AC holds the TTY
index across member event callbacks; no permanent data is allocated.
This does not undo member HUPs already committed before a failure.

Native v875 fault-injection tests a failed second HUP, original TTY
retention, retry, nonleader and detached cases: PASS; the same test
FAILs against pre-v875 source. Lowmem KCORE link PASS at `021222`
octal, four words above v874. Full-system scheduler/session acceptance
and nonreturning APR/EXEC fatal-exit resource safety remain open.
OOM victim termination is not enabled.

# v874 - Type 340 display-list replacement is ownership-atomic (2026-10-31)

Before v874, the optional DPY driver published its new list and IOWD
before attempting `mm_free` on the old list. A failed old release was
ignored and its allocated extent lost its sole published owner.

The corrected replacement prepares the new image and IOWD privately,
disables PI7 while releasing the old extent, and publishes the new base
and IOWD only after release succeeds. If old release fails, the old
list/IOWD remain published; the newly allocated extent is freed and
the old list is scheduled for clock-driven refresh. The caller receives
-1 and the accepted-write counter is not incremented. This needs no
extra permanent KCORE or MRES data words. If rollback of the new
allocation *also* fails, an explicit MM invariant HALT prevents a
silent unowned allocation; that double-failure case remains untested.

Native PDP-6 v874 checks failed release, rollback, retry, successful
replacement, allocation failure, initial installation, STOP, IOWD
preservation and write-count publication: PASS. The same regression
FAILs against pre-v870 source, proving it detects the old bug. v709,
v871, v870 and Type 340 PI policy also PASS. Direct DPY MRES link and
lowmem KCORE link PASS; the resident end is unchanged at `021216`
octal. Actual Type 340 replay after a forced release failure and
system-wide OOM kill acceptance remain outstanding.

# v873 - native PIPE rollback versus full-system FIFO acceptance (2026-10-31)

The v870 native PIPE final-MM-free fixture fails on pre-v870 v869
source and passes after the repair. The separate full-system KCC
named-FIFO regression still times out (exit 124) after D6FS startup;
the same timeout occurs against isolated v869 commit `8b4e7d9`,
so it predates the new close-ordering code. The cause and any possible
additional regressions are not established by this comparison. Keep
full-system FIFO acceptance open, independently of native v870 PASS.

# v871 - Type 340 final-close ownership survives failed MM free (2026-10-31)

The native FILE DPY close previously ignored the raw-list stop result:
`vfs_sync` returned zero for this device even if its dynamic-list extent
could not be freed. The DPY MRES also discarded the active list base
before checking `mm_free`. The corrected close now propagates the real
stop failure so FILE retains the descriptor. With no DPY module loaded,
close is a successful no-op; a write still returns an error.

The DPY MRES disables PI7 while attempting the free. If MM rejects it,
the same extent base and original IOWD are restored and the 30-Hz
refresh is scheduled again, permitting a subsequent close to retry.
On success, the IOWD is cleared. Native v871 fault injection and the
updated v709 direct-gateway tests PASS; direct DPY assembly and lowmem
KCORE link PASS. KCORE exclusive end is `021216` octal, one word below
v870. No additional permanent data is allocated.

Failure while freeing the old list during *replacement* is still an
unresolved resource-lifetime issue. Actual hardware replay following
an injected failure, nonreturning APR/EXEC fatal exits and bounded OOM
reclaim progress also remain unverified. Automatic OOM kill is OFF.

# v870 - last PIPE/FIFO release is retry-safe (2026-10-31)

The PDP-6 `pipe_close_ref` previously published zero reader/writer
references before freeing the final MM allocation. If the free failed,
the FILE layer correctly retained the descriptor, but its next close
would observe a pipe with zero references and could not undo the
partial teardown. The final reference is now freed before publication.
If `mm_free` rejects an active named FIFO, the code relinks its existing
object at the FIFO list head without new storage; reference counts and
the descriptor remain unchanged. Non-final closes continue to publish
updated counts and wake waiting peers as before.

Native PDP-6 v870 exercises failed MM release and retry through the real
FILE and PIPE close code, for both anonymous and named pipes, and tests
ordinary non-final decrement: PASS. KCORE lowmem link PASS, exclusive
end `021217` octal, six words above v869. This resolves one teardown
atomicity bug; it is not an enabled OOM killer. Forced-fatal exits,
provider waits and other resource destructors still require coverage.

# v868-v869 - current EXIT and final teardown FILE guard (2026-10-31)

The native PDP-6 EXIT syscall and current-process fatal-event handler
now respect the aggregate `file_close_all` return. If any VFS sync fails,
that descriptor remains open and the process returns an error rather
than freeing its u-area. The matching C reference fatal-event path
checks close failure too. Native v868 exercises failed first-close,
successful second-close, retry, and preservation of exit status: PASS.

The resident `proc_finish_slot` now rejects a missing stable u-area or
any of its 16 still-open two-word FILE entries *before* modifying RT
ownership, session membership, VM state or run-queue state. The C
reference includes the same preflight. Native v869 confirms that even
the last live descriptor blocks all teardown helper calls, then verifies
normal zombie publication after the entry is cleared: PASS. This adds
no permanent metadata or heap allocations. Lowmem KCORE links at
exclusive end `021211` octal (18 words above v867 `021167`).

This guard prevents orphaned descriptors but does not ensure progress on
unrecoverable fatal exits. APR faults and post-commit EXEC errors cannot
return to the faulting userspace process; provider waits, recursive HUP
and failed teardown still need allocation-free bounded resolution.
OOM termination remains disabled, and full-system OOM acceptance has
not been established.

# v867 - fatal-other FILE close failure keeps victim resources (2026-10-31)

The native PDP-6 `file_close_all_at_v865` now returns a failure result
after visiting all 16 fixed file descriptors. An FD whose `vfs_sync`
fails remains open, so `proc_event_apply` must not finalize that target
and free its u-area. It now returns failure instead. Native v867 fault
injection confirms the failed descriptor survives, another descriptor
closes, and finalization succeeds on retry after provider recovery.
The ordinary v865 target-file isolation test also passes.

This consumes no additional permanent KCORE data. It is a cleanup
correctness prerequisite, not enabled OOM killing or guaranteed resource
progress: current-process EXIT, recursive session teardown, permanently
failed sync, and held provider locks still need bounded OOM-safe handling.

# v670 — swap pressure test still blocked before scheduling

Testkit v670 confirms that the 256K pressure image stops in KINIT
D6FS pre-VFS mounting after BLOCKSET reads and superblock selection
entry. This is not an MM rollback result. Keep isolated native v664-v668
successes distinct from still-open full-system scheduler acceptance.

# v669 follow-up — halt classification

The full-system swap pressure test halts in KINIT root mount/INIT
validation (`?RT`), prior to scheduler or swap transaction execution.
Full-system scheduler rollback has therefore not been exercised.

# v669 — scheduler-level swap fault acceptance status

The native branch-level rollback tests remain valid, but scheduler
integration is not yet established. An updated full-system regression
no longer assumes fixed KCORE addresses for the loadable swap module;
the current pressure guest halts with `?RT` at `065206` before its
expected completion markers. This is an unresolved test/startup
blocker, not evidence of successful or failed swap recovery.

# v668 — late MM-free failure native regression

Native PDP-6 execution now verifies recovery from a failed `mm_free`
after successful swap-out unpin. The provisional BACKING span is
released while original resident VM ownership and swap record are
retained; transition and provisional u-area state are cleared.
An unexpected `mm_unpin` failure remains fatal by v667 design.
Full-system scheduler fault injection remains outstanding.

# v667 — failed unpin is an invariant violation

Contrary to the broader v666 rollback wording, an unexpected failed
`mm_unpin` cannot safely return to normal scheduling: the physical pin
state may be inconsistent. Both swap-out unpin sites now fail closed
through the existing storage invariant handler. In contrast, an
ordinary failed `mm_free` after successful unpin still rolls back the
provisional BACKING allocation before publishing DISK state.
Isolated native PDP-6 branch failure tests PASS. Full-system MM fault
injection and scheduler acceptance remain open.

# v666 — late swap memory release (2026-10-29)

Swap-out keeps DISK state unpublished until both `mm_unpin` and
`mm_free` succeed. The error branch releases provisional BACKING and
clears TRANSITION while retaining the resident extent. Testkit v666
checks the source instruction ordering. Real native MM error injection
is still necessary to establish the complete runtime guarantee.

# v665 — process/MEMFS BACKING failure observation (2026-10-29)

Native PDP-6 BACKING I/O returns failure on the first failed block
without issuing later writes. Process swap-out and MEMFS eviction
keep newly written BACKING extents unpublished until the write succeeds
and release allocations on write failure (testkit v665). This does not
guarantee multi-block physical atomicity or complete late-MM rollback.

V513 SIZE UPDATE (2026-10-27): FRESH CURRENT GCC PERMANENT-SIZE RESULTS,
NOT THE OLD V219 KCORE SNAPSHOT. 32K LOWMEM TAPE: KCORE `020544` (8548
WORDS), PACKAGED KCORE+MRES 13463, PERMANENT LAST 13510, 2873 WORDS FREE
BELOW `040000`. 32K LOWMEM DISK: SAME KCORE, PACKAGED 13539, LAST 13586,
2797 FREE. FULL/AUTO GCC: PACKAGED 18271, SINGLE LAST 18318 (1934 OVER
`040000`), MULTI LAST 18351 (1967 OVER); THAT FULL PACKAGE SIZE CHECK
**FAILS**. PACKAGED MRES SIZE IS NOT A RUNTIME RESIDENT HIGH-WATER MARK.
CONSOLIDATED REMAINING XIP RUN/EXEC WORK AND THE DEFERRED 512-WORD
GRANULARITY INVESTIGATION ARE IN DAIMOS `TODO.MD`. THE PDP-6 APR SETS
RELOCATION/PROTECTION AT OCTAL `02000` (1024 DECIMAL) WORDS, NOT 512;
ANY FINER SOFTWARE ALLOCATION OR FUTURE BACKEND GRANULARITY MUST NOT BE
MISTAKEN FOR HARDWARE-SUPPORTED PDP-6 USER MAPPING GRANULARITY.

### Shared BACKSTORE allocator in pinned MRES (v484, 2026-10-27)

The process swap service and the common process/MEMFS backing allocator
share the pinned SWAP MRES. Four public backing-store calls remain as
single-word patchable KCORE entry points; the four backing-state words
remain authoritative and resident. There is no second package/bitmap.
The KCORE end marker is deliberately linked after these state words;
the MM descriptor table starts exactly at `__kcore_low_end`. GCC PDP-6
lowmem disk KCORE is 8548 words and combined KCORE+MRES is 13415 words
after relocation, 104 fewer KCORE words with no growth in combined RAM.
The 32K native swap-wait and swap-stress tests pass. Dynamic swap-record,
bitmap and storage-mode boot allocation remains unchanged.

### Process swap transfer service in boot MRES (v481, 2026-10-27)

The permanent PDP-6 KCORE retains `proc_swap_reclaim` and
`proc_swap_service_one` as one-word patchable jump entries. The SWAP MINIT
installs a pinned `swapv481` MRES and retargets these entries to its two
exported methods. Calls before publication return -1 through the existing
resident error leaf. Memory allocation retry policy, VM growth retry, and
the idle-loop swap request check remain in KCORE. Swap-in/out transactions,
reclaim orchestration, and PURE prefix omission execute in MRES. The PURE
backing-descriptor decode and packed per-process storage-state functions
remain resident because they have independent VM/lifecycle consumers.

GCC lowmem linked disk-root measurement: KCORE 8960 -> 8652 words; MRES
+308 words; permanent KCORE+MRES 13415 -> 13415 words. A tape-root link
gives 8652 KCORE and 13339 combined, likewise unchanged overall. Native
32K swap-wait and swap-stress and PDP-6 PURE reconstruction/verifier tests
pass. The SWAP MRES source and MINIT entries must appear in the same order,
shortly after MonitorFS; a late package installation failed under 32K
boot allocation pressure even though the final permanent sizes matched.

### Dedicated AUXSTORE and root-mount mapping order (v277)

The D6FS root mount uses the shared BLOCKSET direct-tail configuration.
AUXSTORE therefore publishes its dedicated backing-store mapping **after**
root filesystem mounting, before process initialization. Publishing
AUXSTORE earlier allowed D6FS to replace its I/O span without resetting
the advertised backstore capacity. The corrected order passed the native
PDP-6 256K eight-pressure-child swap/resume and pipe-integrity test.
No permanent kernel words were added (32K GCC lowmem disk-root KCORE 10742,
KCORE+MRES 13605 words). The test does not replace long-duration swap
stress and repeated eviction/recovery verification.

# Historical V0.9 memory management and demand-module design

STATUS: 2026-09-07 DESIGN WITH SUBSEQUENT DATED DEVELOPMENT RECORDS.
The original requirements and intermediate implementation descriptions
below are retained as history. Current source, newer accepted updates,
DAIMOS PROJECT-STATE.MD, TODO.MD and STATUS/SCOPE.MD take precedence.
Canonical three-word DXR and the D6 block LZ/RLE codec supersede old
DXR2/TX2/D6LZ36 descriptions. Restricted privileged MEMFS XIP was later
accepted within its scoped contract; mutable-memory compression was
retired; runtime module loading remains post-1.0. No historical OPEN
statement overrides an accepted closure or subsequent retirement.

## 1. GOALS

THE V0.9 MEMORY SYSTEM SHOULD PROVIDE A FULL MULTIUSER SYSTEM WITHIN THE
PROJECT MEMORY BUDGET: ALL FIXED RESIDENT AND IRREDUCIBLE SCRATCH KERNEL MEMORY
MUST REMAIN BELOW 16K WORDS.  EXACT KCC KCORE/MRES VALUES ARE BUILD
MEASUREMENTS, NOT A SECOND ARCHITECTURAL LIMIT.  THE MEMORY MANAGER MUST
ALSO FORM A SMALL, CLEAN BOUNDARY FOR MACHINE-SPECIFIC VM BACKENDS, INCLUDING A
LATER HARDWARE-PAGER BACKEND.

THE FIRST IMPLEMENTATION TARGETS PDP-6 RELOCATION/PROTECTION HARDWARE, NOT A
PAGE TABLE MMU.  THE PDP-6 HAS USER-MODE MEMORY PROTECTION AND RELOCATION
REGISTERS.  USER LOGICAL ADDRESSES ABOVE THE LOW UNRELOCATED AREA ARE RELOCATED
BY THE HARDWARE; THIS ALLOWS A STOPPED CONTIGUOUS USER IMAGE TO MOVE IN PHYSICAL
CORE WITHOUT REWRITING ITS INTERNAL LOGICAL POINTERS.

THE PERMANENT KERNEL NUCLEUS IS NEVER MOVED AND MUST REMAIN PROTECTED FROM USER
MODE.

### RAM-scaled MM extent descriptors (v261, 2026-10-24)

KINIT reserves the PDP-6 MM descriptor registry immediately after the
linked KCORE boundary, before publishing the first free-memory arena.
The symbol `mm_extents` retains its fixed direct address, so assembler MM
and VM consumers do not acquire pointer indirection. Each descriptor
requires two 36-bit words. Boot-time capacity is twice the selected
process-slot count plus eight non-process/transient entries, giving:

| Installed RAM | Process slots | MM descriptors | MM table (words) |
|---|---:|---:|---:|
| 32K | 8 | 24 | 48 |
| 64K | 16 | 40 | 80 |
| 128K | 32 | 72 | 144 |
| 256K | 64 | 136 | 272 |

Both process slots and extent capacity grow at complete 8K memory-bank
boundaries. The user-image and per-process kernel u-area normally each
require one extent. Capacity is a metadata ceiling, not a promise that
all processes fit resident in physical RAM. The native PDP-6 allocator
boundary tests pass at both 24 and 136 extents; the five-process
fresh-image scheduler test passes with this scheme. A fresh 256K GCC full-profile five-process scheduler boot also
passes; simultaneous 64-process load and peak occupancy testing
remain open.

KCORE size is measured against the 32K-word lowmem GCC disk-root link.
The v261 KCORE label is 10,742 words, while the actual fixed nucleus
plus its external 48-word descriptor backing is 10,790 words. The
corresponding KCORE+MRES physical footprint is 13,653 words, not the
bare 13,605-word linked report. These are 15 words below the earlier
fixed 32-entry registry baseline.

### 256K guest descriptor samples (v266)

A first-boot PDP-6 256K GCC test with all 63 numbered process
slots occupied completed successfully. SIMH sampled the actual
registry without modifying permanent KCORE. At the final process's
start marker, 132 of 136 extent descriptors were occupied; at its
completion marker, eight were occupied. These are point readings,
not lifetime peak statistics. Only four descriptors remained free
at the final-start checkpoint, so additional concurrent allocation
and swapping must be tested before regarding the reserve as adequate.

### 256K native insertion trace (v267)

A new 63-process fresh-boot PDP-6 SIMH run traced every entry into
`mm_extent_insert` with a simulator breakpoint action, without changing
permanent KCORE. The 151 recorded entry samples reached a maximum
pre-insert count of 131. The assembler performs its only positive
extent-count update on successful insertion inside that routine;
together with the independently observed 132-descriptor occupancy in
v266, this establishes a peak of **132 out of 136** for this particular
workload. Only four descriptors remained free at peak. Allocation and
swap-transition pressure beyond this workload is still unverified.

## 2. MEMORY-MANAGEMENT BOUNDARY

V0.9 PLACES ALLOCATION, COMPACTION, PINNING, PROCESS-IMAGE MOVEMENT, AND
SWAPPING UNDER ONE SMALL KERNEL MEMORY-MANAGEMENT SECTION.  RUNTIME MODULE
MOVEMENT HAS ITS OWN RELOCATION IMPLEMENTATION BUT IS NOT YET WIRED INTO THE
GENERAL MM COMPACTOR; THAT INTEGRATION REMAINS DEFERRED UNTIL THE RUNTIME
MODULE/OVERLAY STAGE.

THE INITIAL INTERFACE SHOULD REMAIN NARROW.  CONCEPTUALLY:

```TEXT
MM
 |
 +-- ALLOCATE/FREE CONTIGUOUS EXTENTS
 +-- COALESCE FREE EXTENTS
 +-- PIN/UNPIN PHYSICALLY STABLE OBJECTS
 +-- COMPACT MOVABLE OBJECTS ON DEMAND
 +-- MOVE STOPPED PDP-6 PROCESS IMAGES
 +-- LATER: MOVE/RELOCATE LOADABLE KERNEL MODULES
 +-- PROCESS SWAP POLICY WITH CLEAN/DIRTY TEXT SEMANTICS
 |
 +-- LATER: MACHINE-SPECIFIC PAGER BACKEND
```

THE REST OF THE KERNEL SHOULD REFER TO PROCESS OR MODULE DESCRIPTORS RATHER
THAN SPREADING PHYSICAL-BASE ARITHMETIC THROUGH UNRELATED SUBSYSTEMS.

## 3. PDP-6 ADDRESS MODEL

THE PDP-6 IS NOT A PAGED MACHINE, BUT IT IS ALSO NOT A SIMPLE UNRELOCATED
"NO-MMU" TARGET.  USER MODE HAS MEMORY PROTECTION AND RELOCATION REGISTERS.
THE REPOSITORY PDP-6 HANDBOOK STATES THAT THE MP REGISTER LIMITS THE USER
PROGRAM AND THAT, FOR RELOCATABLE USER REFERENCES, RL IS ADDED BEFORE THE
MEMORY CYCLE.  THE PDP-6 ADDRESS MODEL HERE IS THE ACTIVE DAIMOS DESIGN;
HAVING ONE PROTECTION AND ONE RELOCATION REGISTER.

FOR DAIMOS THIS MEANS A STOPPED PROCESS IMAGE MAY BE COPIED FROM ONE PHYSICAL
EXTENT TO ANOTHER AND RESUMED WITH A NEW SAVED RELOCATION BASE WHILE ITS
LOGICAL ADDRESSES REMAIN UNCHANGED.

THIS DOES NOT APPLY TO EXECUTIVE/KERNEL MODULE CODE.  MOVED MODULES REQUIRE
SOFTWARE RELOCATION.

### 3.1 MEMFS XIP RESERVATION (IMPLEMENTED FOUNDATION V202, 2026-10-23)

TRUE PDP-6 EXECUTION-IN-PLACE MAY USE ONE ALIGNED, MEMFS-OWNED CONTIGUOUS
REGION, BUT THE MACHINE HAS NO INDEPENDENT SHARED-TEXT/PRIVATE-DATA MAPPING.
THE APR CANNOT STOP A USER PROGRAM FROM WRITING INTO ITS OWN TEXT. ORDINARY
DXR PROGRAMS MUST NOT BE TREATED AS SAFE SHARED XIP IMAGES.

THE MEMFS MRES NOW PROVIDES KERNEL-ONLY `MEMFS_XIP_PIN` AND
`MEMFS_XIP_UNPIN` SERVICES FOR ALREADY RESIDENT REGULAR FILES ON DEDICATED,
`02000`-WORD-ALIGNED CHUNKS. FOUR PACKED SLOT/REFERENCE ENTRIES COVER THE
MAXIMUM FOUR DEDICATED MEMFS CHUNKS. THE FIRST FILE REFERENCE TAKES AN
EXISTING MM PIN; THE FINAL REFERENCE RELEASES THAT PIN. PINNED FILES
REJECT WRITES, RESIZING, AND TRUNCATION; RECLAIM SKIPS PINNED CHUNKS;
UNMOUNT REJECTS LIVE REFERENCES.

THE TARGET MEMFS REGRESSION PASSES ON BOTH SIMH AND AAP PDP-6; FIFO TESTS
PASS ON SIMH. THIS IS A COMPLETED PINNING PRIMITIVE, NOT A WORKING PROCESS
XIP LOADER. IMAGE ADMISSION, GUARANTEED ALIGNED ALLOCATION, VM OWNERSHIP,
AND VERIFIED NON-WRITING USER CODE REMAIN UNIMPLEMENTED. NO EXEC/RUN XIP
PATH IS ENABLED.

V203 UPDATE (2026-10-23): NEW LARGE DEDICATED MEMFS EXTENTS NOW USE THE
EXISTING MM ALIGNED ALLOCATOR WITH `02000`-WORD ALIGNMENT. SMALL PACKED
EXTENTS RETAIN THE ORIGINAL PATH. THE NATIVE MEMFS/PINNING TEST PASSES ON
SIMH AND AAP. IMAGE ADMISSION, VM OWNERSHIP AND PROCESS EXECUTION ARE STILL
NOT IMPLEMENTED; ALIGNMENT FRAGMENTATION UNDER PRESSURE NEEDS MEASUREMENT.

V207 UPDATE (2026-10-23): MEMFS MRES PROVIDES `MEMFS_XIP_ADMIT`, WHICH
REQUIRES A DISTINCT RAW-IMAGE MAGIC (OCTAL 054506000000), A VALID LOGICAL
ENTRY, AND PINNED 02000-ALIGNED BACKING. THE ADMISSION PROBE UNPINS ON
FAILURE. SIMH AND AAP NATIVE FIXTURES PASS. THIS ONLY VALIDATES FILE FORMAT,
NOT NON-WRITING PROGRAM BEHAVIOR: XIP PROCESS MAPPING, STARTUP AND TEARDOWN
REMAIN DISABLED. ORDINARY DXR IS NOT ELIGIBLE.

V209 UPDATE (2026-10-23): A TESTKIT-ONLY AAP PDP-6 USER-MODE APR TEST NOW
EXECUTES INSTRUCTIONS FROM A PINNED MEMFS FILE USING ITS ACTUAL RELOCATION
BASE. THE TEST DELIBERATELY STORES TO LOGICAL ADDRESS 030 AND OBSERVES THE
CHANGED PHYSICAL MEMFS WORD. THIS CONFIRMS BOTH RELOCATED INSTRUCTION FETCH
AND THE ABSENCE OF HARDWARE WRITE PROTECTION. IT IS NOT A SAFE PRODUCTION
SHARED-XIP PROGRAM. PROCESS TEARDOWN, SWAP EXCLUSION AND NON-WRITING USER
STARTUP REMAIN TO BE IMPLEMENTED. KCORE AND EXEC/RUN ARE UNCHANGED.

V210 UPDATE (2026-10-23): EXPLICIT XIP ADMISSION REQUIRES EXECUTE MODE
AND REJECTS ALL FILE-MODE WRITE BITS BEFORE ACQUIRING THE IMAGE PIN.
NATIVE TESTS CONFIRM REJECTION OF WRITABLE/NONEXECUTABLE MODES AND ACCEPT
MODE 0555 ON SIMH AND AAP. THIS DOES NOT GIVE PDP-6 HARDWARE READ-ONLY
PROTECTION: PRIVILEGED IMAGE TRUST, VM TEARDOWN AND NON-WRITING USER
STARTUP ARE STILL REQUIRED BEFORE PRODUCTION XIP EXECUTION.

V211 UPDATE (2026-10-23): MEMFS MRES NOW PROVIDES
`MEMFS_XIP_UNPIN_BASE(BASE)` TO RELEASE A LIVE REFERENCE BY ITS EXACT
PHYSICAL IMAGE BASE. THE FOUR EXISTING PACKED REFERENCES PROVIDE REVERSE
LOOKUP WITHOUT ADDING RESIDENT DATA. THE LAST REFERENCE RELEASES THE MM PIN;
UNKNOWN OR REPEATED RELEASES FAIL. SIMH AND AAP PDP-6 NATIVE TESTS PASS.
VM TEARDOWN STILL MUST DISTINGUISH MEMFS OWNERSHIP FROM PROCESS EXTENTS;
EXEC/RUN AND PERMANENT KCORE HAVE NOT BEEN MODIFIED.

V212 UPDATE (2026-10-23): MEMFS MRES ALSO PROVIDES
`MEMFS_XIP_OWNS_BASE(BASE)` AS AN EXACT, NONMUTATING LOOKUP OF A LIVE
PINNED MEMFS ALLOCATION. IT REUSES THE FOUR EXISTING REFERENCE WORDS;
SIMH AND AAP TESTS PASS AND KCORE STAYS AT 025123 OCTAL (10835 WORDS).
THIS IS PROVENANCE SUPPORT ONLY: VM TEARDOWN, SWAP EXCLUSION AND EXEC/RUN
ADMISSION HAVE NOT YET BEEN CONNECTED.

V213 UPDATE (2026-10-23): VM DESTROY NOW USES PRIVATE MEMFS REGISTER OP 026
TO RELEASE A RECOGNIZED XIP PHYSICAL BASE THROUGH THE MOVABLE MEMFS MRES.
AN UNRECOGNIZED BASE STILL REQUIRES THE USUAL MM_TYPE_PROCESS AND OWNER
CHECKS; A MEMFS DYNAMIC ALLOCATION CANNOT BE FREED AS A PROCESS EXTENT.
NATIVE SIMH/AAP DISPATCH TESTS PASS. GCC LOWMEM KCORE IS 025134 OCTAL,
10844 WORDS (+9). PRODUCTION XIP LAUNCH IS NOT IMPLEMENTED YET.

V214 UPDATE (2026-10-23): NATIVE SIMH AND AAP PDP-6 TESTS INJECT AN MM
UNPIN FAILURE THROUGH THE PRIVATE MEMFS XIP RELEASE DISPATCH. FAILURE
RETURNS -1 AND PRESERVES THE LIVE PIN/REFERENCE; RETRY AFTER THE ERROR
CLEARS SUCCEEDS. THIS TEST DOES NOT YET EXECUTE PROCESS-LEVEL VM TEARDOWN
OR EXEC REPLACEMENT. PRODUCTION KCORE/EXEC/RUN ARE UNCHANGED.

V215 UPDATE (2026-10-23): THE NATIVE MEMFS FIXTURE LINKS THE ACTUAL
PRODUCTION `VM_SPACE_DESTROY` ASSEMBLY BODY AND TESTS AN XIP-BACKED VM
DESCRIPTOR. INJECTED MM UNPIN FAILURE PRESERVES THE VM STATE AND MEMFS PIN;
RETRY RELEASES THE PIN AND CLEARS VM STATE. SIMH AND AAP PDP-6 PASS.
SCHEDULER/STORAGE SUPPORT IS TEST-STUBBED; NO KCORE GROWTH.

V216 UPDATE (2026-10-23): A STRICTLY NON-WRITING USER-MODE RAW XIP IMAGE
EXECUTES DIRECTLY FROM PINNED MEMFS BACKING AND ISSUES MONITOR UUO 040.
ITS EXECUTIVE TRAP HANDLER CHECKS THE IMAGE IS UNCHANGED, INVOKES THE
ACTUAL `VM_SPACE_DESTROY` ROUTINE, CHECKS THE PIN AND VM STATE ARE CLEARED,
AND CONFIRMS THE FILE CAN BE RECLAIMED. BOTH SIMH AND AAP PDP-6 PASS.
THE TEST USES FOCUSED SCHEDULER/STORAGE STUBS AND DOES NOT YET EXERCISE
PRODUCTION EXEC/RUN, LIVE PROCESS EXIT, OR THE PRIVILEGED NO-WRITE TRUST
CONTRACT. KCORE REMAINS 025134 OCTAL (10844 WORDS).

V217 UPDATE (2026-10-23): RAW XIP ADMISSION REUSES THE EXISTING DXR PURE
FLAG VALUE 0200000 IN THE LEFT HALF OF RAW HEADER WORD 1, WITH THE LOGICAL
ENTRY IN ITS RIGHT HALF. THE FLAG MUST BE PRESENT; ABSENCE IS REJECTED
WITHOUT LEAVING AN MM PIN. ORIGINAL DXR PURE EXECUTABLES CONTINUE TO USE
THE NORMAL LOAD/COPY PATH. PURE IS A SOFTWARE PROMISE AND CANNOT PREVENT
PDP-6 USER-MODE WRITES; A PRIVILEGED NON-WRITING XIP PATH IS STILL REQUIRED
FOR PRODUCTION EXEC/RUN. NATIVE MEMFS/USER-APR/LIFECYCLE TESTS PASS.

V218 UPDATE (2026-10-23): HOST DLINK NOW HAS `--XIP --PURE -B 020` AS AN
EXPERIMENTAL RAW-IMAGE PRODUCER. IT EMITS EXACTLY 04000 WORDS WITH XIP
MAGIC AT OFFSET ZERO, `PURE,,020` AT OFFSET ONE, PROGRAM TEXT AT 020,
AND ZERO PADDING. NO DATA/BSS IS PERMITTED. THE INITIAL SAFE INSTRUCTION
SUBSET CONSISTS SOLELY OF DIRECT, UNINDEXED MOVEI INSTRUCTIONS FOLLOWED
BY SYS_EXIT UUO 040. THE LINKER REJECTS EVERYTHING ELSE. THE OUTPUT IS
NOT A NORMAL DXR FILE AND PRODUCTION EXEC/RUN DOES NOT YET ADMIT IT.
HOST FORMAT/REJECTION TESTS LIVE IN DAIMOS-TESTKIT. KCORE IS UNCHANGED.

V219 UPDATE (2026-10-23): THE EXISTING MOVABLE MEMFS REGISTER GATEWAY NOW
IMPLEMENTS PRIVATE OP 027 FOR XIP ADMISSION, WITH AC1=VNODE, AC2=&BASE,
AND AC3=&ENTRY. THE MRES DOES VALIDATION AND PINNING; ITS EXISTING OP 026
RELEASES ONE XIP REFERENCE BY BASE. NATIVE SIMH AND AAP TESTS PASS USING
THE REAL GATEWAY. THIS ADDS NO KCORE ENTRY VECTOR OR PROCESS WORD.
PRODUCTION RUN/EXEC MUST STILL PROVIDE ROOT-ONLY ADMISSION AND A
NON-WRITING STARTUP BEFORE USING THE RETURNED BASE.

## 4. PERMANENT NUCLEUS AND MANAGED CORE

MEMORY BELOW THE MANAGED-MEMORY BOUNDARY IS THE PERMANENT NUCLEUS AND IS NOT A
COMPACTION OBJECT.  ABOVE THAT BOUNDARY THE MM LAYER TRACKS CONTIGUOUS EXTENTS.

A MINIMAL REGION DESCRIPTION SHOULD IDENTIFY:

```TEXT
BASE
SIZE
OWNER/TYPE
FLAGS OR PIN COUNT
```

THE EXACT PACKING SHOULD BE CHOSEN BY MEASUREMENT.  DO NOT ADD GENERIC VM
METADATA THAT IS NOT REQUIRED BY THE NON-PAGED V0.9 IMPLEMENTATION.

USEFUL OBJECT CLASSES ARE:

```TEXT
FREE
PROCESS
MODULE
KERNEL-DYNAMIC
RECLAIMABLE-CACHE
```

PHYSICAL STABILITY AND LOGICAL LIFETIME ARE SEPARATE PROPERTIES.  A MODULE MAY
BE LOGICALLY RESIDENT BUT STILL PHYSICALLY MOVABLE.


### 4.1 RECLAIMABLE KERNEL CACHE MEMORY

RECLAIMABLE CACHE IS KERNEL-OWNED BUT NOT PERMANENTLY RESERVED CORE.  ITS
PURPOSE IS TO TURN IDLE MEMORY INTO I/O SPEED WITHOUT REDUCING THE MEMORY
AVAILABLE TO PROCESSES WHEN THE MACHINE BECOMES BUSY.

THE CURRENT FIRST USER IS THE D6FS BLOCK CACHE.  THE PLANNED BSTORE/BCACHE
CONSOLIDATION IN `KERNEL/BSTORE.MD` REPLACES THAT PRIVATE CACHE WITH ONE
GENERIC TWO-BLOCK CLEAN RAM CACHE SHARED BY D6FS AND DTFS/TSFS.  BCACHE IS
WRITE-THROUGH AND CLEAN-ONLY, SO EVERY L1 EXTENT MAY BE DISCARDED WITHOUT I/O.
CACHE RECLAIM PRECEDES MEMFS EVICTION AND PROCESS SWAPPING; IT IS ALSO TRIED
WHEN THE FIXED MM EXTENT-DESCRIPTOR TABLE, RATHER THAN FREE WORD COUNT,
PREVENTS AN ORDINARY ALLOCATION.

THE CACHE MAY GROW ABOVE A LOW FREE-MEMORY WATERMARK AND SHOULD SHRINK AS THAT
RESERVE IS APPROACHED.  DO NOT MAKE THE WATERMARK A LARGE FIXED FRACTION OF
RAM: A 32K PDP-6 AND A LARGER PDP-10 SHOULD BOTH USE THEIR OTHERWISE-IDLE CORE
EFFECTIVELY.  THE MM INTERFACE SHOULD SUPPORT A SMALL RECLAIM CALLBACK/SERVICE
RATHER THAN EMBEDDING D6FS, DTFS, OR DEVICE POLICY IN THE GENERAL ALLOCATOR.

RECLAIMABLE CACHE DOES NOT COUNT AS FIXED KERNEL-IMAGE SIZE FOR THE BELOW-16K
RESIDENT+SCRATCH GATE BECAUSE THE MEMORY IS RETURNED TO THE GENERAL MANAGED-
CORE ALLOCATOR UNDER PRESSURE.  ITS RESIDENT CODE, DESCRIPTORS THAT CANNOT BE
FREED, AND IRREDUCIBLE SCRATCH DO COUNT.  ACTIVE DIRTY I/O AND OTHER
NONREGENERABLE DYNAMIC KERNEL STATE ARE NOT RECLAIMABLE MERELY BECAUSE THEY
WERE ALLOCATED FROM MANAGED CORE.

## 5. ON-DEMAND COMPACTION

UNLOADING OR FREEING AN OBJECT SHOULD ONLY COALESCE ADJACENT FREE EXTENTS.  IT
SHOULD NOT AUTOMATICALLY COMPACT MEMORY.

WHEN AN ALLOCATION OF N CONTIGUOUS WORDS CANNOT BE SATISFIED:

```TEXT
1. RECLAIM CLEAN RECLAIMABLE-CACHE EXTENTS THAT CAN HELP THE REQUEST.
2. EVICT ELIGIBLE MEMFS DATA TO BACKSTORE WHEN THAT CAN SATISFY THE REQUEST.
3. IF TOTAL FREE >= N BUT LARGEST FREE EXTENT < N, RUN THE KERNEL COMPACTOR.
4. MOVE ONLY ENOUGH MOVABLE OBJECTS TO CREATE AN EXTENT >= N.
5. RETRY THE ALLOCATION.
6. IF ACTUAL FREE CORE IS STILL INSUFFICIENT, SWAP AN ELIGIBLE PROCESS TO
   BACKSTORE AND RETRY.
7. FAIL ONLY WHEN CACHE RECLAIM, MEMFS EVICTION, COMPACTION, AND PROCESS
   SWAPPING CANNOT SATISFY IT.
```

THE CURRENT COMPACTOR MOVES PROCESS EXTENTS ONLY.  LOADABLE KERNEL MODULES MAY
EVENTUALLY BECOME COMPACTION OBJECTS, BUT MODULE RELOCATION IS NOT PART OF THE
ACTIVE V0.9 MM ALLOCATION PATH YET.

THE PERMANENT NUCLEUS IS NEVER MOVED.  ACTIVE DMA/I/O USERS AND ANY OBJECT WITH
A NONZERO PHYSICAL PIN COUNT ARE NOT MOVED.

THE IMPLEMENTED COMPACTOR RELOCATES THE EXISTING EXTENT DIRECTLY.  WHILE PI IS
SUPPRESSED, MM TEMPORARILY EXCLUDES THE SOURCE DESCRIPTOR FROM THE FIT SEARCH.
THE SOURCE RANGE THEREFORE PARTICIPATES IN THE CANDIDATE FREE SPAN, WHICH ALLOWS
A DESTINATION TO OVERLAP THE OLD IMAGE EVEN WHEN THE ADJACENT FREE HOLE IS
SMALLER THAN THE OBJECT.  NO SECOND FULL IMAGE AND NO SECOND EXTENT DESCRIPTOR
ARE REQUIRED.

PROCESS IMAGES KEEP THE HIGH-PACKING POLICY.  A MOVE MAY ALSO SELECT A NONOVERLAPPING DESTINATION IN ANOTHER MANAGED ARENA WHEN
THAT IS THE BEST FIT.  `fs_move_words()` PROVIDES OVERLAP-SAFE WORD MOVEMENT:
THE NORMAL FORWARD/BLT PATH IS RETAINED WHERE SAFE AND UPWARD OVERLAP COPIES
BACKWARD.  THE PROCESS SAVED-RELOCATION-BASE UPDATE AND THE MM EXTENT-DESCRIPTOR
REBASE/RESORT ARE PUBLISHED WHILE PI REMAINS SUPPRESSED SO INTERRUPT PATHS
CANNOT OBSERVE A HALF-PUBLISHED OWNER.

THE TARGET CHEAPEST-FIRST ORDER AFTER THE BSTORE/BCACHE MIGRATION IS: RECLAIM
THE GENERIC CLEAN BCACHE L1, EVICT MEMFS TO BACKSTORE, COMPACT IF FRAGMENTED,
THEN SWAP AN ELIGIBLE PROCESS TO BACKSTORE.  CACHE ALLOCATION ITSELF CONTINUES
TO USE THE NO-RECLAIM ENTRY SO IT CANNOT RECURSE INTO CACHE RECLAIM.

### 5.1 COMPACTOR REGRESSION STATUS

THE 2026-09-30 MM SWEEP USED A FOCUSED CURRENT-SEMANTICS HOST REGRESSION.  IT
COVERS:

- LOW/HIGH ALIGNED PLACEMENT AND SORTED DESCRIPTOR INSERT/DELETE SHIFTS;
- PIN SATURATION, PIN UNDERFLOW REJECTION, AND PINNED-STATE QUERIES;
- THE TWO-02000-HOLE / 04000-WORD PROCESS DIRECT-SLIDE CASE;
- ALLOCATION PRESSURE ORDER: DIRECT ATTEMPT, CACHE RECLAIM/COMPACTION, THEN
  PROCESS-SWAP RECLAIM/COMPACTION;
- INVALID ALIGNMENT, TYPE, PREFERENCE, AND OVERSIZED COMPACTION REQUESTS.

THE OLDER `DAIMOS-TESTKIT` `MM-V1` HOST PROGRAM IS NOT A CURRENT ACCEPTANCE
ORACLE: IT FAILS THE UNMODIFIED PRE-SWEEP TREE AT ITS OBSOLETE 32K PROCESS-SLOT
SIZING EXPECTATION.  THE FOCUSED MM REGRESSION SHOULD BE MOVED INTO THE
DESIGNATED PDP-C-TESTKIT WHEN THAT CURRENT TEST TREE IS AVAILABLE.

THE EXISTING REAL PDP-6 ROOT-LOGIN LIFECYCLE TEST ALSO CURRENTLY STOPS WITH
`?RT` ON THE UNMODIFIED PRE-SWEEP TREE, SO THAT FAILURE IS NOT AN MM-SWEEP
REGRESSION.  THE FULL PDP-6 IMAGE BUILD AND PERMANENT-SIZE ACCEPTANCE COMPLETE
SUCCESSFULLY WITH THE CURRENT MM IMPLEMENTATION.

## 6. PROCESS MOVEMENT

ON PDP-6, STOPPED USER PROCESSES ARE THE CHEAPEST MOVABLE OBJECTS.  THE PROCESS
KEEPS ITS LOGICAL ADDRESS SPACE; MM COPIES ITS CONTIGUOUS PHYSICAL IMAGE AND
UPDATES THE SAVED RELOCATION BASE USED WHEN THE PROCESS IS DISPATCHED.

THE RUNNING PROCESS OR AN I/O-PINNED PROCESS MAY BE TEMPORARILY IMMOBILE.  THE
INITIAL COMPACTOR SHOULD WORK AROUND PINNED ISLANDS RATHER THAN ATTEMPTING LIVE
MOVEMENT OF ACTIVE I/O STATE.

## 7. PROCESS SWAPPING AND TEXT SEMANTICS

V0.9 SHALL SUPPORT PROCESS SWAPPING WITHOUT REQUIRING PAGING, COPY-ON-WRITE,
`fork`, OR A GENERAL VIRTUAL-MEMORY LAYER.

EXECUTABLE TEXT HAS A DELIBERATELY SIMPLE ONE-BIT SWAP CONTRACT:

```TEXT
PURE EXECUTABLE TEXT
    THE EXECUTABLE PROMISES THAT ITS TEXT PREFIX IS IMMUTABLE AFTER EXEC.
    DO NOT WRITE COMPLETE BACKSTORE SECTORS COVERED ONLY BY THAT PREFIX.
    RELOAD THE OMITTED TEXT FROM THE EXECUTABLE ON SWAP-IN.

NON-PURE / SELF-MODIFYING TEXT
    IT HAS NO EXECUTABLE-BACKING RECONSTRUCTION CONTRACT.
    WRITE AND RESTORE THE COMPLETE PROCESS IMAGE.

WRITABLE DATA / STACK / HEAP
    SWAP NORMALLY WHEN THE PROCESS IS SWAPPED.
```

PDP-6 RELOCATION/PROTECTION DOES NOT DISTINGUISH WRITES FROM READS OR
INSTRUCTION FETCHES, SO DAIMOS DOES NOT ATTEMPT TO TRAP THE FIRST WRITE TO A
TEXT SUBREGION.  `PURE` IS THEREFORE A PROGRAM/TOOLCHAIN CONTRACT, NOT A
RUNTIME DIRTY BIT.  `DLINK --PURE` REFUSES A LINK WHEN ITS STATIC ANALYSIS
FINDS A DEFINITE TEXT WRITE.  PROGRAMS WHICH INTENTIONALLY MODIFY THEIR TEXT
MUST REMAIN NON-PURE.

THE RESIDENT SWAP RECORD STILL COSTS ONE WORD PER PROCESS.  FOR A PURE IMAGE
THE SWAPPER COMPUTES

```TEXT
SKIP = FLOOR((020 + TEXT_WORDS) / 0200) * 0200
```

AND WRITES ONLY `PROCESS_WORDS-SKIP` TO BACKSTORE.  THIS DISCARDS ONLY COMPLETE
0200-WORD SECTORS; THE SECTOR CONTAINING A TEXT/DATA BOUNDARY IS RETAINED SO
NO SUB-SECTOR DIRTY METADATA IS REQUIRED.  ON SWAP-IN, UNCOMPRESSED DXR2 TEXT
IS READ DIRECTLY FROM THE EXECUTABLE.  FOR D6LZ36 DXR2, THE ALREADY-VALIDATED
IMMUTABLE BACKING IS DECOMPRESSED THROUGH THE NORMAL D6LZ VFS FRONTEND AND THE
SWAPPED SUFFIX IS THEN OVERLAID, RESTORING ALL WRITABLE STATE.

THE 2026-10-16 V20 PURE BACKING FORMAT PRESERVES THIS **ONE-WORD SWAP RECORD**
FOR MOUNT IDS UP TO 26: 18 BITS HOLD THE EXECUTABLE VNODE INDEX, FOUR BITS
HOLD THE LOW ZERO-BASED MOUNT SLOT, AND 14 BITS HOLD THE FULL PURE TEXT LENGTH.
THE FIFTH MOUNT-SLOT BIT LIVES IN BIT 27 OF THE EXISTING STABLE U-AREA
CREDENTIAL WORD 066, ABOVE UID9/GID9/UMASK9. NO ADDITIONAL PROCESS WORD IS
ALLOCATED. SWAP-IN AND THE PURE VERIFIER DECODE THE RECORD WITH THE **OWNING**
U-AREA AND VALIDATE THE ACTIVE VFS MOUNT LIMIT BEFORE READING THE MOUNT ROOT.

RUN ATTACHES THE EXECUTABLE BEFORE ALLOCATING ITS CHILD U-AREA. ONLY WHILE THE
CHILD IS SIDL, THE UNUSED SCHEDULER RH BIT 0 STAGES THE FIFTH SLOT BIT; RUN
COPIES IT INTO THE CHILD'S CREDENTIAL WORD AFTER INHERITING UID/GID/UMASK,
WITHOUT COPYING THE PARENT'S EXECUTABLE BACKING BIT. THE STAGING BIT IS GONE
BEFORE THE CHILD'S SRUN RUN-QUEUE LINK IS PUBLISHED. TRANSACTIONAL EXEC SAVES
OLD AND NEW BACKING EXTENSIONS IN TRANSIENT STACK LOCALS AND RESTORES THE
MATCHING BIT ON FAILURE OR COMMIT. DETACH CLEARS THE BIT; PURE BUSY CHECKS
SKIP PROCESS SLOTS WITHOUT A VALID U-AREA. PDP-6 TESTS COVER THE FULL RAW
AND RAW DISK SWAP WITH COMPRESSED EXECUTABLE BACKING AT MOUNT 26 AND
THE EXEC/RUN LIFECYCLE. THIS IS NOT COMPRESSED DISK-SWAP DATA.

THIS IS A BACKING-FORMAT CAPABILITY, NOT PROOF THAT 26 VOLUMES CAN BE
SIMULTANEOUSLY MOUNTED WITH ANY GIVEN BOOT IMAGE. THE 2026-10-16 V22 KINIT
NOW SELECTS AN EXACT MM VFS CAPACITY FROM VALIDATED ROOT PHYSICAL MEMBERS,
SUCCESSFUL CONTROLLER MINIT PROBES, AND FILESYSTEM MRES PROFILES THAT ARE
ACTUALLY INSTALLED. THE SIZE IS SIX WORDS PER SLOT. ALL SIX TABLE BASES
ARE PUBLISHED BEFORE `VFS_MOUNT_LIMIT` IS UPDATED. A FULL DSK+DRM/D6FS OR
DTC/TSFS ROOT PROFILE WITH MEMFS NEEDS UP TO NINE SLOTS, NOT 26: THE OTHER
FAMILY'S FILESYSTEM MRES IS OMITTED. A DISK-ONLY FULL PROFILE MAY REQUIRE
ONLY FIVE SLOTS; THE REDUCED DISK PROFILE MAY NEED FOUR.

THE STRICT 32K KCORE GATE STILL FAILS BY 2146 WORDS. V22 STATIC 32K BOOT
IMAGE CHECKS END AT 073277 (DISK) AND 074277 (TAPE) OCTAL, LEAVING
1345/833 WORDS AFTER THEIR RESERVED KINIT STACKS. THESE ARE FOOTPRINT
MEASUREMENTS, NOT SUCCESSFUL 32K EXECUTIONS.

WHILE A NONRESIDENT PURE PROCESS DEPENDS ON AN EXECUTABLE VNODE, WRITE,
TRUNCATE, AND UNLINK OF THAT VNODE ARE REJECTED AND THE CONTAINING MOUNT MAY
NOT BE UNMOUNTED.  THE CHECK SCANS THE EXISTING PROCESS TABLE; THERE IS NO
SECOND VNODE REFERENCE TABLE OR PER-VNODE RESIDENT STATE.

DEBUG/VALIDATION BUILDS MAY SET `PROC_SWAP_VERIFY_PURE=1`.  THAT OPTION IS
COMPILED OUT OF NORMAL KERNELS.  BEFORE DISCARDING PURE TEXT IT TEMPORARILY
SAVES THE COMPLETE IMAGE TO BACKSTORE, RECONSTRUCTS THE EXECUTABLE-BACKED
PREFIX, COMPARES THE OMITTED TEXT THROUGH THE SHARED 0200-WORD FILESYSTEM
WORKSPACE, RESTORES THE ORIGINAL IMAGE, AND HALTS AT
`PROC_SWAP_PURE_CONTRACT_VIOLATION` ON A MISMATCH.  THE CHECK THEREFORE COSTS
I/O AND TEMPORARY BACKSTORE IN A DIAGNOSTIC BUILD BUT NO EXTRA PER-PROCESS
RAM.

GOOD SWAP CANDIDATES INCLUDE LONG-SLEEPING, TERMINAL-WAITING, CHILD-WAITING,
AND LOW-PRIORITY BACKGROUND PROCESSES.  A RAW RESERVED SWAP REGION IS PREFERRED
FOR THE FIRST IMPLEMENTATION TO A FILESYSTEM SWAP FILE.

### HISTORICAL PDP-6 EXEC REPLACEMENT LIFETIME CONTRACT (V145-V151)

The October 2026 PDP-6 EXEC regressions established that the process
transition flag excludes a live process from background swap-victim
selection while its old VM is being retired.  Normal replacement must
hold `PROC_TRANSITION` across the destructive VM handoff and release it
on complete commit or recoverable rollback; this is not an extra process
descriptor word and must not be replaced with an enduring VM pin.

The later destructive low-memory retry has a different blocking boundary:
after retiring the old VM it must clear the transition flag before any
blocking executable I/O, then reacquire the transition exclusion for the
short final publication step.  Otherwise the scheduler can exclude the
sleeping process indefinitely.  The historical v151 regression exercised
this on a 64K PDP-6 and checked PID, credentials, session, working directory,
TTY and descriptors.  This is historical acceptance, not a current test run;
32K-specific testing remains deferred.

The current `proc_pdp6.s` swap-victim logic still excludes transition
owners.  Changes to packed-VM state publication must preserve this
contract and be tested against the current implementation.

## 8. BOOT-IMAGE MODULE STORAGE

DRIVER AND OPTIONAL-SUBSYSTEM MODULE PAYLOADS SHOULD REMAIN PRESENT IN THE BOOT
IMAGE SO THEY ARE ALWAYS AVAILABLE WITHOUT DEPENDING ON A SECONDARY MODULE
FILESYSTEM OR ADMINISTRATIVE INSTALLATION STEP.

THE RESIDENT KERNEL SHOULD NOT CARRY STRING NAMES OR LARGE DIRECTORY RECORDS
FOR THESE PAYLOADS.  MODULES HAVE BUILD-TIME NUMERIC IDS.  A COMPACT BOOT-IMAGE
LOCATION TABLE SHOULD USE THE MODULE ID AS THE ARRAY INDEX.

THE TARGET IS ONE WORD PER MODULE OR BETTER.  ONE SIMPLE REPRESENTATION IS AN
END-OFFSET TABLE:

```TEXT
END[0]
END[1]
...

START(N) = END(N - 1)
SIZE(N)  = END(N) - END(N - 1)
```

THE FIRST START IS THE KNOWN MODULE-PAYLOAD BASE.  MODULE-SPECIFIC SIZE OR
RELOCATION METADATA MAY REMAIN IN THE NONRESIDENT MODULE HEADER IF THAT IS
SMALLER OVERALL.  HUMAN-READABLE MODULE NAMES BELONG IN USERLAND/ADMIN TOOLS.

## 9. LOADABLE/UNLOADABLE MODULE MODEL

THE EXISTING MINIT/MRES RELOCATION MECHANISM SHOULD BE EVOLVED RATHER THAN
REPLACED BY AN ELF-LIKE DYNAMIC LINKER.  THE MODULE FORMAT SHOULD REMAIN
compact and numeric, WITH A SMALL FIXED KERNEL-SERVICE ABI.

A loadable module needs only the metadata required for:

```TEXT
IMAGE SIZE / BSS
RELOCATION MAP
IMPORT SERVICE SLOTS
EXPORT SERVICE SLOTS
INIT ENTRY
FINI ENTRY
```

DO NOT ADD STRING SYMBOL TABLES, GENERAL KERNEL DYNAMIC LINKING, HASH TABLES,
OR VERSIONED ELF-LIKE SECTIONS.

CROSS-MODULE CALLS SHOULD GO THROUGH SMALL STABLE SERVICE SLOTS WHERE POSSIBLE.
MOVING A MODULE THEN REQUIRES UPDATING ITS INTERNAL RELOCATION SITES AND A
SMALL NUMBER OF PUBLISHED SERVICE/PI/CALLBACK ENTRIES, NOT SCANNING ALL KERNEL
CALLERS.

## 10. AUTOMATIC DRIVER AND FILESYSTEM LOADING

DRIVER PAYLOADS REMAIN IN THE BOOT IMAGE BUT MAY STAY NONRESIDENT UNTIL FIRST
use.  A tiny resident device descriptor identifies the module ID required to
activate the device.

RAW DEVICE ACCESS AUTOLOADS ONLY THE DRIVER:

```TEXT
OPEN /dev/mt0
    -> LOAD MTC DRIVER IF ABSENT
    -> RAW READ/WRITE/DD WORKS
```

MOUNTING A MEDIUM MAY AUTOLOAD AN ADDITIONAL FILESYSTEM PERSONALITY:

```TEXT
MOUNT /dev/mt0 /mount/tape
    -> ENSURE TAPE DRIVER
    -> PROBE ONLY ENOUGH MEDIA DATA TO IDENTIFY FORMAT
    -> LOAD THE NATIVE DTFS PERSONALITY; TENEX/ITS ARE DISABLED
    -> MOUNT
```

RAW `dd`-STYLE ACCESS MUST NOT LOAD FILESYSTEM-PERSONALITY CODE.

EXPLICIT MOUNT OVERRIDES MAY SELECT A PERSONALITY DIRECTLY AND AVOID PROBING.
PERSONALITY DETECTION MUST NOT LOAD ALL PERSONALITY IMPLEMENTATIONS MERELY TO
ask each one whether it recognizes the medium.

SLOW REMOVABLE DEVICES SUCH AS MAGTAPE, DECTAPE, PAPER TAPE, AND CARD EQUIPMENT
ARE STRONG INITIAL AUTOLOAD CANDIDATES BECAUSE MODULE-LOAD LATENCY IS SMALL
relative to device latency.

## 11. MODULE LIFETIME, REFERENCES, AND MANUAL RESIDENCY

AUTOMATIC AND MANUAL LOADS HAVE DIFFERENT LIFETIME POLICY.

```TEXT
AUTO LOAD:
    UNLOAD WHEN LOGICAL REFERENCE COUNT REACHES ZERO AND THE MODULE IS QUIESCENT.

MANUAL LOAD:
    REMAIN LOADED AT REFERENCE COUNT ZERO.
    UNLOAD ONLY AFTER AN EXPLICIT PRIVILEGED UNLOAD REQUEST.
```

AN EXPLICIT LOAD OF AN ALREADY AUTOLOADED MODULE PROMOTES IT TO MANUAL
RESIDENCY WITHOUT RELOADING IT.

MANUAL RESIDENCY IS A LIFETIME PIN, NOT A PHYSICAL-ADDRESS PIN.  AN IDLE
MANUALLY LOADED MODULE REMAINS MOVABLE BY THE COMPACTOR.

A separate physical pin count protects active I/O, DMA-visible storage, or any
other state whose address must not change temporarily.

UNLOAD REQUIRES AT LEAST:

```TEXT
OPEN/ACTIVE REFERENCES == 0
MOUNT REFERENCES == 0
DEPENDENT MODULE REFERENCES == 0
PENDING/QUEUED I/O == 0
PHYSICAL PIN COUNT == 0
INTERRUPT/CALLBACK ACTIVITY QUIESCENT
```

FORCED UNLOAD IS NOT PART OF V0.9.  A BUSY MANUAL UNLOAD RETURNS BUSY.

THE KERNEL PRIVILEGE CHECK SHOULD BE SMALL; A USERLAND `sudo`-LIKE TOOL MAY
HANDLE AUTHENTICATION AND THEN INVOKE THE PRIVILEGED MODULE LOAD/UNLOAD ABI.

## 12. MODULE RELOCATION DURING COMPACTION

A module executes at executive addresses and therefore cannot use the user
relocation register as a transparent logical-address mechanism.  MM must
perform software relocation when a movable module changes base.

RETAIN OR RECONSTRUCT THE MODULE RELOCATION MAP WHILE THE MODULE IS LOADED.
MOVEMENT IS:

```TEXT
PLAN DESTINATION WITH THE SOURCE EXTENT TEMPORARILY EXCLUDED FROM FIT SEARCH
MOVE IMAGE OVERLAP-SAFELY
APPLY BASE DELTA TO RELOCATION-MARKED WORDS
UPDATE EXPORTED SERVICE SLOTS
UPDATE REGISTERED PI/CALLBACK ENTRIES
PUBLISH NEW MODULE BASE
REBASE/RESORT THE EXISTING MM EXTENT DESCRIPTOR
```

NO SECOND COMPLETE DESTINATION IMAGE OR EXTENT DESCRIPTOR IS RESERVED.  PI IS
SUPPRESSED ACROSS COPY, RELOCATION, OWNER PUBLICATION, AND MM DESCRIPTOR REBASE
SO NO INTERRUPT CAN ENTER HALF-RELOCATED CODE.
A module is skipped while physically pinned.

## 13. OVERLAYS

DO NOT FREEZE OR IMPLEMENT A GENERAL USERSPACE OVERLAY ABI BEFORE INITIAL
NATIVE USERLAND EXISTS.

THE FIRST OVERLAY DECISION POINT IS AFTER DAS AND ELVIS RUN AND CAN BE
MEASURED.  RECORD AT LEAST:

```TEXT
TEXT WORDS
DATA WORDS
BSS WORDS
PEAK DYNAMIC MEMORY
PEAK USER STACK
TOTAL PEAK USER EXTENT
```

MEASURE DAS1 AND DAS2 SEPARATELY.  DAS ALREADY USES SEQUENTIAL PHASES AND
SCRATCH-BACKED WORKING SETS, SO ITS ARCHITECTURE IS EVIDENCE THAT PHASE
SPLITTING CAN SOLVE LARGE-PROGRAM MEMORY PRESSURE WITHOUT A GENERAL OVERLAY
ABI.

ELVIS IS THE FIRST PRACTICAL INTERACTIVE LARGE-PROGRAM MEASUREMENT.  ITS
NATIVE IMAGE AND WORKING SET SHOULD BE MEASURED BEFORE DESIGNING AN OVERLAY
WINDOW AROUND AN ESTIMATE.

GCC IS THE DEFAULT PDP-6 CROSS COMPILER; KCC IS THE REQUIRED NATIVE
SELF-HOSTING COMPILER. THE PLANNED NATIVE KCC INTERNAL OVERLAYS DO NOT
JUSTIFY A GENERAL KERNEL OVERLAY ABI.
BEFORE ADDING OVERLAYS, MEASURE REAL DAIMOS-RESIDENT KCC/DAS/EDITOR WORKLOADS AND COMPARE
AT LEAST:

```TEXT
MONOLITHIC EXECUTION ON A LARGE-MEMORY MACHINE
PROGRAM-LEVEL PHASE SPLITTING
SCRATCH-BACKED INTERMEDIATE STATE
USERSPACE/LOADER OVERLAYS
```

PREFER PHASE SPLITTING OR SCRATCH-BACKED WORKING SETS WHEN THEY ARE SMALLER,
SIMPLER, AND DO NOT HARM NORMAL EXECUTION SPEED.

IF OVERLAYS ARE LATER REQUIRED, KEEP THEIR POLICY PRIMARILY IN USERSPACE AND
LOADER SUPPORT.  DO NOT ADD A GENERAL KERNEL OVERLAY WINDOW OR STRING-HEAVY
KERNEL SYMBOL RESOLUTION.

GENERAL RUNTIME KERNEL OVERLAYS ARE NOT THE PREFERRED V0.9 MECHANISM.  DEMAND
MODULES PROVIDE KERNEL MEMORY SAVING WITHOUT A SINGLE SHARED OVERLAY WINDOW AND
ALLOW SIMULTANEOUSLY ACTIVE FILESYSTEMS AND DRIVERS.

BOOT-ONLY MINIT CODE REMAINS DISCARDABLE AND SHOULD CONTINUE TO BE RECLAIMED
AFTER INITIALIZATION.

## 14. FUTURE PAGER BACKEND

THE PROCESS ADDRESS-SPACE/VM BOUNDARY IS A REQUIRED ARCHITECTURAL ABSTRACTION.
GENERIC PROCESS, EXEC, SCHEDULER, VFS, AND OTHER KERNEL CODE MUST NOT DEPEND ON
PDP-6 PHYSICAL-BASE ARITHMETIC OR THE CONTIGUOUS-PHYSICAL-IMAGE REPRESENTATION.

THE CURRENT IMPLEMENTATION ALREADY PROVIDES THIS BOUNDARY THROUGH THE VM
INTERFACE.  THE PDP-6 BACKEND MAY USE CONTIGUOUS EXTENTS, RELOCATION/PROTECTION,
COMPACTION, AND WHOLE-IMAGE SWAPPING, WHILE A LATER MACHINE-SPECIFIC BACKEND MAY
REPRESENT THE SAME PROCESS ADDRESS SPACE WITH A HARDWARE PAGER.  BACKEND-PRIVATE
STATE MUST REMAIN BEHIND THIS INTERFACE.

USERLAND HEAP GROWTH USES THAT SAME VM BOUNDARY.  BRK IS THE ONLY KERNEL
USER-BREAK OPERATION; SBRK IS A LIBC WRAPPER.  THE PDP-6 BACKEND ROUNDS THE
PHYSICAL EXTENT TO 02000-WORD APR GRANULARITY, RETAINS THE EXACT LOGICAL BREAK
SEPARATELY IN THE STABLE U-AREA, AND CAN GROW A HIGH-PLACED CURRENT PROCESS BY
MOVING ITS EXISTING IMAGE DOWNWARD WITH FS_MOVE_WORDS BEFORE RELOADING APR.
RUN AND EXEC ESTABLISH A NEW BREAK FLOOR AT THE END OF THE COMPLETE INITIAL
PROCESS VM INCLUDING THE FIXED STARTUP/STACK RESERVATION.  THIS ADDS NO WORDS
TO THE THREE-WORD RESIDENT PROCESS DESCRIPTOR.

KEEP THE ABSTRACTION NARROW AND COMPACT.  IT MUST NOT REQUIRE GENERIC PAGING
MACHINERY ON THE PDP-6, AND IT MUST PRESERVE MACHINE-SPECIFIC FAST PATHS.  ADD
PAGE-GRANULAR OPERATIONS ONLY WHEN A SUPPORTED PAGED TARGET REQUIRES THEM.

THE PERMANENT PRINCIPLES THAT SHOULD SURVIVE A PAGER BACKEND ARE:

```TEXT
KERNEL NUCLEUS PROTECTION
PROCESS/MM DESCRIPTOR OWNERSHIP
PINNING FOR PHYSICAL I/O
MODULE LIFETIME REFERENCES
COMPACT MODULE SERVICE ABI
MEASURED MEMORY ACCOUNTING
```

## 15. ACCOUNTING

MM SHOULD EXPOSE SMALL NUMERIC COUNTERS, NOT KERNEL FORMATTING STRINGS.  USEFUL
VALUES INCLUDE:

```TEXT
TOTAL/FREE PHYSICAL WORDS
LARGEST FREE EXTENT
COMPACTION COUNT
WORDS MOVED
SWAP WORDS READ/WRITTEN
LOADED MODULE WORDS
AUTOLOADED MODULE COUNT
MANUAL-RESIDENT MODULE COUNT
ALLOCATION FAILURES
```

USERLAND ADMIN TOOLS SHOULD FORMAT THESE VALUES.

## 16. V0.9 SIZE DISCIPLINE

ALL FIXED RESIDENT AND IRREDUCIBLE SCRATCH KERNEL MEMORY MUST REMAIN BELOW 16K
WORDS.  THIS IS THE ACTIVE ARCHITECTURAL LIMIT.  KCC PERMANENT-SIZE ACCOUNTING
MUST BE RE-RUN AFTER MATERIAL KERNEL CHANGES; EXACT RESULTS ARE DATED
OBSERVATIONS, NOT STANDING SHRINK TARGETS.  ELASTIC RECLAIMABLE CACHE BORROWED
FROM MANAGED CORE IS NOT FIXED KERNEL IMAGE MEMORY, BUT ITS CODE AND
NONRECLAIMABLE METADATA ARE.

THIS MUST NOT BE GAMED BY MOVING EVERY REQUIRED CORE FACILITY INTO A MODULE AND
COUNTING ONLY THE NUCLEUS.  SPECIALIZED OPTIONAL HARDWARE OR FILESYSTEM MODULES
MAY INCREASE AN "EVERYTHING LOADED" CONFIGURATION BEYOND THE NORMAL V0.9
RESIDENT SET.

## 2026-11-20 v1708-v1710: F07 VM refusal and current-owner compaction

Two separate disposable 256K PDP-6 full-system F07 guests reproduced
the 6/18 RUN admission failure before the BACKSTORE bitmap fault armed.
Test-only v1228 RUN diagnosis found EXEC_LOAD_NOMEM (-2) from VM
creation. Test-only v1709 records show its exact MM_ERR_BUSY (-5),
owner 015 octal, request 064000 octal words, 32 MM extents, no aligned
HIGH fit and 0116423 octal total free words. A raw free-space sum does
not establish a usable contiguous, aligned extent. The strict F07
guest and injected bitmap refusal remain unaccepted.

`mm_compact` could try relocating the executing PROCESS despite its
active APR. The VM mover correctly refuses the current process with
-5, but the compactor carried that ordinary, expected immobility into
the allocator as a hard MM ownership refusal. v1710 skips the
nonzero current owner before attempting a PROCESS relocation. Actual
hard -4/-5 results from other owners are still propagated unchanged;
no resident RAM or new owner/retry table is added.

The source-linked native PDP-6 `daimos-k01-compact-current-v1710.sh`
tests current-owner exclusion, genuine other-owner busy refusal and
successful noncurrent relocation, and rejects an unsafe mutant that
tries moving the current owner. Older v1678, v535 and v545 native MM
compaction, VM and pressure regressions and both KCC KCORE PURE modes
pass. At v1710 a physical F07 rerun was still needed to determine
whether this was the sole source of the observed RUN failure.
K01 was subsequently CLOSED under its bounded v1718 acceptance
contract; see `KERNEL/KCORE-K01-K04-CLOSURE.MD`. Do not reopen
that milestone based solely on this earlier diagnostic.
