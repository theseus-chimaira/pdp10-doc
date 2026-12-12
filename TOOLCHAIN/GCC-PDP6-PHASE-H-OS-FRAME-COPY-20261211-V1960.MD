# PDP-6 GCC Phase H: dead frame index copies V1960

V1948 matched a copy followed by the original frame native9 operation.
V1950 Os256 is object-identical: the backward peephole traversal has
already replaced the later operation with V1892 before visiting the
copy. V1951 matches the actual destructive form. Retarget its index to
the original register when both registers die after the sequence, are
distinct allocatable hard registers (not fixed or global), and neither
overlaps the effective address or result. Reuse existing peephole2
liveness and the V1892 instruction; no new verifier or pseudos.

V1952 Os256 PASS. V1954/V1955 H1024 both DAS modes PASS, eight
changed Os objects: Pair Parameter four at -1 word each, sc-root-
parameter four at -2 words each. Delta -12 resident words/-269820
model ticks/0 summed peak stack in both modes. No absolute regressions.
V1956/V1958 G462 exact objects both modes,454 assembly exact and eight
BLT debug-comment deltas independently assembled. V1957 existing
frame oracle32 PASS. V202/V203 objects unchanged, so prior scoped
physical evidence retained; no independent observation of all stack
requests.

Os rank2/256,4 excess words in Base DI Roots (2 per ABI),35 ties.
O2 rank150/256,12 ties; O1 zero deficits. V1951 private candidate.
Absolute gates unchanged; independent KCC comparison, relative rank
reconciliation and consolidated clean release remain open. Production
V1454 unchanged. Manifest-complete source root is source-v1948.

Manifest PDP6-GCC-PHASE-H-OS-FRAME-COPY-20261211-V1960.json
SHA256 f2b7ef8f9e0e365e2e7f9387b04c804a757e758cd0c359f69faef6b5afc91699.
