# Pure Scheduler Recovery

Historical source-linked and physical PDP-6 qualification reports. The recorded
results, build identities, and limitations refer to their original experiments,
not to a fresh replay or an alternative current implementation. Current native
media and lifecycle contracts are in DECTAPE.MD and SWAPLESS-MEMORY.MD.

## K05 Clock Wrap

### PDP-6 K05 v1914: true 17-bit PCLK retry-clock rollover

Date: 2026-11-24. **Original 48K PDP-6 scoped physical PASS.**

#### The K05 terminal clock hazard

The original quarantined last owner can retain its immutable
PACKED RAW source, foreign-claimed provisional PROCESS target,
existing escrow, and private executive context indefinitely
until ownership becomes trustworthy. The permanent slot0
reaper must keep retrying at its capped `01000` octal clock
interval and must never mistake *no runnable user* for
*no live user*. Clock wrap is a particularly important
boundary: a wrong subtraction could initiate an early free,
starve a forever-pending owner or spuriously HALT.

Original KCORE uses `PROC_TIMER_CLOCK_MASK=0377777` octal,
a 17-bit epoch. Original `proc_idle_loop` subtracts the saved
retry epoch from the current masked `proc_timer_clock`, masks
the difference again, and checks the original shared retry
interval. The original PCLK PI6 handler at permanent address
`017225` executes `AOS 1,proc_timer_clock`. The low 17-bit
field can wrap while the full physical clock keeps increasing.

#### Unchanged original guest and synchronized test leap

The physical test reuses the byte-identical source-built
v1910 48K five-child compressed TSFS guest, fixed KCORE and
optional PURE, plus original v1913 last-unrepaired-orphan
controller. The entire real original v1911-v1913 physical
prefix runs again: PACKED source `mm_free=-5`, temporary
PROCESS target test-claimed by foreign owner2, refused parent
TERM, real parent and healthy child EXIT, only quarantined
slot3 live, fifteen capped native retries and four genuine
PCLK PI6. The pre-rebase physical transcript passes the
independent accepted v1913 AND v1911 positive verifiers.

The controller then stops at the original last v1913 PCLK PI6
entry. In order to test the actual wrap without running tens
of thousands of unrelated clock ticks, it makes exactly two
**test-only synchronized time-coordinate deposits**:

| Existing permanent KCORE location | Physical value before | Deposited octal value |
| --- | --- | --- |
| `proc_timer_clock` (`024530`) | `000000043736` | `000000377770` |
| `proc_finish_last_tick_v881` (`024532`) | `401000043736` | `401000377770` |

The pending tag, capped `01000`-tick delay, and relative
elapsed time are preserved. Original `proc_timer_next` at
`024531` is zero and stays unchanged. No MM extent, saved
executive state, code, AC1 return, or process descriptor is
deposited, and no artificial timer-interrupt success is used.
**This is a controlled near-wrap clock/epoch leap, not a
natural full-uptime timing test.**

#### Genuine hardware PI6 observations

The original interrupted PI6 executes normally, incrementing
the source-linked clock to `0377771`. The controller then
observes SEVEN additional distinct real PCLK PI6 entries at
original `proc_sched_pi_tick=017225`. Each is followed by an
original `proc_idle_loop=017552` completion, so a repeated
SIMH breakpoint at one unexecuted instruction cannot count
as another timer tick. The final pair proves:

| Original physical clock state | Full clock (octal) | Masked 17-bit clock |
| --- | --- | --- |
| Immediately before last boundary PI6 | `0377777` | `0377777` |
| After original PI6 AOS and idle return | `0400000` | `000000` |

The original retry pending word remains `401000377770`
during the actual hardware rollover. No premature retry or
user dispatch is observed at the boundary.

Three new genuine native slot0 reaper calls at fixed KCORE
`proc_finish_service_v881=013065` occur at precisely:

| Native retry | Full original PCLK (octal) | Saved pending/delay/epoch |
| --- | --- | --- |
| First after wrap | `0400770` | `401000000770` |
| Second | `0401770` | `401000001770` |
| Third | `0402770` | `401000002770` |

Each native call occurs exactly `01000` octal ticks (512
decimal) after the prior retry epoch, including across the
masked clock wrap, and each has its own original idle-loop
completion. Shared backoff remains capped at `01000` and
pending remains armed after all three failed reconciliations.

The complete physical ten-entry MM table remains unchanged:
RAW source `111200..120000` owner3 pin0; foreign temporary
PROCESS target `120000..130000` owner2 pin0, compacted target
MM metadata `024707`; sole live slot3 `047017600001`
orphan parent0/TRANSITION/VMbase0; private executive CTX_PC
`340000016704`, FDCTL `000000004010`, and uarea word067
escrow `040000120000`. ROOT and all retired/free user slots
also remain unchanged. There is NO native guest HALT, forced
FINALIZE or test-only foreign-owner repair. The simulator
ends only by operator EXIT after the final physical snapshot.

The source-linked read-only positive verifier checks the
complete unchanged original MM/ROOT/CTX/escrow and strict
real PCLK/idle instruction gates. It independently runs the
accepted v1913 and v1911 physical oracles against the SAME
original pre-rebase trace, confirms both test-only clock
deposits are paired, requires exact seven observed original
PI6 increments, the true `0377777->0400000` crossing,
and three 512-tick native retry checkpoints.

FOUR independent unsafe physical mutants reject: mismatched
timer/epoch rebase, missing clock rollover, an early post-wrap
retry and false foreign MM owner repair. The first verifier
attempt had incorrectly fixed the nondeterministic pre-rebase
clock at `042342`. The accepted guest's actual pre-rebase
clock was `043736`; correcting this *verifier assumption*
to a same-run physical reading made the unchanged trace PASS.
There was no KCORE, assembler or simulator production defect.

Accepted normalized physical SHA256:
`7b7d9afefbe9e2d59e8fc46876d22ce57e3538cb0cacc39ad6fd3d09c72fa705`.
Source-linked simulator script SHA256:
`932f7607e91bb140e119158120f17938b643c1cfbec6bd74cef737fc42550c1f`.
Original KCORE SHA256:
`a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`.
Original optional PURE SHA256:
`09f65d0ca272986b462c63580eae3c4006490004cd060529ce40f10a55949351`.

Testkit:
`daimos-testkit/tests/validation/pure-k05-clock-wrap-v1914/`.
DAIMOS design: `archived historical report (V1914)`.
Accepted physical evidence:
`$TMPDIR/daimos-k05-clock-wrap-v1914-physical-v1/`.

**Scope:** the specific controlled near-wrap/reaper ordering
is physically proven with unchanged production code and RAM.
This is not a proof of arbitrary uptime, all clock-counter
states, every MM/PI6 failure permutation, or cross-platform
release acceptance. K05 remains OPEN; K06-K09 OPEN.
No fixed KCORE/PURE image, C/ASM source, BSS/RAM or default
feature policy changes; RAW PURE and mode3 remain OFF.

## K05 Held Pi6

### PDP-6 K05 v1909: real clock PI6 with quarantined foreign FULL target

Date: 2026-11-24. **Scoped original 48K PDP-6 physical PASS.**

The optional RAW PURE v1906 recovery remembers the exact
original provisional FULL target base in the right half of
the original u-area word 067, with the existing swap-retry
marker in the left half. v1907 proved genuine user TERM refuses
against this still-live executive continuation; v1908 proved
ten parent HBs under an indefinitely held foreign owner, with
MM18 unchanged and the original shared retry backoff capped.

v1909 inserts exactly one actual 60Hz **PCLK PI6** observation
between the existing HB4 and HB5 checkpoints. It uses the
same original source-built compressed TSFS five-child guest,
fixed KCORE, optional PURE MRES and deliberately unrepaired
foreign owner of the full temporary PROCESS target.

Original source `mm_free(PACKED)` returns true -5, the target
owner is test-retagged owner3 -> owner2 without changing base,
size, type or pins, and original parent TERM(3) returns `TR`.
Parent HBs 1..10 keep source RAW, foreign full target, all MM18
extents, ROOT, child TRANSITION/VMbase0, executive CTX_PC/FDCTL,
and private u[067] escrow `040000120000` unchanged.

At the original physical PI6 breakpoint:

| Original witness | Octal value |
| --- | --- |
| Permanent `proc_sched_pi_tick` PC | `017225` |
| Actual instruction (`AOS 1,proc_timer_clock`) | `350040024530` |
| Hardware-saved `pdp10_pi_level6` address | `023714` |
| Actual saved PI6 return word | `340000017560` |
| Interrupted original executive PC | `017560` |
| Linked original slot-0 idle-loop range | `017552..017620` (exclusive) |
| Actual `proc_current_slot` | `0` |

This event is from the real original PDP-6 PCLK/PI6 entry;
no timer, kernel status, interrupt frame, ownership cleanup,
or MM return value was fabricated by the test controller.
The full MM18 physical table and saved private context are
identical before, during and after the interrupt. The parent
continues to HB10 and the original slot-0 retry reaches/holds
the existing `01000`-octal-tick (512 decimal) upper bound.
The simulator then stops on **operator command**; this is NOT
native completion of the intentionally unrepairable target.

The complete v1908 positive MM/TERM/backoff oracle re-PASSes.
Exactly three new independent physical trace mutants are
rejected: incorrect PI6 instruction, false saved interrupted
PC, and lost target-base escrow at PI6. Existing earlier
MM/TERM/backoff negatives are not redundantly rerun with
unchanged production binaries.

The original source-level PI6 path also limits the suspected
tag/escrow-store race. `proc_sched_pi_tick` permits a slot-0
context switch ONLY when the saved interrupted PC is inside
the original idle loop; ordinary executive code cannot switch
at an asynchronous PI6. Thus a clock tick while the PURE
arm helper executes cannot independently launch another
idle reaper before the same executive continuation stores
the target escrow. This structural argument is distinct
from v1909's physically observed idle-loop PI6 ordering.

Unchanged original SHA256:

- KCORE `a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`
- PURE MRES `09f65d0ca272986b462c63580eae3c4006490004cd060529ce40f10a55949351`
- Accepted original physical trace `fbe72332fc0540331c9d4b131d0efded53e42d3da5b746b089ecc99f0f4cbb52`

No production C/ASM, KCORE/PURE IMAGE, BSS, process storage,
or default feature policy changed. Testkit:
`daimos-testkit/tests/validation/pure-k05-held-pi6-v1909/`.
DAIMOS design:
`archived historical report (V1909)`.
Accepted physical evidence:
`$TMPDIR/daimos-k05-held-pi6-v1909-physical-v1/`.

**K05 remains OPEN** for other PI6 timings and terminal MM
ownership uncertainty; no forced FINALIZE on an unreleased
foreign target or live saved executive stack. RAW PURE and
mode3 remain default OFF; K06-K09 also OPEN.

## K05 Midfull Pi6

### PDP-6 K05: real PI6 interrupt inside pinned FULL restoration

Date: 2026-11-23. **Scoped original physical PDP-6 PASS**.
K05-K09 remain OPEN; optional RAW PURE and mode3 remain OFF by default.

#### Verified native hardware sequence

The exact source-built five-child v1845/v1847 48K PDP-6 system keeps
TSFS as the selected root, with immutable compressed PURE executable
backing held on independently mounted secondary DTC3. A real original
RUN/PIPE pressure sequence reaches native bounded FULL restore with
slot3's authoritative PACKED RAW suffix `111200..120000` and a
temporary full PROCESS APR `120000..130000` (octal). Both are actual
separate MM extent-table owners and are pinned exactly once.

The testkit v1848 controller arms a breakpoint at the permanent
KCORE `proc_sched_pi_tick` **after** the FULL loader's entry snapshot,
but **before** any attempted DTC3 removal. An actual physical 60Hz
PCLK PI6 arrives at original KCORE PC `017205`, executing source-
matched `350040024510` (`AOS 1,proc_timer_clock`). The actual PI6
frame saved word is `340000037637`, yielding interrupted executive
PC `037637`. The source-linked load-base calculation from KCORE's
actual patched reclaim JRST gives removable PURE MRES base `032417`.
Thus the interrupted PC is at offset `005220`, bracketed by the
original linked source symbols `vfs_create_op=005201` and
`vfs_symlink=005252`. This is a real interrupt within a module
executing as part of the original FULL transaction.

The original physical clock/cooldown/cursor at PI6 are octal
`057171/0/3`. Both source and target MM pins are STILL one, and the
complete active MM extent table is identical to its original
pre-interrupt FULL snapshot. The service continues in slot 0,
the namespace-selected TSFS root is unchanged, and no unfinished
PROCESS APR has been published as runnable.

Only AFTER this hardware PI6 observation does the host detach the
secondary DTC3. The real original FULL callback returns `-4`,
its checked rollback releases the temporary full PROCESS APR,
and the exact RAW PACKED suffix remains owned and unpinned. The
same private DTC3 reel returns and all five original child canaries,
EXIT/WAIT and HALT PC 0 complete. The complete v1845 physical
source-loss/owner/WAIT oracle is required and also passes on this
original unchanged trace.

The v1848 independent physical verifier rejects three separately
executed corrupted original traces: a missing PI6 frame continuation,
a fabricated continuation outside the linked PURE MRES range,
and a dropped target pin. In every case the exact source-linked
PI6/owner verification fails. All physical images are unmodified
from the previous accepted five-child 48K configuration.

SHA256 provenance:

* Original KCORE: `33bf700218a73fefcb36ebb1f1d835c1817f3a291a642898ccb3cbd5d9039d8b`
* Original PURE MRES: `ad246ce14079a821cd69f4c4f7b7661f5d1a0f58c118bdfa5cfa7adf2b2bfe3f`
* Original v1848 physical trace: `6375e8dc51ef6a9e05edbb2b7c9c5252f8ad8e332e9696a05ffea0495cca195d`

Testkit: `tests/validation/pure-k05-midfull-pi6-v1848/`, including
the separate physical source-linked re-audit target. DAIMOS design:
`archived historical report (V1848)`. No resident KCORE word,
process bit, MM registry, feature default or loader code changed.

#### Remaining K05 acceptance

This validates **one** true PCLK interrupt *inside* a pinned FULL
transaction, and its subsequent independent source-loss rollback.
It does not establish all possible PI6 interleavings, permanently
unknown MM pin/free results, allocator failure under each owner
configuration, physical continuous write-watch memory bounds,
KA10, optional mode3, or production PURE acceptance. Preserve the
TRANSITION quarantine rule described in
`archived historical report (V1658)`. The earlier v1847 after-rollback
PI6 witness remains separately documented in
`archived historical report (V1847)` and is not conflated with v1848.

## K05 Target Pin Idle

### PDP-6 K05 v1904: pinned FULL target, idle backoff and final typed WAIT

Date: 2026-11-24. **Scoped source-built original 48K PDP-6 physical
PASS.** This extends v1903's actual FULL commit and five-child
EXIT/WAIT/HALT acceptance with three real parent heartbeats while
the provisional PROCESS target is externally pinned.

#### Exact physical MM owners and retry invariants

The original secondary TSFS-backed five-child RUN/PIPE/BRK
workload enters the original FULL and returns genuine native
MM_ERR_BUSY=-5 from `mm_free(PACKED)` while RAW source is pinned.
The source remains authoritative; the provisional full PROCESS
owner is not runnable and slot3 is TRANSITION-held. After the
initial external source pin is released, the physical controller
adds ONE temporary pin to the actual slot3 full PROCESS extent.

Original physical MM metadata entries (two words per extent):

- `024723` RAW source: owner3, PACKED, `111200..120000`;
- `024725` full provisional PROCESS target: owner3, `120000..130000`;
- `024727` unrelated original resident parent: owner1, `130000..140000`.

Only target metadata changes `000001000003` to `000011000003`
while held. The original MM extent count remains 18 at three
successive real resident parent user heartbeats. RAW source pin0,
PROCESS target pin1, slot3 TRANSITION and VMbase0, original backing,
saved private executive CTX_PC/FDCTL, root and unrelated MM owners
remain exactly preserved. Independent PCLK advances `025256`,
`025356`, `025456` octal.

The original single shared post-VM retry word at `024532` retains
the pending bit. Its bounded retry interval progresses `0100`,
`0200`, `0200` octal. The native target-free is not executed with
the target pinned; no uncommitted APR is published. An exploratory
attempt to stop at a folded-code service return did NOT hit an
authoritative return PC, so no claim is made of observing a
particular C return code while the target is pinned.

After removing only that external target pin, the original
native slot0 `mm_free(PROCESS)` executes and returns MM_OK=0 after
`000060` octal additional clock ticks. The temporary full target
is removed, sole unpinned PACKED RAW owner remains and original
TRANSITION clears. Another original FULL then frees the RAW source,
publishes a real RESIDENT VMbase `120000` and returns the original
children to execution. All five original typed EXIT/WAIT results,
parent Z and real PDP-6 HALT PC0 PASS; MM occupancy is 8 at Z,
6 after HALT, no residual slot3 PACKED/PROCESS owner.

#### Test/controller provenance

The first two exploratory runs incorrectly selected the unrelated
parent owner at `source_meta+4` rather than the true target at
`source_meta+2`. These are REJECTED, not kernel bug evidence.
An independent original timer diagnostic preserved the valid
experiment idea, proving pending original retry state and exact
owner conservation during three actual user heartbeats.
The final v4 controller uses original current linked addresses,
original MM/pin metadata, and strict source-linked native target
free and eventual FULL/WAIT/HALT checkpoints. All **12** separately
mutated genuine physical transcript controls reject, including a
wrong-parent-owner target, premature release/publication, changed
saved context, lost timer pending bit or stale clock.

The accepted production images are byte-identical to v1903.
KCORE DXR IMAGE `024167` octal, BSS `000415`;
optional PURE MRES IMAGE `004615`. No production source, field,
fixed RAM, or default policy has changed.

- KCORE SHA256 `a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`
- PURE SHA256 `55be5113d4d15fe5c4a44409dca22afd463c75f05f661b3f8f71451a057c577f`
- Accepted original physical SHA256 `f912b6cae1c470a876a404cd2e49af708b727f9bb423fbc2eaefe1d0777f16de`

Testkit:
`daimos-testkit/tests/validation/pure-k05-target-pin-idle-v1904/`.
DAIMOS implementation report:
`archived historical report (V1904)`.
Accepted local physical evidence:
`$TMPDIR/daimos-k05-target-pin-v1904-physical-v4/`.

**Remaining K05:** continuously inaccessible/foreign MM owners,
allocator/free ambiguity, terminal failed-FULL teardown and other
real PI6 interleavings. The successfully released temporary target
pin does not establish permanent ownership recovery. K05-K09 and
optional mode3 stay OPEN. RAW PURE remains default OFF.

## K05 Reclaim Refusal

### PDP-6 RAW PURE reclaim failure policy (v1916)

The optional PURE reclaim entry implements the permanent
proc_swap_reclaim ABI. Hard MM compaction failures (INVAL -4,
BUSY -5) must propagate to the BRK and general allocation callers,
before or after a RAW prefix DROP. Ordinary memory pressure may
still request another eligible sleeping/stopped owner.

A successfully committed DROP remains PACKED even if subsequent
compaction fails. A refused DROP may clear TRANSITION only when
the original resident or committed PACKED extent is proven exact
and unpinned. Otherwise leave the process quarantined and return
a hard refusal; do not initiate further victim reclamation.

The source-linked native PDP-6 regression reproduces the original
failure (0601 octal) and passes five targeted cases after correction.
No new persistent storage or fixed KCORE code is required. The
standalone native service region grows eight 36-bit words.

K05 implementation is complete. Persistent MM ownership uncertainty
(K06), executable backing lifetime (K07), scheduler integration
(K08) and production integration (K09) remain open. This scoped
native validation does not prove organic physical fragmentation,
descriptor exhaustion or broad platform acceptance. RAW PURE and
mode3 remain disabled by default.
