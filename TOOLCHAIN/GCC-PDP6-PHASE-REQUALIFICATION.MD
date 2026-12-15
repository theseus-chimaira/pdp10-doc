# GCC PDP-6 optimization phase requalification

Historical Phase G/H qualification of bounded dynamic families, clean rebuilds and SIMH comparisons. The reports do not certify every CPU or all release configurations.

Historical record commands, symbols and evidence paths remain unchanged except for documentation cross-references. Current naming policy is in [GCC-CLEANUP.MD](GCC-CLEANUP.MD).

## Phase g dynamic family rebind

Historical record: PDP-6 GCC Phase G dynamic family rebind, V557.

Installed V531, commit 091065d4, remains unchanged. V551 reproduces
all 36 existing repaired family profiles (V313-V322): 4258 accepted
printer observations and 150 rejected contexts, exact markers,
sequence bytes and seed assemblies. V553 reproduces all 196 range
and 24 TLZN printer observations. In total 4478 additional accepted
printer observations, 150 rejects. No new guest matrix.

V555 checks the prior guest source, root object, linked image,
map and model-log hashes. Reassemble with current DAS and link with
current DLINK; independently reconstruct the complete image and
map. All 2328 no-library guest groups reproduce their exact objects
and images/maps. Retain 4656 historical model outcomes, including
314 deliberate negatives, and 44600 positive checks. Both model
binaries and the image converter retain the historical identity.

V556 binds the 121 dynamic roots individually:
- 21 current direct-context roots, 4432 positive printer contexts
  retained from V548;
- 93 current printer and independently linked result families;
- seven extension roots with current natural final annotations
  and V537 elision-decision observations. Of 672 decisions, 112
  remove the first redundant instruction, and 560 retain it.
  The chain cases additionally remove the second instruction.
  Only proved same-hard-AC redundant extensions are eliminated.
  Retained paths use ordinary output and cost policy.

No dynamic root now depends solely on historical compiler
observations. The bounded family evidence does not establish
exhaustive operand, EA, metadata or timing acceptance.

The V217 policy family routing is recorded for each dynamic root.
The cost header, target header and contiguous backend cost-function
source interval are unchanged since the V322 source commit
e18fc827. The policy routes preserve the existing admission guards,
conditional address/relocation rules, and heuristic fallbacks.
Unknown exact timing is not zero. No new claim of exact timing
or an unconditional bound is made. Individual decoded operand/EA
and cost-policy applicability remains a separate obligation, as
does static-context rebind and final G6/G7 acceptance.

V552 initially expected a normal exit from the historical detached
range probe, which intentionally issues GDB kill after DONE; V553
recognizes that original completion convention and passes. V554
initially rejected repeated range fixtures; V555 confirms that the
duplicate cases have identical emitted sequence hashes and retains
the corresponding result groups. V556 initially expected a four-field
range marker for TLZN, whose original marker has an extra field;
the corrected index retains the layout-selected length. No target
failure, source modification or compiler installation change.

Manifest PDP6-GCC-PHASE-G-DYNAMIC-FAMILY-REBIND-20261209-V557.json
SHA256 3c24793519f54c7f63650ceedea9506a318c70160f45d0e81372a8a780a27c0f.
Evidence HOME/tmp/gcc-phase-g-family-v551.Cg2On7Vp.
1548 testkit scripts; zero ownership issues. No active batches.

## Phase h clean rebuild simh rebind

Historical record: PDP-6 GCC Phase H clean rebuild and SIMH rebind V1095.

2026-12-10. Scope: completed clean rebuild and finite arithmetic
requalification, not production acceptance. V1087 describes the
native byte compound-assignment optimization and correction of
uninitialized host padding in gcc/real.c PUT_REAL for DOUBLE_TYPE_SIZE
72. Candidate V1078 H1024, -2464 resident words summed versus V1038,
59 remaining KCC-shorter spans among 814 comparable O1 spans.

The V77 SF identity discrepancy was reproduced with unchanged V1065
and V1078 using the installed fc6a8e0 SIMH (17c73389d9d30ae64baa996fc8c86810f99e7b1cbe72710030e6d5a26a2ac5a3).
The previously qualified V67 passed the identical failing guest. The
current committed simulator source 7211d5a29fbf26836aedfac98a03f50c0f9a7ee3 already contains the
Type 166 floating correction. Clean V1089 build SHA256 092e8f0ee5b6acc580c51499234e11e4762fe9ec5fe2d6dacbac7a72543f3b66.
No new source change or guest workaround. The clean build excludes
unrelated uncommitted DCS edits and passes register sanity checks.

Existing testkit oracles: FAM 6192, FDV 1232, FDV addressing 640,
FP support 768, total 8832 cases per emulator, no disagreements.
V77 fold/execute: 48 SF,14 DF,8 identity,8 pool paired programs,
156 guest PASS. Clean V1091 compiler SHA256 9b6981607d86bef4795246e02041255c451fd696bc0b772c074beadb0cd603b3.
H1024 object hashes and measured words/ticks/stack exact to V1078;
824 unchanged against V1038,200 fresh AAP/SIMH runs using unchanged
production archives. Extra G462 assemblies exact to V1078; all 18
changed objects requalified on AAP and clean SIMH (36 guest runs).

Private stage differs in four host programs and fourteen freestanding
math/stdio archive or assembly files; libgcc and libc unchanged.
Neither GCC, SIMH nor rebuilt libraries were installed in production.
The latter fourteen files require separate runtime qualification if
promoted. Legacy -F and outstanding boundary/observer/smoke gates
are not complete. Phase H remains open.

Manifest PDP6-GCC-PHASE-H-CLEAN-REBUILD-SIMH-REBIND-20261210-V1095.json SHA256 ba2bf5d41f6973e9442e2844f0f8214bf064e8f038901fb3b82c051bcafd96bf.
