# GCC PDP-6 legacy divider oracle migration v304

The public native71 unsigned divider return representation was
corrected in v301. Retain the original v59m source and historical
evidence. The new misc/compat/test-gcc-wide-divider-v304.py preserves
all 300 legacy calls, including direct zero-divisor behavior, input
words (including unsigned clear sign-copy), AC5..AC16 checks and SP
balance. Only eleven expected AC2 result words acquire bit 35.
The active SPECIAL_TESTS.tsv entry now selects v304; v59m is manual.

Use the actual v301 base/native71 archives, check their manifest
identities, and independently reconstruct the two linked images
with the selected divider member. Both AAP and SIMH pass all 300
calls in each group: four executions and 1200 calls. No later CPU
execution in this migration. The registered multi-CPU driver keeps
the historical CPU list for the eventual cross-CPU regression sweep;
the private PDP-6 validation uses the isolated direct linker/model
audit because p10run is absent from the private prefix.

No compiler/runtime change, installation or commit. 36 existing
script ownership issues unchanged. v301 private candidate, v261
last integrated. G2/G5-G7 remain open.

Manifest PDP6-GCC-LEGACY-DIVIDER-20261207-V304.json.
SHA256 c4c526d42eb6e62e772c8f95b076e5477452b93cfce2010e25ba447fa3bb04d8.
source_complete=false, deployment_ready=false.
