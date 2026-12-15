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

## RAM-first policy clarification (2026-12-15)

The operator approved a bounded timing concession when actual RAM
consumption decreases. The current phase-H policy allows up to one
percent more model ticks per matched profile only when resident size
or peak stack strictly decreases and neither increases. Preserve the
fixed pre-exception timing reference to prevent cumulative concessions.
Correctness, semantic, ABI and physical transaction requirements are
unchanged. Equal RAM still requires non-increasing timing. This
supersedes the earlier unconditional timing gate; historical results
below retain their original acceptance criteria. See
GCC-PDP6-PHASE-H-ADDRESSING.MD, RAM-first timing acceptance.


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

## Retrospective rank-only admission review (2026-12-15)

Relative Os/O2 ranks are diagnostic optimization objectives, not
admission gates. Retain independently qualified absolute improvements.
The pair-home and halfword-advance increment is qualified with three
new relative O2 timing deficits and no absolute regression: twelve Os
objects, 44 resident words and 2261864 nofold model ticks saved;
2261604 legacy ticks saved. The relative Os size gap is 29 words in
16 profiles. See GCC-PDP6-PHASE-H-ADDRESSING.MD for the scoped rules.

Source review of the previously identified rank-only restrictions
against that candidate confirms the following existing implementations:

- V782: named word-origin dynamic coordinates, two-position even
  slices, and bounded residual shift/OR formation.
- V809/V814/V911: proven native narrow stores and invariant frame
  origins, superseded by the shared known-narrow-store helper.
- V922/V923: exact unsigned-counter unbiasing and loop reversal.
- V927/V928/V929: direct indexed slice coordinates and physical
  halfword clears, combined with the preceding frame/loop rules.
- V2031/V2032, V2190/V2196, V2203/V2204: shared word-addressed
  parameter pair, scalar load/store and low-half byte coordinates.
- V2053/V2067: signed wide and ordinary pair-store residuals.
- V2090/V2092/V2096: named dynamic and union scalar coordinates;
  V2094 mask elision is present in the full-word slice load.
- V2165 named volatile same-word loads: admitted in the current
  two-position field-load selection.

Do not reapply the historical patches: the corresponding mechanisms
are already present, and their historical savings are not additive.
The broader V987/V990 selector alternatives incurred real losses on
their subsequent rebase; their qualified narrower descendants and
bounded V1002 carry repair remain. Those broader alternatives are not
rank-only admission omissions. This review covers the identified
candidates and the rank-related manifest records inspected, not an
exhaustive replay of all historical experiments. Absolute per-profile
cost, semantics and applicable physical observations remain mandatory.

## Expanded modular coordinate-copy reduction

The existing post-allocation coordinate-copy reduction also accepts
the expanded shift/add/shift product in Os, alongside the shorter
shift/subtract product. Distinguish the forms by their last product
operation and retain the complete sequence, recognizer, control-flow
boundary and exact hard-register death checks. The same register
exchange eliminates the copy into the quotient accumulator; residual
calculation and physical accesses are unchanged.

All four AC0 Crossword Os profiles save two resident words each.
The total delta is -8 words/-704440 model ticks/0 peak-stack words
in nofold and -8/-651080/0 in legacy. Both H1024 modes pass, G462
is identical to the predecessor, canonical DAS4, existing observer16,
directed72, field-offset eight expected negatives and eight corrected
passes, and sibling36 pass. O0/O1/O2 objects remain identical.
Relative Os size deficits fall from 16 profiles/29 words to 12/21.
Four additional relative O2 timing deficits reflect the Os gains,
not an absolute O2 regression. Production qualification is separate.

## Shifted address copy reduction

Compute the arithmetic right shift by two in the final word address
accumulator and commute the subsequent register ADD, removing the
private base copy. Require the exact adjacent full-word register
sequence, distinct nonfixed accumulators, the temporary quotient's
sole death note on the ADD, and no intervening control-flow boundary.
Use the existing recognizer group validation and local register
checks. All subsequent physical accesses are unchanged.

Eight Os profiles in SF Parameter and Parameter Array save two
resident words each: -16 words/-6047700 model ticks/0 peak-stack
words in nofold, -16/-6097460/0 in legacy. Both H1024 modes pass,
G462 exact462, canonical DAS8, existing observer16, directed72,
field-offset eight expected negatives and eight corrected passes,
and sibling36 pass. O0/O1/O2 objects remain unchanged. Relative Os
size deficits are 12 profiles/17 words; admissible equal-size timing
deficits fall to nine in both modes. Relative O2 timing deficits
are nine in nofold and eleven in legacy; these are diagnostics, not
absolute regressions. Broader production qualification is separate.

## Scalar right-aligned native byte extraction

Reuse the existing scalar word ZERO_EXTRACT pattern for Os unsigned
byte loads whose exact local symbolic selector denotes the rightmost
nine bits. Preserve the MEM attributes when recovering the physical
word address, and require the existing narrow scalar word-slot proof.
Exclude volatile accesses and unknown or nonlocal byte pointers. The
recognizer selects LDB instead of MOVE/ANDI without introducing a new
instruction pattern or proof mechanism.

Four Scalar Store Os profiles save one resident word and 10480 model
ticks each. Both H1024 modes pass without absolute losses; O0/O1/O2
objects remain identical. Of 462 frozen assemblies, 454 are unchanged
and eight residual programs are independently replayed in both DAS
modes, with identical resident size, ticks and peak stack. Canonical
DAS4, existing observer16, directed72, field-offset eight expected
negative and eight corrected passes, and sibling36 pass. Relative Os
size deficits fall to 10 profiles/13 words. Two native Scalar Store
profiles still have one excess word each. Broader physical-path and
production qualification remain separate.

## Bounded symbolic native byte selector

Select the existing destructive symbolic native9 pattern at Os only
when the immediately preceding RTL definition masks its index to 7.
The existing post-allocation bounded-coordinate reduction can then
replace quotient formation with a conditional word increment and
retain the original immutable selector-table read. All existing
hard-register death, recognition and control-flow checks remain.
The unrestricted destructive form is not profitable: its trial had
24 absolute cost losses, including 310 adverse resident words.

Four Scalar Store Os profiles save one resident word and 75340 model
ticks each. Both H1024 modes pass with no absolute losses; G462 is
identical to the predecessor. Canonical DAS4, existing observer16,
directed72, field-offset eight expected negatives and eight corrected
passes, and sibling36 pass. O0/O1/O2 objects remain unchanged. All
Scalar Store size deficits are closed. Relative Os size deficits
total 11 words in eight profiles. Two additional relative O2 timing
deficits in each DAS mode are diagnostic only. Production qualification
remains separate.

## Direct symbolic coordinates for full-word scalar loads

Reuse the existing direct symbolic word-origin path at Os for
nonvolatile full-word scalar loads with a named word-addressed root.
Keep the displacement in the legal indexed physical word reference
rather than materializing a second address accumulator. The residual
shift and the conditional second-word access remain unchanged.

Four SF Parameter profiles save one resident word each; four SF
profiles save two each. Both H1024 modes save 12 resident words and
9182280 model ticks, with unchanged peak stack and no absolute losses.
G462 exact462 to the predecessor, canonical DAS8, existing observer16,
directed72, field-offset eight expected negatives and eight corrected
passes, and sibling36 pass. O0/O1/O2 objects remain identical. SF size
deficits are closed; six Os profiles retain seven excess words.
Relative O2 deficits remain diagnostic only. Production qualification
is separate.

## Direct native integer pair result

Extend the existing complete-pair result reuse to native71 at Os for
nonvolatile loads. Require both ordered SI subregs to belong to the
same DI pseudo and cover the complete physical pair. Return that
pseudo directly instead of copying the two physical words to a new
pair. Do not normalize the redundant sign bit or alter the shift,
conditional third-word access or memory transaction order. Preserve
the previous volatile path: unrestricted reuse caused absolute
timing losses in two volatile DI transfer profiles.

Two DI Roots Os profiles improve by 22 resident words, 706850 model
ticks and two summed peak-stack words in nofold, or 24 resident
words, 746210 ticks and two summed peak-stack words in legacy. Both
H1024 modes pass without absolute losses. G462 exact462 to the
predecessor, canonical DAS2, existing observer16, directed72,
field-offset eight expected negatives and eight corrected passes,
and sibling36 pass. O0/O1/O2 objects remain identical. DI Roots size
deficits are closed; five Os profiles retain one excess word each.
Relative O2 timing ranks remain diagnostic only. Direct physical-path
and production qualification remain separate.

## Reuse of the symbolic native byte pointer word address

The local symbolic native9 constructor and the subsequent local
MOVEI form the same right-half word coordinate when the index and
symbol are unchanged. Use HRRZ on the existing pointer instead of
repeating MOVE, ASH right by two and MOVEI. Require the exact
allocated accumulator, local MOVEI alternative, dead temporary and
full-word hard-register death note; reject intervening definitions,
control-flow boundaries, calls, volatile operations and assembly.
The memory transactions and literal selectors remain unchanged.

Eight SF and SF Parameter Os profiles save two resident words each:
16 words and 1710564 model ticks in both DAS modes, with unchanged
peak stack. Both H1024 modes pass without absolute losses; G462
exact462 to predecessor, canonical DAS8, existing observer16,
directed72, field-offset eight expected negatives and eight corrected
passes, and sibling36 pass. O0/O1/O2 objects remain unchanged.
SF Parameter size deficits are closed; three Os profiles retain one
excess word each. Direct symbolic deposits instead increased the
literal pool and were rejected. Production qualification is separate.

## Shared constant indexed shift difference

Extend the existing indexed shift-difference reduction to a private
count initialized from a separately materialized constant at Os.
Require the immediately preceding full-word constant definition,
distinct allocated accumulators, the dead count and ordinary local
control flow. Preserve the constant definition for its other uses;
replace the copy/subtraction with NEG and the shift with the existing
indexed displacement pattern. Validate both replacements as a group.

Twenty Os profiles across Packed Transactions and four scalar-root
groups save one resident word each, 39750684 nofold or 39761774 legacy
model ticks in total, with unchanged peak stack. Both H1024 modes
pass without absolute losses; G462 exact462 to predecessor, canonical
DAS20, existing observer16, directed72, field-offset eight expected
negatives and eight corrected passes, and sibling36 pass. O0/O1/O2
objects remain identical. Fixed Parameter size deficits are closed;
only one resident-word deficit remains, in native72 Parameter Pair.
Two additional relative stack/timing conflicts reflect improved Os
costs, not increased stack use. Production qualification is separate.

## Terminal raw72 pair-store dead mask

Extend the existing dead-mask consumption to a nonvolatile terminal
store at base+2 preceded immediately by full-word stores at base
and base+1. Require the same allocated base and its death at the
terminal store, and retain the existing mask/result death, local
control-flow, memory attribute and grouped recognition checks.
The original word read and all three word writes remain in order.

Six Mixed Pair, Mixed Pair Words and Parameter Pair Os profiles save
one resident word each, 1416850 model ticks in total in both modes,
with unchanged stack. H1024 both modes, G462 exact462 to predecessor,
canonical DAS6, existing observer16, directed72, field-offset eight
expected negatives and eight corrected passes, and sibling36 pass.
O0/O1/O2 objects remain identical. No absolute regressions.
The relative Os size gap is zero in both modes, down from 233 nofold
words at the start of the size campaign. This closes the Os size
objective, not the remaining stack and timing objectives or broader
production qualification. Resume O2 timing optimization as directed.

## Fixed frame byte-copy carriers

After closure of the O2 timing ranks, resume Os stack reduction.
Classic GCSE can create a fresh saved carrier for a physical SP-based
MOVEI shared between two byte-copy pointer initializations across a
call. The existing reload-frame rematerialization predicate correctly
excludes physical SP, but the existing local-frame-byte-copy PRE
profitability predicate also recognizes this case. Reuse that
predicate for both definition and use in the existing classic GCSE
carrier-creation guard, with the established call-crossing check.
This suppresses a redundant carrier, not a legality check. The
physical stack-pointer invariance and reload rules are unchanged.
Both pointer initializations retain their original local MOVEI and
selector decoration; byte-copy transactions are unchanged.

Four Packed Parameter Array Os profiles save one resident word and
one peak-stack word each, and 153890/115580 ticks per profile in
nofold/legacy. No absolute regressions against the predecessor or
installed baseline; all O0/O1/O2 objects unchanged. All O2 timing
ranks and Os size ranks remain closed in both DAS modes. Relative Os
stack deficits fall from five/seven words to three/three words:
native71/raw72 Parameter Array and native raw72 DI Roots. Equal-size
timing deficits remain 14/2660690 ticks, with six stack-priority
conflicts totaling 23316578 ticks. The separate extension of repeated
subtractive-product recognition to Os was object-neutral in all 256
Os profiles; do not adopt it.

H1024 both modes pass (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED504/PASS4), G462 exact462 to predecessor, canonical
DAS4, existing Os observer16 (256 intervals, 792 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
and sibling36 identical. EXACT/REUSED retain object-bound evidence.
Evidence: `$HOME/tmp/gcc-os-byte-copy-carrier.7HMgcMdM`.
Manifest SHA256 `24cbb773f1f44638cd5925e92a9cac8a2fa5f4b283117582b10e24da140be519`.
Candidate cc1 SHA256 `06f02f5c2f68ac7b6d081cf03d38eebd2ec93b4a6be209bcf2ed873b1cf93503`.
Private qualification only; no installation, commit, push or wider
production acceptance. The existing observer is not exhaustive.

## Packed parameter byte guard differences

Extend the existing unsigned modular equality branch expansion from
disposable call results to byte-aligned, dynamically indexed nine-bit
fields of memory-resident packed parameters with even byte displacement.
Retain the original unsigned full-word type, small positive immediate,
local unaddressed nonvolatile comparison operand and equality-only
guards. Consume the field value by subtraction instead of retaining a
separate adjusted comparison value. No extra memory access or change to
the physical field lowering is needed. At Os admit the existing
same-word two-position field case; at O2 admit both byte positions.

The broader tree-level bitfield equality experiment incurred absolute
size and timing losses and was rejected. The same-word-only branch
variant removed the two native Parameter Array stack deficits, but
reopened four relative O2 timing ranks; extending the O2 cost policy
to the other byte position closes them. A separate global allocation
preference for a dead byte pointer at IBP removed a register copy in
the raw72 DI Roots probe but did not reduce its frame. It is not part
of this candidate.

Both H1024 modes pass (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED460/PASS48). Relative to the fixed frame byte-copy
carrier predecessor, 24 Os and 24 O2 profiles change. Total savings
82/84 resident words, 64910860/65532388 model ticks and four summed
peak-stack words in nofold/legacy. No absolute regressions against
predecessor or installed baseline; all O0/O1 objects unchanged.
Os size and O2 timing ranks remain closed in both modes. Os stack
deficits fall to one word in native raw72 DI Roots. Equal-size Os
timing deficits remain 14/2660690 ticks, with six stack-priority
conflicts totaling 23316578 ticks.

G462 exact462 to predecessor, canonical DAS48, existing observer32
at Os and O2 (512 intervals, 1584 requests), directed72, field-offset
eight expected negatives and eight corrected passes, sibling36
identical. EXACT/REUSED retain object-bound evidence. The observer
does not cover every parameter-specific physical path.
Evidence: `$HOME/tmp/gcc-packed-guard-cost-policy.nq93rNRX`.
Manifest SHA256 `479c10379d4ec522fa6934315b017630c87809c4b5aa9792c804fd58ce5ff23f`.
Candidate cc1 SHA256 `e9c3c125b674c0f88b29c01b03423a9e9a6e5c21197132a93abfd6f7489ceb76`.
Private qualification only; no installation, commit, push or wider
production acceptance.


## Invariant frame byte origins and raw72 pair lifetimes

Recover a native frame word coordinate with the existing reload-frame
address predicate. The pointer must be constructed in the entry block
with the native nine-bit byte-zero selector and a low-half word address,
and its pseudo must have one definition. Exclude alloca, setjmp and
nonlocal control flow. A one-byte IBP cannot cross a word from byte zero;
the following position decode is therefore constant 18. Require the
immediate address and position decodes in the same basic block. The
address pseudo must be private and used exclusively for nonvolatile
physical word MEMs, with legal direct frame or frame-plus-constant
addresses. Validate all changes as one group, preserve MEM attributes,
and leave other pointer uses intact. Apply at Os and O2. Bound the
proof scan and use the existing dead-code elimination.

At Os expire a low-half address mask only when the existing CSE
value class establishes its input as a valid native one-byte advance
and the masked pseudo's original lifetime has ended. This drops a
reuse fact rather than changing semantics, so a short HRRZ can replace
a long-lived carrier. Reuse the early-tail pair-store scheduling for
nonvolatile raw72 DI with a negative residual shift count.

The frame-origin optimization alone eliminated one Os stack word but
reopened four O2 timing deficits. Shared application at O2 restored
most timing ranks but preserved a raw72 stack difference. Broader
selector PRE combined with early tail reopened Os size ranks; broad
low-half mask expiry caused Mixed Grid stack and timing regressions.
Reject both. Restrict expiry to the existing proven byte-pointer
value class; all Mixed Grid profiles remain unchanged.

Both H1024 modes pass (nofold EXACT516/REUSED504/PASS4; legacy
EXACT516/REUSED500/PASS8). Four Os and four O2 DI Roots profiles change.
Relative to the packed parameter guard predecessor, save 174/171
resident words, 3752805/3692026 model ticks and ten summed peak-stack
words (nofold/legacy). Relative to installed baseline, save 2891/2895
resident words, 9569363743/9567817620 ticks and 147 summed peak-stack
words across 324 changed profiles. No absolute regressions. All
O0/O1 objects unchanged. Raw72 native DI Roots Os frame decreases
from nine to seven words and O2 from eight to seven; peak stack
32/31 becomes 30/30. All 256 Os size, Os stack versus O2 and O2 timing
comparisons per mode now satisfy their rank objectives.

The remaining equal-size Os timing deficit increases from 14 to 15
profiles because base native71 DI Roots now ties O2 size and stack
but is slower by 85499/85479 ticks. Total equal-size timing deficits
are 2746189/2746169 ticks; six stack-priority conflicts totaling
23316578 ticks remain in each mode. Do not trade existing stack or
size gains for speed.

G462 exact462 to predecessor, canonical DAS8, existing observer32
(512 intervals, 1584 requests), directed72, field-offset eight expected
negatives and eight corrected passes, sibling36 identical. EXACT and
REUSED retain object-bound evidence. The observer does not exhaust
all frame-specific physical access paths.
Evidence: `$HOME/tmp/gcc-frame-pair-policy.cejL2Dir`.
Manifest SHA256 `3e499b3b7ffc364ca959fad469ef5a4086c9e2cac4e38dad20a94e100b07aac4`.
Candidate cc1 SHA256 `cf7b9b8d9e6d5481e14a6f5304b55d7822195ca1ae4b929b085e2e11143b50ad`.
Private qualification only; no installation, commit, push or wider
production acceptance.


## Two adjacent post-loop guard comparisons

Extend the existing Os forward error layout to a two-predecessor
failure block only if the two checks are consecutive, the first has
an exclusive fallthrough predecessor with a loop back edge, and the
second has an exclusive predecessor from the first check. Retain the
existing one-word error assignment, common return, and ordinary CFG
edge proofs. Move only the failure block; preserve every memory access.

The broader two-guard experiment saves 75200 ticks across twelve
profiles but makes four QI Array Os profiles faster than O2. Retain
it as an experimental alternative, not the chosen rank-preserving
candidate. The null-loop-comparison experiment changes 48 objects
with identical measured costs and is not adopted. Broad native9
literal pricing improves AC0 Crossword but adds two resident words
per profile in Packed Complex Words, Pair Embedded and Pair Parameter;
reject that unrestricted pricing change.

Both H1024 modes pass (EXACT516/REUSED504/PASS4). Four volatile
indexed bitfield Os objects save 4700 ticks each in both modes, with
unchanged linked size and stack. O0/O1/O2 remain object-identical;
no absolute losses. All three size, stack and O2 timing rank objectives
remain closed; admissible equal-size Os timing deficits fall from 15
to 11, totaling 2727389/2727369 ticks (nofold/legacy). Six stack-priority
conflicts remain (23316578 ticks in each mode). Relative to installed
baseline, 324 profiles change, saving 2891/2895 resident words,
9569382543/9567836420 ticks and 147 summed peak-stack words.

The full replay commands retain the original PASS reports supporting
the predecessor's REUSED rows, rather than all historical reports.
All baseline, object, image, map, profile and semantic log hash checks
and the full 1024-profile scope are retained. The earlier focused
116-profile trial is not used as a full qualification.
G462 exact462 to predecessor, canonical DAS4, existing observer32
(512 intervals, 1584 requests), directed72, field-offset eight expected
negatives and eight corrected passes, sibling36 identical. The observer
is not exhaustive. Private qualification only.
Evidence: `$HOME/tmp/gcc-os-postloop-guard-layout.V6tBZUUt`.
Manifest SHA256 `8c52054121055ece7e52d43624cbc59112354ca20c7d8a376da709b3a231412e`.
Candidate cc1 SHA256 `f36e10e1d0f613aa9b38ba403eaadadc61a4278607372ec08bbe37ff53666439`.


## Established user byte-pointer copies in CSE

The existing native first-byte literal cost is too broad at Os: it
can encourage register copies for explicit literal loads. For an
original register-to-register SET from a user-variable pseudo, retain
its canonical source among the alternatives after ordinary CSE
value-class pruning if a native first-byte literal is equivalent.
Price only the competing literal representations as nonzero for
this choice, without altering the global value-class ordering.
The ordinary recognizer validates the selected SET; no new
memory or pointer equivalence is inferred. Do not apply to explicit
literal loads or compiler-generated source pseudos. The earlier
lifetime-only and original-copy cost experiments were ineffective
without retaining the register alternative after pruning; admitting
all copy sources reintroduced the Packed Complex Words cost loss.

Four AC0 Crossword Os objects improve by eight resident words,
four summed peak-stack words and 23600/84640 ticks (nofold/legacy).
Both H1024 modes pass (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED504/PASS4), G462 exact462 to predecessor, canonical
DAS4, existing observer32 (512 intervals, 1584 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
sibling36 identical. EXACT/REUSED retain object-bound evidence.
The observer is not exhaustive. O0/O1/O2 unchanged, no absolute
losses. Installed baseline comparison: 324 changed profiles,
2899/2903 resident words, 9569406143/9567921060 ticks and 151 summed
peak-stack words saved. All size, stack and O2 timing ranks remain
closed. Four AC0 profiles now have lower resident size than O2;
they leave the equal-size timing category but are not timing-equal.
Seven equal-size Os timing deficits remain, 1712189/1712169 ticks;
six stack-priority conflicts remain, totaling 23316578 ticks.

An additional experimental reuse of the forward error layout for
two adjacent guards and a common in-place complemented word result
with a bare return passes the 256-profile nofold Os matrix. Four
Mixed Stride profiles save 169200 ticks each, no size/stack changes
or absolute losses. Two base O2 timing ranks would reopen by 900
ticks each, so retain the rank-preserving predecessor while seeking
an actual O2 improvement. This experiment is not fully qualified.
Evidence: `$HOME/tmp/gcc-os-complement-return-layout.KWowpVfW`.

Qualified AC0 evidence: `$HOME/tmp/gcc-os-established-byte-copy.D56jHDXI`.
Manifest SHA256 `575e05f4d391b2d4d05d66309916d1c4986d6eca84b3d2e91920f3b7bd708646`.
Candidate cc1 SHA256 `01f8e970ecd3f44409d3144c086fcdadcca7b5586e3ca4b56000739ce32e5756`.
Private qualification only; no installation, commit, push or wider
production acceptance.


## Complete local affine coordinates and complementary return layout

Reuse the existing affine availability walk for a repeated complete
short modular product within the same loop. Require the exact existing
REG_EQUAL product, the short even shift/add decomposition, a distinct
basic block, and direct decomposition into word quotient and remaining
selector bit. Both physical bases must be identifiable and distinct.
Recognize either the existing shift-expanded scalar product or the
established generic O2 low-word pair copy. The native O2 expansion may
use the quotient directly in the symbol-plus-constant indexed stores
in both arms. Recognize this narrow two-store shape, without moving or
combining any memory accesses. Ordinary availability and recognizer
validation remain authoritative. Do not retain partial products later
added to a second independent index, or extend lifetimes across calls
or loop boundaries. Bound the new local search. Preserve the existing
native nested-loop affine rule separately.

Reuse the existing Os forward error layout for the two adjacent checks
sharing an in-place complemented word result and a bare return. The
first generic-only product trials were object-neutral for Mixed Stride.
Unrestricted same-loop product reuse regressed Mixed Byte and Mixed
Grid; reject it. Restrict reuse to the direct coordinate shape. The
explicit-base variant restored generic equality but left two native
O2 timing deficits of 11046 ticks each. Recognizing the native indexed
store form closes those deficits without any absolute loss.

Eight Mixed Stride objects improve, four Os and four O2: each saves
four resident words, with unchanged peak stack. Each Os saves 853831
model ticks; generic O2 saves 685531 and native O2 685361, in both DAS
modes. Both generic profiles tie Os/O2 exactly; native O2 is 674315
ticks faster than Os, while Os is eight words smaller. Combined
increment: 32 resident words and 6157108 ticks per mode. Both H1024
modes pass (nofold EXACT516/REUSED508; legacy EXACT516/REUSED500/PASS8).
G462 exact462 to predecessor, canonical DAS8, existing observer32
(512 intervals, 1584 requests), directed72, field-offset eight expected
negatives and eight corrected passes, sibling36 identical. EXACT and
REUSED retain original object-bound evidence. Observer not exhaustive.
O0/O1 unchanged. No absolute regressions against either predecessor
or installed baseline. Installed baseline comparison: 328 changed
profiles, 2931/2935 resident words, 9575563251/9574078168 ticks and 151
summed peak-stack words saved. All three size, stack and O2 timing
rank objectives remain closed. Five equal-size Os timing deficits
remain, totaling 1375589/1375569 ticks: two native Parameter Pair,
two base RH18, and one base native71 DI Roots. Six stack-priority
conflicts remain (23316578 ticks per mode).
Evidence: `$HOME/tmp/gcc-symbolic-affine-policy.lf3v7vJk`.
Manifest SHA256 `cf02f440ea720e004a560ac01cffd202af914af0cd62e43a2e553db298a8a57d`.
Candidate cc1 SHA256 `1478cc7352f8863feee61709a68bc97232980b1f8268b9d2e1f92c23e354d767`.
Private qualification only; no installation, commit, push or wider
production acceptance.


## Entry packed-pair store arm layout

Use the existing CFG layout mechanism to move the aligned two-word
alternative of an entry packed-pair store diamond after the return.
Require the exact masked byte selector and negative nine-bit shift
count, consecutive physical word stores at the same base, unique
arm entries, a shared continuation and ordinary CFG edges. Admit up
to two full-word register copies after the count definition, provided
they do not change the count; this covers the volatile expansion.
The selector has four possible positions, only one of which is aligned.
The three-word path falls through instead of taking an extra jump.
No physical memory operation is rewritten, duplicated or reordered.
The call-result loop layout experiment changed eight objects but was
cost-neutral and is not adopted. Earlier broad nested BLT motion
experiments increased stack and are not adopted.

Eight Os objects improve: four Parameter Pair profiles save 188000
model ticks each; four DI Roots profiles save 18800 each. Total
827200 ticks per DAS mode, with no change in resident size or stack.
Both H1024 modes pass (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED500/PASS8), G462 exact462 to predecessor, canonical
DAS8, existing observer32 (512 intervals, 1584 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
sibling36 identical. Observer not exhaustive. O0/O1/O2 unchanged.
No absolute losses against predecessor or installed baseline.
Installed baseline comparison: 328 changed profiles, 2931/2935
resident words, 9576390451/9574905368 ticks and 151 summed peak-stack
words saved. All three size, stack and O2 timing ranks remain closed.
Five equal-size Os timing deficits remain, 980789/980769 ticks;
six stack-priority conflicts total 23316578 ticks per mode.
Evidence: `$HOME/tmp/gcc-packed-pair-copy-layout.Lt8dsPnC`.
Manifest SHA256 `81bbf7b80c06b5ee1f2559d4b751ee5ade4bb4bbba3387a39321099a4663c031`.
Candidate cc1 SHA256 `a497fc233bcb9ba9328864b741bc0f2a11991b4a8f3562960e06c5e3da676ede`.
Private qualification only; no installation, commit, push or wider
production acceptance.


## Physical register pair shifts for volatile D-format stores

Reuse the existing raw physical pair shift in the dynamic indexed
store expansion when the two source limbs are subregs of the same
DFmode register. This replaces separate scalar shifts and OR with
LSHC on a private pair; do not normalize the low word. Preserve the
original late tail computation, the aligned arm, and the number and
order of volatile memory operations. Leave the integer and independent
SCmode component policies unchanged. Apply at Os and O2.

Twelve Os objects save 146 resident words and 32595382 model ticks;
twelve O2 objects save 145 resident words, 24891505 ticks and two
summed peak-stack words. Total 291 resident words, 57486887 ticks and
two peak-stack words per DAS mode. No absolute regressions. Both
H1024 modes pass (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED484/PASS24), G462 exact462 to predecessor, canonical
DAS24, existing observer32 (512 intervals, 1584 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
sibling36 identical. Observer does not exhaust D-format accesses.
O0/O1 unchanged. Installed baseline comparison: 328 changed profiles,
3222/3226 resident words, 9633877338/9632392255 ticks and 153 summed
peak-stack words saved. All size, stack and O2 timing ranks remain
closed. Two native Parameter Pair Os profiles are one resident word
smaller than O2 but remain 337771 ticks slower each. Three equal-size
Os timing deficits remain, 121527/121507 ticks; six stack-priority
conflicts total 23316578 ticks per mode.
Evidence: `$HOME/tmp/gcc-volatile-float-pair.HmcZwjC3`.
Manifest SHA256 `f21b542d325389eb5b68b52c68fe55ba5af0a2a9b75bd547eab3b0af0c583123`.
Candidate cc1 SHA256 `52a41d18ea41dec6ca84dce262b31a0c483e3fa31cf94062d9bde3f9bf738780`.
Private qualification only; no installation, commit, push or wider
production acceptance.


## Immutable expected words and call argument carrier expiry

At Os, make the immutable word operand of an equality between a
volatile observation and a nonvolatile readonly word available to
ordinary CSE by using the existing force_not_mem path. Expose readonly
word operands of complement and AND operations to CSE as well; the
comparison-only experiment was object-neutral because later arithmetic
retained direct memory operands. Existing equality-edge facts permit
reuse of the observed value, not reuse of the volatile memory access.
Recognize and combine normally. No new alias or memory equality proof.
Four RH18 Os profiles save 27414 ticks each without size/stack changes.

At native O2, the expected indexed readonly value had been held in a
register across the preceding call, introducing a register copy for
argument setup. Reuse existing expired-carrier invalidation before the
call, only for immutable nonvolatile word MEM with register-plus-symbol
address and an equivalent hard register listed in the call's USEs.
Retain ordinary equivalence validity and original last-use tests.
Do not expire unrelated indexed coordinates. Broad readonly call expiry
cost five resident words and 132783 ticks in each native RH18 profile
while saving two stack words; reject it. The argument-scoped rule saves
one resident word and 1985 ticks per native O2 profile, stack unchanged.
All four RH18 Os/O2 profiles now tie in resident size, stack and ticks.

Six objects improve (four Os, two O2), total two resident words and
113626 ticks per DAS mode, stack unchanged. Both H1024 modes pass
(nofold EXACT516/REUSED508; legacy EXACT516/REUSED502/PASS6), G462
exact462 to predecessor, canonical DAS6, existing observer32 (512
intervals, 1584 requests), directed72, field-offset eight expected
negatives and eight corrected passes, sibling36 identical. Observer
not exhaustive. O0/O1 unchanged. No absolute regressions. Installed
baseline: 328 changed profiles, 3224/3228 resident words,
9633990964/9632505881 ticks and 153 summed peak-stack words saved.
All three size, stack and O2 timing ranks remain closed. One equal-size
Os timing deficit remains: base 71-bit DI Roots, 66699/66679 ticks.
Six stack-priority conflicts total 23316578 ticks per mode.
Evidence: `$HOME/tmp/gcc-readonly-argument-expiry.4ZsQnLhx`.
Manifest SHA256 `8346b9fd6cbc2565f067c81633f043890b2fc5af9ed65aedc1231ca17293eb02`.
Candidate cc1 SHA256 `ce22e72503831ab8736cc10c227d4e82c6b14437a7b23c6ce52a2841a98ff513`.
Private qualification only; no installation, commit, push or wider
production acceptance.


## Unit-stride argument-home word walks

Extend the existing Os frame-coordinate motion predicate to an
argument-pointer-plus-constant base used by a unit-stride physical
word load in a leaf loop. Require the existing invariant and private
pointer conditions, immediately consumed indexed address, and one
index definition of index plus one. Retain the existing loop motion,
recurrence profitability and validation machinery. Do not extend the
rule across calls or containing loops. No new memory-access proof.
Four Wide Grid Os profiles save 133152816 ticks in aggregate, four
Fixed Parameter profiles 1897200, and four Parameter profiles 1899040.
Total 136949056 ticks per DAS mode, unchanged resident size and stack.
Both H1024 modes pass (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED496/PASS12), G462 exact462, canonical DAS12, existing
observer32 (512 intervals, 1584 requests), directed72, field-offset
eight expected negatives and eight corrected passes, sibling36
identical. O0/O1/O2 unchanged. No absolute regressions. Installed
baseline: 332 changed profiles, 3224/3228 resident words,
9770940020/9769454937 ticks and 153 summed peak-stack words saved.
All three size, stack and O2 timing ranks remain closed. Equal-size
Os timing deficit remains one, 66699/66679 ticks. Six stack-priority
conflicts total 22367978 ticks per mode, down by 948600 ticks.
Indirect Root peak remains 12/15; base Fixed Parameter 41/43.
Evidence: `$HOME/tmp/gcc-os-frame-word-induction.MiikVpgM`.
Manifest SHA256 `74e986f9f7e94ee68bde572896189ca623caadb565abf862229777765cff377a`.
Candidate cc1 SHA256 `702d69fc8b9c54897b15c515013f317d245df28803253beea54e57f4bdaac3bd`.
Private qualification only; observer not exhaustive; no installation,
commit, push or wider production acceptance.


## Volatile physical register shifts for native71 integer pairs

Extend the existing volatile DFmode same-register subreg pair rule
also to native71 DImode. Retain the physical raw shift, ordered
memory transactions and late tail computation. Do not extend it to
raw72 integer pairs. Six Os profiles save 54 resident words and
9128708 nofold ticks; six O2 profiles save 55 words and 8803051 ticks.
Combined increment: 109 resident words and 17931759/17930715 ticks
(nofold/legacy), unchanged stack. Both H1024 modes pass (nofold
EXACT516/REUSED508; legacy EXACT516/REUSED496/PASS12), G462 exact462,
canonical DAS12, existing observer32 (512 intervals, 1584 requests),
directed72, field-offset eight expected negatives and eight corrected
passes, sibling36 identical. O0/O1 unchanged; no absolute regressions.
Installed baseline: 333 changed profiles, 3333/3337 resident words,
9788871779/9787385652 ticks and 153 summed peak-stack words saved.
All four rank objectives closed. Generic 71-bit DI Roots Os is one
word smaller than O2, but remains 47404 ticks slower in nofold.
Six stack-priority conflicts total 22367978 ticks in each mode.
Evidence: `$HOME/tmp/gcc-volatile-integer-pair.kJSx8xDD`.
Manifest SHA256 `9dd77edddf5e667094d1feab7063b035fe704bd859536fc1a8cca637ca00bd29`.
Candidate cc1 SHA256 `e0eb350d658277de051ae7f17c66d562ed91f844cb4edd6096c8eda8bf4e221a`.
Private qualification only; observer not exhaustive; no installation,
commit, push or wider production acceptance.
