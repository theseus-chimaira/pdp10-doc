# KCORE: consolidated acceptance reference V15

Current open work is maintained in DAIMOS TODO.MD and kcore-todo.md.
KCORE.MD describes the accepted kernel boundary; subject documents in
KERNEL/ own the interfaces. This summary records existing results,
not a new full-system qualification.

## Accepted milestones

- P0-A: critical ROOT/BACKSTORE loss must fail closed; secondary provider
  loss must not stop a healthy root. Use source-linked device models.
- P0-B v1575: DTVOL2 writable media uses trusted-operator retention,
  WRITE_INTENT and checked CLEAN publication. A dirty failed reel is
  quarantined. Discard must not read replacement media; subsequent
  independent MOUNT validates the replacement. No hardware interlock.
- P1-C v1603: two 128K four-member Type-236 D6FS-root guests proved
  independent PI6-woken owners, 1120 PI2 completions each, exact rollback,
  torn LOGSTORE commit refusal/retry and unchanged clean cache. Both
  HALTed normally; MEMFS snapshot recovery and backing ownership passed.
  This is a scoped historical matrix, not acceptance of every profile.
- P1-D v1601: dynamic FSINFO/mount inventory, absent-controller handling,
  high mount slots and correct device capacity. Logical 26 mounts do not
  imply 26 attached drives.
- D6 block codec v1464: one production block format; fixed decoder v1458,
  shared VFS/direct-buffer frontends, raw disk/drum swap. D6LZ36 retired.
  See KERNEL/D6CODEC-PRODUCTION.MD#block-format-production-cutover and KERNEL/DAIMOD-LAYOUT.MD.
- Restricted privileged MEMFS XIP v1469-v1485: strictly nonwriting source
  ownership/pins and failure cleanup in qualified full profiles.
- K01-K04 closed v1718/v1730/v1803/v1801. K05-K09 closed through v1959
  for their scoped RAW PURE lifecycle, source identity, recovery and
  scheduler contracts. RAW PURE remains default-OFF.
- Mutable-memory compression was retired V20261210.9; its K10-K16
  reports are historical. RAW PURE remains supported, default-OFF, with
  its remaining profile and RAM gates intact.
- K17 v1974: native 64K KA10 ONESEG baseline, four usable root/terminal
  profiles, Type270 and both RM10 swaps, critical RM10 loss, DCS/PI2
  overlap, swapped-reader wake, preemption/protection/fault cleanup.
  Full KA10 architecture remains post-0.9.

## Stable constraints

Keep PDP-6 1024-word APR extent granularity and word-granular software
allocation distinct. Measure real linked resident memory, installed
MRES and transient allocations separately. 32K kernel-only regression
remains required; full 32K userspace is a deferred size target.
Physical hardware is not an acceptance requirement. No compressed
disk swap, no premature MRES dynamic lifecycle (post-1.0).
Final RAM accounting follows functional acceptance; unified TSFS
follows KCORE and precedes 0.9. No status or measurement here promotes
an optional feature or replaces the actual release matrix.

Original historical documents: local Git ref `archive/documentation-before-v15-20261209` in the
corresponding repository. Browse that snapshot for exact original
reports, provenance, measurements, commands and negative results.
