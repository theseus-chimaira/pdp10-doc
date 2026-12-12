# PDP-6 GCC Phase H: redundant insert masks V1470

2026-12-11. V1454 production rank census: KCC shorter26/814
(770 GCC shorter,18 equal); actual Os18/256,O2 156/256;
strict including ties Os46/O2 168, O1 zero. Counts are identical
for both DAS modes; KCC compares matched textual instruction lines.

V1463 postreload size-mode fold: a physical SI/BLK insert consumes
only the low field-width bits of its register source. Delete a
redundant AND whose mask retains those bits, optionally the private
preceding copy. Require the temporary dead after the insert, no
address overlap, no address side effects, ordinary temporary AC and
non-AC0 source. The shared predicate checks mode, position and width.
Retain the exact MEM and field, including volatility. Do not change
logical QI inserts, early RTL costs, ABI, runtime or allocator.

H1024 vs V1454:1016 exact/8 reused no-fold,1016 exact/8 fresh
PASS legacy. Both -136 summed resident words/-5921940 ticks/0
stack, zero absolute losses. Native71 wide-word oracle 3259->3217,
raw72 3185->3165 each architecture. Four additional wide-grid
profiles save2/4 words each. G462:452 exact text,8 text-only
changes,2 changed objects, both paired PASS and cross-mode identical,
-16 words/-451200 ticks/0 stack separately. All residual objects
unchanged in each mode. G volatile and V203 grid substitutions
retain the exact field and effective address; only pure register
operations deleted or source register changed. V1467 reuses the
V60B independent word oracle and V202 observer:8 paired profile
executions,1280 marked stores/3456 identical ordered requests,160
exact setter bodies modulo local labels. No universal hardware or
all-CPU claim.

Actual Os14/256 (strict42), O2 156/256 (strict168), KCC26/814
unchanged (O1 unchanged). Remaining actual Os deficits: packed
union identifier4 x5 words, RH18 2 x3, unaligned complex4 x2,
dynamic scalar member4 x1. V1462 legacy reference binding failed
on the old staged compiler hash; V1465 uses V1454 exact postinstall
object evidence, no gate relaxed. V1463 private incremental
candidate; production V1454 remains installed.

Manifest PDP6-GCC-PHASE-H-OS-INSERT-MASK-20261211-V1470.json
SHA256 ef559d1875d1bb51429422d5f41bb3ab0e057b9f478775c1c7fe8272475ea9f6.
