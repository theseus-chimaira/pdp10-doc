# Pure Full Transactions

Historical source-linked and physical PDP-6 qualification reports. The recorded
results, build identities, and limitations refer to their original experiments,
not to a fresh replay or an alternative current implementation. Current native
media and lifecycle contracts are in DECTAPE.MD and SWAPLESS-MEMORY.MD.

## Full Atomic

### P1-E v1648: FULL MM release and pin refusal matrix

Date: 2026-11-17. Scope: source-linked native PDP-6 validation,
not a live multiple-process provider-scheduling acceptance.

The opt-in PURE MRES FULL restoration transaction (v1391)
preserves the authoritative uncompressed writable suffix in a
`PACKED_PROCESS` MM extent, allocates a separate full user APR,
loads validated immutable text under the exact destination bound,
then overlays the original writable suffix. The process must
remain nonresident/TRANSITION-owned until the old suffix can be
released and the new user APR is safe to publish.

The accepted native testkit v1648 checks these three additional
MM failures against the real compiled FULL C transaction:

1. `mm_free(PACKED source)` returns `MM_ERR_BUSY`.
2. The same owner release returns `MM_ERR_INVAL`.
3. `mm_pin(new full APR)` returns `MM_ERR_BUSY`.

For all three, the exact old unpinned RAW descriptor and its
word-identical contents survive without a second process owner,
the provisional target is completely freed, the saved executable
backing and PACKED storage mode remain authoritative, and
`PROC_TRANSITION` remains set. Removing the one injected failure
allows the same v1391 transaction to finish with one exact full
PROCESS owner, restored text and raw suffix, zero pins, valid
published resident APR and cleared transition.

The original v1395/v1397 source-linked native MM tests and
v1611/v1612 scheduler service tests still PASS. Two independent
test-only invalid FULL sources are separately compiled and run
on native PDP-6: omitted authoritative suffix overlay exits
`0706` octal and intentionally leaked target on source-free
invalid refusal exits `01004` octal. Both are rejected.

DAIMOS report: `archived historical report (V1648)`.
Testkit: `tests/validation/pure-full-atomic/`, commit
`500d023`, branch
`test-kcore-p1e-full-mm-atomic-v1648-20261117`.

This proves only the tested source-free and pin failure paths:
actual physical concurrent bounded FULL reload versus sleeping
DTFS I/O/mutation/unmount, permanently uncertain MM ownership,
32K/48K/64K peak RAM and distinct KA10 VM/APR behavior remain
OPEN. The v1647 real V2 quiescence/RUN admission and v1638
physical simultaneous pinned source/full target are independent
accepted gates. No permanent KCORE/MM source, ABI or RAM changed.
PURE default OFF and strict 32K optimization HOLD.

## Full Commit

### P1-E v1654: original PDP-6 atomic FULL MM commit

Date: 2026-11-17. Real production opt-in PURE MRES correction.
Source-linked native PDP-6 MM error matrix and newly rebuilt
original physical 48K secondary-DTC3 read-failure/recovery PASS.
No fixed KCORE, process, MM metadata or syscall ABI growth.

#### Correct FULL source/destination ownership

The original v1391 FULL restore held the PACKED RAW source and
the separate reconstructed PROCESS destination pinned through
the bounded loader, but deleted the authoritative RAW source
and published RESIDENT before its final fallible target unpin.
If that unpin returned MM_ERR_BUSY, the process remained
TRANSITION-held RESIDENT with a pinned APR and no original
PACKED image to retry. That ordering was unsafe.

v1654 unpins the complete destination FIRST, while the RAW
source is still authoritative, intact and pinned. The short
PI-disabled MM commit then unpins and frees that source,
publishes the restored APR and RESIDENT storage, clears
backing and TRANSITION, and reenables PI. No I/O or
allocation happens with PI disabled.

A one-shot target-unpin refusal rolls back to exactly one
unpinned PACKED owner and unchanged saved executable backing;
retry succeeds with full immutable TEXT and exact private
writable suffix. Persistently refused source or destination
unpin retains TRANSITION, raw source ownership and PACKED
state; the safe refusal is NOT claimed to automatically
resolve permanently uncertain MM pins.

The original v1395/v1397 and v1648 native PDP-6 regressions
still PASS; two new native permanent-unpin cases PASS.
A separately compiled and executed test-only mutation
restoring post-publication target unpin is REJECTED.
Testkit:
tests/validation/pure-full-commit-v1654/,
branch test-kcore-p1e-full-commit-v1654-20261117,
commit 01a6932.

#### Actual newly rebuilt physical 48K validation

Original source-built GCC PDP-6 48K/no-AUX, selected TSFS
root and independent native DTC3 DTFS compressed executable
produces six real PACKED children. At bounded FULL address
035261 octal, slot3 owns one RAW suffix 111200..120000
and a separately allocated full PROCESS APR 120000..130000,
both pin1. Physical removal of only DTC3 causes the original
bounded read to return -4; exact RAW unpins and full target
frees without losing selected ROOT. The same physical reel
reappears and another FULL succeeds, six original PIPE/
DATA/EXIT-057/PID/WAIT checks pass, no child MM owner is
left and the simulator HALTs normally. Two forged source pin
and loader-success physical witnesses are correctly rejected.

Only the exact changed MRES loader offset was updated in
the testkit's private original-v1643 replay: 003224 ->
003233. Its original entire physical state oracle remains.
Permanent GCC KCORE map low end is still 024253 octal
and the fixed KCORE stream remains byte-identical with
the previously accepted release test:

SHA256 88970ee633dc22094565172348bc1dcb9f49ba0417e104fb5608b71a87668d01.

The optional linked PURE-on transient KINIT end moved
113621 -> 113631 octal (+8 decimal words); no resident
KCORE RAM increase.

Complete DAIMOS report:
design/kcore-p1e-full-commit-atomic-v1654.md.
Actual logs, linker maps, DXRs and media identity:
$TMPDIR/daimos-p1e-v1654-evidence-20261117.tar.gz
SHA256 294ea909464d5d42226042296affeb8a7c1f768d2f035873b62354afe47d438d.

#### Current completion boundary

Strict 32K boot/footprint acceptance is now explicitly
DEFERRED until after remaining PDP-6 KCORE functionality
and the matched-source functional freeze. Original v1653
6289-word KINIT overflow remains an unsolved future goal.
Do not remove required MRES, weaken stack reserve or call
the oversize build a 32K physical acceptance.

Active finish gates: permanently uncertain MM owner policy,
whole-machine physical peak including KCORE/MRES/BCACHE,
actual optional mutable-suffix compression net-RAM YES/NO
decision, current-source DTFS stale-fixture modernization,
complete original native/physical release freeze and RAM
budget report. KA10/KI10 ports are NOT accepted and are not
PDP-6 KCORE-release prerequisites. Final code-size
optimization is LAST, after feature freeze.

## Full Mount Guard

### P1-E v1649: source-linked FULL mount and backing ownership

Date: 2026-11-17. Native PDP-6 acceptance; no production
KCORE/MM/PURE/VFS modification and no permanent RAM increase.

The original v1391 bounded FULL restore keeps a PINNED
PACKED_PROCESS RAW suffix and separately allocates and pins a
complete PROCESS APR while restoring immutable executable text.
Before the suffix is released, `PROC_TRANSITION` and the saved
executable backing remain authoritative.

The native v1649 testkit directly executes the original
`proc_swap_mount_busy` and `proc_swap_backing_busy` assembler
scanner leaves inside a v1391 FULL callback at precisely this
two-pin state. It uses a genuine source-linked provider-5 DTFS
executable identity and checks the original MM owner/type/size,
pins, storage mode, backing and VM base.

Both guards return busy on the owning mount/executable, without
altering either pinned MM descriptor. The same guards allow
unrelated mount/file identities. The unchanged FULL loader then
completes and publishes a single unpinned RESIDENT PROCESS APR
with correct executable text and original writable suffix.

Two separately assembled scanner mutants execute and are
rejected at octal exit `002002`: inverted PURE text guard,
and inverted exact backing-file comparison. Original v1563
owner/staging tests also PASS 26 native cases and reject six
independent mutants.

The v1523 VFS UNMOUNT path checks the original mount-owner
scanner before the v1562 DTFS V2 quiescence bit is acquired,
without a scheduler yield between those operations. The
existing PACKED dependency during FULL should consequently
prevent ordinary unmount from reaching the provider teardown.
This guard proof does not substitute for an independent user
process attempting UNMOUNT during real blocked provider I/O
under PI6. That physical interleaving and clock/MM audit
remain OPEN.

DAIMOS:
`archived historical report (V1649)`.
Testkit:
`tests/validation/pure-full-mount-guard/`,
commit `5b51d68`, branch
`test-kcore-p1e-full-mount-guard-v1649-20261117`.

Other open P1-E boundaries: permanent uncertain MM ownership,
whole 32K/48K/64K transient RAM peak and distinct KA10 VM.
PURE OFF by default; strict 32K optimization HOLD.

## Slot0 Serial

### P1-E v1650: original PDP-6 PI6 serialization during FULL

2026-11-17. Native source-linked instruction-level PASS, correlated
original v1643 accepted 48K physical trace PASS. No production change.

The original swapless PURE restoration runs from the permanent
slot-0 `proc_swap_service_one` service. The PDP-6 PI6 clock
path switches from slot 0 only when the recorded interrupt
PC lies within `[proc_idle_loop, proc_idle_loop_end)`. A pending
swap request in `proc_sched_cursor & 0400` also excludes a
normal idle-loop dispatch. The software PI6 reschedule path
uses the same saved-PC interval and swap ownership condition.

The original linked 48K bounded FULL MRES loader is at
**035252 octal**. The switchable idle interval is
**017216..017264 octal**: FULL is not in it. At the original
physical FULL_PINNED checkpoint `proc_current_slot` is 0.
Slot 3 owns both the original pin1 PACKED writable suffix
`111200..120000` and a separate pin1 full user APR
`120000..130000` (all octal).

The new testkit fixture executes the original extracted
scheduler instructions on native PDP-6 in eleven cases:
permitted idle scheduling, forbidden MRES-PC scheduling,
due/non-due timer, lower/upper PC boundaries and swap
ownership. Three deliberately broken gate variants
execute and are rejected. A separate auditor requires the
original v1643 source-linked physical trace/map identities
and refuses two manipulated traces (false current slot;
missing RAW source pin). The full v1643 read failure,
rollback, later successful restore and WAIT audit also
passes again. The physical trace is reused; v1650 is NOT
a new physical simulation.

**Conclusion:** an independent user-space DTFS UNMOUNT
cannot execute concurrently with the slot-0 FULL MRES
continuation using the original PDP-6 scheduler. Forcing
an unmount at that point by bypassing PI6 would fabricate
an invalid interleaving. The original mount-owner guard
and V2 quiescence remain separately verified by v1649
and v1647.

DAIMOS report:
`archived historical report (V1650)`.
Testkit:
`tests/validation/pure-slot0-serial-v1650/`,
branch `test-kcore-p1e-slot0-serial-v1650-20261117`,
commit `39febe6`.

P1-E remains OPEN for real device/media failure,
uncertain MM pin ownership, complete transient peak
RAM/BCACHE in 32K/48K/64K and distinct KA10 VM.
PURE remains opt-in/OFF; strict 32K optimization HOLD.
