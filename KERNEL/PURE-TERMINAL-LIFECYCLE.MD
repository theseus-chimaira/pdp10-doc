# Pure Terminal Lifecycle

Historical source-linked and physical PDP-6 qualification reports. The recorded
results, build identities, and limitations refer to their original experiments,
not to a fresh replay or an alternative current implementation. Current native
media and lifecycle contracts are in DECTAPE.MD and SWAPLESS-MEMORY.MD.

## K05 Foreign Term

### PDP-6 K05 v1907: native TERM refused during foreign FULL ownership

Date: 2026-11-24. **Scoped original 48K PDP-6 physical PASS.**

The v1906 exact-target escrow prevents a failed FULL owner from
becoming runnable when its still-live temporary PROCESS target
is incorrectly claimed by a foreign process. The separate
v1901 original physical test proved user TERM rejection on a
TRANSITION-held saved executive stack. v1907 directly tests
this combined condition, avoiding a redundant broad test matrix.

With unchanged production KCORE and optional PURE MRES, the
source-built original compressed TSFS five-child workload
first executes real `mm_free(PACKED)` returning -5. The test
controller releases the original source pin, then temporarily
changes only the full PROCESS target metadata `024725` from
owner3 to owner2. Three parent HBs preserve the MM18 RAW source,
foreign-claimed target, TRANSITION/VMbase0, original saved
CTX_PC/FDCTL and escrow `040000120000` in child u-area word 067.

Immediately after the first foreign-owner heartbeat, the
controller opens ONE test-only parent user-space gate at
physical `135361`. The original parent issues a genuine
`SYS_PROCCTL_EVENT_PID` with `SYS_EVENT_TERM` for slot3, and
prints **`TR`** (refused). The exact physical snapshot at this
point confirms no MM free, FINALIZE, FILE change, escrow loss,
TRANSITION unlock, unexpected APR or premature parent WAIT.
The original parent WAIT release gate at `135357` remains zero.

After two further safe parent heartbeats, the test controller
repairs only its own injected MM target owner. The original
slot-0 native target free, subsequent FULL source free and
RESIDENT publication all succeed. Original five child EXITs,
typed parent WAITs, Z and actual PDP-6 HALT PC0 PASS. Final
MM count is 6, no residual child owner; selected ROOT unchanged.

The full v1906 physical validator re-PASSes. Exactly **four**
targeted additional corruptions (false TERM success, early
TERM gate, missing foreign target, and lost escrow) are
independently rejected. The existing 16 v1906 MM mutants
need not be repeated for this unchanged production binary.

No production source, KCORE image, BSS, per-process field,
PURE image size, or default policy changed:

- KCORE SHA256 `a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`
- PURE SHA256 `09f65d0ca272986b462c63580eae3c4006490004cd060529ce40f10a55949351`
- Accepted original v1907 physical SHA256 `da5ae4d1920279f78965080297985b5e698f1ae6ea3390b573a5edb34b26c7dc`
- KCORE IMAGE `024167` / BSS `000415`; PURE IMAGE `004761` octal

Testkit:
`daimos-testkit/tests/validation/pure-k05-foreign-term-v1907/`.
Implementation analysis:
`archived historical report (V1907)`.
Accepted physical evidence:
`$TMPDIR/daimos-k05-foreign-term-v1907-physical-v1/`.

**K05 remains OPEN**: this proves that ordinary remote TERM
cannot discard an original live executive continuation while
the temporary target is foreign-claimed. It does NOT prove a
way to terminate an irrecoverably pinned or foreign MM owner.
Never bypass TRANSITION or invent FINALIZE to force cleanup.
Other PI6/allocator cases, K06-K09 remain open; RAW PURE and
mode3 remain default OFF.

## K05 Last Orphan

### PDP-6 K05 v1911: quarantined foreign FULL as the last live user

Date: 2026-11-24. **Original 48K PDP-6 physical PASS (scoped).**

#### Why this matters

The v1906 optional RAW PURE target-base escrow retains a
still-live foreign-claimed temporary FULL PROCESS extent under
TRANSITION, without forfeiting the original PACKED source or
the saved private executive stack. v1910 proved that its
ordinary parent can EXIT normally and adopt the child into
parent0 while releasing only parent-owned MM. v1911 tests
the next true boundary: whether slot0 stays alive after ALL
the remaining ordinary children exit and the unrepaired
foreign-claimed child is the only live process.

The same real original 48K five-child compressed TSFS guest,
permanent KCORE and optional PURE MRES execute unchanged.
One genuine PACKED source `mm_free` returns -5; the source
pin is released and only the exact provisional full target's
original MM metadata is test-retagged owner3 -> foreign owner2.
Genuine parent TERM(3) refuses (`TR`). Genuine user SYS_EXIT(0)
enters permanent `proc_exit_current=013655`, invokes slot0
owner finalizer `012610`, and retires the parent (v1910).

#### Native last-user observations

After original parent EXIT, actual original child EXIT
breakpoints see `proc_current_slot=4`, then `5`, then `6`.
There is an independent original fixed-KCORE idle-loop entry
at `017552` after EACH of these three EXIT requests. No
SIMH repeated breakpoint at the same unexecuted PC is counted
as another EXIT. Final `proc_high_slot=4`, current slot0,
slots 1,2,4,5,6 FREE; original slot3 is the sole live user.

The complete physical MM table changes **16 -> 10** records,
with exactly six extents freed:

| Original resource | Address range (octal) | Owner |
| --- | --- | --- |
| Child4 KERNEL_DYNAMIC uarea | `047427..050037` | `01004` |
| Child5 KERNEL_DYNAMIC uarea | `050037..050447` | `01005` |
| Child6 KERNEL_DYNAMIC uarea | `050447..051057` | `01006` |
| Child6 PACKED RAW | `061200..070000` | `6` |
| Child5 PACKED RAW | `071200..100000` | `5` |
| Child4 PACKED RAW | `101200..110000` | `4` |

No unrelated MM extent or owner changes. The original slot3
descriptor remains `047017600001`: parent0 orphan with
TRANSITION, VMbase0; authoritative PACKED RAW source
`111200..120000` owner3, full provisional PROCESS target
`120000..130000` **foreign owner2**, both unpinned,
are still physically allocated. Original private executive
CTX_PC `340000016704`, FDCTL `000000004010`, and already
existing uarea word067 target escrow `040000120000` stay exact.
The original ROOT is unchanged.

Three independent original slot0 `proc_finish_service_v881`
entries at permanent KCORE `013065` are separated by actual
idle-loop completions. Their physical PCLK clock values are:

| Retry | Original PCLK (octal) | Shared backoff (octal) |
| --- | --- | --- |
| 1 | `020046` | `01000` |
| 2 | `021046` | `01000` |
| 3 | `022046` | `01000` |

Thus native original clock advances **exactly `01000` octal
ticks (512 decimal)** between successive real retries, with
no new process table or additional fixed resident RAM. The
entire MM10 table, ROOT, orphan state, executive stack and
escrow are unchanged throughout. The last original PCLK/PI6
at `proc_sched_pi_tick=017225` saves real hardware word
`340000017617`, interrupted PC `017617` inside native slot0
idle. There is no native guest HALT and no unsafe child free;
the controller explicitly issues simulator operator EXIT
after its bounded observations.

The source-linked read-only physical verifier proves exact
native EXIT and idle break counts, original MM source -5,
foreign-owner injection, source/target preservation, all
six peer MM deletions, the single remaining orphan and
three distinct 512-tick retry intervals. Three targeted
unsafe physical mutants reject a falsely live sibling,
cleared pending retry and missing target escrow at last PI6.

The initial v1911/v1 experimental transcript was rejected:
the controller rearmed the same SIMH EXIT breakpoint without
advancing its PC, producing three stops of the SAME slot4.
v1911/v2 fixes this by requiring original idle completion
between each child EXIT and between each retry checkpoint.
This was a test-controller problem, not a kernel defect.

Accepted physical normalized SHA256:
`2863df28f5712639a8c42ecce7c6b6566cd9328f06cbbee7809f2642dd60ff9c`.
Physical control script SHA256:
`58fdb78e540ce849d92193a0930400ac7f28f970325277bb6d8806f68741c9d7`.
Unchanged fixed KCORE:
`a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`.
Unchanged optional PURE MRES:
`09f65d0ca272986b462c63580eae3c4006490004cd060529ce40f10a55949351`.

Testkit:
`daimos-testkit/tests/validation/pure-k05-last-orphan-v1911/`.
DAIMOS design:
`archived historical report (V1911)`.
Accepted physical evidence:
`$TMPDIR/daimos-k05-last-orphan-v1911-physical-v2/`.

**No production C/ASM, IMAGE, BSS, fixed RAM, process storage
or default feature policy changes.** K05 still OPEN for
permanently unknown-owner terminal policy, other physical
MM/PI6 orders, and wider acceptance. Three finite retries
do NOT prove indefinite survival; the foreign-owned target
must not be freed without authoritative reconciliation.
K06-K09 remain OPEN, RAW PURE and mode3 default OFF.

## K05 Orphan Oom

### PDP-6 K05 v1915: requester-only BRK capacity OOM with foreign FULL child

Date: 2026-11-24. **Original source-built 48K PDP-6 physical PASS, scoped.**

#### Source policy and question

The K05 v1910-v1914 physical tests established that a child
stalled in RAW PURE FULL rollback can remain LIVE under a
foreign-claimed temporary PROCESS target, even after its
parent and other processes exit. Its original PACKED RAW
suffix and private executive continuation cannot be freed
without definitive MM ownership. v1915 tests a separate
ordinary process's genuine physical-memory capacity failure
while that foreign owner is still quarantined. Rejected
allocation must affect the requester, NOT steal another
owner's retained RAW/PROCESS extents or force a premature
last-user HALT.

The original PDP-6 VM BRK path first checks whether its
requested aligned APR could EVER fit inside a real managed
physical MM arena. A mathematically impossible request is
refused with MM NOMEM before compaction or destructive
swap-victim reclamation. The original BRK syscall then enters
its requester-only fatal-OOM exit path with status1. This
is **an early capacity impossibility** test, not a general
fragmented-allocation or descriptor-table exhaustion test.

#### Original guest and source-linked test-only user gate

The unchanged fixed PDP-6 KCORE, optional PURE MRES and
original 48K compressed-TSFS boot are source-built again.
Only the TEST USER executable differs: the v1907 original
five-child pressure/TERM fixture adds one C89 call behind
the existing test-only user gate `v1901_term_gate`. The
original PACKED-source `mm_free` first genuinely returns -5,
the original full target is test-claimed by foreign owner2,
and the parent's genuine TERM(3) attempt is refused. Only
then does the controller open the parent user gate, causing
it to emit `P` and invoke ordinary `dsys_brk(0130000UL)`.
If this syscall returns, the guest prints `!O` and the test
fails. No test-time allocator call, executable patch or
fabricated MM error return is supplied by the controller.

The original `mm_arena_fits_v1260` physically executes at
PC `002154` with the real AC1=`0130000` and AC2=`002000`
octal. Its sole original physical arena is
`044633..0140000`, size `073145` octal words. After APR
alignment its largest possible interval is `072000`, so
the requested `0130000` words cannot fit even if every
other process allocation were first reclaimed.

Original `proc_fatal_close_current_v879=013713` then runs
with AC1=1 and the current original parent at slot1.
The real native `proc_exit_current=013655` and permanent
slot0 finalizer release only the requesting parent's own
KERNEL_DYNAMIC u-area `045761..046371` owner `01001`
and PROCESS `130000..140000` owner1: **MM18 -> MM16**.
The original MM18 table did not change during the BRK
capacity check, fatal-OOM entry or parent SYS_EXIT entry.

#### Native child cleanup and last-owner conservation

The three remaining ordinary child users slots4,5,6 execute
distinct original user-mode EXIT syscalls, each followed by
its own native `proc_idle_loop=017552` return before the
next EXIT stop is armed. Their exact six KERNEL_DYNAMIC and
PACKED_PROCESS extents disappear lawfully, with no unrelated
MM changes: **MM16 -> MM10**. All ordinary active user slots
are FREE. The sole last-LIVE child slot3 is orphan parent0,
descriptor `047017600001` (TRANSITION and VMbase0), with:

| Existing original resource | Physically preserved |
| --- | --- |
| Authoritative PACKED RAW | `111200..120000`, owner3, pin0 |
| Unretired provisional PROCESS target | `120000..130000`, foreign owner2, pin0 |
| Private saved executive context | CTX_PC `340000016704`, FDCTL `000000004010` |
| Target identity escrow | uarea word067 `040000120000` |
| Parent and live process bound | parent0, `proc_high_slot=4`, slot0 running idle |
| ROOT and unrelated MM owners | Entirely unchanged |

The original slot0 `proc_finish_service_v881=013065` then
performs three genuine recovery scans at physical clock
`024075`, `025075`, `026075` octal, exactly `01000`
(512 decimal) ticks apart. The shared pending retry flag
and capped delay remain armed at every native checkpoint.
The final PCLK PI6 saves original hardware word
`340000017565`, interrupting actual slot0 idle. The
original PDP-6 does NOT execute a guest HALT. The simulator
is ended by the operator after the final snapshot.

#### Strict source-linked acceptance

The v1915 positive audit checks the byte-identical original
KCORE/PURE hashes, original user-mode BRK and exact ACs,
the physical arena geometry and native OOM control flow,
the parent-only MM18->MM16 release, and every exact
six-peer MM16->MM10 removal. It requires preservation
of the foreign target, original RAW, process descriptor,
saved executive context, target escrow and ROOT at EVERY
OOM/EXIT/retry/PI6 checkpoint. The controller observes the
complete real process table `045700..045726` and confirms
the source-linked KCORE `proc_table` variable at `024635`
points to `045700` rather than treating the pointer as
the table's physical address.

Four independent unsafe physical transcript mutations
all reject: a false native BRK target, an unauthorized
foreign PROCESS owner change, lost private escrow, and
premature last-orphan FREE. Original KCORE/PURE binaries
are not modified. The user executable and its TSFS metadata
are test-only changes, not production code.

Two preliminary v1915 runs were correctly rejected for
incomplete test-controller observations. The v1915/v2
snapshot did not include slot6 word `045722`. The next
v1915/v3 snapshot mistakenly read KCORE variable `proc_table`
as an inline table, omitting `045722` again. These were
addressing errors in the test controller, NOT an observed
kernel or compiler defect. Accepted v1915/v4 observes
all original process descriptor words. No workaround or
forced MM outcome was introduced.

Accepted original normalized physical SHA256:
`fc8ac14b4c1a31507d974982fb624a52abad72f2d15250c6683a609d9ea53d58`.
Source-linked simulator script SHA256:
`d0a6860c3fc8fb4979ec4f73dccd84d0d17f26281e8a7de36ed701e69b995bfc`.
Byte-identical fixed KCORE SHA256:
`a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`.
Byte-identical optional PURE SHA256:
`09f65d0ca272986b462c63580eae3c4006490004cd060529ce40f10a55949351`.

Testkit:
`daimos-testkit/tests/validation/pure-k05-orphan-oom-v1915/`.
DAIMOS design:
`archived historical report (V1915)`.
Original physical evidence:
`$TMPDIR/daimos-k05-orphan-oom-v1915-physical-v4/`.

**K05 OPEN:** this establishes requester-only capacity OOM
without corruption of a foreign-held child, but not general
fragmentation/compaction MM refusal, descriptor exhaustion,
every PI6/allocation interleaving or cross-platform release.
No production C/ASM, fixed RAM/IMAGE/BSS or default policy
change. K06-K09 OPEN; RAW PURE and mode3 remain OFF.

## K05 Parent Exit

### PDP-6 K05 v1910: genuine parent EXIT with an unrepaired FULL child

Date: 2026-11-24. **Original 48K PDP-6 physical PASS (scoped).**

The optional RAW PURE recovery remains quarantined when its
original complete temporary PROCESS target is foreign-owned.
Previous v1906-v1909 tests proved its exact target-base escrow,
genuine user TERM refusal, capped pending retries and one real
PCLK PI6. The next ownership question is whether the parent
can exit normally without falsely tearing down that child.

The v1910 guest reuses the original five-child compressed
TSFS/BRK/PIPE/RUN workload with one **test-only parent USER APR
EXIT gate**; KCORE and PURE are unchanged. Original first
PACKED source `mm_free` actually returns -5. Only the provisional
target's MM metadata is test-corrupted owner3->owner2, leaving
its geometry, type, base and pins intact. A real original parent
TERM(3) syscall is refused (`TR`). The controller then opens
gate `135401` and the parent prints `E` and executes original
`dsys_exit(0)` from user mode; no kernel response or MM return
is fabricated.

Original fixed KCORE stops at `proc_exit_current=013655`,
native `proc_finish_slot_owner_v932=012610` on permanent slot0,
and `proc_idle_loop=017552`. Original parent slot1 descriptor
`045703` changes `045761400001` -> `045761600001` -> `0`,
proving the parent really finalizes rather than merely reports
an EXIT request.

The actual MM extent count decreases **18 -> 16**, removing
exactly these original parent resources:

| Resource | Physical span (octal) | Owner |
| --- | --- | --- |
| KERNEL_DYNAMIC u-area | `045761..046371` | `01001` |
| PROCESS APR | `130000..140000` | `1` |

There is NO other MM deletion or insertion. In particular the
authoritative child PACKED RAW `111200..120000` owner3 and the
unreleased temporary PROCESS target `120000..130000` foreign
owner2, both pin0, remain exact. Original child metadata at
`045711` changes `047017600401` -> `047017600001`: proper
parent1 -> parent0 orphan adoption with TRANSITION still held,
VMbase0 and unchanged original private executive CTX_PC
`340000016704`, FDCTL `000000004010`, and uarea word067
target escrow `040000120000`.

One actual post-EXIT clock PI6 enters original fixed KCORE
`proc_sched_pi_tick=017225` with hardware-saved word
`340000017562`, returning into the original slot0 idle
loop. MM16, ROOT, original RAW and target extents, transition,
escrow and saved executive context remain unchanged. The
simulator is then stopped by the **operator**: it is not a
native guest HALT or cleanup of the unresolved child.

The focused read-only source-linked physical audit passes,
including the real user syscall, parent EXIT/finalizer
breakpoints, exactly two freed MM extents, orphan reparenting,
saved child state and original PI6. Three targeted physical
unsafe mutants independently reject a missing slot0 finalizer,
premature child transition clearance and lost child escrow.
No broad repeated fault matrix is needed with unchanged KCORE.

Two discarded test-only launches are NOT acceptance evidence:
the first used an illegal simulator port above 65535; the
second used an incomplete guest build interrupted before its
compressed `/SYSTEM/COMP` TSFS media hook, and the user correctly
reported `!3` before any child workload. The corrected test
requires all three actual compressed TSFS members and `tsfscheck`
PASS before launching. Neither discarded trace is a kernel bug.

Source-built SHA256:

- Fixed KCORE `a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`
- Optional PURE `09f65d0ca272986b462c63580eae3c4006490004cd060529ce40f10a55949351`
- Test-only parent USER DXR `6204b31ec342a1fd406f64952ba74bbe4af442837d7ff587d13fef3e997d7338`
- Accepted physical transcript `262998e8a03dcad8b96247dd6761661cd5a8668226e0dd6db6332ea94bc10a70`

No production C/ASM, KCORE/PURE image, BSS, process storage or
default policy changed. Testkit:
`daimos-testkit/tests/validation/pure-k05-parent-exit-v1910/`.
DAIMOS design:
`archived historical report (V1910)`.
Accepted physical evidence:
`$TMPDIR/daimos-k05-parent-exit-v1910-physical-v3/`.

**K05 remains OPEN** for the live unrecoverable child's terminal
cleanup. Parent exit safely releases **its own** resources,
not the foreign MM claim. Other PI6/allocator ambiguities
remain; K06-K09 OPEN, RAW PURE/mode3 default OFF.

## K05 Permanent Orphan

### PDP-6 K05 v1913: permanent last-orphan quarantine without MM owner repair

Date: 2026-11-24. **Scoped original PDP-6 48K physical PASS.**

#### Terminal question

The v1912 regression proved the final original child can resume
its private executive continuation and reach a genuine normal
guest HALT **after** the artificial foreign MM owner is corrected.
v1913 tests the opposite ordering: the exact foreign-owner
ambiguity is NEVER reconciled during this run. Once the parent
and all other children exit, the final TRANSITION-held child
still has a retained authoritative PACKED RAW source, a
foreign-claimed provisional PROCESS target, and a live saved
executive stack. Freeing any of these speculatively could
destroy the only legal continuation or reassign unknown memory.

The existing fail-closed policy must therefore preserve this
child as LIVE despite there being no runnable user APR. The
machine must remain in bounded slot0 recovery/idle, not enter
normal last-process HALT, until trustworthy MM reconciliation
actually becomes possible. This is resource retention, not
automatic recovery from permanently incorrect metadata.

#### Source and original 48K physical evidence

The test uses exact original v1910 source-built 48K five-child
compressed TSFS guest, byte-identical fixed KCORE and optional
PURE MRES. The complete original v1911 sequence runs first:
genuine PACKED-source `mm_free=-5`, test-only target owner3 ->
foreign owner2, native parent TERM refusal, real parent EXIT,
distinct healthy child slots4/5/6 EXIT, only child3 still live
with MM10, three capped native slot0 retries, and original
post-parent and last-orphan PI6. The entire pre-extension
trace passes the independent strict v1911 oracle again.

v1913 then runs **12 additional original slot0 native**
`proc_finish_service_v881=013065` calls with distinct original
`proc_idle_loop=017552` returns after EVERY call. The
physical original PCLK values increase exactly `01000` octal
ticks (512 decimal) between native retry entries, from
`027342` at new retry1 through `042342` at retry12, and
also from v1911 retry3 to v1913 retry1. Original shared
pending remains set and its backoff stays capped at `01000`.

Two MORE real PCLK PI6 enter original fixed-KCORE
`proc_sched_pi_tick=017225` after additional retry6 and
retry12. The actual machine-saved PI6 words are
`340000017553` and `340000017564`, each interrupting the
genuine slot0 idle code. Counting original v1911's two
PI6 checkpoints, the full run observes FOUR genuine PI6s
while following the original parent/last-orphan lifecycle.

| Still-live resource | Original physical state throughout |
| --- | --- |
| MM extent table | Exactly 10 records, unchanged across all extra retry entries, idle returns, PI6 |
| RAW PACKED source | `111200..120000`, owner3, pin0 |
| Provisional full PROCESS target | `120000..130000`, foreign owner2, pin0, compacted MM metadata `024707` |
| Sole child process descriptor | `047017600001`, parent0, TRANSITION, VMbase0 |
| Saved executive continuation | CTX_PC `340000016704`, FDCTL `000000004010` |
| Target-base escrow | Existing uarea word067 `040000120000` |
| Live process bounds | `proc_high_slot=4`, current slot0, every other user slot FREE |
| ROOT | Unchanged throughout |

There is no controller owner-repair deposit after the original
injection, no synthetic MM return, no forced FINALIZE, no
TRANSITION unlock and NO normal or diagnostic guest HALT.
The simulator exits only by its operator command after the
last original physical PI6 evidence has been collected.

Original assembler policy was also reviewed: the non-sleeping
`proc_finish_service_v881` keeps a pending failure marker and
reports true last-user completion only after a successful
release; `proc_has_live_user` treats a still-live TRANSITION
descriptor as active. `proc_idle_loop` can jump to
`proc_exit_halt` only on a genuinely completed last-user
cleanup. **No runnable user** is not equivalent to **no live
user**. There is no new fixed memory table or additional
per-process field to carry this policy.

Four independently executed forged physical trace controls
reject false owner correction, premature transition-clear,
missing target escrow and false 512-tick clock intervals.
FIFTEEN genuinely clock-separated capped last-orphan retries
are now physically observed across v1911 and v1913. This
is bounded evidence, not a mathematical proof of indefinite
uptime or all 18-bit timer-counter wrap boundaries.

Accepted normalized original physical SHA256:
`88867609a4329cd0a352f9681a3c59e34afe24b557ed20c3354d84918a0b7529`.
Source-linked simulator controller SHA256:
`677886f622428b6f579a09391cd8219a8a0fc29e0c2f32b49dae824fd4bb7486`.
Fixed original KCORE SHA256:
`a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`.
Original optional PURE SHA256:
`09f65d0ca272986b462c63580eae3c4006490004cd060529ce40f10a55949351`.

Testkit:
`daimos-testkit/tests/validation/pure-k05-permanent-orphan-v1913/`.
DAIMOS in-tree design:
`archived historical report (V1913)`.
Accepted physical evidence:
`$TMPDIR/daimos-k05-permanent-orphan-v1913-physical-v1/`.

**K05 remains OPEN.** This test supports the safe conservative
policy while an MM owner remains unresolved, but does not make
permanent foreign ownership safely reclaimable or prove
unbounded execution. Remaining allocator/PI6/wrap/platform
cases need separate evidence. K06-K09 OPEN. No production
C/ASM, fixed RAM, KCORE/PURE IMAGE, BSS or feature default
changed; RAW PURE and mode3 remain disabled by default.

## K05 Terminal Dual Owner

### PDP-6 K05 v1900: exact two-owner RAW PURE terminal cleanup

**Historical policy:** v1920 supersedes direct dual-owner terminal
release. The current contract requires deferred ownership reconciliation
before terminal destruction; see PURE-K06-TERMINAL-IDENTITY-V1920.MD.
The results below describe the original v1900 source, not current
production acceptance.

Date: 2026-11-23. Scoped **original PDP-6 native terminal/MM/
FINALIZE+PREVM integration PASS**. The production source correction
is entirely in the opt-in removable PURE terminal MRES. K05-K09
remain OPEN; RAW PURE and mode3 OFF by default.

#### Defect discovered in original terminal code

An interrupted or failed original FULL restore can leave TWO
authoritative physical MM descriptors for one process slot:
the PACKED RAW mutable suffix and a complete temporary PROCESS
APR allocated for the unsuccessful restore. The original v1609
RAW terminal leaf accepts a single PACKED descriptor only and
thus refused such teardown forever even after all external pins
were released. The actual original PDP-6 native VM/terminal
guest reproduced the exact valid two-owner failure before the
correction at octal assertion `000000001001`.

The original source-free refusal v1895 and target-free refusal
v1896 physical experiments separately proved these retained
two-owner states can arise from actual allocator outcomes, not
merely testkit constructions. The normal finalizer must not
discard the authoritative PACKED owner, bypass native pin
validation, publish RESIDENT or reuse the process slot while
either extent remains uncertain.

#### Correction, no new persistent metadata

Only `system/kernel/proc/proc_pure_packed_detach_v1609.s`
changes. Existing terminal preflight continues to check exact
PACKED storage mode, TRANSITION, stable u-area, saved executable
backing identity, absent live VM APR and original 02000-octal
APR alignment. Its native MM owner scan now executes with the
global PI gate disabled through BOTH possible free calls and
checked result publication. It accepts ONE exact unpinned
PACKED RAW suffix, plus optionally ONE complete, aligned,
unpinned PROCESS target of original logical APR length.

Original MM count must be positive, within permanent descriptor
capacity 136 decimal and within the actual runtime
`mm_extent_capacity`. Duplicate, extra, malformed, truncated,
overpinned or reserved process-MM ownership is refused before
any release. MODULE and KERNEL_DYNAMIC keep their independent
owner namespaces. No new process field, registry or resident
MM descriptor has been introduced.

The provisional PROCESS target is retired FIRST with the real
native `mm_free(PROCESS)`. An actual refusal keeps the last
PACKED RAW source intact. If target deletion committed despite
an error reply, the existing PREVM retry later finds the sole
authoritative PACKED owner and safely continues. Next, the
native `mm_free(PACKED_PROCESS)` releases the source. If this
last deletion committed but reported a false error, a second
PI-excluded scan must prove the original source base is absent
and no unexpected slot-owned PROCESS or PACKED extent survives
before publishing RESIDENT. A true refusal or uncertain owner
retains PACKED mode and original backing for finalizer retry.

The existing idle-stack `FINALIZE+PREVM` retries and shared
exponential backoff remain unchanged. There is no sleeping
operation, new resident kernel state or unconditional MM scrub.

#### Measured memory effects

| Region | Original v1899 | Corrected v1900 | Difference |
|---|---:|---:|---:|
| Permanent fixed KCORE | unchanged | unchanged | 0 words |
| PURE terminal text | 90 words | 156 words | +66 |
| Installed opt-in PURE MRES | 2071 words | 2137 words | +66 |
| New permanent BSS/process/MM fields | 0 | 0 | 0 |

Unchanged fixed-KCORE DXR SHA256:
`33bf700218a73fefcb36ebb1f1d835c1817f3a291a642898ccb3cbd5d9039d8b`.
Original optional PURE MRES DXR SHA256:
`a0fb25c51cf1c57f4bc70ca1dc83d8b9ea39b1ac3ddb3bba7b9ffcea17e5b3fd`.
Rebuilt optional PURE MRES DXR SHA256:
`09bcb71e4cbb172222f6389153c27293353fdaf6d3210eeef4630ed06de934f2`.
The original reclaim JRST confirms physical installed PURE base
`032417` octal on the updated real 48K PDP-6.

#### Actual tests and limits

The first native fixture source-links the ACTUAL PDP-6 terminal,
actual VM-destroy instructions, compiled KCORE swap detach and
storage-mode machine code. A testkit allocator fixture drives
exact two-owner successful release, repeated source/target
pin refusal and recovery, malformed/duplicate/foreign owner
cases, genuine native-free refusal and retry, and falsely lost
success replies. FOUR separately executed unsafe terminal ASM
mutants are rejected at exact octal assertion results `001103`,
`001203`, `001305` and `001714`.

A second stronger native fixture links the ORIGINAL PDP-6
allocator `mm_pin`, `mm_unpin`, `mm_free`, `mm_delete` and
`mm_find_base`, real VM teardown, original process finalizer
and `proc_finish_service_v881` idle-stack PREVM retry/backoff,
with BOTH slot-owned extents. The first true source pin refuses
teardown; PREVM remains marked after original idle retry.
Native unpin releases that source; the original allocator
deletes both extents. The real finalizer then completes VM_NONE,
u-area release and zombie publication, without repeated VM
release or double-free. The historical v1609, v1680, v1681
terminal native suites and v1855 FULL native tests also pass.

The full-system 48K test links the updated MRES with unchanged
fixed KCORE and preserves the original five-child ROOT/secondary
DTC3 compressed guest, including independent user parent HBs.
Its real physical original `mm_free(PACKED)` -5/persistent pin
path **PASSes** original PURE FULL fail-closed compatibility:
MM count18 with authoritative RAW PACKED `111200..120000` pin1
and temporary full PROCESS `120000..130000` pin0 remain through
actual native source free refusal, original FULL service and
TWO new parent HBs. Slot3 retains TRANSITION/VMbase0, MM and
selected TSFS ROOT remain unchanged and actual PCLK advances
`021574` -> `021674` octal between parent user HBs.

The installed PURE MRES grows by 66 words without changing fixed
KCORE, so the original dynamic `proc_table` moves from `044712`
to **`045014`** octal. Physical runtime pointer and actual slot3
meta `045025=046133600401`/VM `045026=010000000000` are checked
at all snapshots, not presumed to remain at old lowcore addresses.
Independent physical acceptance and TEN executed unsafe physical
owner/pin/process/PCLK/user transcript controls PASS. All seven
earlier v1893-v1899 physical cases also re-PASS independent audits
and their 74 executed unsafe transcript negatives.

Original normalized v1900 physical PDP-6 trace SHA256:
`91d9cacd28c8f6de77640340f30a431e6e74f23959eabc411fcdcc033aa45a55`.

One test-only late relink regenerated the base TSFS tapes and
temporarily omitted compressed `/SYSTEM/COMP` (real guest `!3`).
Restoring the exact compressed test root tapes after linking
resolved that test setup error with both kernel binaries
unchanged. The accepted physical preflight checks the actual
root tapes and the REAL updated process table pointer.

This work does **NOT** yet prove real
physical foreign SIGTERM or EXIT on the still-quarantined
two-owner child followed by a real PI6-scheduled idle finalizer
and eventual pin release. That remains a separate K05 gate.

Executable versioned testkit:
`tests/validation/pure-k05-terminal-dual-owner-v1900/`.
DAIMOS design:
`archived historical report (V1900)`.
The accepted 48K original physical evidence is in the versioned
`$TMPDIR/daimos-k05-terminal-physical-v1900-real-v3/` run.

K05-K09 remain OPEN. RAW PURE/mode3 stay disabled by default.

**v1901 physical safety follow-up (2026-11-23):** A real user
`SYS_PROCCTL_EVENT_PID`/`SYS_EVENT_TERM` sent AFTER original
dual-owner source `mm_free(PACKED)` refusal is correctly refused:
slot3 still holds TRANSITION, VMbase0, and original saved
executive `CTX_PC=340000016664` with the USER-return bit CLEAR.
Forcing foreign finalization would free its live private stack.
The next step must reconcile the provisional PROCESS owner
from a safe slot-0 context after pins release, preserving the
executive continuation, not bypass the event guard. NINETEEN
executed unsafe physical controls PASS. See
`KERNEL/PURE-TERMINAL-LIFECYCLE.MD#k05-transition-term`.

## K05 Terminal Reconcile

### PDP-6 K05 v1912: late foreign-owner repair and genuine last-user HALT

Date: 2026-11-24. **Scoped original 48K PDP-6 physical PASS.**

#### Lifecycle boundary

The v1906-v1911 K05 tests show why an uncertain FULL target
must retain a private executive continuation under TRANSITION,
including after parent EXIT and ordinary sibling cleanup. The
last-user v1911 result was intentionally operator-stopped with
the quarantined orphan live after three real slot0 retries
and a genuine PCLK PI6. The outstanding question tested in
v1912 is whether the ORIGINAL kernel can then safely reach
normal terminal shutdown if the exact original foreign-owner
uncertainty is eventually resolved, with no forced FINALIZE,
synthetic syscall return, or discarded live executive stack.

v1912 reuses byte-identical v1910/v1911 five-child compressed
TSFS guest, original 48K KCORE and optional PURE MRES. Initial
native PACKED source `mm_free` genuinely returns -5. The
original provisional PROCESS target is test-retagged owner3
-> foreign owner2, original TERM(3) is genuinely refused, and
the parent/other healthy children really EXIT. Only slot3
remains live; MM10, three capped recovery retries each `01000`
octal PCLK ticks apart, and a real idle-loop PI6 are observed.
The entire pre-repair portion PASSes the independent v1911
source-linked positive physical oracle.

#### Physical MM metadata compaction

The original test fault was injected at MM owner word
`024725`. By the time the normal children EXIT, the original
MM extent array has compacted. The exact still-live original
temporary full PROCESS target `120000..130000` owner2, pin0,
is now active at **MM owner word `024707`**, with authoritative
PACKED RAW `111200..120000` still owned by slot3. The controller
derives this new index by exact geometry/type/owner/pin from
the independently accepted original MM10 v1911 physical
table, then confirms owner2 immediately before the correction.

The valid v1912/v3 controller performs only one test-only
deposit `024707` owner2 -> owner3. This merely reverses the
artificial fault, and is NOT an automatic kernel repair path.
An initial v1912/v2 controller erroneously reused old
`024725` after compaction; that word was then an inactive
owner4 field. The invalid simulation was terminated and its
evidence rejected. The addressing error was fixed in the
test controller, with no production kernel source change.

#### Original recovery and final halt

| Genuine PDP-6 event | Observed physical result |
| --- | --- |
| Original native `mm_free(PROCESS)` | Call `033420`, return `033421` **AC1=0**, exact provisional target freed, MM10 -> MM9 |
| Original TRANSITION clear | Code `033456` runs after free; escrow u[067] `040000120000` -> zero, RAW source retained |
| Second original FULL source free | Native PACKED source `mm_free` return at `036175` **AC1=0**; RAW `111200..120000` freed |
| Second FULL completed | Original service return `033737` **AC1=0**, slot3 `047017400001` RESIDENT, VMbase `130000`, TRANSITION clear, MM9 |
| Genuine final user EXIT | Child emits `w` following its pipe read, enters `proc_exit_current=013655` with current slot3 |
| Original last-user HALT | Actual hardware HALT PC `000000`, final MM6, high slot1, slot3 descriptor FREE, no residual slot3 PROCESS/PACKED MM owner |

At every observed stage, ROOT remains original and no
unrelated memory is reclaimed. Original finalization is
performed by KCORE on the permanent slot0 stack after the
restored child invokes its own genuine user-mode EXIT.
This is the original PDP-6 HALT instruction, not an operator
EXIT or fabricated monitor message.

The strict physical audit checks original KCORE/PURE hashes,
the unique live target after MM compaction, exact MM/ROOT
ownership across target free and second FULL, actual native
AC1 results, escrow retirement only AFTER lawful target free,
the final child EXIT and true last-user HALT. FOUR narrowly
targeted negative physical mutants all reject: a failed
owner repair disguised as successful, a forged native
target-free reply, premature TRANSITION clearance and an
incorrect final MM count. The entire pre-repair v1911
positive oracle also re-PASSes on the same physical run.

Accepted physical normalized SHA256:
`d4e4c884b00eb61f455587e60cd8d19033dfbcb220160bf21f4584a51045de96`.
Source-linked simulator controller SHA256:
`0ab39813f75552eb623171899ca56b64dbe10d979ce12d40d407da01fec1b26e`.
Fixed original KCORE SHA256:
`a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`.
Optional PURE SHA256:
`09f65d0ca272986b462c63580eae3c4006490004cd060529ce40f10a55949351`.

Testkit:
`daimos-testkit/tests/validation/pure-k05-terminal-reconcile-v1912/`.
DAIMOS design: `archived historical report (V1912)`.
Original accepted physical evidence:
`$TMPDIR/daimos-k05-terminal-reconcile-v1912-physical-v3/`.

**No production C/ASM, fixed KCORE/PURE IMAGE, BSS, RAM, process
state, or feature defaults changed.** K05 remains OPEN for
permanently unknown-owner cleanup policy, other MM/PI6 and
allocator failures, and broader platform release. This proof
requires a trustworthy later ownership reconciliation; it
does NOT authorize speculative owner rewriting or destruction
of an irrecoverable child's private executive continuation.
K06-K09 OPEN; RAW PURE and mode3 remain default OFF.

## K05 Transition Term

### K05 v1901: real PDP-6 foreign TERM must not discard private executive context

Date: 2026-11-23. **Original full-system 48K PDP-6 physical PASS,
19 executed unsafe physical transcript controls correctly rejected.**
This is a completed, scoped event-lifetime safety proof, not
full K05 acceptance. Original fixed KCORE/PURE are unchanged
from accepted v1900 and RAW PURE/mode3 remain OFF by default.

#### Observed failure and original event policy

Original FULL restore can fail with one authoritative PACKED RAW
MM owner and one complete provisional PROCESS target allocated
to the same slot. The v1900 corrected removable terminal PURE
MRES can free both only from an authentic finalized process
cleanup context. Before that, `proc_event_apply` in permanent
KCORE refuses events to a slot with `PROC_TRANSITION` set;
`proc_finish_slot` also rejects a transition owner that has not
been legitimately marked FINALIZE. Those checks protect
in-flight private executive continuations, not just MM descriptors.

v1901 executed a REAL user-mode `SYS_PROCCTL_EVENT_PID` /
`SYS_EVENT_TERM` request from the resident parent to child slot3
AFTER its original native `mm_free(PACKED)` had genuinely
refused with `MM_ERR_BUSY=-5`, preserving both original owners.
The original user dispatcher returned failure (`TR` printed
through two original user writechar calls). The process was
not killed; no FINALIZE was invented, no MM extent was freed,
and the resident parent continued normally.

#### Why the rejection is necessary here

Actual physically saved original slot3 descriptor and context:

| Word | Physical octal address | Original octal value |
|---|---|---|
| Process table pointer | `024615` | `000000045014` |
| Slot3 metadata | `045025` | `046133600401` |
| Slot3 VM | `045026` | `010000000000` |
| Slot3 saved `CTX_PC` | `046153` | `340000016664` |
| Slot3 FDCTL | `046157` | `000000004010` |
| Slot3 FINALIZE | `046222` | `000000000000` |
| PACKED RAW MM source | `024703` | `000014000003` |
| PROCESS scratch target | `024705` | `000001000003` |

The slot3 saved `CTX_PC` has its original user-return bit
`010000` CLEAR in the left half. It therefore still owns a
private **executive continuation**. A foreign TERM that forcibly
calls VM/u-area release would deallocate memory required by
that continuation and is unsafe. Slot3 has TRANSITION set
and VMbase ZERO. MM extent count stays 18, including original
PACKED `111200..120000` pin1 and temporary complete PROCESS
`120000..130000` pin0. No synthetic mode or allocator result
was used to prove this. The real parent remains current slot1;
original PCLK increases `022015` -> `022115` across two new
post-fault user HBs and TERM.

#### Controlled source-built physical method

The test-only five-child original ROOT/secondary DTC3,
RUN/BRK/PIPE parent guest adds one C89-compatible `dsys_procctl`
call. An exploratory initial user fixture mistakenly delivered
TERM BEFORE the original FULL fault (`HBTA`); that run is
REJECTED. The corrected fixture compiles a **test-only user
variable** `volatile kword_t v1901_term_gate`, mapped from the
original linked user DXR at logical octal `005265`. Its actual
resident parent base `130000` yields physical `135265`.

The physical controller first validates the FULL native -5,
the owner table, slot3 TRANSITION and the first independent
resident-parent HB. It then examines test-only USER word
`135265` as zero, deposits only `012345670123` into that
one USER word, and resumes the actual guest. The parent C code
performs the original SYS_PROCCTL native call ONCE and prints
`TR` if the kernel refused it. The controller does not alter
kernel memory, user syscall result, physical MM ownership,
slot3 metadata or native return PCs. This prevents a premature
event from being mistaken for a quarantined-child terminal case.

The original normalized 48K PDP-6 physical transcript SHA256:
`ce5460ee0b43593eeb158b60f11df7dd7336918e9ad0977d9afc7677ae8bc251`.
Production fixed KCORE SHA256:
`33bf700218a73fefcb36ebb1f1d835c1817f3a291a642898ccb3cbd5d9039d8b`.
Optional v1900 corrected PURE MRES SHA256:
`09bcb71e4cbb172222f6389153c27293353fdaf6d3210eeef4630ed06de934f2`.
Test-only modified user INIT DXR SHA256:
`e678526d30901f58308bf3d10bba0df0c8b0c648d75367fc32eaabca60f4ffd9`.

The v1901 read-only oracle reuses complete original v1895/v1900
physical MM/root/quarantine/PCLK checks. NINE independently
mutated physical TERM gate, result, MM owner, context and
finalizer transcript variants and TEN historical v1895 physical
negative controls all FAIL at their intended safety assertions
and are thus correctly rejected. All 19 controls PASS.

#### Remaining K05 path

The ordinary PURE single-owner retry verifier
`ppure_retryable_v1612` cannot unlock an already failed FULL
with both same-slot source and scratch target present. Even
after an external pin is released, TRANSITION remains held,
so the original private executive continuation cannot resume.

The next fix should add a **bounded exact-owner rollback and
reconciliation path from a safe slot-0 context**, retaining
the authoritative PACKED source and all private context while
it genuinely frees the temporary PROCESS allocation. Only
after it proves a valid original single-owner state should it
release TRANSITION and allow the normal process-owned return,
fatal event and VM/finalizer paths. Do not bypass the foreign
event TRANSITION guard, forge FINALIZE or free an unverified
private executive stack. This recovery, fatal delivery and
subsequent original parent WAIT/HALT remain OPEN.

Versioned tests:
`daimos-testkit/tests/validation/pure-k05-transition-term-v1901/`.
Production design analysis:
`archived historical report (V1901)`.
Accepted physical evidence:
`$TMPDIR/daimos-k05-transition-term-v1901-physical-gated/`.

**v1902 physical follow-up:** the missing bounded slot-0
dual-owner rollback is now implemented. On the original 48K
PDP-6, a real source-free -5 retains both MM owners; after
the external pin is released, the native idle service frees
only the provisional PROCESS target (MM18 -> MM17), clears
TRANSITION, and the scheduler enters a new FULL retry (MM18).
The original private u-area remains unchanged. This is scoped
recovery, not proof of final FULL commit or WAIT/HALT. See
`KERNEL/PURE-OWNER-RECOVERY.MD#k05-reconcile`.

## Terminal Backend

### v1666: split PDP-6 terminal release into selected memory MRES

Date: 2026-11-18. Parent DAIMOS v1665:
`08a31f16c1c5a7793e8bc59995efaed238954f31`.

#### Why a boot-selected terminal release

v1665 makes KINIT select one memory-management service from the
actual root controller class and positively validated BACKSTORE
capacity. Still, the fixed `proc_swap_detach()` had interpreted
disk swap blocks itself and linked a separate RAW PURE MM-owner
scanner, wasting KCORE words on systems that could only use one
backend. v1666 eliminates that dual permanent implementation.

The fixed `proc_swap_entry_v481.s` adds one default-refusing
`proc_swap_term_v1666` JRST alongside the existing installed
`proc_swap_reclaim` and `proc_swap_service_one` entries. KINIT
patches the third entry exactly once, from the same MRES as the
other two. The disk MRES exports its terminal at index 7, PURE
at index 2. KCORE's common `proc_swap_detach()` checks mode0;
if already RESIDENT it can complete metadata cleanup without
calling any backend. For nonresident modes it requires successful
`proc_swap_term_v1666(slot, descriptor, saved_record)` before
clearing the swap record, stable u-area backing and mount-staging
credential bits. Refused release leaves those fields unchanged.
An uninstalled MRES returns -1 for any nonresident release.

#### The two independently owned implementations

Disk swap MRES now includes original PDP-6 ASM leaf
`proc_swap_mres_terminal_v1666`. It requires exact mode1,
zero process APR, nonzero exact disk block length and sufficient
accounted swap blocks. It calls original `backstore_free`
without requiring new allocation to remain enabled. Only when
the backing allocation is successfully released does it reduce
the used-block count and publish mode1->mode0. An impossible
post-free publication mismatch remains a fatal invariant, not a
second fallible free or guessed recovery.

PURE MRES now contains the exact RAW PACKED_PROCESS owner release
originally named `pdp6_pure_detach_v1609`, formerly part of fixed
KCORE's `proc_swap.s`. It continues to validate TRANSITION,
the stable u-area and saved executable identity, absent APR,
valid PURE suffix size, exactly one unpinned process-owned MM
extent and original MM-free success. v1666 adds exact mode2
verification BEFORE attempting the free, so a corrupt mode
cannot retire the wrong kind of owner. This module knows no
disk-block allocation details and uses no extra per-process word.

The fixed KCORE still refuses compressed mode3 in
`vm_space_destroy`; the staged v1659..v1664 bitmap compressor,
commit and FULL APR restore remain unlinked. The v1609 RAW
terminal is not a compressed terminal dispatcher. A subsequent
PURE-only integration must add mode3 release/restore inside PURE
MRES before admission becomes possible. The disk MRES should
remain completely unaware of bitmap ownership.

#### Measured net RAM change against accepted v1665

| Source-built profile | Fixed KCORE saving | Installed MRES growth | Net permanent saving |
| --- | ---: | ---: | ---: |
| KCC FULL, DISK | 114 words | 42 words | **72 words** |
| KCC FULL, PURE | 114 words | 90 words | **24 words** |
| GCC lowmem TSFS, PURE | 111 words | 90 words | **21 words** |

KCC FULL `__kcore_low_end` changes octal 024535->024353.
KCC DISK MRES goes 1,795->1,837 resident words (128 BSS
unchanged), PURE MRES 2,217->2,307 resident words (zero BSS).
The KCC FULL ROOT=auto KINIT end grows from octal 140154 to
140230 (44 transient words); unused candidates still occupy
transient KINIT input, but only the selected MRES is installed.

GCC lowmem fixed bound changes octal 024255->024076. GCC PURE
MRES increases from 1,773 to 1,863 resident words. These are
linked-size comparisons from corresponding accepted source-built
v1665 images; not reductions in measured physical high-water or
process RAM consumption. Dedicated swapless-only candidate
removal remains open.

#### Acceptance evidence

The testkit links the actual source KCORE `proc_swap_detach`
with the original source-extracted PDP-6 disk terminal assembler,
real storage-mode assembler and original `vm_space_destroy` leaf.
The native cases cover disk success/repeated detach, refused
free, zero/insufficient blocks, absent record, wrong mode2/mode3,
still-mapped APR, SIDL staged mount, and RESIDENT bypass. Native
tests also use the actual default-refusing KCORE JRST without
an installed MRES, ensuring mode1 cannot be silently discarded.
Both independently executed unsafe source mutations (uninstalled
terminal falsely succeeds; disk terminal ignores live APR) are
rejected by the native PDP-6 oracle. The historical v1609 RAW
teardown and source mutation, v880/v957 disk host tests, v1613/
v1665 source-linked KINIT selector tests and v1659..v1664 staged
bitmap/FULL restore native tests all PASS.

The actual source-built 64K PDP-6 with GCC lowmem TSFS on three
DECtapes, no attached auxiliary disk/drum backing and PURE
opt-in, reaches `MEM 64 K`, `DTC OK`, `PURE LOADED` and `INIT V1`
without a root or INIT failure. KCC FULL ROOT=auto image links
with both candidates and the single fixed terminal trampoline;
the fixed KCORE map contains `proc_swap_term_v1666` but NOT
`pdp6_pure_detach_v1609`, which appears only in the PURE MRES
map. The disk terminal similarly appears only in the disk MRES.

#### Remaining acceptance gates

Mode3 compressed terminals/RUN/EXIT/WAIT and PI6 scheduler are
not yet live; integrating them must remain isolated to PURE MRES.
Full 48K/64K physical peak and net memory accounting, a dedicated
swapless-only TSFS image without disk candidate, and strict 32K
physical acceptance are open. PURE default OFF, mode3 disabled.
