# PDP-6 GCC Phase G frozen clean build and context delta v361-v364

2026-12-08. Freeze the v359 backend; build from clean HEAD 6a0dc378
and exact candidate source using the canonical host flags and configure
regeneration. Host linker temporarily waited for I/O, then completed.
Stage only the clean cc1 in the private prefix. No installation changes.
All 11 generated pattern files and four rebuilt libgcc archives exact
v354, all 14 separately rebuilt runtime archives exact v359.

All 924 natural assemblies and root objects match v359, preserving
1848 previously qualified model outcomes with identical tool and
library identities. All 300 floating-point translation units in 126
cells match their anchored v226/v306 assembly references. This is
assembly evidence, not fresh execution or a complete FP runtime image
join for all historical hooks.

The initial v362 lowering harness used -F -C -O instead of the original
p10run assembler invocation -c. This caused spurious object differences
and unnecessarily ran changed images. v364 restores the exact original
assembler command and verifies the historical root, startup objects,
model reports and selected libc identity. Independently link and compare
current DXR/map. Preserve the original expected markers (exit-only or
exit and fail_id). 118 objects/images/maps are identical; 12 changed
images (six indexed-bitfield and six short16 pointer-scaling cells)
pass on AAP and SIMH. 236 retained and 24 fresh model results. All 130
lowering cells pass. 4306 artifact checks at consolidation.

This is incremental evidence under frozen classification, not new
pattern classification or complete proof of every lowering root.
No target defect observed. Internal producer/length/context joins,
remaining cost acceptance and deployment are separate open tasks.
No live source merge or installation. The v363 length batch is not
part of this completed report.

Manifest PDP6-GCC-PHASE-G-CLEAN-CONTEXT-20261208-V364.json.
SHA256 32337c783672fbc4c05d3fdf545520fd2c59f9c73eaeb9de27b2f7e1d40d41e5.
Evidence HOME/tmp/gcc-phase-g-clean-v361.qpFFtRxa.
