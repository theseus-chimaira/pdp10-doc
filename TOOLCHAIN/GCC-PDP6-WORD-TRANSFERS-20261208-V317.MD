# GCC PDP-6 nested SUBREG and double-word transfers v317

Continue the original v300 dynamic coverage queue on unchanged
private v301. Exercise codes 106 through 113 (nested CDI/DI/SI
word moves) and code 128 (*movdf_notKI10up). Four base/PDP-6
native71/raw72 profiles, 79 recognized printer rows each.
All 316 accepted, no default-length deviations.

Check all four physical words of the nested register object,
three starting ACs, tied and disjoint register sources, AC0
sources and direct symbol memory. DF tests cover same-register,
overlapping and disjoint register pairs, direct memory loads
and stores, and zero register/memory transfers. Treat stored
DF words as opaque bit patterns; no floating arithmetic claim.
Check all fifteen non-SP accumulators, SP and three memory
words with independent word-transfer oracles.

All 158 positive and 18 intended negative guest groups pass
on both AAP and SIMH: 352 outcomes, including 1896 positive
vector/model checks and 36 negative outcomes. Nine original
dynamic obligations gain bounded PASS. Dynamic ledger:
64 PASS, four failed/suspect, 53 without bounded tests.
Indexed pair loads, general allocation, timing and ordered
memory request contexts remain outside this block.

Initial harness used the GDB variable $di, which names an x86
16-bit register and truncated an RTL pointer. Corrected the
variable name and the floating zero constant expression;
the repeat passed. Delete 23 obsolete files from the initial
attempt. One manual audit registered. Ownership audit still
reports 36 issues across 18 distinct scripts.

Manifest PDP6-GCC-WORD-TRANSFERS-20261208-V317.json.
SHA256 3c528ff9f1fcca833e510f1a473c50e7f101a0179772aac5914d57b6968473a2.
Keep the compiler frozen until remaining independent coverage
is complete. Repair confirmed errors and ownership together
after testing. No compiler change, installation, commit or
KA10 work. source_complete=false, deployment_ready=false.
