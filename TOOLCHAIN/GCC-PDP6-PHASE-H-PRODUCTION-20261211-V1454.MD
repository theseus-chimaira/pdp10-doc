# PDP-6 GCC Phase H production V1454

2026-12-11. - V1434 rebuilt from clean source with regular autotools regeneration
  as V1443. H1024 and G462 identical to qualified candidate.
- H1024 no-fold: 248 exact/776 reused, -22275 words,
  -51761385013 ticks/-654 summed stack vs V1038. Legacy DAS:
  248 exact/776 fresh PASS, -22215 words/-51652520716 ticks/-654
  stack. Zero absolute losses in both H matrices. G462 legacy audit
  220 changed/242 unchanged; all 430 nonresidual cross-mode objects
  identical in each respective compiler; 32 residual pairs replayed
  PASS, -772 words/-6286481 ticks/0 stack, zero losses.
- Record-domain 64 model runs PASS (32 per compiler), including
  member addresses, valid negative indices and one-past pointers.
  Existing V1236 policy: bounded DAIMOS VM extent, no universal
  proof for arbitrary freestanding placement; V1230 diagnostic retained.
- stdio 78 links/156 runs PASS; 80 boundary cells (16 exact,
  64 fresh PASS), 1984 marked intervals/2840 physical requests PASS.
- Installed clean cc1 only; original runtime/DAS hashes preserved.
  All 776 changed H cells recompiled postinstall, exact with both
  assemblers; installed freestanding audit PASS. Nine source files
  applied, verified; V1038 compiler/source backups retained.
  One formatting-only blank line at MD EOF recorded. No commit/push.
- Deferred: Next: fresh KCC and Os rank census against V1454; optimize actual
  losses, not historical counts. V1291 not implemented; broad early
  cost tuning deferred. Existing bounded scope, no all-CPU claim.
  Manifest PDP6-GCC-PHASE-H-PRODUCTION-20261211-V1454.json
  SHA256 ab2ae469bedfffb22c1576e8fa4b02005df228a7151377613a360bb2628eac92.

## Defined record domain

The DAIMOS vm_space_create path rounds to 02000 words;
mm_alloc_aligned_noreclaim rejects a nonzero high half of extent
size. A successful extent is at most 0776000 words. vm_user_words
checks the logical lower bound 020 and the exclusive extent end;
BRK rejects an unrepresentable or rounding-overflowing end. Hence
valid member addresses and representable one-past endpoints in this
allocation domain stay within Y. For valid signed displacements
within the object the resulting Y does not carry/borrow into LH.
The defined negative-index fixture also exercises typed adjustment.
This does not prove arbitrary freestanding image placement at the
address-space limit; V1230 remains a synthetic diagnostic under
V1236. No expansion of qualification to all CPUs.

## Installation

cc1 SHA256 6530cc3b5f6917e13e2db333dc9b4e0e5689bd83f977aa3edfdf3eddbd1e679c.
Backup: /home/theseus/tmp/gcc-release-regressions-v1397.F7Q5Wnlu/promotion-v1454/cc1-v1038.

The first fresh --no-regen build lacked generated configure files;
normal regeneration succeeded. The stdio scratch import and boundary
CRT harness errors were corrected before qualification. The
source-format warning is one blank line at MD EOF, retained for
exact source hash identity.
