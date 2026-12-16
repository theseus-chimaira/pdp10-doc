# PDP-6 GCC O2 optimization results

Date: 2026-12-13

The O2 optimization campaign is closed. The qualified candidate is now
committed on master and installed in the local development toolchain. This
is not a universal correctness or full production qualification claim.
The reference is the consolidated installed compiler V2274. RAM is the
primary objective; execution time and peak stack are independently checked
per profile. Relative ranks are diagnostic, not acceptance gates, as stated
in the existing optimization policy clarification.

## Policy clarification (2026-12-14)

For equal linked resident word counts, both O2 and Os prefer the
faster independently qualified alternative, regardless of which level
originally generated it. Existing absolute size, timing, peak-stack,
semantic, ABI and physical transaction constraints remain unchanged.
Relative ranks alone are not rejection gates. See the equal-size speed
tie-break in GCC-PDP6-PHASE-H-ADDRESSING.MD.

## RAM-first policy clarification (2026-12-15)

The operator withdrew the O2 timing concession. No positive per-profile
O2 timing delta is admissible, even with reduced resident size or stack.
The bounded RAM-first exception applies exclusively to Os. All existing
correctness, RAM, ABI and physical transaction gates remain strict.
See GCC-PDP6-PHASE-H-ADDRESSING.MD, RAM-first timing acceptance.


## Results

| Measure | nofold | legacy |
| --- | ---: | ---: |
| Resident image word delta | -1466 | -1472 |
| Execution tick delta | -484287034 | -483623949 |
| Peak stack word delta | -10 | -10 |
| Changed O2 objects | 174 | 174 |
| Absolute per-profile losses | 0 | 0 |
| Relative O2 timing deficits | 8/256 | 8/256 |
| Positive O2 timing gap | 124228 | 124228 |
| Relative Os size deficits | 108/256 | 108/256 |
| Positive Os size gap (words) | 1075 | 1083 |

Deltas are sums across independent measured profiles, not savings in one
loaded program. O0, O1 and Os objects are unchanged relative to V2274.
The higher relative Os deficit arises from improvements to O2, not from
absolute Os regressions. Do not remove qualified O2 improvements to restore
relative Os rank.

The remaining O2 timing deficits are Stack Pointer Insert (four profiles,
62520 ticks) and Packed QI Array (four profiles, 61708 ticks). These are
retained as diagnostics; no further O2 rank closure is required.

## Qualified optimization mechanisms

The cumulative candidate includes raw paired-word shifts, shared crossing
loads, bounded selector and affine-product reuse, local constant placement,
short forward result-chain layout, redundant scalar extension elimination,
and postallocation register-copy elimination. The final change generalizes
the established forward constant-result check chain to three incoming
check edges. Existing semantic constraints and target instruction patterns
are retained. The final change improves 32 objects by four resident words
and 281820 ticks in each assembler mode, without a stack increase.

## Evidence and limits

H1024: nofold {'EXACT': 536, 'REUSED': 488}; legacy {'EXACT': 536, 'PASS': 32, 'REUSED': 456}. EXACT and REUSED identify
verified identical results, rather than fresh execution of every cell.
G462: all 462 assemblies identical to the immediately preceding candidate;
its four earlier changed movement assemblies retain their exact H1024 object
bindings in both assembler modes. Canonical DAS reproduced all 32 newly
changed objects. Reload 8/8 and V373 16/16 passed. All 16 V202/V203 O2/Os
transaction fixture objects remain identical to their preceding qualified
objects in both modes.

Source base: `1dba590dd8a94c91518fae1394b227726e9fca17`.

Candidate cc1 SHA256: `2fd4e9988aad0a75103ff5479b4a106d74b5483f910276694a4fbb7f42b2fbf0`.

Cumulative patch SHA256: `d76d2ae6177c43cfb631bc14d2b1899c002d45010c120aacfbee92c8d7fd662e`.

The cumulative patch was checked against the original source commit in an
isolated Git index. Concurrent source-name changes remain uncommitted; their overlapping
working-tree changes were reconciled with the O2 commit. The installed
cc1 is the exact qualified binary; the remaining prefix files are unchanged. Applicable fresh physical halfword and
successor observation, V899 and dynamic-array observations, independent KCC
and cross-CPU qualification remain open. Closing the O2 optimization campaign
does not waive any production acceptance gate.

## Integration and installation

Compiler master commit: `38f5c14b73125ff82871a9562dbcff87660d3aa4` (pushed). The O2 branch was
fast-forward merged into master. All six modified committed files are
byte-identical to the qualified source overlays. The concurrent local
renames are not part of this commit. No clean full-toolchain rebuild of
the renamed working tree is claimed.

Installed cc1 SHA256: `2fd4e9988aad0a75103ff5479b4a106d74b5483f910276694a4fbb7f42b2fbf0`.
Previous cc1 SHA256: `90d0bf0d8e4ede9def9aef35450b48dee710f389488a7889b58e428ed5c637a4`.
Only cc1 was replaced. All 8904 other regular
non-symlink prefix files were verified unchanged. Post-install reload
8/8 and V373 16/16 passed with the installed compiler. The previous
compiler is backed up locally. No acceptance gate has been waived.


## Reopened O2 campaign: completed 2026-12-14

The independently qualified O2 and Os improvements and the pointer
subtraction correctness fix are consolidated on the previous installed
Os commit `f2ce65ffb7ea600c16630b25a299ce9de7c85f01`. The final local
skip-pair fold accepts a shared sibling call at O2, retaining the
existing Os ordinary-call/return guard. It saves eight words and 400
ticks across four Stack Pointer Insert profiles without changing peak
stack. No measured O2 timing deficit remains in either assembler mode.

| Measure against previous installed compiler | nofold | legacy |
| --- | ---: | ---: |
| Changed O2 objects | 142 | 142 |
| O2 linked resident word delta | -1150 | -1155 |
| O2 execution tick delta | -5070078802 | -5070224190 |
| O2 summed peak stack word delta | -20 | -20 |
| Changed Os objects | 84 | 84 |
| Os linked resident word delta | -326 | -324 |
| Os execution tick delta | -98815180 | -98918170 |
| Absolute measured losses | 0 | 0 |
| Relative O2 timing deficits | 0/256 | 0/256 |
| Relative Os size deficits | 53/256 | 53/256 |
| Os size gap (words) | 178 | 179 |

H1024 nofold EXACT532/REUSED492; legacy EXACT532/REUSED488/PASS4.
G462 identical462, canonical DAS4/4, existing V202/V203 observer16/16
(256 intervals, 792 requests), reload8/8, V373 expected negative8 and
corrected8, shared-return8/8, immediate checks8/8, pointer subtraction
48/48, sibling replay36 paired profiles/144 executions identical.
EXACT and REUSED are verified object-bound reuse, not fresh execution.

Commit `431089a80f22923a6864af655b54e6add4a9d361` pushed to master,
verified by remote ref. All seven source overlays match the commit.
The exact qualified cc1 is installed; all other prefix files remain
unchanged. Installed driver O2/Os smoke passes. Isolated release
worktree avoids disturbing concurrent local source-name cleanup; the
original dirty master checkout remains at its old HEAD until reconciled.
Evidence: HOME/tmp/gcc-o2-local-tail-check-pair.B9YU0VI4 (manifest,
combined patch, matrix reports, install.log, prior binary backup).
Manifest SHA256 `c609bf6c421c4840b124ff48b0d9cb2c94f142f005255b5fa85eca4fa0eb222c`.
Installed cc1 SHA256 `f9c50a0bbb874759c71bea47817942fd77f43b9c54a5ec2602cda2fe97aa0f55`.
This closes the O2 optimization objective, not the independent KCC,
cross-CPU, outstanding direct physical-access or clean full-build
production qualification. Continue Os under the equal-size speed and
lower-stack preference; preserve all absolute gates.

## Private O2 rank closure after Os improvements (2026-12-15)

The subsequent Os campaign introduced 84 relative O2 timing deficits
without an absolute O2 regression. The private follow-up O2 campaign
now closes all of these deficits in both H1024 assembler modes.
The final change reuses the forward-error-chain layout for an exact
in-place word complement, two guard predecessors and a final bare
return. It keeps both successful guards contiguous, preserving
all memory operations. Four Mixed Stride profiles each save 169200
model ticks at unchanged resident size and peak stack.

Compared with the preceding private candidate, both H1024 modes
pass, all 462 frozen assemblies are unchanged, and there are no
absolute cost losses. Canonical DAS4/4, existing physical observer
16/16, directed72, eight expected negative and eight corrected
field-offset tests, and 36 paired sibling-call profiles pass.
O2 timing deficits are zero in all 256 comparisons per mode.
Relative Os size deficits remain 32 (233 words nofold, 232 legacy),
with four stack deficits (six words). At equal resident size and
without a conflicting stack advantage, Os has ten timing deficits
in nofold and eight in legacy. Four stack-priority conflicts remain.
The next task is Os size reduction; retain every absolute gate.
This is private matrix qualification, not canonical source promotion,
installation or broader CPU and physical-access qualification.

## Resume O2 after Os size closure

The subsequent Os campaign closed every relative resident-size deficit
in both assembler modes. Its absolute improvements are retained; the
resulting relative O2 timing deficits are diagnostic, not regressions.

Extend the qualified nonvolatile native71 pair-result reuse from Os
to O2. Require both ordered SI subregs to cover the same complete DI
pseudo. Return that pseudo directly without changing normalization,
physical representation or memory transaction order. The volatile
path remains unchanged.

Two DI Roots O2 profiles save four resident words, 373246 nofold or
377148 legacy model ticks and one summed peak-stack word. Both H1024
modes pass without absolute losses; G462 exact462 to predecessor,
canonical DAS2, existing O2 observer16, directed72, field-offset eight
expected negatives and eight corrected passes, and sibling36 pass.
O0/O1/Os objects remain unchanged. The Os size gap remains zero.
Relative O2 timing deficits total 12/2451187 ticks in nofold and
14/2908434 ticks in legacy. Production qualification is separate.

## Direct symbolic coordinates for scalar loads

Extend the qualified Os direct symbolic coordinate path to O2 for
nonvolatile full-word scalar loads with the existing named word-origin
and byte-stride restrictions. Retain the conditional second-word
access and the existing residual calculation. Avoid materializing a
separate address accumulator for the second physical reference.

Two generic SF Parameter profiles save one resident word and 373705
model ticks each; two generic SF profiles save two words and 1581140
ticks each. Total improvement is six words and 3909690 ticks in both
DAS modes, with unchanged peak stack. Both H1024 modes pass without
absolute losses; G462 exact462 to predecessor, canonical DAS4,
existing O2 observer16, directed72, field-offset eight expected
negatives and eight corrected passes, and sibling36 pass.
O0/O1/Os objects remain unchanged, and the Os size gap remains zero.
O2 timing ranks are 12/1703777 ticks in nofold and 14/2161024 ticks
in legacy. Production qualification remains separate.

## Native integer pair schedule and bounded symbolic index

At O2, reuse the existing late-tail preserving-store schedule for
nonvolatile native71 integer pairs on the local Type 166 target.
Consume the trailing mask directly as on the qualified Os path;
retain the original physical read/write order and the floating,
volatile and raw72 schedules. The unrestricted integer experiment
passed semantic tests but regressed one raw72 PDP-6 DI Roots profile
by three resident words, 87713 model ticks and one stack word, and
was rejected.

For symbolic native9 pointer formation, admit the existing destructive
pattern at O2 when the immediately preceding RTL definition masks
the index to 7, as already qualified at Os. Reuse the existing
postallocation death and recognition checks and immutable selector
table read. Do not admit unbounded generic indices.

The combined private candidate changes four O2 objects. Relative to
the direct scalar-coordinate predecessor, resident words improve by
4/5 and ticks by 169973/191170 (nofold/legacy); peak stack is unchanged.
Two Scalar Store timing deficits close in both modes. Native71 DI
Roots improves by 19293/40490 ticks across two profiles. O0/O1/Os
objects remain identical, and there are no absolute cost losses.
Both H1024 modes pass (nofold EXACT516/REUSED506/PASS2; legacy
EXACT516/REUSED504/PASS4), G462 exact462 to predecessor, canonical
DAS4, existing O2 observer16 (256 intervals, 792 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
and sibling36 identical. EXACT/REUSED are object-bound evidence,
not fresh execution of every cell. The existing observer covers its
V202/V203 fixtures, not every new integer pair transaction context.

The operator explicitly requests closure of all O2 relative timing
deficits as an optimization objective. The existing absolute acceptance
gates and the independent Os size closure remain unchanged.

| Remaining timing deficits | nofold profiles / ticks | legacy profiles / ticks |
| --- | ---: | ---: |
| DI Roots | 4 / 949204 | 4 / 987622 |
| AC0 Crossword | 4 / 338400 | 4 / 338400 |
| SF Parameter | 2 / 246200 | 2 / 246200 |
| Packed Parameter Array | 0 / 0 | 2 / 397632 |
| Total | 10 / 1533804 | 12 / 1969854 |

Os relative resident-size deficits remain zero in both modes.
Evidence: `$HOME/tmp/gcc-o2-integer-schedule-and-bounded-index.sYzbas7n`.
Manifest SHA256 `7256a05dd0fe2de03918b470c12efbcc388e622b96292915d66916cc4c82bda1`.
Candidate cc1 SHA256 `5883b2e955bfaf14551064ad55db24102581925c7b4e21b1c523feabd0ead37f`.
Private qualification only; no installation, commit, push or broader
production acceptance.

## Native9 literal cost and generic integer-pair selector bias

Price canonical symbolic native9 first-byte constants when materialized
at O2, using the existing exact first-byte word-address proof. A literal
read is more expensive than copying its available accumulator value.
The existing CSE policy can retain and reuse the symbolic value; no new
peephole or access-verification mechanism is needed. A postreload-only
price change had no effect. Pricing all symbolic byte-pointer constants
earlier in CSE introduced one additional stack word in each of four
Packed Pointer Words profiles, so that wider rule was rejected. The
qualified rule leaves halfword and other pointer forms unchanged.

For generic local Type166 O2, reuse the existing Os selector-bias
expansion for nonvolatile byte-aligned complete integer-pair loads:
negate the extracted selector and add the immediate bias in the same
accumulator. Retain the native PDP-6 speed-model path: the unrestricted
O2 trial introduced 780 ticks of loss in each of two native profiles.
Neither selected rule changes physical transaction semantics.

Combined private qualification changes ten O2 objects, improving four
resident words and two summed peak-stack words in both DAS modes,
and 1682582/1681850 model ticks (nofold/legacy). AC0 Crossword closes
all four timing deficits in each mode and Packed Mixed Align improves
four profiles. DI Roots improves both generic profiles by 140982/140250
ticks. No absolute losses; O0/O1/Os objects remain unchanged. Both
H1024 modes pass (nofold EXACT516/REUSED508; legacy EXACT516/REUSED498/
PASS10). G462 exact462 to predecessor, canonical DAS10, existing O2
observer16 (256 intervals, 792 requests), directed72, field-offset eight
expected negatives and eight corrected passes, sibling36 identical.
EXACT/REUSED are retained object-bound evidence, not fresh execution.

| Remaining timing deficits | nofold profiles / ticks | legacy profiles / ticks |
| --- | ---: | ---: |
| DI Roots | 4 / 808222 | 4 / 847372 |
| SF Parameter | 2 / 246200 | 2 / 246200 |
| Packed Parameter Array | 0 / 0 | 2 / 397632 |
| Total | 6 / 1054422 | 8 / 1491204 |

Os size closure remains intact in both modes. Relative Os equal-size
speed deficits rise to 14/1908690 ticks due to O2 improvements, not
absolute Os losses. Existing stack deficits and conflicts are unchanged.
Evidence: `$HOME/tmp/gcc-o2-native9-cost-and-pair-bias.xJlBmXyx`.
Manifest SHA256 `46d23b68112ecdb62b09fe9dc66c9280abdf5c4ba6648d3c969fed3c5cdcad4c`.
Candidate cc1 SHA256 `820f331ee347595a518d4e29b6028b5ce400a0c234c21bb6b2b28e1d1286d660`.
Private qualification only; direct physical contexts and wider production
qualification remain separate. No installation, commit or push.

## Complete subtractive product and immediate halfword copies

At native local Type166 O2, admit the existing short modular
shift/add/sub product in the existing complete-product GCSE policy.
Require a repeated exact MULT equivalence on a decomposed MINUS,
the established target cost and recognizer predicate, and the short
compound shift bound. Retain the existing loop/call-region conditions
and let ordinary GCSE determine availability. Do not retain partial
products across calls merely to reconstruct the same coordinate.
Generic and size-mode product policy is unchanged.

Reuse the existing Os halfword-copy rematerialization before O2 block
layout. Its existing CFG, hard-register liveness, recognition, and
single-word immediate guards apply unchanged. Replace the two copies
with the immediate and eliminate the unnecessary carrier, then update
liveness before the shared error-result and block-layout passes.

Disabling direct named physical coordinates for odd-displacement
nonvolatile DI loads increased all four DI Roots profiles by one
resident word and 110808--112868 nofold ticks; retain the direct path.
The subtractive-product-only increment improved two native profiles
by ten resident words, 280116/273566 ticks and two summed peak stack
words. The independently tested halfword rule improves six profiles.
Do not sum overlapping effects: the combined qualified candidate
changes six O2 objects and saves 16 resident words, 1489154/1376880
ticks (nofold/legacy), and two summed peak stack words in each mode.
DI Roots improves all four profiles by 357116/350166 ticks, and Packed
Mixed Grid improves both native profiles. No absolute regressions
against predecessor or installed baseline; O0/O1/Os objects unchanged.

Both H1024 modes pass (nofold EXACT516/REUSED504/PASS4; legacy
EXACT516/REUSED502/PASS6), G462 exact462 to predecessor, canonical
DAS6, existing O2 observer16 (256 intervals, 792 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
and sibling36 identical. EXACT/REUSED retain object-bound evidence.

| Remaining timing deficits | nofold profiles / ticks | legacy profiles / ticks |
| --- | ---: | ---: |
| DI Roots | 4 / 451106 | 4 / 497206 |
| SF Parameter | 2 / 246200 | 2 / 246200 |
| Packed Parameter Array | 0 / 0 | 2 / 397632 |
| Total | 6 / 697306 | 8 / 1141038 |

Os size closure remains intact. Relative Os stack deficits increase
to five profiles/seven words as a consequence of O2 stack improvement,
not an absolute Os loss. SF Parameter diagnosis points to the guessed
failure-edge layout of consecutive pre-loop checks; the corresponding
policy change has not been tested. Legacy-only Parameter Array has a
357997-tick relative change per generic profile between assembler
modes; it requires separate analysis, not a finding of an assembler
correctness defect.
Evidence: `$HOME/tmp/gcc-o2-complete-product-and-halfword-copy.5iZzY35E`.
Manifest SHA256 `7d30d47d5a5b24a6682836cc408e255c9c8d99526fb0f2f90b6baa3aea547d45`.
Candidate cc1 SHA256 `d95d20e115993ca96ff3bb933bffd28e91b3c973f05c5143d5a599c0e813ddaa`.
Private qualification only; no installation, commit, push or wider
production acceptance. The observer covers existing fixtures rather
than all physical access contexts.

## Shared preloop error-chain layout

Extend the existing forward-error-chain layout policy at local Type166
O2. Two adjacent constant inequality guards may share a one-word
failure result with the following loop's unlikely failure exits.
Require the existing single-result/terminal-return recognition,
ordinary CFG edges, consecutive sole-predecessor success blocks,
a loop-entry fallthrough, two preloop guards and at least two loop
failure edges including exactly one fallthrough. Preserve the adjacent
success path rather than placing the common error block between the
guards based on guessed probabilities. Never override measured branch
probabilities. The normal CFG layout machinery preserves all edges.

Sixteen O2 objects improve without resident-word or stack cost:
SF Parameter and Packed Parameter Pair each save 376000 ticks per
profile, Packed Mixed Byte saves 84600 and DI Roots saves 37600.
Total reduction 3496800 ticks in each DAS mode. SF Parameter closes
both remaining relative timing ranks in each mode. O0/O1/Os objects
remain unchanged; no absolute losses against predecessor or installed
baseline. Re-testing the previously rejected native selector-bias
extension after these layout changes still adds 780 ticks in each
native DI Roots profile; do not adopt it.

Both H1024 modes pass (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED492/PASS16), G462 exact462 to predecessor, canonical
DAS16, existing O2 observer16 (256 intervals, 792 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
and sibling36 identical. EXACT/REUSED retain object-bound evidence.

| Remaining timing deficits | nofold profiles / ticks | legacy profiles / ticks |
| --- | ---: | ---: |
| DI Roots | 4 / 300706 | 4 / 346806 |
| SF Parameter | 0 / 0 | 0 / 0 |
| Packed Parameter Array | 0 / 0 | 2 / 397632 |
| Total | 4 / 300706 | 6 / 744438 |

Os size closure and previous absolute improvements remain intact.
Relative Os equal-size timing deficits are 14/2660690 ticks as a
consequence of the O2 improvements; relative stack deficits and
stack conflicts are unchanged. The two generic nofold DI Roots
deficits are now only 6580 and 5200 ticks, with larger native gaps.
Evidence: `$HOME/tmp/gcc-o2-preloop-error-chain.yjUjk7ks`.
Manifest SHA256 `254f71216a315297b2e15cc956f51d808de0c56f88ffd018e19b88d2d0ba071f`.
Candidate cc1 SHA256 `4c836ff05733ae11eff6ed551bc724395c4105ab154269eb0653e8f49fc476ff`.
Private qualification only; no installation, commit, push or wider
production acceptance. The existing observer is not exhaustive.

## Scalar and halfword selector counts

Reuse the existing Os immediate-bias calculation for nonvolatile
byte-aligned partial scalar loads from word-addressed named roots
under generic local Type166 O2. Under native PDP-6 O2, admit the
existing direct selector-count halfword load for ordinary named and
parameter roots, as already used for volatile halfword loads. Keep
the conditional second-word access, representation, and signedness
handling unchanged. Do not change O0/O1/Os or volatile access policy.

The scalar-bias-only alternative passes both H1024 modes and saves
four resident words and 293193/294337 ticks. The unrestricted direct
halfword alternative passes both modes and saves 32 words and
1995365/1994553 ticks, closing DI Roots, but opens two relative Os
size ranks totaling 12 words. Use the cost-model split to preserve
the established Os size objective: the generic assemblies match the
scalar-bias alternative and the native assemblies match the direct
halfword alternative. Combined four changed O2 objects save 16
resident words and 1105324/1105124 ticks, with unchanged peak stack
and no absolute losses against predecessor or installed baseline.
All O0/O1/Os objects are unchanged.

Both H1024 modes pass (each EXACT516/REUSED504/PASS4), G462 exact462
to predecessor, canonical DAS4, existing O2 observer16 (256 intervals,
792 requests), directed72, field-offset eight expected negatives and
eight corrected passes, sibling36 identical. EXACT/REUSED retain
object-bound evidence. All 256 nofold O2 relative timing ranks and
both Os size matrices close. DI Roots closes in legacy too.
Only two generic legacy Packed Parameter Array timing ranks remain,
198816 ticks each (397632 total). The broad volatile parameter byte
two-position rule saves seven words and 1031364 nofold ticks per
generic Parameter Array profile but adds one peak stack word in
each generic Mixed Byte profile; reject that broad admission.
The legacy Os assembly executes 72 fewer MOVEs after folding; no
assembler correctness defect has been established. A narrower
coordinate rule needs separate qualification, including size ranks.
The independently tried acyclic error-chain extension improved
eight profiles on the scalar-bias alternative with four additional
cost-neutral changes; it was not combined or fully qualified.

Evidence: `$HOME/tmp/gcc-o2-halfword-count-policy.VlVHFeQe`.
Manifest SHA256 `543a5b7d2084db543915bd9902702d6bd91667907a38ce80aa885636359e11e1`.
Candidate cc1 SHA256 `7b80561db872b89a836970c25275dd5b6b84be1c205abdf4836afcb407422435`.
Private qualification only; no installation, commit, push or wider
production acceptance. The existing observer is not exhaustive.

## Shared preloop complemented error result

Reuse the existing preloop error-chain layout also when the common
one-word error result complements its return accumulator in place.
The structural requirements on two adjacent preloop guards, ordinary
forward edges, unlikely loop failure exits and terminal return remain
unchanged. Only block layout changes; the result calculation and CFG
edges are preserved. The separate complemented-result rule for a
bare return remains unchanged.

Twelve changed O2 objects save 2707200 model ticks in each DAS mode
with identical resident words and peak stack. Packed Parameter Array
generic profiles save 423000 ticks each, native profiles 253800 each;
Packed Union Root and Packed Word Stride save 169200 per profile.
Both remaining legacy generic timing deficits close, with O2 now
224184 ticks ahead of Os in each. The rejected broad volatile-byte
load change is unnecessary. No absolute regressions against the
predecessor or installed baseline; all O0/O1/Os objects unchanged.

H1024 passes both modes (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED496/PASS12), G462 exact462 to predecessor, canonical
DAS12, existing O2 observer16 (256 intervals, 792 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
sibling36 identical. EXACT/REUSED retain object-bound evidence.
All 256 O2 timing comparisons per mode now satisfy the objective.
Os size deficits remain zero in both modes. Relative Os stack
deficits remain five (seven words), equal-size timing deficits 14
(2660690 ticks), and stack-priority conflicts six (23316578 ticks).
The complete O2 timing-rank objective is closed in both DAS modes;
this is not independent production qualification. Against the
installed baseline, 312 changed profiles save 2631/2636 resident
words, 9500084518/9498130886 model ticks and 129 summed peak-stack
words in nofold/legacy respectively.

Evidence: `$HOME/tmp/gcc-o2-complement-preloop.ixrQzg1E`.
Manifest SHA256 `ff1a65389e8d1a5542e1c9799672e7e820b174549f7faf972487faf335fafc15`.
Candidate cc1 SHA256 `ad3c4b645cbfe525b146aa3cc5c2ce5d3596f12c5f72a0f313ab917d161e9b80`.
Private qualification only; no installation, commit, push or wider
production acceptance. The existing observer is not exhaustive.


## Rejected local inner-loop initializer carriers

The experiment kept inner-loop initializer constants local rather than
hoisting them across calls. Four O2 Indirect Root profiles reduced
resident size from 747 to 744 words and peak stack from 15 to 13 words,
but increased time by 118576 model ticks each (0.534 percent nofold,
0.535 percent legacy). Both H1024 modes and additional checks passed.
The operator rejected the timing tradeoff for O2. Do not adopt this
candidate or treat its historical qualification as promotion authority.
Retain measurements for future investigation only:
`$HOME/tmp/gcc-local-initializer-carriers.f90WeKNO`.
The prior qualified compiler is restored. No installation or commit.


## Local initializer carriers with dead deposit extension elimination

Combine the previously rejected local inner initializer motion policy
with an independently useful physical narrow-deposit simplification.
A physical ZERO_EXTRACT store to SImode memory consumes only its low
field-width source bits. At O2 after allocation, require the adjacent
private QImode register copy and zero extension to a hard SImode
register, a constant field width no greater than BITS_PER_UNIT, and
an exact dead source note on the deposit. Exclude address overlap
with the eliminated register, frame-related instructions and notes
on the removed definitions. Substitute the original word register
using existing RTL recognizer validation, clear obsolete links and
remove the dead copy and extension. No physical memory operation is
removed or reordered. Keep the existing basic-block boundary helper.
The local initializer rule remains the earlier bounded profitability
restriction, using the existing loop motion and invariant machinery.

Against the restored pre-exception baseline, all four Indirect Root
O2 profiles now save five resident words (747 to 742), two peak-stack
words (15 to 13) and 49809 ticks each. Nofold 22209689 to 22159880;
legacy 22167389 to 22117580. The prior 118576-tick increase is more
than offset by eliminating the redundant deposit copy and extension.
Nested Root, Union Root and Word Stride each improve four profiles,
with two fewer resident words per profile and respective tick savings
of 171155, 336460 and 167800 per profile. Total sixteen changed O2
profiles: -44 resident words, -2900896 ticks, -8 summed peak-stack
words per mode. Strict O2 per-profile timing and RAM gates pass against
predecessor, installed baseline and fixed policy anchor. No exceptions.

Both H1024 modes pass (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED492/PASS16), G462 exact462 to predecessor, canonical
DAS16, existing observer32 (512 intervals, 1584 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
sibling36 identical. Observer not exhaustive. O0/O1/Os unchanged.
Installed comparison: 341 changed profiles, 3377/3381 resident words,
9791772675/9790286548 ticks and 161 summed peak-stack words saved.
Sixteen relative Os size deficits (32 aggregate words) arise from
real O2 gains; do not reject or inflate the O2 code to close them.
Os stack, O2 timing and admissible equal-size Os timing remain closed.
Indirect Root peak Os/O2 is 12/13; base Fixed Parameter remains 41/43.
Two equal-size stack-priority conflicts remain, totaling 19360882
model ticks per mode. Eight aggregate words remain of the original
six-profile O2 stack target. A probe of the remaining zero initializer
carrier found that the existing motion predicate accepts keeping it
local, but its final placement is still outside the enclosing loop;
the cause is not yet resolved. Do not claim a third saved word.
Evidence: `$HOME/tmp/gcc-local-carrier-deposit.vXEjBL1B`.
Manifest SHA256 `de670f8e797cb8390c00d304c068d886727e65000a2baac39f3009350054ccd9`.
Candidate cc1 SHA256 `412f937b0b2b96cc9769f62f03fcc75b96c2b419b8628bdc248f05e0fbf461bc`.
Private qualification only; no installation, commit, push or wider
production acceptance. The prior standalone initializer experiment
remains rejected; the timing exception is still Os-only.


## Private zero initializers and indexed mask shift counts

Retain the nonvolatile zero initializer carrier through both loop
motion passes, including when its UID is now part of the second
pass's original UID range. Retain the established behavior for
volatile deposit groups, where later independent deposits can share
that carrier. The broad zero rule was rejected: four Nested Root
profiles saved one stack word but added one resident word and 33156
model ticks each. Combine two full-word register clears separated by
up to two independent immediate materializations with the existing
SETZB pattern, using the existing straight-line boundary and physical
AC predicates and recognizer validation. No memory operation changes.
Four Indirect Root O2 profiles now have peak 12 (previously 13,
originally 15), resident 742, and 7952 fewer model ticks each.

For a full-word 1 shifted left by 35 minus an unsigned remainder
modulo 36, expand the bounded residual into a negated register and
reuse the existing indexed physical shift with immediate bias. This
avoids a second constant carrier throughout the mask-generation loop.
Also retain the short subtractive affine coordinate with scale
2^n-1 and immediate bias locally when its only use is a nearby
hard-register call argument; use the existing GIV profitability
analysis and single-use metadata. Cover both the biased coordinate
and its sole precursor, otherwise the latter still becomes a spilled
induction variable. Preserve existing recurrence legality, never force
motion or replace memory operations. Both base Fixed Parameter O2
profiles reduce peak 43 to 41 words, save eight resident words and
2517530 nofold ticks each. The native profiles also improve. All six
original O2 stack targets now equal Os peak stack.

Thirty O2 profiles change in total: 106 resident words, 45463483/
45547749 ticks (nofold/legacy), 34 summed peak-stack words saved.
Both H1024 modes pass (nofold EXACT516/REUSED508; legacy
EXACT516/REUSED478/PASS30), G462 exact462 to predecessor, canonical
DAS30, existing observer32 (512 intervals, 1584 requests), directed72,
field-offset eight expected negatives and eight corrected passes,
sibling36 identical. Observer not exhaustive. O0/O1/Os unchanged.
Strict per-profile gates against predecessor, installed reference and
fixed anchor pass without exceptions. Installed comparison: 348
changed profiles, 3483/3487 resident words, 9837236158/9835834297
model ticks and 195 summed peak-stack words saved. Relative Os size
26 profiles (80/79 words); Os stack and O2 timing ranks closed.
Base DI Roots 71-bit now has equal RAM but Os 52263/52123 ticks
slower; base72 equal resident size, Os peak 30 vs O2 31 and Os
14223/18063 ticks slower. These are diagnostic results of O2 gains,
not absolute regressions. All original six stack targets are met.
Evidence: `$HOME/tmp/gcc-local-call-coordinate.S9GgMKBR`.
Manifest SHA256 `40f026fb40777a0fe0a160ca9d7e7db3338fe080dc9cca5673f024d79134c2e8`.
Candidate cc1 SHA256 `34e4d9586391acaffa693e047bc858d46295d53588f6c582dcc98a7437e9ccb5`.
Private qualification only; independent production release and clean
source integration verification remain required.


## Development installation and source consolidation (2026-12-15)

Published GCC master commit `9dad58d44091ad4e5810e6959685e2c6d9410fd8` integrates the
qualified stack campaign with the canonical source names. A fresh
out-of-tree build reproduces both H1024 matrices exactly in object,
resident size, model ticks and peak stack. G462 has 424 exact hashes
and 38 comment-only RTL pattern renames; all 38 reassembled objects
are identical. Existing observer32 (512 intervals, 1584 requests),
directed72, selected SIMH cross-CPU matrix388 (GCC280, KCC108), staged
library ABI32 links/64 guests, math4 and stdio archive checks pass.

Installed cc1 SHA256 `d2d5e34452879fcc1ac106e0785e20aa9d856f36737c8d4dbcec8cd698d6206c`.
Previous cc1 SHA256 `3d7610f1b4003a2481f9db5ea22f0ecab3cedae60c12f207456363d2a3c5de8e`.
Installed frame-address reload8 passes. Only cc1 replaced; all 9028
other regular non-symlink prefix files verified unchanged. Six
original stack targets reached; O2 timing remains strict, no absolute
losses or timing exceptions. Existing runtime archives are retained.
The active consolidation manifest is
`pdp10-testkit/manifests/GCC-CONSOLIDATION.json`
(SHA256 `5bde20dfafa0c18a4350dd4b357168742fa2fb454b0940760ff9d103fc0669e4`).
Evidence: `$HOME/tmp/gcc-clean-integration.qzgGikC9`.
This is the qualified development compiler, not the complete
production release or archive migration. Independent KCC performance
comparison and broader physical observation remain open.

## Native development compiler installations (2026-12-15)

The compiler source at da6f7709d391cbd42c5059498c449676b210ad7b
was built with committed KCC 07a922c, DAS a2658ee and daimos-tools
9796d28. GCC 9efa10c3 adds explicit GNU make selection (gmake by
default on OpenBSD); the tested patch does not change target compiler
code. The explicit MAKE=gmake build/install path passes on Devuan.

| Host | Production prefix | Installed cc1 SHA256 |
| --- | --- | --- |
| Alpine x86-64 | HOME/cross | abf681534b0efca9ed576f1cc4ff7bace1a7010069a170a55ec92e36ee4da7c1 |
| Devuan x86-64 | /usr/local | 9b99ba60973701eb88b17172b4ec4d52a19099db15054d86d17366769cf7dd17 |
| Termux AArch64 | HOME/cross | 209fda91331c10a97a479f8e3605c8aa09e3b6338faeffa6d5ab0fd569315455 |

All three native builds and staged/installed checks pass. The 81
target files (49 DOBJ, 16 DXR and 16 maps) from the existing frame
address and memory fixtures match the previous qualified compiler
exactly across base/PDP-6, both integer ABIs and O0/O1/O2/Os. The
installed tree comparison covers 138 files/links on each x86-64
host and 126 on Termux. The actual previous Alpine runtime set
(73 files, including all four libgcc archives) is retained byte for
byte on all three hosts; no new runtime archive is promoted.
GCC driver, host compiler, headers and the required DAS/DLINK/DARC
tools are installed; KCC and the excluded emulator installations
are not replaced. Existing common archives in other KCC views
are not requalified by this installation.

On the relocated Alpine production candidate the existing frame
address reload test passes 8/8 on AAP/SIMH. A separate staged
new-runtime replay passes 32 ABI links and 64 guest runs, but does
not constitute a complete runtime migration gate. Build logs contain
existing machine-description/legacy documentation warnings; the
GCC host build suppresses host-C warnings and is not warning-free
qualified. Earlier files were backed up before publication.

This earlier snapshot was not installed on OpenBSD 8.0 octeon.
The subsequent fa78b6c1 compiler and common-libc release completed
installation on Kerberos on 2026-12-16; see
PDP10-COMMON-FREESTANDING-LIBC.MD for the current four-host
qualification. The earlier three-host hashes above are historical.

Evidence: HOME/tmp/gcc-four-host-install.rcjfBscf (coordinator),
with host-specific paths and publication logs. This is a scoped
development compiler installation, not complete system acceptance.
