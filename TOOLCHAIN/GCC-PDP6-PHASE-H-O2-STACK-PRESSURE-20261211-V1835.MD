# PDP-6 GCC Phase H: native O2 stack pressure V1835

V1811 refines V1804 cheap constant rematerialization using actual
two-use loop depth. Keep the existing REG_EQUIV and -2 allocation
marker. Do not move a constant into a deeper loop. SF Parameter
stack deficits gone without Indirect Root time losses. 256 O2
PASS, two remaining Volatile Pair stack deficits.

V1813 prevents hoisting cheap one-word SUBREG copies across a
call-containing loop when the invariant full pair remains used.
Single direct copy, no dependencies or forced/multi-insn motion.
Avoid redundant call-spanning homes without rereading volatile
source objects. All eight original native stack deficits gone.

V1828 restricts initial spill-home sharing to one physical word.
Original global interference matrix proves each previous owner
disjoint; no shared allocno, no declared variable, no wider
reference, no setjmp/nonlocal-label function, no later reload
sharing change. Contiguous groups, most recent first, one
linear scan per allocation; no second conflict matrix or separate
slot object. Sparse entries freed after initial allocation.

H1024 both modes PASS,48 O2 object changes vs V1763, no absolute
losses. Nofold -2604 words/-867133087 ticks/-26 stack; legacy
-2604/-868426952/-26. Cumulative vs V1454 nofold
-17264/-6117003837/-478; legacy -17274/-6123363893/-478.
V1828 exact to V1813 in both complete H matrices; G462 assembly
exact to V1813. G461 object exact to V1763; one packed-pointer
movement replay both DAS/models PASS, metrics identical.

V1833/V1834 symbolic/frame32 PASS each. V1821/V1822 existing
physical observers12 PASS,192 intervals/588 requests, rebound by
exact H object identity. V1832 all128 native O2 H object replays
PASS,12 actual one-word slot shares,12 pairwise conflict checks,
24 retained pair-word copies. These are scoped observations, not
a universal proof of spill aliasing or all physical accesses.

Policy V1809: absolute gates unchanged; non-strict relative ranks
are phase completion gates, not individual change gates. O2
first; then freeze reference and minimize Os, reconcile O2.
O2 139/256 (12 ties),Os23/256 (34 ties),O1 0/256,KCC0/814
(30 ties). Relative Os deficits deliberately deferred.
Private V1828 candidate, clean release pending. V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-O2-STACK-PRESSURE-20261211-V1835.json
SHA256 562e4ac827b6b0a09c382fcccec914c1a3f0af791cb6e530c5590e5b79644a8d.
