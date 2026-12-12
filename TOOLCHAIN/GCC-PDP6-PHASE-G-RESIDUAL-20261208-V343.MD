# PDP-6 GCC Phase G residual result joins v343

2026-12-08. Complete the nine missing bounded independent result joins
identified in v342. Preserve the existing classification and installed
compiler, assembler, linker and runtime identities. Use the exact v334
emitted sequences and anchored v248 carry, v240 DIV literal and v265
SUBREG oracle implementations. Independently validate carry encoding,
relocations and accepted operand alternatives; reconstruct expected
arithmetic and field results. Execute targeted no-library guests with
current DAS/DLINK and both PDP-6 software models.

All 50 guest configurations PASS, including 16 deliberate wrong-result
negative configurations. There are 100 fresh model outcomes, 32 expected
negatives and 5620 positive checks. The nine paths are codes 134 alt0,
135 alt0/1, 136 alt0/1, 184 alt2, 424 alt0/1 and 427 alt0. The v342
200-path ledger now has 196 bounded result paths and four retired guards,
with all 197 original groups having bounded evidence. Together with the
86 groups rebound by v339-v341, this covers 283/283 original semantic
groups at bounded evidence level only. Full RTL operand/overlap/metadata,
natural producer, ordered request and per-context cost joins remain open.
No full semantic closure or full Phase G acceptance is claimed.

All 50 source/object/image/map/model-log hashes, report hashes and
current tool/installation hashes are verified during consolidation.
1383 testkit scripts, zero ownership issues. No target defect observed.
No classification, backend or installation change.

Manifest PDP6-GCC-PHASE-G-RESIDUAL-20261208-V343.json.
SHA256 44b94dc96b2002282117d8022ab6677fdd3b8b8dfc323a6533c70508490b0548.
Evidence HOME/tmp/gcc-phase-g-semantic-v343.JEhnGxRm.
Report SHA256 865d72e1fa9b93e13273a08ae619b03677c05be876fa5c456e13c5c509e1a291.
Detached PID 14248 exited with COMPLETE status; no active batch.
