# PDP-6 GCC Phase H: supplemental size PRE V1860

Operator prioritizes Os relative rank before further O2 rank work.
Keep the absolute size, model-time and peak-stack gates unchanged.
Reference V1828/V1835; installed V1454 unchanged.

V1847 supplemental PRE retains classic GCSE and hoisting, rebuilds
CUID/register-set data, and admits no expression requiring new CFG
edge computations. Os256 nofold passed, -904 words/-489841300 ticks,
but eight time losses (DI and Pair Access) and four +5 stack losses
(SF Parameter) prevented promotion. V1850 dumps locate the repeated
symbolic native9 selector UNSPEC30; SF roots spans four calls.

V1851 compares repeated-deletion and call-span filters. V1852 requires
at least two eliminated occurrences and rejects call-spanning layout
intervals; Os256 PASS with no absolute losses. Call-only V1853 retains
the eight time losses. V1854 replaces the linear interval estimate
with actual predecessor traversal, stopping at retained available
definitions, following transparent blocks, and checking calls in
the relevant endpoint intervals. Reject all expressions requiring new
edge computations. Existing PRE legality and copy handling remain.
Reuse one worklist, two bitmaps and first/last call CUID arrays; no
second liveness matrix. The two-deletion threshold is a conservative
profitability policy, not an exact size or allocation guarantee.

V1855 Os256 assembly and objects exactly match V1852. H1024 nofold
V1856 and legacy V1857 PASS; 36 changed Os objects, all other levels
object exact. No absolute regressions against V1828. Summed changes
in resident words/model ticks/peak stack: nofold
-428/-465407598/0, legacy -428/-465404672/0. G462 V1858 assembly
exact to V1828, retaining both earlier DAS-mode object identities.

Os rank 23 -> 15/256 deficits; excess words 238 -> 164 in nofold,
legacy remaining 172. Os32 ties. O2 rank 139 -> 147/256 deficits
because improved Os wins additional cases; O2 code unchanged, 12 ties.
O1 zero deficits. No independent KCC rerun in this increment.

V1854 separate selector minimum-size price experiment (five words,
untied alternative six) gives no size change in the 33 focused cases;
not integrated. The generic one-word UNSPEC estimate remains open.
No new physical-access observer run for the changed H objects;
scoped physical rebind, further rank work, clean release and production
promotion remain open. No policy waiver or installation.

Manifest PDP6-GCC-PHASE-H-OS-SUPPLEMENTAL-PRE-20261211-V1860.json
SHA256 f13b12aa07e2b10a439cfda8c6de77f0bcefd87e970918b6a60baaaf6147ce71.
