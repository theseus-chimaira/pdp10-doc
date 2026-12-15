# PDP-6 GCC Os optimization results

Date: 2026-12-14

The Os optimization campaign is closed. The final candidate is committed
and installed in the local development toolchain. This is not a full
production qualification. The comparison baseline is the installed O2
campaign result, commit `38f5c14b73125ff82871a9562dbcff87660d3aa4`. RAM is the primary objective;
absolute per-profile size, execution time, peak stack, semantics and
applicable physical transactions remain independent acceptance checks.
Relative ranks are diagnostics, not acceptance gates.

## Policy clarification (2026-12-14)

At equal linked resident word counts, Os and O2 must prefer the faster
independently qualified alternative. A faster O2 form at equal size is
therefore also an Os optimization target, and conversely. No relaxation
of peak-stack, absolute regression, semantic, ABI or physical transaction
constraints. Prefer lower peak stack at equal resident size; a faster
form with a higher stack peak is not an admissible Os improvement.
Prefer a smaller stack even at equal timing. The existing independent
absolute timing gate remains in force. See
GCC-PDP6-PHASE-H-ADDRESSING.MD for the full rule.

## Results

| Measure | nofold | legacy |
| --- | ---: | ---: |
| Resident image word delta | -1944 | -1948 |
| Execution tick delta | -5245991334 | -5245948114 |
| Peak stack word delta | -8 | -8 |
| Improved Os objects | 128 | 128 |
| Absolute measured per-profile losses | 0 | 0 |
| Relative Os size deficits | 13/256 | 11/256 |
| Positive Os size gap (words) | 19 | 17 |
| Os size ties | 58 | 58 |
| Os strictly smallest | 185 | 187 |
| Relative O2 timing deficits | 66/256 | 66/256 |
| Positive O2 timing gap (ticks) | 2638024476 | 2638204946 |

Deltas are sums across independent measured profiles, not savings in one
loaded program. The nofold positive Os size gap fell from 1075 to 19
words (98.23 percent); legacy from 1083 to 17. O0, O1 and O2 objects are
byte-identical to the preceding installed compiler in both modes. The
new O2 relative timing deficits reflect faster Os code, not an absolute
O2 regression. Do not inflate or slow either optimization level to alter
relative ranks.

## Mechanisms

The cumulative patch reuses indexed physical raw pair loads and stores,
whole-word coordinate and signed residual calculations, redundant sign
extension cancellation, local shift-difference and byte-successor folds,
fixed packed pointer reconstruction, direct symbolic array origins,
shared crossing scalar reads and physical pair shifts, and bounded GCSE
selector and complete-product reuse. Native71 raw shifts preserve all
physical bits without 71-bit arithmetic normalization; raw72 uses the
existing paired-word instruction patterns. The final shared scalar read
selects a positive count after both word reads and takes the high word.
It saves 108 resident words and 21794096 ticks over 16 Os profiles in
both modes with no measured stack increase.

## Evidence and integration

H1024 nofold: `{'EXACT': 532, 'REUSED': 492}`; legacy: `{'EXACT': 532, 'PASS': 16, 'REUSED': 476}`. EXACT and REUSED
are verified identical results, not fresh execution of every cell.
G462: 462 assemblies identical to the predecessor. Canonical DAS
reproduced the 16 final changed objects. Reload 8/8 and V373 16/16
passed before and after installation. The existing V202/V203 transaction
objects (16 O2/Os profiles) are unchanged in both modes; the preceding
Os physical replay observed 256 marked intervals and 792 requests,
with exact object bindings. It does not separately qualify the changed
scalar or pair access paths.

Compiler master commit: `f2ce65ffb7ea600c16630b25a299ce9de7c85f01`. The Os branch was
fast-forward merged into master; both refs were pushed and verified.
The three committed source files are byte-identical to the qualified
source overlays. Concurrent local renames were reconciled but not
committed; their working tree has not been built or qualified.

Installed cc1 SHA256: `a6665954573c2e2388d4a01bdd6ad90e73d3244654978d7836efc47d1d780d3f`.

Previous cc1 SHA256: `2fd4e9988aad0a75103ff5479b4a106d74b5483f910276694a4fbb7f42b2fbf0`.

Cumulative patch SHA256: `24ac176eba920278048d4379dad472adae51a54b72807e0901c676388960d524`.

Final manifest SHA256: `fba2e7041c1797321a97c69f47f5d4923781e42a2e38e83a7e92dd9aba54b63b`.

Only cc1 was replaced; all 8904 other regular
non-symlink prefix files were verified unchanged. Previous cc1 backed
up locally. Remaining physical qualifications include SF/packed pointer
and dynamic scalar/array load and deposit paths, changed pair stores,
AC0 and byte-successor wrap, prior O2 halfword/V899 and other recorded
physical gaps. Independent KCC and cross-CPU qualification remain open.
Closing the optimization campaign does not waive production gates.

## Next optimization scope

Resume O2 using this installed compiler as the frozen baseline. The
largest positive O2 timing gaps are packed pair access, packed DI,
mixed pair words and volatile pair. Re-examine qualified Os physical
shift and address-coordinate mechanisms for O2 profit; keep Os and
other levels unchanged. Remaining small Os size ranks are diagnostic.

## Reopened size optimization results

The subsequent private optimization campaign eliminates all remaining
relative size deficits in both assembler modes. The comparison baseline
is the installed compiler f2ce65ff documented above. This result is
qualified within the measured optimization corpus; it is not installed.

| Measure | nofold | legacy |
| --- | ---: | ---: |
| Resident image word delta | -326 | -324 |
| Execution tick delta | -98815180 | -98918170 |
| Peak stack word delta | 0 | 0 |
| Improved Os objects | 84 | 84 |
| Absolute measured per-profile losses | 0 | 0 |
| Relative Os size deficits | 0/256 | 0/256 |

Both H1024 matrices pass with verified exact or reused results and
fresh execution of changed objects where required. O0, O1 and O2
objects remain unchanged in H. G462 is unchanged relative to the
qualified preceding candidate (including the eight previously changed
split-argument entries). Relative ranks remain diagnostic, not policy
gates.

The additional mechanisms are direct native71 pair-load origins,
constant-zero packed pair stores, shared constant error returns,
paired immediate checks, selective sibling-call outgoing frame release,
narrow volatile array symbolic origins, and coalescing a dead volatile
physical-word load accumulator into the adjacent copy feeding a logical
right shift. The last mechanism preserves the original memory reference
and shift, removing only the redundant accumulator copy.

The selective sibling-call path requires proof that the ordinary outgoing
argument reservation is unused by the retained RTL. Separate directed
measurements show savings of 114 words and 22575084 ticks in 36 paired
freestanding profiles (20 improved), plus 34 words and 397140 ticks in
four hosted split-argument profiles. Guard profiles are unchanged. These
measurements are not included in the H totals.

The independent constant-folder pointer-subtraction correction is also
included. Its directed regression passes 48 cases across integer ABIs,
optimization levels and PDP-6/KA10 emulator combinations. It leaves
both H matrices and G462 unchanged when applied in isolation to the
preceding optimization candidate. The final candidate repeats the
48 cases successfully. The final sibling-call replay preserves all
36 paired profiles. Canonical DAS reproduces the eight final changed
objects; the existing physical observer passes 16 profiles, 256 marked
intervals and 792 requests.

The size-optimization objective is complete. Separate direct physical
transaction evidence for changed scalar/array and pair access paths,
caller-owned stack-slot writes and earlier outstanding paths is still
required for production qualification. Independent KCC and cross-CPU
qualification, clean source integration and the release decision remain
open. No production qualification or installation is implied.

## Further Os development installation (2026-12-14)

The subsequent optimization campaign has been integrated and installed
at the operator's direction. This is a local development installation,
not a full production qualification. The comparison baseline is the
previous installed compiler 431089a8.

| Measure | nofold | legacy |
| --- | ---: | ---: |
| Resident image word delta | -826 | -826 |
| Execution tick delta | -5115450010 | -5115451040 |
| Summed peak stack word delta | -24 | -24 |
| Changed Os objects | 168 | 168 |
| Measured absolute per-profile losses | 0 | 0 |
| Relative Os size deficits | 5/256 | 5/256 |
| Positive Os size gap (words) | 6 | 7 |

Deltas are sums across independent measured profiles. O0, O1 and O2
objects are unchanged from the preceding installed baseline. Relative
size and speed ranks remain diagnostic. The remaining nofold size gap
is four Scalar Store profiles and one raw72 DI Roots profile (two
words). The equal-size admissible Os speed gap affects 34 profiles;
four additional profiles have stack/speed conflicts.

The installed improvements reuse dead accumulators, direct word
coordinates with proved even byte displacement, invariant BLT setup,
conditional halfword constants, and existing CFG layout and liveness.
They retain the independent absolute cost and transaction checks.
The final six changed objects pass Canonical DAS, both Phase H matrices
pass (2048 profiles), G462 is exact relative to its preceding candidate,
and the existing physical observer passes 16 profiles with 256 marked
intervals and 792 requests. All 36 paired sibling-call profiles are
unchanged; directed regression results are 72 passes plus eight
expected negative controls and eight corrected passes.

Compiler master: `9ceef9a0c98cdc88eb4ca4f30194df0e946d7fad` (pushed,
exact qualified source tree). Installed cc1 SHA256:
`3d7610f1b4003a2481f9db5ea22f0ecab3cedae60c12f207456363d2a3c5de8e`.
Previous compiler SHA256:
`f9c50a0bbb874759c71bea47817942fd77f43b9c54a5ec2602cda2fe97aa0f55`.
Evidence and previous compiler backup:
`$HOME/tmp/gcc-os-even-pair-origin.vgigAedg`.
Qualification manifest SHA256:
`bf2baf06ce4536c90dad726d49f898a8628f390e3f0ba70954b36a0d1219eb97`.
Postinstall smoke8/8 matches the candidate; directed tests repeat their
expected results. All 8906 other regular prefix files remain unchanged.
Outstanding physical-path coverage, independent KCC comparison and
broader CPU qualification remain mandatory for production. No full
clean-toolchain rebuild or waiver of Policy is claimed.

## Relative resident size objective completed (2026-12-14)

The subsequent qualified combined candidate closes all relative Os
resident-size deficits in both assembler modes. It is consolidated
on compiler master at `d685ea1f57ae0be694e87ef01151de108210d82c`
(pushed 2026-12-15). It has not been installed; the preceding
development installation remains 9ceef9a0.
Use the existing absolute per-profile cost, semantic, ABI and physical
transaction checks independently of the relative size objective.

| Measure versus installed 9ceef9a0 | nofold | legacy |
| --- | ---: | ---: |
| Changed Os objects | 28 | 28 |
| Resident word delta | -220 | -220 |
| Execution tick delta | -13396174 | -13388644 |
| Summed peak stack delta | 0 | 0 |
| Absolute measured losses | 0 | 0 |
| Relative Os size deficits | 0/256 | 0/256 |
| Relative Os size gap (words) | 0 | 0 |

The cumulative resident delta versus 431089a8 is -1046 words in both
modes. These are sums across independent measured profiles, not savings
in one loaded program. O0, O1 and O2 objects are unchanged. The final
mechanisms use native byte advance for nonvolatile named fields in
defined static word-origin objects, and a direct CAM for an adjacent
volatile full-word equality test with a live comparison carrier and
dead load temporary. Preserve the original physical MEM and data
access count. Broader CAM variants were rejected for measured absolute
timing losses. No fixture-dependent selection is permitted.

Both H1024 matrices pass. The final G462 audit has 454 identical and
eight changed composed assemblies. Complete paired replays in both
assembler modes use existing independent link, AAP and SIMH oracles.
The original composed stack-sentinel startup and equivalent explicit
stack initialization for the V3 peak observer both pass, saving 24
words and 8953108 ticks per mode in these supplemental profiles,
separate from the H totals. Canonical DAS, existing V202/V203 physical
observer, directed regression and sibling-call comparisons pass.

Remaining optimization preferences: 17 relative Os stack deficits
(22 words), 34 admissible equal-size timing deficits, and four
stack/speed conflicts. The 64 relative O2 timing deficits reflect
actual Os improvements; no absolute O2 regression has been measured.
Evidence: `$HOME/tmp/gcc-os-combined-word-compare.fVdzbyHH`;
manifest SHA256
`928366212f0fbdc73a0fc80f42c94faa0b969a4aeded3523b42f6aac0d659875`.
Outstanding direct physical access and local-Y boundary observation,
independent KCC and cross-CPU production qualification are not waived.

## Relative stack and equal-size timing objectives completed (2026-12-15)

The subsequent privately qualified compiler closes the remaining Os
relative resident-size, peak-stack and admissible equal-size timing
deficits in the existing Phase H matrix. These results are for the
qualified source series based on the historical compiler, not a new
installed compiler or production release. The canonical master merge
at afefe202 still requires source integration and requalification.

| Measure versus historical 431089a8 | nofold | legacy |
| --- | ---: | ---: |
| Changed Os objects | 196/256 | 196/256 |
| Resident word delta | -1640 | -1642 |
| Execution tick delta | -5758834430 | -5758860390 |
| Summed peak stack delta | -86 | -86 |
| Absolute measured losses | 0 | 0 |
| Relative Os resident-size deficits | 0/256 | 0/256 |
| Relative Os peak-stack deficits versus O2 | 0/256 | 0/256 |
| Admissible equal-size Os timing deficits | 0/256 | 0/256 |

These sums are across independent measured profiles, not savings in
one loaded program. O0, O1 and O2 objects are unchanged. The relative
O2 timing rank now has 84 deficits, reflecting genuine Os improvements
rather than an absolute O2 regression.

The additional mechanisms reuse exact frame-origin proofs for local
effective-address construction, native narrow DIV normalization,
constant frame addresses directly in argument ACs, proven crossing
pair stores, native byte advancement, proportional loop coordinates,
and existing dead-code elimination. Control-flow improvements reuse
CFG layout to place shared failure blocks outside successful paths,
without speculating or duplicating memory operations. Local register
reductions include direct byte returns and replacing a temporary
source adjustment, narrow copy and restoration with a destination
copy and adjustment, retaining the zero extension and all memory
operands. These rules are based on RTL and control-flow conditions,
not workload identity.

The final QI Array improvement saves one resident word and 26365 ticks
per affected profile, with unchanged peak stack. Each of the four
profiles is now one word smaller and 14660 ticks faster than O2.
Both H1024 matrices pass with no absolute cost loss. G462 is unchanged
relative to the preceding qualified candidate; prior changed G462
cells were independently replayed using the existing AAP/SIMH and
matched-library link oracles. Canonical DAS4/4, the existing observer
16/16, directed72 passes plus eight expected negative controls and
eight corrected passes, and 36 paired sibling-call profiles pass.

Four Indirect Root profiles retain a three-word peak-stack advantage
and a combined 3007096-tick timing conflict at equal resident size.
The Policy prioritizes that stack advantage; it does not permit
trading it for speed. Dynamic Scalar Member and RH18 also retain
timing gaps at smaller resident size. No universal Os timing dominance
is claimed. Separate physical-path and local-Y boundary observation,
independent KCC comparison, broader CPU qualification and canonical
source requalification remain required before production promotion.
The installed development compiler is unchanged.
