# P10OBJOPT kernel corpus V83

User explicitly includes KCORE alongside DSH, native tools and Libgcc.
Fresh isolated PDP-6/GCC full/auto build, PURE and mode3 default off,
DAIMOS HEAD69961388 working tree, existing Makefile snapshot/diff.
Actual28 link commands recorded, no source changes or installation.
All KCORE/27 MRES links built; permanent-size target exits1 because
single-root 24862 words (last060517) exceeds040000. No limit changes,
boot or full-profile acceptance. Packaged totals are not actual peak
installed RAM. Blockset33 excluded in single-root report.

V80 P10OBJOPT and V76b DLINK: all28 baseline links reproduced exactly,
including symbol maps and 24 DXR files; no extracted Libgcc members
needed. 70 input object occurrences, pre-fold TEXT24390 DATA114 BSS506.
Existing zero-cost savings115 (KCORE75/MRES40). Full-domain report-only
min2 saves191 (103/88), min1 saves208 (114/94). Broader scope is NOT
approved for kernel application. Existing KCORE fold-list21 objects
(includes unused pclk; no selected rule refers to it); exact min2
79 words vs75, min1 89 only reported. Relink min2 existing scope and
all27 packages with updated KCORE map and original module plans.
KCORE11656 ->11652 resident, BSS271 unchanged, decoder boundary000147
unchanged, __kcore_low_end 026672 ->026666. 48 DXRCHECK total on
baseline and scope2 DXRs. Package resident sum including blockset
24895 ->24891; single-root report projection24862 ->24858. No guest
execution, fixed-address/interrupt runtime or physical peak validation.
No broader policy or new verifier; no extra JRST in scope2.

Suffix census V45/V58 on actual independent domains preserving
scope2/baseline fold donors and anchors: seven nonempty domains,
42 weighted selections complete. Report-only 128 sites/341 net words:
KCORE61/151, swap29/78, dtfs20/64, memfs11/34, monitorfs2/7,
cty3/4, d6fs2/3. No coldness proof or executable suffix plan. Do not
add these to broad zero-cost estimates; overlaps may change.
Three advisory peepholes (mach_user_pdp6, ptr_io, dtfs) and18 branch
report lines, no transformations. Kernel lifecycle and ABI boundaries
remain mandatory; analysis only outside existing fold scope.

Fixed corpus manifest50 domains: DSH V73 primary,13 current native
programs plus4 selected variants V81, four Libgcc multilibs V78,
KCORE and27 MRES V83. Reuse earlier DSH/native/libgcc objects, not new
full reruns. KINIT, KA10 and optional RAW PURE/mode3 profiles not yet
in this manifest. Corpus qualification is per entry, not overall.
Research under daimos-tools/research/p10super-p10fold-20261211-v83/,
corpus-v83.tsv, exact plans, reports, link records, input hashes and
SQLite dsh-functions-super-fold-v83.sqlite3 integrity ok. V82 hashes
verified. No production changes, new kernel policy or merge.
