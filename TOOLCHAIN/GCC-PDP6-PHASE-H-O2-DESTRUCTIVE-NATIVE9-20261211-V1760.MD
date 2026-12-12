# PDP-6 GCC Phase H: destructive symbolic native9 index V1760

V1747 broad frame expansion:256 O2 PASS, -5626 words/
-2015157469 ticks/-72 stack vs V1718; 14 absolute losses, six
more than V1744. Reject; retain existing frame selector.

V1749 isolates V1744 symbolic index construction on qualified
V1718, preserving original origin admission. The private index
copy is a read/write nonzero AC, explicitly clobbered. Separate
earlyclobber output cannot overlap; quotient/address computed
before destructive remainder. Dead original can coalesce.
Native PDP6 O2 only. No new GIV or origin admission changes.

H1024 both modes PASS,16 O2 objects change (six improve, ten
metric ties). -14 words/-3392848 ticks/0 stack vs V1718 in both
modes; zero absolute losses vs V1718 and V1454. Cumulative
nofold -11326/-3777122073/-340; legacy -11334/-3781047911/-340.
G462:332 text exact,130 comment-only,462 object exact both modes.

V1755 reuses V142b arithmetic:32 guest PASS,132 raw pointer
checks/run,66 preserve a live index; four reached selector
patterns in each native candidate O2 ABI. Lowering-level wrap
controls are not defined C arithmetic outside an object. V1757
reuses V202 observer on five exact extracted H scalar access
bodies:4 PASS,160 intervals/160 physical target-word requests,
including all byte slots in two words and neighbor-bit checks.
Not a full-image or selector-table trace.

Policy V1709 unchanged. Os0/256 (28 ties), O1 0/256, O2 166/256
(12 ties), KCC0/814 (30 ties). Next: broader V1744 eight stack
losses, and restore Os rank before qualification. V1749 private
qualified reference; clean release still pending; V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-O2-DESTRUCTIVE-NATIVE9-20261211-V1760.json
SHA256 f329208cd270ae350a5c87fc68fb99bfa2cc690614260706584077e283aa99fe.
