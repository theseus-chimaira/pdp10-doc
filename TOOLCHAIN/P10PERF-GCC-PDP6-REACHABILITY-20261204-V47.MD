# PDP-6 final bounded reachability and private tool verification v47

Testkit baacd528; GCC 05e2bb81; host DAS 363fb58, manual 3af8215.
The V4 reachability review binds 65 source hashes, including the
optional standalone runtime build and common formatter/math/heap
sources. The actual host DAS source used by the private build is the
committed revision, not the live checkout containing unrelated native
scratch-path edits. The explicit audit source view uses the retained
exact DAS source and the current other reviewed source trees. The
v46 layout guard restricts existing transformations and adds no numeric
opcode encoding. The remaining exclusions and exceptional RTL domains
retain the v45 classification and limitations.

## Revalidated finite domain

Using the final v46 private installation and its retained native/base
AAP matrix, the v8 audit with the V4 review passes:

| Check | Result |
| --- | ---: |
| Exceptional RTL declarations | 32/32 |
| Ordinary fixed forms | 1324/1324 |
| Special formula cases | 32/32 |
| Complete observed semantic configurations | 928/928 |
| Observed numeric opcodes | 150 |
| Observed instruction intervals | 4493020 |
| Unpriced intervals | 0 |
| Independently replayed exact linked images | 928/928 |

Additional numeric domains 345 and 346 each retain 304 special-form
samples; 616 retains eight fixed forms and 36 samples. As before, only
13 native libgcc members and no libc members are extracted by this
specific matrix. This is bounded evidence, not exhaustive instruction
or operand reachability. Report-only audit succeeds; the strict gate
is intentionally still closed.

The ten real optional archive O2 guest images from v46 (five libraries,
both ABIs) also execute with exactly the retained guest output and
complete V2 profiles. Their combined 3319690 intervals, 104 distinct
numeric opcodes and 20861825540 modeled ticks reconcile. Every observed
opcode has fixed-domain evidence; no new general exceptional operand
coverage is claimed. These profiles are separate from the 928-cell
matrix and must not be added to its counts as if a single program.

## Private installation verification

103/103 ABI/linker command checks pass, including the retained v40
DAIMOS host DOBJ2A/DOBJ3A tools and v39 legacy-reader rejection. 5/5
compiled multilib selection probes pass, and the archive symbol closure
and shared ABI-neutral libc member identity checks pass. The four core
archive hashes match v46. The installed DAS, DAS2, dlink and p10run
hashes match the private build evidence. Production remains unchanged.
Script ownership 722, zero issues.

## Evidence

HOME/tmp/gcc-pdp6-optional-v46.OdFg85xK contains audit-source-v47,
audit-v47.json, audit-v47.log, optional-profiles-v47, object-abi-full-v47.log
and multilib-v47.log. Full ABI evidence HOME/tmp/gcc-object-abi-v40.hnpwmtup;
multilib evidence HOME/tmp/gcc-multilib-v39.s8ob4p_9.
V4 review SHA256:
5aefd9c519cacf7fac5b5220d8f6498fdfa766a6195d7ed4e4a2e407462ba347
Audit SHA256:
20f6339df95b128e9065aaf2d6a0064a00943b847b859a4bdb7dc43fbea19cc7

Full AAP long-running matrix replay remains separate from this completed
bounded audit. Raw IDIV minimum emulator discrepancy and the historical
KCC branch corpus mismatch remain documented limitations. No production
installation or push. Deployment NOT READY.
