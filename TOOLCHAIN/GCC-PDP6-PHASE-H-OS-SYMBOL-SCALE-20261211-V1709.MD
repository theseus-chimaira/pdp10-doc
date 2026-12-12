# PDP-6 GCC Phase H: Os symbolic origin and modular scale V1709

V1693 combines V923 symbolic-origin recovery, V1658 reload frame
address rematerialization, V1132 CSE lifetime expiry, and atomic
modular MULT RTL with V1434-derived shift/add/sub output. V1680
early expansion lost affine GIV recognition; V1689 alone had eight
absolute losses. V1693 has none vs V1670 or V1454 in either H1024
mode. 96 changed Os objects; other levels object exact.

H1024 nofold -4320 words/-1723085008 ticks/-272 stack vs V1670;
legacy -4328/-1723239246/-272. Cumulative vs V1454 nofold
-11032/-3726201826/-304; legacy -11040/-3730127414/-304.
G462: 460 objects exact both modes, two short16 scaling profiles
replayed on AAP/SIMH in both modes, each -16 words/-83895 ticks/
-4 stack. No absolute regressions.

V1699 modular arithmetic32 PASS,612 host-computed products/run,
16 coefficients reach new RTL in every candidate Os profile.
V1700 symbolic wrap32 PASS,66 raw pointer checks/run. V1708
dynamic one-past frame32 PASS,11 frame sequences per assembly;
V1701 constant-foldable one-past test also passed but superseded
for dynamic coverage. V1705 existing V202/V203 physical observer
16 PASS,256 intervals,792 requests,64 bound accessor bodies.
Scope is watched target objects, not all accesses/selector reads.

V1709 user policy accepts equal relative ranks. Os0/256 deficits
(28 ties), O1 0/256, O2 168/256 (12 ties), KCC0/814 (30 ties).
Ties retained as diagnostics, not outstanding requirements.
Absolute and semantic/physical gates unchanged.

V1693 compared with unqualified V1687: -248 words/-69830166 ticks/
-32 stack in aggregate,12 individual size/time losses recorded.
Private development candidate; clean release still pending.
Production V1454 unchanged. V1666 broad branch eight stack losses
remain open separately.

Manifest PDP6-GCC-PHASE-H-OS-SYMBOL-SCALE-20261211-V1709.json
SHA256 9797703361de15658c040a9f3788d528a65b71110f8953e52f82c5a8bfdc4e02.
