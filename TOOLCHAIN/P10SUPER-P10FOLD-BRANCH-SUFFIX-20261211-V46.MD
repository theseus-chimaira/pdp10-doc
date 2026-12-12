# P10SUPER/P10FOLD conditional suffix folding V46

2026-12-11. Experimental host research. No production modification.

## Motif

For an existing direct conditional JUMP over a terminating suffix,
when its local TEXT relocation targets exactly the first word after
that suffix, invert the condition and target an exact retained suffix.
Removing the original suffix makes the old taken target the new
fallthrough. No new instruction, stack allocation, or function address
alias. A matching motif alone is not proof: skip/skip-return entries,
computed targets, source labels, relocation/anchor conflicts and
interrupt/PC observability remain relevant. Reuse existing P10FOLD
range equality and V45 shape reports. The census is report only.

17 pairs, five distinct donor sites (two historical KCORE, three
system-boot). System-boot projected total 10 words before exclusions.
No automatic DOBJ or source rewrite is implemented. No DSH changes.

## Source-bound experiments

Historical system-boot vfs, proc_swap_mres_v481 and file_runtime
reference objects reassembled byte-identically with DAS -F -C.
The donor words for the two same-object experiments have no named
entry, local relocation target or DAS label. Source reviewed for the
ordinary PUSHJ/POPJ return convention of the relevant predicates.

- VFS offset octal 0647 length 5 -> existing suffix 0723 (new private
  label vfs_provider_pop3_v46). JUMPN after vfs_readonly becomes JUMPE.
  The write path still pops AC4 before entering the shared suffix;
  the three-argument mutation path does not. TEXT 1130 -> 1125,
  DATA27 BSS128 unchanged.
- proc_swap_mres_v481 offset octal 01772 length 3 -> existing
  proc_swap_pure_ok_v785 at 01220. JUMPN after
  mm_process_verify_pinned_v792 becomes JUMPE. TEXT 1528 -> 1525,
  DATA0 BSS128 unchanged.

Total 8 assembled TEXT words, not linked KCORE/MRES or RAM acceptance.
file_runtime cross-object candidate remains advisory.

## Existing runner qualification

Reuse native swap preflight V792 witness and extract the original or
candidate function plus its shared tail. PDP-6 and KA10, both variants,
4/4 PASS. The witness tests the success path and existing early refusal
cases; it does not independently force a nonzero final MM callee result.
VFS source-slice regression with existing p10run and stub callees:
CHMOD/UNLINK/WRITE/TRUNCATE success, readonly and busy refusals, provider
operation and arguments, stack restoration; 4/4 PASS across PDP-6/KA10.
No integrated kernel boot, runtime timing comparison or new Policy
qualification. Existing V443 source-shape assertions describe the old
local pop layout and need review before any integration.

Evidence: daimos-tools/research/p10super-p10fold-20261211-v46/,
source patches, report-only census, object/source hashes, native logs,
versioned DB dsh-functions-super-fold-v46.sqlite3 (integrity ok).
Native VFS tests: daimos-testkit/tests/experiments/
daimos-p10super-branch-20261211-v46.sh and .s. No install or merge.
