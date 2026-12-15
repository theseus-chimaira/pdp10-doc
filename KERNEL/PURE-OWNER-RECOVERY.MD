# Pure Owner Recovery

Historical source-linked and physical PDP-6 qualification reports. The recorded
results, build identities, and limitations refer to their original experiments,
not to a fresh replay or an alternative current implementation. Current native
media and lifecycle contracts are in DECTAPE.MD and SWAPLESS-MEMORY.MD.

## K05 Foreign Target

### PDP-6 RAW PURE K05 v1906: exact failed FULL target identity escrow

Date: 2026-11-24. **Original 48K PDP-6 defect reproduced (v1905),
corrected native and full-system physical acceptance PASS (v1906)**.
K05-K09 remain OPEN and RAW PURE/mode3 stay default OFF.

#### Why an MM owner count alone cannot prove completed rollback

A failed FULL restoration can retain two original MM extents:
the authoritative PACKED RAW source and the complete but still
uncommitted PROCESS destination. Both must remain owned through
the original saved private executive continuation while
TRANSITION is held. v1902 introduced bounded idle recovery of
that exact pair, freeing the provisional full target without
destroying the original RAW source or saved stack.

The old recovery counted descriptors under the original child
slot, but did not retain the original full target address. The
native v1902 test had intentionally treated an extent now
assigned to another process as unrelated. In fact, that is
ambiguous: it might be genuinely unrelated, or it might be the
same unfreed scratch target with an incorrect owner field.

The original 48K v1905 physical test demonstrates the latter:
after an actual `mm_free(PACKED)` -5, test-only corruption of
the full target at MM metadata `024725` owner3 -> owner2
left the same physical PROCESS target at `120000..130000`,
MM count18. The original recovery nevertheless cleared slot3
TRANSITION with the saved executive stack still live and the
temporary full allocation physically present. This is an
unsafe premature unlock, not successful target deletion.
Actual v1905 defect trace SHA256:
`660ca0198938bc52cb1a4496f00116d78e390e58905e94062b157c074db70ba1`.

#### Corrected v1906 ownership proof

When the optional PURE MRES first detects an exact failed FULL
RAW+PROCESS pair and arms original slot0 idle recovery, it
stores the original provisional PROCESS target physical base
in the 18-bit right half of the **existing** u-area word 067.
The existing high-half bit32 nonresident swap-retry tag remains
armed. That right half ordinarily contains a swap retry clock
epoch, but while a RAW FULL is TRANSITION-held it instead
escrows the full target address; the scheduler does not dispatch
TRANSITION-held owners. No extra process table/u-area or fixed
resident kernel storage is introduced.

The PI-atomic recovery verifies the saved target address,
alignment, full words and authoritative RAW ownership. A
surviving same-slot provisional target is eligible for actual
`mm_free(PROCESS)` only at the escrowed address and exact size,
type, owner and pin0. After MM free, regardless of a lost or
failed return code, the kernel rescans the ENTIRE physical MM
table: even a foreign-owned or wrongly typed extent partially
overlapping the original full target prevents TRANSITION
clearance. The original RAW source remains untouched; no
foreign extent may be freed or retagged by slot0 recovery.

Only when the entire target is provably absent and the sole
authoritative RAW source remains unpinned may the existing
u-area recovery tag be retired and TRANSITION cleared. If
owner metadata is genuinely ambiguous, this intentionally
chooses continued quarantine over fabricated progress.

#### Original source-built 48K PDP-6 acceptance

With current source-built KCORE/PURE and the original five-child
compressed TSFS/BRK/PIPE workload, native first source free
returns -5 at `036175`. After release of the external source
pin, the test controller changes only original target MM owner
at `024725` from slot3 to foreign slot2; exact target range,
type1, pin0 and size are unchanged, and original MM count18.

At three independent parent user heartbeats the entire original
MM extent set is identical to the foreign-claimed snapshot:
RAW source `111200..120000` pin0, full PROCESS target
`120000..130000` owner2 pin0, unrelated parent intact.
Slot3 keeps TRANSITION/VMbase0, its saved CTX_PC/FDCTL and
backing. Physical u[067] at `047106` is `040000120000`,
encoding the original full target base `120000`. Hardware
PCLK advances `024625`,`024725`,`025025` octal; shared
bounded backoff stays armed, intervals `0100`,`0200`,`0200`.

The controller next **repairs its own deliberately corrupt
MM owner metadata** by returning the one target at `024725`
from owner2 to original owner3. This is a test-only operator
repair, not automatic MM foreign-owner correction. The real
native target `mm_free(PROCESS)` at `033420` then returns 0,
removing the target (MM18 -> MM17). Original transition clear
at `033456` executes only after the original target is absent;
u[067] escrow is retired. The next original FULL source free
at `036175` returns 0, publishing RESIDENT at physical `120000`.
All five children complete typed EXIT/WAIT, parent Z and real
PDP-6 HALT at PC0; MM8 at Z, MM6 at HALT, no residual child
PROCESS or PACKED allocation, original selected ROOT preserved.

The source-linked PDP-6 KCC native tests PASS genuine normal MM
free, pin refusal, lost successful free replies, wrong/missing
escrow, foreign target and partial overlap safety. The original
v1612 normal service and unsafe READY mutant suite re-PASS.
**16 independently corrupted full original physical transcript
controls** all reject, including premature TRANSITION clearance,
wrong escrow, false successful native free, early APR and missing
typed WAIT/HALT.

Exact evidence:

- Fixed KCORE SHA256:
  `a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`
- Corrected optional PURE MRES SHA256:
  `09f65d0ca272986b462c63580eae3c4006490004cd060529ce40f10a55949351`
- Accepted original fixed physical SHA256:
  `c22a45e4b89602b2edfbe2daa75c4294d7c4ffd828cf5094584e3f5d5832055a`
- Fixed KCORE IMAGE `024167`, BSS `000415`, byte-identical to
  v1903/v1904; optional PURE MRES IMAGE `004615` -> `004761`
  octal (+100 decimal words). No new persistent u-area/owner fields.

Testkit:
`daimos-testkit/tests/validation/pure-k05-foreign-target-v1905/`
and `daimos-testkit/tests/validation/pure-k05-foreign-target-v1906/`.
DAIMOS implementation report:
`archived historical report (V1906)`.
Accepted physical trace:
`$TMPDIR/daimos-k05-foreign-target-v1906-physical-v1/`.

**Remaining K05:** permanently inaccessible external pins and
foreign owners, uncertain allocator metadata, terminal teardown
and additional real PI6 interleavings. The v1906 correction is
safe quarantine and operator-repaired recovery, not a means to
forcefully reclaim unknown foreign allocations. K06-K09 remain
separately OPEN; PURE and mode3 remain OFF by default.

## K05 Full Commit

### PDP-6 RAW PURE K05 v1903: FULL retry to RESIDENT and typed WAIT

Date: 2026-11-24. **Scoped 48K physical PASS.** This document records
the original PDP-6 transaction completion after v1902's dual-owner
source-free refusal and autonomous slot-0 target rollback. It is not
RAW PURE production enablement, a mode3 result or K05-K09 closure.

#### Ownership and safe publication sequence

The initial source-built five-child TSFS/BRK/PIPE workload enters
an original FULL restore with both PACKED RAW source and provisional
PROCESS target pinned. One external test-only source descriptor pin
causes the real `mm_free(PACKED)` return at `036031` to be -5.
The process remains TRANSITION-held, VMbase0, with its original
private executive continuation, FDCTL and backing retained.

After the controller releases only that external test pin, the
permanent kernel's original slot-0 backoff invokes the optional
PURE reconciliation routine. The actual original native target
`mm_free(PROCESS)` at `033263` returns MM_OK=0 at `033264`;
MM occupancy drops 18 -> 17. The recovery verifies a sole RAW
source before clearing TRANSITION at `033313`. The saved CTX_PC
and FDCTL are unchanged through cleanup and independent parent
user heartbeat/PCLK progress continues.

Next, the scheduler retries the actual FULL, allocating a new
temporary target (MM17 -> 18). The second original `mm_free(PACKED)`
returns MM_OK=0 at `036031`; the original source is gone, and the
sole unpinned PROCESS target occupies `120000..130000` (MM18 -> 17).
The original service returns at `033574` with RESIDENT VMbase
`120000`, TRANSITION clear. This is a genuine committed APR,
not a fabricated READY_ONCE result.

A test-only gate in the original resident parent's USER APR at
`135335` remains zero throughout the transaction. Only afterward
the simulator sets it, allowing original parent execution to pass
from heartbeat into five typed WAIT checks. All five child output
markers `w`, parent `Z`, and actual PDP-6 HALT PC `000000` pass.
At `Z` there are 8 original MM extents; after HALT, 6;
no slot3 PROCESS/PACKED owner remains and the TSFS ROOT is unchanged.

#### Current compiler and breakpoint controller integrity

The installed GCC differs from the accepted v1902 compiler.
From unchanged DAIMOS source, the current KCORE DXR IMAGE is
`024167` octal (+2 words), permanent BSS `000415`, and optional
PURE MRES IMAGE `004615`. The installed PURE base is now `032453`,
the runtime process table `045534`, and slot3 u-area `046653`.
These are independently matched to real native linker relocations,
MM extent records and physical process-table pointers. No compiler
or assembler semantic regression is inferred from the size change.

The first candidate simulator trace was NOT accepted: bare SIMH
`nobreak` leaves previously installed breakpoints, which led to a
second FULL source-free CALL being confused with its RETURN.
v1903 uses explicit `nobreak all` at ten stage boundaries. A
separate wrong-address trace was also stopped rather than accepted.
The final source-matched original 48K physical run passes its
complete read-only owner/PC/ROOT/WAIT/HALT verifier and ten
independent unsafe physical transcript mutations all reject.

Production image SHA256:

- KCORE `a201a7fdcf481b436b06694e5dd55c9367036ebd9f64c630486f854b1a4f89be`
- PURE `55be5113d4d15fe5c4a44409dca22afd463c75f05f661b3f8f71451a057c577f`
- Accepted original physical trace `03a3763c12f1da7a8dc6297e8857639d46f64ed63fe5517ec7f2dc16552e3796`

Testkit:
`daimos-testkit/tests/validation/pure-k05-full-commit-v1903/`.
DAIMOS implementation report:
DAIMOS Git `1e657c319ba5c580e3fdf3fcb3feb9107dcee61d:design/kcore-k05-full-commit-v1903.md`.
Accepted scratch evidence:
`$TMPDIR/daimos-k05-full-commit-v1903-physical-v3/`.

**Remaining at this historical checkpoint:** permanent source pin,
foreign or uncertain MM owner, terminal failed-FULL cleanup, and
actual PI6 restore interleavings. Later K05-K09 functional closures
are recorded in DAIMOS KCORE.MD and TODO.MD. Mutable mode3 is retired.
RAW PURE remains OFF by default pending release/profile gates.

## K05 Persistent Source Pin

### PDP-6 K05 v1895: persistent native MM source-free refusal and parent progress

Date: 2026-11-23. **Scoped original 48K full-system physical PASS**.
K05-K09 OPEN. RAW PURE/mode3 remain OFF by default. No production
fixed KCORE or optional PURE MRES code/RAM growth.

#### Three authoritative source-free failure cases

The original v1839-v1855 PURE FULL transaction must never free
the last authoritative mutable suffix or publish an incomplete
PROCESS APR merely because `mm_free(PACKED)` reported failure.
The real original source-linked MM extents provide the only
authoritative decision:

* Sole exact unpinned full PROCESS successor: physical source
  deletion committed even if the reply is -5. Publish target.
  v1893 original physical PASS.
* Both exact original PACKED and PROCESS owners exist and BOTH are
  unpinned: source free genuinely refused; free only provisional
  target, preserve PACKED source. v1894 original physical PASS.
* Original source still pinned, with complete target unpinned:
  uncertain physical owners. **Do not release either owner or
  publish an APR.** v1895 original physical PASS with two new
  independent resident parent heartbeats.

This last case is distinct from v1890-v1892 target overpin: here
the genuine original `mm_free(PACKED)` itself executes and
returns its OWN `MM_ERR_BUSY=-5`, not a forged AC1 error, and
the external pin belongs to the PACKED RAW source.

#### Physically executed original PDP-6 FULL transaction

Use the original source-built fixed KCORE and removable PURE
MRES of v1855, unchanged. The original 48K user fixture uses
the accepted v1892 testkit-only INIT, preserving all original
five-child RUN/BRK/PIPE pressure, writable sentinel checks and
secondary compressed DTC3 backing; only the already-resident
parent emits repeated new user-mode `HB` after the normal `L`
pressure milestone instead of blocking in WAIT for the
deliberately quarantined child.

The original installed PURE base is physically measured from
the original KCORE reclaim JRST. Compiled source-linked FULL
DOBJ symbol/relocation entries and linked MRES instructions prove
the actual runtime call/return in original PDP-6 physical core
(octal):

* bounded original FULL loader entry `036202`;
* actual original PACKED-source `PUSHJ 17,mm_free` `035310`;
* original native `mm_free` return consumer `035311`;
* original FULL service return `033067`;
* original source metadata physical word `024703`.

The original FULL pinned checkpoint has 18 MM extents, including
slot3 RAW PACKED source `111200..120000` pin1 and provisional
full PROCESS `120000..130000` pin1, as well as separately
resident parent slot1 PROCESS `130000..140000` pin0. The loader
completes and both original transaction pins are successfully
removed. At original source-free entry, BOTH slot3 descriptors
are present pin0, and original source meta is
`024703: 000004000003`.

Only the private SIMH controller adds ONE external physical pin
at that exact native call boundary:

    024703: 000004000003 -> 000014000003

Original unmodified fixed-KCORE `mm_free` genuinely refuses the
pinned source, returning AC1 `777777777773` = `MM_ERR_BUSY=-5`.
The native MM table retains all 18 descriptors, including source
pin1 and target pin0. **Unlike v1894, the external source pin
is NEVER released.** The original v1839 zero-pin owner scan
cannot establish exact unpinned source/target pair, so it
correctly returns -5 at original FULL service `033067` without
freeing either reservation or publishing a runnable APR.

The actual original slot3 process word `044723` is
`046031600401`, with TRANSITION set, and VM word `044724` is
`010000000000`, physical base zero. Original selected TSFS root
`070101000000` and the **entire** 18-entry original MM owner/pin
table remain unchanged throughout the native -5, the original
quarantined FULL service return and two later new user `HB`
checkpoints.

The parent slot1 actually executes both user-mode `HB` syscalls
after the genuine failed FULL, with `proc_current_slot=1`,
its valid scheduler state and original resident PROCESS APR
`130000..140000` pin0. The original PCLK is `016640` octal
at the failed service and first HB, then **`016740`** at the
second new HB. Do not misreport a clock advance BEFORE HB1:
it is the two newly emitted independent HBs that prove the
original later clock actually advanced. The first testkit-only
verifier incorrectly demanded a tick between service and HB1.
That check was corrected; the original unchanged physical
trace then PASSed all original hardware owner/clock assertions.

#### Source-backed original physical audit

| Physical checkpoint | Slot3 PACKED | Slot3 PROCESS | MM extents | PCLK |
|---|---|---|---:|---:|
| Original pinned FULL | pin1 | pin1 | 18 | -- |
| Actual original source-free call | pin0 | pin0 | 18 | -- |
| Genuine native original MM -5 | pin1 | pin0 | 18 | -- |
| Original FULL -5 / TRANSITION held | pin1 | pin0 | 18 | `016640` |
| First real parent user HB | pin1 | pin0 | 18 | `016640` |
| Second real parent user HB | pin1 | pin0 | 18 | `016740` |

The independent source-linked physical audit verifies original
KCORE/PURE binary hashes, real MM call/return PCs, genuine -5,
original source/target MM exact owner/type/size/base/pin,
slot3 TRANSITION/VM0, full unchanged MM table and TSFS ROOT,
parent slot1 resident APR/dispatch/state, TWO new real HB
outputs, and original PCLK progress. TEN separately executed
unsafe owner/pin/process/return/heartbeat/clock transcript
mutations are rejected at intended code-path checks.

Original normalized physical PDP-6 transcript SHA256:
`8f2bb94995d3522b076c845f5e784cb7f682b5cb565ae553b24b717342f62c92`.
Unchanged original fixed KCORE DXR SHA256:
`33bf700218a73fefcb36ebb1f1d835c1817f3a291a642898ccb3cbd5d9039d8b`.
Unchanged optional PURE MRES DXR SHA256:
`a0fb25c51cf1c57f4bc70ca1dc83d8b9ea39b1ac3ddb3bba7b9ffcea17e5b3fd`.

Original private simulator evidence:
`$TMPDIR/daimos-k05-persistent-source-pin-v1895-real/`.
Design and precise original owner table:
`archived historical report (V1895)`.
Testkit implementation and executable acceptance:
`tests/validation/pure-k05-persistent-source-pin-v1895/`, targets
`make test-pure-k05-persistent-source-pin-physical-v1895` and
`make test-pure-k05-persistent-source-pin-audit-v1895`.

#### What remains

The private simulator exits after TWO real new parent HBs. This
is deliberately NOT original five-child EXIT/WAIT or HALT.
Original quarantined slot3 cannot have its PROCESS/RAW extents
released without an independently verified owner transition.
Actual eventual source unpin, terminal cleanup of permanently
quarantined owners, other PACKED children restoring under 48K
pressure, permanently refused target rollback, unknown allocator
or foreign owner outcomes, arbitrary PI6 timing, 64K/KA10 and
K05-K09 release acceptance all remain OPEN.

## K05 Physical Overpin

### PDP-6 K05: actual physical overpinned FULL refusal v1890

Date: 2026-11-23. **Scoped 48K original PDP-6 physical PASS**.
K05-K09 OPEN. RAW PURE and mode3 disabled by default.

#### Original source-matched hardware sequence

The source-built 48K PDP-6 KCORE and optional v1855 PURE MRES are
unchanged from the accepted full five-child normal-run image. A
newly run KCORE reclaim-JRST probe observes the installed removable
PURE base `032417` octal, source-linked bounded FULL entry `036202`
and service return `033067`. There is no hard-coded stale MRES PC.

At the original FULL entry, after the native RUN/PIPE pressure guest
has admitted five child processes and before the compressed DTC3
image read, slot3 owns two separate physical MM reservations:

* Authoritative PACKED RAW suffix: `111200..120000` octal, pin **1**.
* Temporary complete PROCESS image: `120000..130000` octal, pin **1**.

Only testkit SIMH control alters a runtime word: inspect the actual
MM descriptor metadata at physical KCORE address `024705`, observe
`000011000003` (target pin1), deposit `000021000003` (target pin2),
and re-read that real physical word. The production kernel and
optional MRES are not changed or instrumented. The executable
source remains on attached DTC3 throughout the test; no media loss
or replacement is confused with the MM fault.

After the original loader completes, the actual source-linked FULL
function returns `777777777773` octal, namely `MM_ERR_BUSY=-5`,
at service PC `033067`. Both original physical MM reservations
remain: source pin1, target pin2. The full MM table is identical to
its pre-injection state except for that one newly added target pin.
No other MM owner, selected TSFS ROOT, descriptor count or current
slot changes. The original code rejects the unexpected pin count
without releasing the sole authoritative PACKED RAW suffix or
publishing successful RESIDENT restoration.

A subsequent *real* PCLK PI6 reaches original fixed KCORE handler
`proc_sched_pi_tick=017205`, with clock/cooldown/cursor
`021676/0100/3` octal. Another whole MM table snapshot matches
the first failed-return state: both original extents, including
their pin counts, and the selected ROOT remain unchanged.

#### Verification and provenance

The testkit versioned harness is
`tests/validation/pure-k05-physical-overpin-v1890/`, with independent
physical source/map/owner verifier and saved original-trace audit.
The complete native v1855 regression and healthy 48K five-child
WAIT/HALT acceptance remain separate tests, not substituted for
this physical pin fault.

Four **executed** negative physical trace mutations are rejected:
an invalid original predeposit pin, an absent deposited extra pin,
a missing authoritative source pin at the service return, and a
missing retained target pin at the later clock. Each is rejected
at its precise physical MM witness. The unaffected original trace
was restored after every negative attempt.

Source image SHA256:

* Fixed KCORE:
  `33bf700218a73fefcb36ebb1f1d835c1817f3a291a642898ccb3cbd5d9039d8b`
* Optional v1855 PURE MRES:
  `a0fb25c51cf1c57f4bc70ca1dc83d8b9ea39b1ac3ddb3bba7b9ffcea17e5b3fd`
* New original physical v1890 transcript:
  `fa522cdbd0c1dfa8c429ba551d12db84d4671784928204f729c73eb8a0bb8b1e`

The source-built five-child fixture, MM field geometry and
actual physical MM count are validated; no additional permanent
KCORE word, MRES code word, process field, native MM table,
kernel data or feature flag was introduced by v1890.

#### What remains open

The simulator intentionally exits at the postfault physical clock
checkpoint, **not** at native child WAIT or machine HALT. v1890
does not physically read slot3's process TRANSITION bit; the
**separately accepted v1891 physical run now does**. See
`archived historical report (V1891)` for verified original
slot3 TRANSITION, VM base zero, unaffected peer process descriptors
and four physical negative mutants. Independent user child EXIT/WAIT
after the fault and recovery of a permanently corrupt pin remain
further acceptance gates, as do free/allocator uncertainty,
other PI6 timings and
K05-K09 production integration. The fix itself is v1855;
v1890 is its source-linked full-system physical fault witness.

DAIMOS design report:
`archived historical report (V1890)`.
Related accepted normal-run result:
`archived historical report (V1855)`.

## K05 Reconcile

### K05 v1902: bounded dual-owner RAW FULL recovery on original 48K PDP-6

Date: 2026-11-23. **Scoped physical PASS.** The original
PDP-6 source-built 48K guest recovers from a genuine native
PACKED source `mm_free` -5 refusal without discarding its
authoritative RAW source or live private executive continuation.
After the external pin is released, original slot-0 idle
maintenance frees the provisional PROCESS target, clears
TRANSITION and permits a new FULL restore. The final FULL
commit and original parent WAIT/HALT are **not yet proved**.
K05-K09 remain OPEN; RAW PURE/mode3 default OFF.

#### Lifecycle rule

An original FULL transaction can leave two same-slot MM owners
when freeing the PACKED source fails after the temporary full
PROCESS target has been populated. The old single-owner retry
guard cannot unlock this state. The original scheduler cannot
run a TRANSITION-held child, and v1901 proved a foreign TERM
cannot safely discard its still-owned private kernel stack.

The v1902 optional PURE MRES therefore checks the actual
source and target descriptors, types, owner, sizes, alignment,
nonoverlap, MM capacity, pin state, storage mode, backing
identity and unchanged saved u-area. From safe slot-0 idle
context, after both pins are absent, it invokes original
native `mm_free(PROCESS)` **only on the provisional target**.
It then rescans the actual MM table, so a lost successful
free reply is reconciled without double-freeing. It clears
TRANSITION only after exactly one authoritative, unpinned
PACKED RAW owner remains. It never frees the u-area, FILE,
backing, foreign MM extent or saved executive continuation.

The permanent KCORE idle-finalizer reuses the existing
backoff clock and non-FINALIZE swap-retry bit in u-area word
067, with a tagged AC1 request through the already installed
PURE service trampoline. The scheduler cursor and original
ordinary swap service behavior are preserved. No new process
field or BSS allocation is needed. The fixed KCORE IMAGE
grows from `024147` to `024165` octal (**14 words**), with
BSS unchanged at `000415`; optional PURE IMAGE grows from
`004131` to `004615` octal.

#### Source-linked physical evidence

Original KCORE SHA256:
`aa80ea2d98778298c13ae96de76c52815cfd40ad5486030e5056b436f85072f5`.
Optional PURE MRES SHA256:
`2dd7b7f7340d5b1b9542a97d0e8aca8478ac32afc3c555f0ae1ab38d0cd39a6b`.
Installed PURE base `032435` octal, original bounded FULL
loader `036704`, original PACKED free call `036012`, return
`036013`, original service return `033556`. The test-only
controller changes only the external source MM pin at
`024721` from `000004000003` to `000014000003` immediately
before native source free, observes the genuine return
`777777777773` (-5), and releases that same pin only AFTER
the first independent parent HB. It does not fake MM free,
kernel flags, native return results or a FINALIZE marker.

The second original physical trace independently examines
the newly relocated process table at `045516` octal and
slot3 u-area `046635`. The actual observations are:

| Original stage | MM extents | Slot3 metadata | Source pin |
|---|---:|---|---|
| Native refusal and first parent HB | 18 | `046635600401` | 1 |
| Next parent HB after external pin release | 17 | `046635400401` | 0 |
| Following parent HB, new FULL restore | 18 | `046635600401` | 0 |

The original MM count decreases only when the real provisional
PROCESS target is released. The original TRANSITION bit clears
at that point; the same u-area and VMbase0 remain. A subsequent
original FULL attempt acquires a new temporary PROCESS target
and TRANSITION again. This is positive evidence for autonomous
rollback and reentry, **not** for the final successful FULL
commit or terminal process cleanup.

Full original physical trace SHA256:
`3bb07f4c9a3429601dd63a3dce4832913e80fac0168fbf8a5d1fd786cb404ede`.
Independent native KCC PDP-6 tests cover source/target pins,
native target-free -5, lost-successful-free reply, malformed
and foreign MM ownership, MM capacity, FINALIZE and backing
identity, absent retry marker and saved PC/FDCTL conservation.
The read-only full-system audit executes **12 independently
corrupted physical transcript controls**; all correctly fail
at the intended safety assertion. Both native and physical
audits PASS.

##### Exact native target-free and saved executive continuation

An additional source-linked original 48K PDP-6 physical
controller stops at the real KCC `mm_free(PROCESS)` call
`033245`, return `033246` (native `MM_OK=0`), and actual
compiled TRANSITION-clear store at `033275`. The slot-0
service has genuinely removed the temporary target (MM18 ->
MM17), without changing the original saved executive CTX_PC,
FDCTL, u-area, backing or authoritative PACKED source.
Original parent user HB and real PCLK advance afterward.
Source-linked exact native target-free trace SHA256:
`88e640e3eef12834a2fb6c97d3f0694280092844019c5372e35748a26fab25d5`.
An independent rebuilt identical production binary passes
the same original native controller, physical trace SHA256:
`4fa67d715017fc4e566781c624c3041cf706129a1097fa35216856e1ce5f19fb`.
SIX additional independently corrupted native-target physical
controls all reject fake MM success, retained target,
premature/stuck TRANSITION, altered saved PC and stale PCLK.
Together with the first twelve this makes **18 executed
v1902 physical negative controls**. The actual original
FINALIZE+PREVM cleanup path remains separate.

#### Next K05 acceptance gate

The current resident parent is intentionally an independent
heartbeat fixture; it does not execute its final WAIT/Z path.
The next full-system fixture must verify that the newly
reentered FULL eventually commits RESIDENT, resumes the
original private executive continuation, permits all five
children to EXIT with correct typed parent WAIT results,
and reaches Z/real HALT. Continue testing permanent pins,
foreign MM ownership and genuine terminal cleanup without
bypassing the foreign-event TRANSITION safety guard.

Production design:
`archived historical report (V1902)`.
Tests:
`daimos-testkit/tests/validation/pure-k05-reconcile-v1902/`.
Accepted private physical evidence:
`$TMPDIR/daimos-k05-reconcile-v1902-physical-v2/`.

## K05 Source Unpin Refusal

### PDP-6 K05 v1899: actual source mm_unpin -4 and original child recovery

Date: 2026-11-23. Scoped original 48K PDP-6 full-system physical
**PASS**, including five original children typed EXIT/WAIT,
mutable-data sentinels and actual parent hardware HALT. K05-K09
remain OPEN; RAW PURE/mode3 OFF. No permanent KCORE/PURE code,
RAM, process field or executable-format modification.

#### The original FULL source-unpin failure contract

Original `proc_pure_ram_restore_v1391` reconstructs a complete
PROCESS target while retaining the authoritative PACKED RAW
mutable suffix. After v1855 PI-atomic exact-one-pin owner check,
it unpins the temporary target first, then the RAW source.
If `mm_unpin(source)` returns error, the C transaction marks
source ownership uncertain and does NOT issue a speculative
second unpin on that last authoritative RAW extent. Its target
rollback is allowed to release only the exact physically
complete unpinned PROCESS target; the child must remain
TRANSITION/VMbase0 until a safe subsequent restore.

In v1898, both real native TARGET-unpin calls refused -4 after
a test-only target zero-pin deposit and kept both original MM
reservations. v1899 instead makes the ORIGINAL SOURCE native
`mm_unpin` genuinely refuse after the original target unpin
SUCCEEDED, then proves successful target disposal and all-five
child retry/WAIT/HALT on the unchanged original machine.

**Fault-model qualification:** The original v1855 owner guard
and target/source commit unpins execute under PI exclusion.
The normal asynchronous MM client cannot remove the source pin
between the exact owner proof and source unpin; private SIMH
changes the physical source descriptor during a stopped native
instruction. This is an injected unexpected MM state, NOT a
naturally occurring interrupt interleaving.

#### Source-linked original PDP-6 execution

The original source-built v1855 48K fixed KCORE and optional
PURE MRES, normal INIT, root TSFS child and four secondary
compressed DTC3-backed executable children run unchanged.
Their original RUN/BRK/PIPE workload, writable sentinels,
typed EXIT/WAIT and parent Z/HALT are independently checked.
The KCORE reclaim JRST physically locates installed PURE MRES
base `032417` octal. The original compiled FULL DOBJ function
symbol `.text+000504`, all FOUR `mm_unpin` and both `mm_free`
relocations are checked against the native linked `PUSHJ`
opcodes. Actual original physical addresses (octal):

* successful target commit `mm_unpin` `035271`;
* source commit `mm_unpin` **`035276`** and native return
  **`035277`**;
* original temporary PROCESS rollback `mm_free` `035371`,
  return `035372`;
* original PURE FULL service return `033067`.

At pinned FULL the MM table contains 18 original extents,
including authoritative PACKED RAW `111200..120000` pin1 and
complete PROCESS target `120000..130000` pin1, owned by slot3.
The normal target unpin succeeds under original PI exclusion.
At the original source-unpin call, physical RAW source is
pin1 and complete target is pin0, MM count18. The private
test controller changes ONLY source metadata word `024703`:

    before: 000014000003 (PACKED, slot3, pin1)
    after:  000004000003 (PACKED, slot3, pin0)

The unchanged ORIGINAL fixed-KCORE native `mm_unpin(source)`
genuinely returns AC1 `777777777774` = `MM_ERR_INVAL=-4`
at the actual return `035277` because its actual source
descriptor is already unpinned. Original MM still owns both
extents, source pin0 and target pin0. The C caller marks its
source pin uncertain, enters the original `fail_target` cleanup
WITHOUT a second source unpin, and lets the real original
fixed-KCORE `mm_free(PROCESS)` release ONLY the unpinned full
target. That original native MM call returns **AC1=0** at
`035372` and physically deletes target `120000..130000`.

The MM count drops **18->17**. Sole remaining slot3 MM owner
is exact PACKED RAW `111200..120000` pin0. Original FULL
service returns -4 at `033067`, preserving slot3 TRANSITION
and VMbase0. The original slot3 process meta at physical
`044723=046031600401` retains TRANSITION, and VM word
`044724=010000000000` has physical APR base zero. The
selected TSFS root `070101000000` octal and unrelated
physical MM extent records/pins are unchanged throughout.

The unchanged original five-child guest retries the child and
finishes original PIPE/sentinel/typed EXIT/WAIT assertions,
prints parent `Z` and actually executes
`HALT instruction, PC: 000000`. Final MM count is 8 with
no remaining slot3 PROCESS or PACKED reservation. This is
normal terminal recovery after a transient injected MM error,
not a fabricated child release or just a resident parent HB.

#### Physically measured MM checkpoints (octal)

| Original checkpoint | MM count | Source PACKED RAW | Target PROCESS |
|---|---:|---|---|
| Pinned FULL | 18 | pin1 | pin1 |
| Original source `mm_unpin` entry | 18 | pin1 | pin0 |
| Original source native -4 | 18 | pin0 | pin0 |
| Original target rollback `mm_free` entry | 18 | pin0 | pin0 |
| Original target free returns MM_OK | 17 | pin0 | gone |
| Original FULL -4, TRANSITION/VMbase0 | 17 | pin0 | gone |
| Original five child WAIT and parent Z/HALT | 8 | gone | gone |

The independent read-only acceptance verifies source-linked
native return PCs, original genuine MM_ERR_INVAL, exact owner
and pin state at each physical MM stage, native target free
result and actual deletion, retained RAW source, unchanged
TSFS root/unrelated owners, process TRANSITION/VM0, five typed
child EXIT/WAIT and actual parent hardware HALT. **THIRTEEN
separately executed unsafe physical transcript mutations**
are rejected at intended original MM/owner/pin/return/VM/HALT
invariants.

Accepted normalized original PDP-6 physical trace SHA256:
`32b178432dce4404a405b15cb7a812718115205ad4a119f376256142abc68844`.
Unchanged original fixed KCORE DXR SHA256:
`33bf700218a73fefcb36ebb1f1d835c1817f3a291a642898ccb3cbd5d9039d8b`.
Unchanged optional PURE MRES DXR SHA256:
`a0fb25c51cf1c57f4bc70ca1dc83d8b9ea39b1ac3ddb3bba7b9ffcea17e5b3fd`.

Original private simulator evidence:
`$TMPDIR/daimos-k05-source-unpin-refusal-v1899-real/`.
DAIMOS state/design:
`archived historical report (V1899)`.
Runnable testkit physical preparation, independent oracle and
negative controls:
`tests/validation/pure-k05-source-unpin-refusal-v1899/`.
Targets `make test-pure-k05-source-unpin-refusal-physical-v1899`
and `make test-pure-k05-source-unpin-refusal-audit-v1899`.

This closes injected original SOURCE `mm_unpin` genuine -4,
verified target cleanup and all-five normal child recovery.
It does NOT prove a lost successful source unpin reply, naturally
occurring MM pin loss, foreign owners, persistent/quarantined
terminal cleanup, other PI6 timing, 64K/KA10 or K05-K09 release.

## K05 Target Free Lost Reply

### PDP-6 K05 v1897: completed target rollback free, lost success reply

Date: 2026-11-23. **Scoped original 48K PDP-6 physical PASS**,
with original five-child EXIT/WAIT and real machine HALT.
K05-K09 remain OPEN; RAW PURE/mode3 OFF by default. No permanent
KCORE or removable PURE MRES code/RAM change.

#### Original FULL owner contract

The original v1839 source-free reconciliation uses the physical
MM extent table to distinguish a PACKED source free that really
succeeded despite an error reply, a genuinely refused source
free with two exact unpinned owners that permits checked target
rollback, and ambiguous owner sets that must remain quarantined.
The original `fail_target` cleanup then calls the actual native
`mm_free(target,MM_TYPE_PROCESS,slot)` to release the complete
temporary PROCESS APR. A failed reply from THAT call does not
prove whether target deletion committed. The original C returns
`MM_ERR_BUSY`, retaining the RAW PACKED suffix and TRANSITION,
without publishing a speculative APR or freeing another owner.

v1896 physically proved the target free GENUINELY refused because
the target had a persistent extra pin. v1897 physically proves
the opposite completed-deletion case with ONLY a falsified
postcommit return. The unchanged original guest must be able
to retry, reconstruct the process again, and complete all five
original child WAIT operations without leaking the target.

#### Source-linked original PDP-6 execution

The original source-built v1855 48K PDP-6 original KCORE/PURE
images, parent INIT, five child executables and secondary DTC3
media are reused, including one TSFS-root-backed child and four
compressed secondary-backed children with original RUN/BRK/PIPE
pressure, writable-data sentinels and typed EXIT/WAIT assertions.
The original installed PURE base `032417` octal comes from the
actual running KCORE reclaim JRST, not a guessed address.
Compiled original FULL DOBJ symbol `.text+000504` and `mm_free`
relocations `.text+000674` and `.text+000755` are checked against
the original linked native `PUSHJ 17,mm_free` instructions:

* original bounded FULL loader `036202` octal;
* real PACKED-source free call `035310`, return `035311`;
* real PROCESS-target rollback free call **`035371`**, return
  **`035372`**;
* original FULL service return `033067`.

At original FULL pinned stage, MM count18 includes slot3 PACKED
RAW `111200..120000` pin1 and separate complete PROCESS target
`120000..130000` pin1. The original FULL completes data loading
and unpins both; one test-only external source pin makes the
original source `mm_free(PACKED)` genuinely refuse with its OWN
`MM_ERR_BUSY=-5`. The controller releases that external pin;
original v1839 exact MM scan then sees both original owners
complete and pin0, and enters real `fail_target` cleanup.

At actual original target free call `035371`, the full target
`120000..130000` is exactly pin0. The original unmodified fixed
KCORE `mm_free(PROCESS)` is allowed to execute normally. At the
actual return `035372`, native AC1 is **0** (`MM_OK`), target
PROCESS has been **physically deleted**, original MM count falls
from 18 to 17, and the only surviving slot3 MM owner is exactly
PACKED RAW `111200..120000` pin0. Every unrelated owner/pin and
selected TSFS root `070101000000` octal remain unchanged.

ONLY AFTER this physical proof does the private test controller
deposit AC1 `777777777773` (= `MM_ERR_BUSY=-5`); no original
code, MM descriptor, source, media or user memory is changed.
The original FULL service returns that failure at `033067`,
with original slot3 process descriptor `044723=046031600401`
still TRANSITION and VM word `044724=010000000000` physical
base0, retaining the sole PACKED RAW source (MM count17).
There is no invalid runnable APR publication and no speculative
second target deletion.

The unchanged original user workload then retries the child,
executes all original five typed EXIT/WAIT and PIPE/sentinel
checks, emits parent `Z` and physically HALTs at
`HALT instruction, PC: 000000`. The final original MM table
contains 8 entries, none of them remaining slot3 RAW PACKED
or PROCESS allocations. Original selected TSFS ROOT never
changes across the failed reply/retry/terminal sequence.

#### Actual physical MM stages (octal)

| Original checkpoint | MM count | slot3 PACKED source pin | slot3 PROCESS target pin |
|---|---:|---:|---|
| Pinned original FULL | 18 | 1 | 1 |
| Original source-free invocation | 18 | 0 | 0 |
| Genuine original source free -5 | 18 | 1 | 0 |
| External source pin released | 18 | 0 | 0 |
| Original target-free invocation | 18 | 0 | 0 |
| Original target free SUCCESS at `035372` | 17 | 0 | gone |
| Only AC1 modified to false -5 | 17 | 0 | gone |
| Original FULL returns -5, TRANSITION/VM0 | 17 | 0 | gone |
| Five children reaped; original HALT | 8 | gone | gone |

#### Independent audit and limitations

The read-only physical verifier checks both original compiled
and linked `mm_free` sites, original source/target type/owner/
size/base/pin, genuine PACKED source free refusal, unpinned
pair before target cleanup, original successful target free
AC1=0 and ACTUAL deletion, sole authoritative RAW source,
test-only lost reply AC1=-5, original conservatively failed
FULL service with TRANSITION/VM0, unchanged unrelated MM/root,
five typed child EXIT/WAIT, terminal owner cleanup and HALT.

**TWELVE independently executed unsafe physical transcript
mutants** are rejected at exact original source/pin/free,
process/owner, terminal MM or HALT checks. The first negative
oracle incorrectly expected the MM count only once per
original physical snapshot. Correcting this test-only duplicate
count parser left the original physical trace and all original
source-linked checks intact.

Accepted original normalized PDP-6 transcript SHA256:
`6aeb9da4b13d471ca300b2091b4b663be867f24c3e54850579287f140fa6d11e`.
Original unchanged fixed KCORE DXR SHA256:
`33bf700218a73fefcb36ebb1f1d835c1817f3a291a642898ccb3cbd5d9039d8b`.
Original unchanged optional PURE MRES DXR SHA256:
`a0fb25c51cf1c57f4bc70ca1dc83d8b9ea39b1ac3ddb3bba7b9ffcea17e5b3fd`.

Private real physical evidence:
`$TMPDIR/daimos-k05-target-free-lost-reply-v1897-real/`.
Full DAIMOS design/state:
`archived historical report (V1897)`.
Executable physical testkit:
`tests/validation/pure-k05-target-free-lost-reply-v1897/`.
Testkit targets:
`make test-pure-k05-target-free-lost-reply-physical-v1897` and
`make test-pure-k05-target-free-lost-reply-audit-v1897`.

This closes the exact original target `mm_free(PROCESS)` COMPLETED
but success reply LOST case, including eventual normal child
retry/WAIT/HALT. This does NOT prove foreign MM owner states,
permanently failed unpins, terminal cleanup of still-quarantined
processes, arbitrary PI6 timing, 64K/KA10 or K05-K09 release.

## K05 Target Free Refusal

### PDP-6 K05 v1896: genuine native PROCESS-target rollback free refusal

Date: 2026-11-23. **Scoped original 48K PDP-6 physical PASS**.
K05-K09 remain OPEN. RAW PURE and mode3 remain OFF. No change to
production fixed KCORE, optional PURE MRES, MM code or RAM footprint.

#### Contract

Original `proc_pure_ram_restore_v1391` retains one authoritative
PACKED RAW suffix until it has reconstructed a complete PROCESS
target and proven a safe owner transition. Original v1839's
post-error MM scan distinguishes source free committed, exact two
unpinned owners allowing target rollback, and an uncertain owner
set requiring quarantine. Even when exact two owners existed at
the start of cleanup, a **new pin may prevent target `mm_free`**.
If that original target release fails, the kernel must preserve
both real original MM reservations and slot3 TRANSITION, without
publishing a speculative APR or claiming that target was freed.

Earlier physical acceptance isolated v1893 source-free completed
with a false failure reply, v1894 genuine PACKED source-free
refusal followed by source-pin release and successful target
rollback, and v1895 a permanently pinned source that blocked
even choosing target cleanup. v1896 now **reaches and executes
the original target cleanup call** and forces the original native
`mm_free(PROCESS)` itself to refuse.

#### Original fixed-KCORE instructions and full machine

The same source-built original v1855 48K PDP-6 production fixed
KCORE and removable PURE MRES are used byte-identically. The
test-only v1892 parent INIT retains original five-child RUN/BRK/
PIPE pressure, writable-data sentinel checks and compressed
secondary DTC3 executables while allowing already-resident parent
user `HB` continuation instead of waiting for a deliberately
quarantined child. No original kernel, MM, loader, media or user
child code changes.

The original installed PURE base `032417` octal comes from the
actual running KCORE reclaim JRST, corroborated by compiled
original `proc_pure_full_v1611.dobj` and the linked MRES image.
Its original FULL `mm_free` relocations are `.text+000674`
for PACKED source and `.text+000755` for temporary PROCESS
target, relative to original function `.text+000504`.
Actual verified physical instructions (all octal):

* original bounded FULL loader `036202`;
* original PACKED-source `PUSHJ 17,mm_free` `035310`, return
  `035311`;
* original `fail_target` cleanup `PUSHJ 17,mm_free` **`035371`**,
  return **`035372`**;
* original FULL service return `033067`;
* original MM metadata for source `024703`, target `024705`.

The original pinned FULL has EXACT slot3 RAW source PACKED
`111200..120000` pin1 and separately complete PROCESS target
`120000..130000` pin1, plus independent already-resident parent
slot1 PROCESS `130000..140000` pin0; original MM count 18.
The original loader completes its full data reconstruction and
original successful unpins leave both slot3 owner pins zero.
As in v1894, a one-time test-only external source pin makes
original native `mm_free(PACKED)` genuinely return -5 at `035311`
without deleting either extent. The test-only source pin is
then released; the original v1839 scan confirms exactly TWO
unpinned original owners, and the C transaction chooses rollback.
The actual original `fail_target` target-free call at `035371`
is reached with source pin0, target pin0, MM count 18 and all
unrelated owners and selected TSFS ROOT unchanged.

Only then the private simulator raises the original target
metadata pin by ONE; this is a test-only physical owner mutation:

    024705: 000001000003 -> 000011000003

The ORIGINAL unmodified fixed-KCORE `mm_free(PROCESS)` runs and
refuses the pinned target, returning actual `MM_ERR_BUSY=-5`
as physical AC1 `777777777773` at original `035372`. No target
extent is deleted. The test-only external target pin is NOT
released. At original service return `033067`, the original FULL
reports -5, keeps BOTH MM owners (source pin0, target pin1),
and leaves original slot3 TRANSITION and VMbase zero. Its original
process meta at `044723` is `046031600401` (TRANSITION), and
VM word `044724=010000000000`. There is no falsely published
runnable APR, and the authoritative PACKED RAW suffix is safe.

The original full MM extent table has 18 descriptors at every
stage. All unrelated MM owner/type/size/base/pin records and
selected ROOT `070101000000` octal remain unchanged through
the failed target cleanup and two later user-mode heartbeat
stops. The real parent slot1 remains unquarantined, SRUN with
resident APR `130000..140000` pin0, executing from original
`proc_current_slot=1` at BOTH new `HB` events. Real fixed-KCORE
PCLK advances from `015401` to `015564` octal between the HBs.

#### Physical MM checkpoints

| Original checkpoint | MM extents | PACKED source pin | PROCESS target pin |
|---|---:|---:|---:|
| Original pinned FULL | 18 | 1 | 1 |
| Original source free invocation | 18 | 0 | 0 |
| Genuine source `mm_free` -5 | 18 | 1 | 0 |
| External source pin released | 18 | 0 | 0 |
| Original target cleanup free invocation | 18 | 0 | 0 |
| Genuine target `mm_free` -5 | 18 | 0 | 1 |
| Original FULL reports failed rollback | 18 | 0 | 1 |
| First and second new original parent HB | 18 | 0 | 1 |

The independent read-only acceptance validates original production
binary hashes, original DOBJ-to-linked-image native `mm_free`
locations, BOTH real source/target -5 replies, owner geometry,
unchanged ROOT/MM, original TRANSITION/VM0 and independent parent
dispatch/PROCESS APR/PCLK. **THIRTEEN separate executed unsafe
physical transcript mutations** are rejected at intended checks:
source free error lost, original source pin not released, target
already pinned at cleanup, missing target external pin, target
free falsely succeeded, target/source owner corruption, false
RESIDENT/VM publication, falsely successful original FULL return,
wrong parent current process, nonadvancing PCLK or missing HB.

Accepted normalized original PDP-6 physical SHA256:
`b408a84b27b39b351e56196356fb4abaac2b60c64175abe4bb74d38382ab7601`.
Original fixed KCORE DXR SHA256:
`33bf700218a73fefcb36ebb1f1d835c1817f3a291a642898ccb3cbd5d9039d8b`.
Original optional PURE MRES DXR SHA256:
`a0fb25c51cf1c57f4bc70ca1dc83d8b9ea39b1ac3ddb3bba7b9ffcea17e5b3fd`.

Real physical evidence:
`$TMPDIR/daimos-k05-target-free-refusal-v1896-real/`.
Detailed DAIMOS design/state:
`archived historical report (V1896)`.
Testkit source and runnable audit:
`tests/validation/pure-k05-target-free-refusal-v1896/`.
Targets `make test-pure-k05-target-free-refusal-physical-v1896`
and `make test-pure-k05-target-free-refusal-audit-v1896`.

#### Scope

This closes genuine original rollback `mm_free(PROCESS)` refusal
under a permanently held target pin, without unsafe deletion or
APR publication, and independent resident parent progress. The
test controller deliberately exits after two new parent HBs;
it does NOT demonstrate release of the target pin, quarantined
owner terminal cleanup, child EXIT/WAIT/HALT, successful target
free with lost result, foreign owner, permanent allocator/unpin
uncertainty, arbitrary PI6 timings, 64K/KA10 or K05-K09 release.

## K05 Target Unpin Refusal

### PDP-6 K05 v1898: two genuine target unpin failures and safe quarantine

Date: 2026-11-23. Scoped **original 48K PDP-6 physical PASS**.
K05-K09 remain OPEN, RAW PURE and mode3 OFF by default. Original
fixed KCORE and optional PURE MRES code/RAM footprint unchanged.

#### Original FULL unpin contract

The original `proc_pure_ram_restore_v1391` fully reconstructs a
temporary PROCESS APR while the authoritative PACKED mutable
suffix remains retained. Before commit, the original v1855
PI-atomic owner check requires exactly one live pin each on RAW
source and complete PROCESS target. The transaction first calls
`mm_unpin(target)`. If it fails, `fail_target` must not assume
target release or free it speculatively; it retries its own
target pin release and, if that too fails, returns BUSY while
keeping the child TRANSITION and physically unpublishable.

The original fixed KCORE `mm_unpin` is a real pin-counter
operation. Attempting to unpin an already-zero MM descriptor
returns `MM_ERR_INVAL=-4` and changes nothing. v1898 deliberately
forces that unexpected state at an original call boundary to
test both actual native failure paths. **This test-only debugger
deposit is inside a normally PI-disabled section.** The normal
OS scheduler and interrupt-side MM code could NOT remove a pin
there after the v1855 exact-one-pin guard. The scenario tests
defensive handling of an abnormal MM state, not an anticipated
natural PI6 race.

#### Real original source-linked physical execution

The original source-built fixed KCORE/PURE v1855 and original
five-child RUN/PIPE/BRK pressure from root and secondary compressed
DTC3 files are used unchanged. The accepted v1892 test-only
parent fixture continues already-resident user `HB` instead of
waiting for a child deliberately retained in quarantine.

Original KCORE reclaim JRST physically locates installed PURE
base `032417` octal. The original compiled FULL function symbol
`.text+000504` and **four** actual `mm_unpin` relocations
`.text+000655`, `.text+000662`, `.text+000746`, `.text+000766`
are checked against original linked `PUSHJ 17,mm_unpin` opcodes.
Native runtime PCs (octal):

* first original target-unpin call `035271`, return `035272`;
* original `fail_target` target-unpin retry `035362`, return
  `035363`;
* original FULL service return `033067`.

At original first target-unpin entry, the actual physical MM
table has 18 records, including source PACKED `111200..120000`
pin1 and target PROCESS `120000..130000` pin1, both owned by
slot3. The test-only SIMH controller changes ONLY target MM
metadata at original physical word `024705`:

    from 000011000003 (PROCESS, slot3, pin1)
    to   000001000003 (PROCESS, slot3, pin0)

The unmodified original `mm_unpin(target)` REALLY returns AC1
`777777777774` (-4) at original PC `035272`, with source pin1,
target pin0 and all 18 extents still physically present. The
original FULL error branch enters the real `fail_target` retry
at `035362`, whose target STILL has zero pins and whose original
unchanged `mm_unpin` AGAIN returns genuine -4 at `035363`.
The original FULL service then returns `MM_ERR_BUSY=-5`, without
freeing either retained MM owner or ever publishing a valid
RESIDENT APR for the quarantined child. Slot3 process meta at
`044723=046031600401` remains TRANSITION; VM word at
`044724=010000000000` retains physical base0.

The complete original 18-entry MM descriptor table is identical
from the first actual unpin failure through both original
`mm_unpin` returns, original FULL service and two later genuine
user-mode parent `HB` outputs. The authoritative PACKED source
is pin1, temporary full target pin0, all unrelated owners,
pins, geometry and selected TSFS ROOT `070101000000` octal
unchanged. Parent slot1 remains independently resident PROCESS
`130000..140000` pin0 and SRUN; actual current slot is 1 at
both new HBs, with original PCLK advancing from `016325` to
`016425` octal between them.

#### Original physical MM checkpoints

| Physical checkpoint | MM count | PACKED source | PROCESS target |
|---|---:|---|---|
| Pinned FULL / first target unpin entry | 18 | pin1 | pin1 |
| Private target zero-pin injection | 18 | pin1 | pin0 |
| First genuine native `mm_unpin` -4 | 18 | pin1 | pin0 |
| Second genuine native cleanup `mm_unpin` -4 | 18 | pin1 | pin0 |
| Original FULL returns -5, TRANSITION/VM0 | 18 | pin1 | pin0 |
| Two new independent parent user HBs | 18 | pin1 | pin0 |

The independent physical testkit oracle checks compiled/linked
native PCs, both original typed -4 returns, exact original MM
table and process TRANSITION/VM0, preserved executable backing
and ROOT, resident parent APR/SRUN/current slot, and true
PCLK advancement across two original user-mode HBs. **Thirteen
separately executed unsafe physical transcript mutants** are
rejected at their intended source/target pin, return, process,
current-user, PCLK and second-heartbeat checks.

Normalized original 48K PDP-6 physical trace SHA256:
`c7d5350098f69474e1fd2398c0822d3abf11bd21ad754c5a69d973a7ef3e215e`.
Unchanged original fixed KCORE DXR SHA256:
`33bf700218a73fefcb36ebb1f1d835c1817f3a291a642898ccb3cbd5d9039d8b`.
Unchanged optional PURE MRES DXR SHA256:
`a0fb25c51cf1c57f4bc70ca1dc83d8b9ea39b1ac3ddb3bba7b9ffcea17e5b3fd`.

Original simulator evidence:
`$TMPDIR/daimos-k05-target-unpin-refusal-v1898-real/`.
DAIMOS design and physical state:
`archived historical report (V1898)`.
Executable testkit source and read-only independent audit:
`tests/validation/pure-k05-target-unpin-refusal-v1898/`.
Targets `make test-pure-k05-target-unpin-refusal-physical-v1898`
and `make test-pure-k05-target-unpin-refusal-audit-v1898`.

The original private controller exits after two new parent HBs;
this is NOT a successful child WAIT/HALT or terminal MM cleanup
proof. Source-unpin failures, naturally occurring PI race,
foreign MM owner, permanently quarantined terminal teardown,
other PI6 timings, 64K/KA10 and K05-K09 release remain OPEN.
