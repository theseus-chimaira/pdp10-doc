# PDP-6 GCC Phase H arithmetic optimization

The records cover modular arithmetic, shift counts, division, scalar products and residual arithmetic. Preserve exact integer ABI semantics and the recorded admission guards.

Current campaign results: [O2](GCC-PDP6-O2-OPTIMIZATION.MD) and [Os](GCC-PDP6-OS-OPTIMIZATION.MD). The following original records retain their historical candidate identities, measurements, commands and scope.

## Narrow floor divmod

Historical record: PDP-6 GCC Phase H: compact narrow floor DIV pair V1215.

2026-12-10. V1205 retains writable quotient and remainder SUBREGs
through RTL floor normalization; reload still copies both. V1206
introduces a six-instruction floor DIV pattern, then copies results.
V1207 consumes the normalized pair directly. The pattern uses the
existing Type166 widened DIV sequence, tests the signed remainder
and, when negative, decrements q and adds divisor to r. It does not
substitute IDIV or change the signed MIN contract. V1205/V1206 were
assembly-only. V1207 H1024:12 fresh changed PASS, -132 resident
words,-1527332 ticks,-4 stack words, but four O2 time regressions
(+9039 each). Representative run has four extra guest steps,
including five extra MOVE executions; not purely a layout issue.

V1211 selects compact floor DIV only for size and proved canonical
native narrow slots with existing residual proof. Speed expansion
retains explicit RTL control flow for allocation and scheduling.
H1024:548 exact/476 reused,4 changed objects hash-identical to fresh
V1207 qualification, -60 summed words,-1127764 ticks,-4 summed
stack words, no absolute regression. G462 object exact; 22 assembly
text differences. Both V1209/V1213 reuse V142b for 23040 checks each
on exact H1024 narrow function bodies in16 profiles on AAP/SIMH,
including 36-bit signed count extremes. Not a general DIV allocator
qualification. at_uchar6 PDP6 Os 19->16, at_char7 Os18->16;
O1/O2 unchanged in V1211. KCC shorter44/814, Os22/256 (4 fewer
losses), O2 156/256. Total -9963 summed resident words vs V1038.
Private candidate only, production unchanged; clean/legacy gates open.

Manifest PDP6-GCC-PHASE-H-NARROW-FLOOR-DIVMOD-20261210-V1215.json
SHA256 33e2da90e91e2c10a8458a35935e3f27c69d24b1b82dddbf102e0ac390328fa6.

## Trunc compare

Historical record: PDP-6 GCC Phase H: lowpart comparison and residual reuse V1262.

2026-12-10. V1254 retained three-step typed residual CSE facts but
extended lifetimes of full and truncated integer values, leading to
two additional saved ACs at O2/Os. V1257 tried a depth-limited
lowpart proof; assembly-only, no target function change. V1258
tracks required low bits through explicit lowpart SUBREG and
ZERO_EXTEND operations and valid CSE equivalence classes. Given an
explicit zero extension of the proved lowpart, equality/inequality
with the full SI register is equivalent to an AND/zero test of its
upper bits. Bound recursive exploration; use existing target
AND-zero conditional-jump pattern. Restrict to optimized local
Type166. No additional pointer-origin or alias assumptions.

H1024:548 exact/464 reused/12 fresh PASS; -76 summed resident words,
-1748360 ticks,unchanged stack,no absolute regression vs V1249.
G462 exact assembly. change() O1 106->98 (KCC83), O2/Os100->93.
V1261 uses existing V142b guest runner; 48 runs,82 36-bit input words
per run,328 record calls and902 comparison calls each, including
independent operands, signed extension and changed source controls.
All24 change bodies match original H1024 modulo local labels.
Not exhaustive of arbitrary RTL graphs. Other probes need not
trigger the rule. The private candidate shares an existing target
CSE compile guard; separate feature guard and integration review
remain before production promotion. KCC shorter36/814, Os22/256,
O2 156/256. Total -10983 summed resident words vs V1038. V1258
private candidate; no installation or new policy exception.

Manifest PDP6-GCC-PHASE-H-TRUNC-COMPARE-20261210-V1262.json
SHA256 6fe8528b476e0327f4edfbffa3bb7cb920bcae3eca4e60ce52df9e3ca32bfbf7.

## Signed div split

Historical record: PDP-6 GCC Phase H: signed DIV sharing with preallocation split V1322.

2026-12-11. V1310 keeps the original dividend visible in the
signed SI DIV/MOD parallel and lets CSE share both results, but
matching reload changes the bitfield register allocation. V1317
uses the existing preallocation split pass to restore the explicit
dividend-to-pair-lowpart copy, followed by the established
pdp10_sdivmodsi4_166 pattern. V1318 requires a register pair,
nonoverlapping divisor and distinct dividend lowpart. The split
creates no new pseudos, retains matching constraints and the
Type166 widened DIV and +1 special case. V1317 assembly-only;
six focused assemblies match V1318. V1315 not implemented.

H1024:308 exact/704 reused/12 fresh PASS,-12 summed resident
words,-55920 model ticks,unchanged stack,no absolute regression.
All twelve changed objects are bitfield-cast-promotion-v1. The
four V1310 O2 losses disappear. G462:276 byte-identical objects,
186 identical assembler texts without a new object; eight
comment-only changed texts among the identical objects. Inherited
G462 qualification, not an additional whole-program replay.
V1321 reuses V55 inputs and V142b guest runner:64 model runs,
62 signed input pairs per run PASS. All12 optimized V1318 qr
profiles contain one DIV instead of two; O0 retains two.
O1 qr 24->11,qr5 18->8 instructions. Not exhaustive arbitrary
RTL overlap or hardware timing; general DIV allocation open.
KCC shorter28/814,Os22/256,O2 152/256. Total -20531 summed
resident words vs V1038. Private candidate, production unchanged.

Manifest PDP6-GCC-PHASE-H-SIGNED-DIV-SPLIT-20261211-V1322.json
SHA256 fcdffe78adbf38278f86fb2a774ed81801232eecc063a4d236b136b19136e8c5.

## Variable div pair

Historical record: PDP-6 GCC Phase H: variable unsigned DIV pair V1387.

2026-12-11. V1378 retains the V1362 read/write DI result-pair
pattern and its guarded preallocation split. Restrict V1330's
complete simultaneous word-definition recognition to UDIV/UMOD
with identical operands and a register divisor. Explicit old
source dependencies remain scanned. Other complete word pairs,
including constant division, retain original flow analysis;
generic accounting and allocation optimization remain open.

H1024:304 exact/704 reused/16 fresh PASS,-476 summed resident
words,-2401668 ticks,-128 summed stack words,zero absolute
losses vs V1318. Only bitfield-cast-promotion-v1 changes.
G462:300 exact assembly/122 changed text object-identical/40
changed objects,40 paired programs PASS,-316 words/-2339806
ticks/-8 stack. All32 H and4 movement losses of V1369 absent.
V1381 64 guest runs,110 input pairs/run PASS.

One natural G462 timing loss remains: residual-72-base-O2,
-5 words,+1803 ticks,0 stack. V1384 controlled replay adds five
unreachable diagnostic-only words after divmod, restores original
map and gives22696831 ticks vs22701927 baseline and22703730
natural candidate. Candidate and padded opcode counts, steps,
and memory-request counters identical. V1386 extracts exact
emitted divmod bodies, actual input19/7, return205; fixed
entry/caller placement, repeat counts1,33,65, both models pass.
Repeat slopes show one fewer instruction and5096 fewer model
ticks per call-plus-control. Placement difference6899 ticks;
classify the one natural loss under V1236. No production padding,
no blanket timing tolerance. V1385 last increment assertion
mistakenly64, corrected to32 in V1386.

KCC shorter28/814,Os18/256,O2 156/256. O2 relative rank worsens
by4 without absolute losses; Os improves by4. Total -21007
summed words vs V1038. Private candidate, not installed. Cost
model requalification, generic flow/constant DIV, valid-domain
and release gates remain open. No broader architecture or
physical timing claim.

Manifest PDP6-GCC-PHASE-H-VARIABLE-DIV-PAIR-20261211-V1387.json
SHA256 1b942e8fba0419f61c06515c305b4b4ed67e56fb07620309918c732289fda220.

## Constant div pair

Historical record: PDP-6 GCC Phase H: constant unsigned DIV pair V1393.

2026-12-11. V1388 extends V1378 complete simultaneous UDIV/UMOD
word definition recognition to CONST_INT divisor. Identical
sources, disjoint full-word coverage, and pre-reload pseudo
checks remain mandatory. Positive constant nonextended Type166
uses a separate read/write DI result pair pattern before the
more general constant pattern. The preallocation split moves
the dividend into the first AC, preserving CSE operand identity
before the split. No new pseudo. The DIV sequence copies that
AC into the second AC, shifts the high word, clears the low
word sign bit and issues DIVI or literal DIV. No change to
one/high-bit divisor handling or other complete pair analysis.

O1 q36 8->5,r36 8->6,qr36 9->8 static instructions. H1024:
248 exact/608 reused/168 fresh PASS,224 objects changed relative
to V1378,-484 summed resident words,-39171086396 model ticks,
-248 summed stack words,no absolute regressions. All32 V1369
H loss profiles improve vs V1378. G462:332 exact assembly,
126 text-changed object-identical,4 actual changed objects
(wide-carry-v60v);all4 paired programs PASS,-16 words/
-11313848 ticks/-8 stack,no new losses. The V1387 classified
residual-72-base-O2 placement loss retains byte-identical input
object and assembly; prior qualification applies, no fresh
placement claim. V1391 reuses V416/V546 vectors and V142b
runner,64 model runs,121 pairs/run,including paired constant
36 and literal octal1000003, both result orderings.

Total -21491 summed H words vs V1038. KCC shorter28/814,
Os18/256,O2 156/256 unchanged. Private V1388 candidate, not
installed. Generic non-DIV flow bookkeeping, unsigned cost
requalification, remaining release gates and untested target
architectures remain open. No physical hardware timing claim.

Manifest PDP6-GCC-PHASE-H-CONSTANT-DIV-PAIR-20261211-V1393.json
SHA256 2867ce89a835ebd6acd8fda5afd39302ac594e653672c408c2f01069debdc3db.

## Modular mul low

Historical record: PDP-6 GCC Phase H: modular low multiplication V1440.

2026-12-11. V1434 replaces the allocated MUL/canonicalize pair for
positive (2^a+1)*2^b constants by MOVE/LSH/ADD and optional LSH when
its high AC is dead, the input equals the high AC and the low result
is the adjacent AC. The exact modulo-36-bit result does not require
MUL sign reconstruction. No new registers, spill slots or runtime
helpers. Native speed pricing remains unchanged; optimized local
Type166 fallback only. V1179 broad ADD price is not retained.

V1427 and V1430 functionally passed H1024 but introduced respectively
2 and 6 absolute H losses; V1427 also 3 G size losses. Rejected.
V1434 H1024 248 exact/740 reused/36 fresh PASS,60 changed objects,
-272 resident words/-75141566 modeled ticks/0 stack vs V1418,
zero absolute losses vs V1418/V1038. G462 all object identical
(332 assembly exact/130 text changes). V1438 64 paired model runs,
459 independent modular products per run; 12 coefficients reached
new pattern in base O1/O2 for both ABIs. V1439 existing observer:
24 paired cells,2688 stores/8064 exact requests,all put_h bodies
match H1024 modulo labels. Not an exhaustive physical-access proof.

V1434 private candidate,-22275 summed H words vs production V1038.
General early cost tuning deferred. No rank census or production
installation. V1291 unimplemented, valid-domain and release gates
remain open; policy unchanged.

Manifest PDP6-GCC-PHASE-H-MODULAR-MUL-LOW-20261211-V1440.json
SHA256 39f5f2af4887f479398a240b998ab09a61cf4f79736ee51cfefa83bc6fe5bfba.

## O2 scale frame

Historical record: PDP-6 GCC Phase H: O2 modular scale and frame destination V1730.

V1710 extends proved symbolic origins, rematerialization and CSE
expiry to O2: 256 PASS, -6316 words/-2355005993 ticks/-72 stack
vs V1693, 20 stack losses. V1712 adds single-register GIV grouping
and attempts atomic scale for O2: -6504/-2414566391/-108, eight
stack losses and two mixed-grid size/time losses. Both rejected.

V1715 isolates atomic scale selection, separates V1434 coefficient
decomposition from its legacy post-reload guard, and uses the
existing native timing cost model for profitability and RTL costs.
256 PASS, -268/-47291929/-36, four copy-related losses. V1718
post-reload peephole matches a dead modular product, transfer and
frame selector. It computes the product in the final selector AC,
requires dead intermediate registers, disjoint source/destination
and independent address; existing scratch reused. Removes two
copies per matched sequence without extra live registers.

H1024 both modes PASS,20 O2 objects changed,zero absolute losses
vs V1693 and V1454. Nofold -280 words/-47527399 ticks/-36 stack;
legacy -280/-47527649/-36. Cumulative vs V1454 nofold
-11312/-3773729225/-340; legacy -11320/-3777655063/-340.
G462:459 text exact,1 comment-only change,460 object exact;
two short16 O2 changes each -13 words/-66625 ticks/-4 stack,
replayed both DAS modes and both emulators.

V1723 32 guest PASS,612 products/run. 16 coefficients reach new
atomic RTL at candidate base O2 and both Os architectures; native
PDP6 O2 standalone fixture does not reach that pattern. V1727
reuses V206 observer and exact measured SC parameter H objects,
8 PASS,128 intervals,384 requests, including private parameter
storage. Other object accesses/selector table reads not observed.

Policy V1709 unchanged. Os0/256 (28 ties),O1 0/256,O2 166/256
(12 ties),KCC0/814 (30 ties). Next: resolve broad symbolic/GIV
stack losses and prevent new relative Os deficits, then requalify.
Private candidate; V1454 installation unchanged; clean release
still pending. Earlier experiments retained in manifest.

Manifest PDP6-GCC-PHASE-H-O2-SCALE-FRAME-20261211-V1730.json
SHA256 8456c2b31dbf7d385680969496f374dfc77464e9f80b68ea5d5cee3ba55bf4e4.

## Loop shift count

Historical record: GCC PDP-6 Phase H: loop-local variable shift immediates V2046.

### Policy

For local Type166 O2, retain simple single-use positive halfword
constant definitions inside call-free loops if the use is a variable
shift value, or a subtraction whose result has a single use as a
variable shift count. Materializing MOVEI directly into the result
avoids keeping an extra invariant accumulator and copying it on each
iteration. Existing loop legality and dependency checks apply.
Ordinary constant SETs with REG_EQUAL can be marked move_insn;
exclude library-call notes and dependencies rather than all move_insn.
The broader V2037 rule interfered with induction reduction, causing
four 2948-tick increases. V2039 preserves other subtraction users,
eliminating those losses. Extending the same policy to Os (V2044)
has no object-level effect.

### Qualification

V2040 and V2041 H1024 each PASS,56 changed only O2. Compared with
V2038, nofold saves102 resident words,1,303,034,315 model ticks and
76 summed peak-stack words. Legacy saves102/1,304,248,255/76.
No absolute regressions. All462 G assemblies match V2038.
Existing V202/V203 physical observer V2043 passes32 profiles,
512 marked intervals and1584 ordered memory requests; all16
candidate objects match H exactly. V373 eight corrected passes and
eight expected control failures reproduced.

O2 rank violations remain132/256,16 ties. Positive nofold rank gap
falls from4,487,305,432 to3,282,580,450 ticks (26.85 percent).
Legacy gap3,284,119,838. O1 zero violations. Os has two relative
size violations, one word each, in Wide Transactions 71-bit base
and pdp6. Os code itself unchanged. Retain V2038 as the closed-size
reference and reconcile the new relative deficits; V1809 phase
policy does not relax absolute gates. Fresh KCC and consolidated
release qualification remain open. No production installation;
V375 unchanged. No fresh parameter-specific physical observation.

Manifest PDP6-GCC-PHASE-H-LOOP-SHIFT-COUNT-20261212-V2046.json
SHA256 436e821a2da0ec3833f457ce79200589569ec05da755212cfa689d9f1ab6f1b0.

## Indexed shift difference

Historical record: GCC PDP-6 Phase H: indexed logical shift difference V2147.

### Policy

For local Type166 O2, a dead shift-count register holding C-R
can instead hold -R when the existing V1171 indexed LSH supplies
the constant displacement C. The postreload rule matches a
straight-line constant initialization, subtraction, constant
shifted-value initialization and tied logical shift. Require
ordinary complete SETs, a nonfixed/nonzero count AC, a dead count
after the shift, a bounded constant and no intervening block
boundary. Reuse existing RTL and effective-address shift semantics.
No additional pseudo, scratch AC or data access is introduced.

Example (octal): MOVEI 4,043; SUB 4,7; MOVEI 5,1; LSH 5,0(4)
becomes MOVN 4,7; MOVEI 5,1; LSH 5,043(4).

### Experimental boundaries

V2138/V2140 common-address complementary bit-update diamond
produced two short skips instead of the original branches. Each
variant passed256 O2 profiles,56 changed,-168 words/-3104691227
ticks/0 stack, but12 absolute timing losses and four relative
Os deficits totaling six words. Reject both. The extra test on
the formerly cheaper arm is data-dependent. Do not select rules
according to fixture names or observed test input distributions.

V2141 eliminates one instruction from the matched shift-count
sequence without changing the branch policy. Full O2 focus
256 PASS,36 changed,-36/-4750062816/0,zero absolute losses.
Much of the removed aggregate timing gap originates in common
oracle bit-update helpers; this is a general instruction-sequence
optimization, not evidence of an equal speedup in individual
packed accessors. Retain the full H workload and all absolute gates.

### Qualification

V2142/V2143 H1024 each PASS,36 changed exclusively O2. Compared
with V2136: nofold -36 resident words/-4750062816 model ticks/0
stack; legacy -36/-4750372412/0. No absolute regressions. All462 G
assemblies exact to V2136. V373 eight corrected passes and eight
expected control failures. V2146 reuses the established V202/V203
observer:32 PASS,512 marked intervals,1584 ordered memory requests;
all16 candidate whole objects match nofold H exactly.

O1 and Os satisfy all256 comparisons. Os46 ties nofold,48 legacy.
O2 has84 remaining violations,20 ties,152 wins. Positive gap
258664692 ticks nofold and260176492 legacy, down91.3 percent
in nofold from V2136. Mixed Stride108592890 and Parameter Array
82240390 ticks comprise73.8 percent of the remaining nofold gap.
Fresh independent KCC comparison, scalar-specific ordered physical
observations and consolidated clean release remain open. V2141
private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-INDEXED-SHIFT-DIFFERENCE-20261212-V2147.json
SHA256 8cfbbafd5a86d504e3058e61e68c226df7c7fc18ac8f5db4025df42d7a1d8275.

## Short loop affine

Historical record: GCC PDP-6 Phase H: short affine scalar products in loops V2161.

### Policy

For generic local Type166 O2, a modular scalar product expanded
as a MUL pair and low-word canonicalization may obscure its
affine form before the loop pass. Recover a recognized MULT:SI
from an exact REG_EQUAL note on the copy of the low word of a
DI pseudo, within loop notes. Require a register multiplicand
and constant coefficient with the existing V1434 shift/add
decomposition, positive final shift and total shift count at most
two. This is the shortest even non-power-of-two coefficient
class. Validate the replacement and use existing dead-code
removal before normal GIV analysis. The V1434 recognizer now
admits generic O2 before reload; native cost selection and Os
remain unchanged. Preserve modular word semantics, ABI and
memory access order. No new verification scheme.

### Experimental boundaries

V2149 broad early affine expansion passes256 O2 cells,32 changed,
-580 words/-61354374 ticks/-94 stack but10 absolute losses and
eight relative Os deficits. V2151 restricts recovery to loop
notes and existing REG_EQUAL,256 PASS,12 changed,-242/-80206162/-72
but six absolute losses. Neither is adopted. V2153 short even
class passes256 O2 profiles, four changed base profiles,
-238 words/-81421094 ticks/-66 summed stack peaks,zero absolute
losses. Native cost eligibility alone is object-neutral. Native
RTL already expands the coefficient to shifts and addition;
V2159 recovery from the final ASHIFT introduces four native
size/time losses (Mixed Stride +7 words/+1522605 ticks and
Parameter Array +2/+521120 per ABI). Do not adopt.

### Qualification

V2154/V2155 H1024 each PASS, four changed exclusively base O2
profiles, Mixed Stride and Parameter Array at both ABIs. Both
DAS modes relative to V2147: -238 resident words/-81421094
model ticks/-66 summed stack peaks. No absolute regressions.
All462 G assemblies exact. V373 eight corrected passes and eight
expected control failures reproduced. V202/V203 transaction
objects exact to V2147 in both H modes; retain previous physical
observations by identity, not a fresh parameter-specific observer.

O1 and Os satisfy all256 comparisons. Os46 ties nofold,48 legacy.
O2 remains84 violations,20 ties,152 wins. Positive gap177243598
ticks nofold,178755398 legacy; nofold gap down31.5 percent from
V2147. Independent KCC compilation, parameter-specific ordered
physical observation and consolidated clean release remain open.
V2153 private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-SHORT-LOOP-AFFINE-20261212-V2161.json
SHA256 2987528e5af98cd29098e56970369d206e5d4380b1b011746e1cb7d38549847f.

## Shared bounded residual factor

For generic local Type166 O2, a bounded two-bit selector may feed
both a scaled modular product and its unscaled odd factor. After
the existing exact REG_EQUAL and local AND 3 proof, expose the
scaled product as a recognized scalar MULT followed by ASHIFT.
Normalize a later matching decomposed PLUS with the exact factor
note to the same MULT. The odd coefficient is (1 << a) + 1,
with a at most three and a positive residual shift. Restrict the
search to a bounded interval without loop boundaries or input
redefinitions; require scalar pseudo destinations and validate
both replacements as one group. Introduce a fresh scalar pseudo
and refresh the GCSE register bound. Ordinary GCSE determines
availability, including across calls. No assumption about memory
stability or physical register preservation is added.

The private candidate qualifies both generic RH18 integer ABIs:
two resident words and 30797 model ticks saved per profile, with
unchanged peak stack. Both H1024 modes pass without absolute
losses, and all 462 frozen assemblies remain identical to the
previous candidate. Native O2 and all other optimization levels
remain unchanged. This establishes the scoped optimization, not
production promotion or broader physical coverage.
