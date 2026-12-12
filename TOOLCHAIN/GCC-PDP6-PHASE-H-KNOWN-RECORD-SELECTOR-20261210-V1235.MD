# PDP-6 GCC Phase H: known record selector deferral V1235

2026-12-10. V1231 isolates V1225's known-selector construction
from its broader unknown-LH rollover changes. For optimized
nonextended Type166 paths that already construct a new selector
and have an integral word stride, defer TLO and install the new
P/S/I/X with HRLI after adding the word index. This discards any
carry into LH. All other paths retain V1211. No ABI or Policy
change. In byte_read, MOVEI/TLO/ADD becomes indexed ADDI/HRLI;
byte_write is the same instruction count after allocation.

H1024:548 exact/464 reused/12 fresh changed PASS. All changes
are in indirect-record-index-v1 at O1/O2/Os. -12 summed resident
words,-178940 ticks,unchanged stack,no absolute regression.
G462 exact assembly. V1234 reuses the V142b raw pointer oracle
on the exact compiled address prefixes of byte_read/byte_write,
returning the address operand instead of executing LDB/DPB.
8640 checks on AAP/SIMH in12 profiles; all24 prefixes match H1024.
This tests address formation, not data-memory transactions;
H1024 checks full valid C operations. The V1230 unknown-LH
mixed_address synthetic rollover discrepancy remains open.
No observed valid in-object C failure for that discrepancy.
KCC shorter44/814, Os22/256, O2 156/256. Total -9975 summed
resident words vs V1038. V1231 private candidate only; production
unchanged, clean/legacy/release gates remain open.

Manifest PDP6-GCC-PHASE-H-KNOWN-RECORD-SELECTOR-20261210-V1235.json
SHA256 962bfe8601f053ff2d0131f76e1ee4ca789bcfe63290dc0cb6b04ae673821427.
