# Direct conditional suffix census V47

2026-12-11. Report only; no automatic rewrite or production change.
V47 directly enumerates forward ordinary direct conditional JUMP
instructions over terminating suffixes in each DOBJ. Reuses V42
range_equal and block_ends_path; same-object exact anchors only.
One-word suffixes included, since the existing JUMP can be reused.
Reject named and local relocation targets within the donor, preceding
known skip/I/O words, and overlap with the branch/donor. No new Policy
or computed-entry proof. The anchor need not have been reported by
P10SUPER. All 445 input rows hash-matched the V36 corpus.

29 groups: 20 pairs, 13 sites. Historical KCORE 3 sites/6 words;
system-boot 10 sites/23 words. After V37 min1 fold conflicts (including
the changed branch), 2 sites/4 words and 9 sites/21 words respectively.
These are distinct-donor sums, not conflict-free achievable savings;
prospective anchors may conflict. System-boot includes V46 eight-word
source experiments. No additional assembled or linked savings in V47.
No other domains have matching sites.

Extended V792 fixture forces refusal from the final MM callee and
checks that the callee was actually reached twice. Original and V46
both PASS on PDP-6 and KA10. Versioned V443 source-shape test retains
frame and operation checks and accepts the exact inline or V46 shared
three-POP success path. Both layouts PASS; wrong shared POP rejected.
Original V443 unchanged. New tests in daimos-testkit/tests/experiments:
daimos-p10super-swap-branch-20261211-v47.s and
 daimos-p10super-vfs-frame-20261211-v47.py.

Research daimos-tools/research/p10super-p10fold-20261211-v47/;
C99 report adapter, exact candidate TSVs, regression logs and
versioned SQLite DB integrity ok. No install or merge. V46 full
kernel/MRES linking and source/Policy closure remain open.
