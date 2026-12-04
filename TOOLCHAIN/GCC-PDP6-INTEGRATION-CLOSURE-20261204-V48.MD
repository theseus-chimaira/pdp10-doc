# PDP-6 GCC integration closure and coordinated publication v48

GCC 6744f602; testkit ed71b818 and 0f18e294. Host DAS 363fb58
(manual 3af8215), DAIMOS host object tools 43d5d54e, canonical p10run
from daimos-tools b1de822 and SIMH arithmetic correction fc6a8e0.

## Final regression closure

The original 8810-cell GCC AAP selection has 8761 retained passing
checkpoints and 49 passing targeted replays. The union is exactly
8810/8810; no new full GCC or KCC sweep. All 49 recovered assembly
files and linked images match the corresponding successful SIMH
controls byte-for-byte, with HALT/PASS reports. Longest elapsed 270.37
seconds. The 600/602-second AAP watchdog and 100000000 instruction
budget remain unchanged. The recovered evidence table binds each
profile, elapsed time, instruction count and report path.

At the start of v48, 33 retained passes were verified (rather than the
11 in the previous report). Twelve further cases passed in the first
resume. Concurrent invocation of the same checkpoint directory was
observed during the final four cases, producing a setup failure; the
conflicting exact replays were stopped. The four base strncmp-1.c
profiles were then replayed independently in final-four-v48-aap-v1
with a separate directory and invocation lock. All four passed, with
elapsed times 160.43--176.01 seconds. No concurrent-run checkpoint is
used for those four results.

## Relocation correction

The installation rehearsal uncovered a real driver defect: the
configure-time absolute DEFAULT_ASSEMBLER was preferred over the
relocated executable-prefix lookup, despite local assembler links.
The bare target now searches the normal prefix list first, preserving
explicit -B priority. The configured assembler remains a bootstrap
fallback if no prefix candidate exists. Other target drivers retain
their previous behavior. The bare installation also supplies DLINK
lookup links in both compiler executable and target-bin directories,
relative for a same-prefix install and explicit for a separate
bootstrap prefix. The build verifies the selected assembler and linker
identity. The relocation fixture fails the old driver and passes the
new one, checking the actual relocated tools, poisoned PATH decoys,
explicit -B overrides and both ABI links. No target code or static
RAM is added by this host driver change.

A fresh build.sh --no-regen installation succeeded. All 18 GCC runtime
archives are byte-identical to qualified v46, including optional and
core archives. Recompilation of the 45 retained recovered cells using
the final driver/compiler produces identical assembly. The last four
cells execute the final relocated toolchain. The V5 source review
binds 66 hashes, adding the driver and updating the installation and
bare-target header hashes. The retained 928-cell audit passes all
1324 fixed forms, 32 special formula cases, 4493020 intervals, 150
observed opcodes and 928 exact relocation replays. Its initial attempt
with a different byte-identical archive pathname correctly rejected
the historical link records; the successful audit uses the original
recorded paths. This is offline validation, not another guest sweep.
The audit's deliberately conservative strict deployment flag remains
false; no claim of exhaustive arbitrary instruction/operand coverage.

## Coordinated production publication

Published to HOME/cross using the existing GCC staged-tree installer.
The publication tree has 119 files/links, 57 differing from the
previous installation, including 21 new paths. All 119 match their
staged hashes or relative link targets. The prior 98 files/links were
backed up and verified; the 21 previously absent paths are recorded.
The production preflight verified unchanged original hashes and no
running executables from the production bin or compiler libexec tree.
The installation and focused checks succeeded without rollback.

The shared object tools retain DAIMOS ownership: its five object tools
(darc, dlink, p10fold, p10super, pdp10-objdump) rebuilt byte-identical
to the previously qualified v40 owner binaries. The canonical p10run,
DAS/DAS2, PDP-6 SIMH and compiler/runtime are published together. The
existing KCC library view, hosted libc, unrelated tools, KA10 simulator
and pending source changes are preserved. No private-directory links
are present in the publication tree. GCC as/dlink/cc1 lookup resolves
inside HOME/cross. The configured bootstrap fallback remains available
when no prefix assembler exists; the normal installed path is local.

Post-publication only: relocation fixture PASS, 60/60 ABI/linker
command checks and 5/5 compiled multilib selection probes PASS.
No further full PDP-6 GCC/KCC sweep, as requested. No push.

## Evidence and rollback

HOME/tmp/gcc-pdp6-optional-v46.OdFg85xK:
- recovered-aap-final-v48.tsv; final-four-v48-aap-v1 and log.
- reloc-build-v48.log; reloc-old-v48.log; reloc-new-v48.log.
- audit-retained-v48.json; audit-retained-v48.log.
- deploy-final-tree-v48; deploy-final-manifest-v48.json.
- production-backup-v48; production-backup-manifest-v48.json.
- production-install-v48.ok; production-reloc-v48.log;
  production-abi-v48.log; production-multilib-v48.log.

Restore the prior backed-up files/links using install-tree-v1.py and
remove only the paths marked absent in the backup manifest if a
rollback is needed. Verify hashes before and after restoring. No
rollback was necessary.

Final driver SHA256:
ce93dc2daf983b2d4bdc0d54240bb02c76d263dc13cdbc97acd4a74ee9239a9c
Final cc1 SHA256:
58d7d66b6c749b31f87ebd2453e8f2d4f1c0f4735a30b360d3817fb8d21dd8e0
V5 review SHA256:
e19ef8a8210087fb18f77a47a18bea95ec0515d08196b061942d43fb3aa4c11e
Retained audit SHA256:
2e662f5b7920fc496cad344290b4cc4f39ebb10420414cc593b5299f24439567

## Scope and known limitations

PDP-6 integration is complete for the tested GCC bare target and
published toolchain. The raw minimum-dividend IDIV AAP/SIMH discrepancy,
historical DAS KCC branch-corpus profile mismatch, untagged legacy ABI
limitations, unsupported exceptional cost shapes, exhaustive dynamic
reachability and physical hardware verification remain documented.
Native guest object tools are not qualified for tagged objects. No
claim of broader GCC/KCC qualification or a fresh complete sweep of the
published driver. Production publication is a scoped decision based
on the complete retained/replayed GCC matrix and focused checks, not
an assertion that the conservative exhaustive-audit gate has passed.
