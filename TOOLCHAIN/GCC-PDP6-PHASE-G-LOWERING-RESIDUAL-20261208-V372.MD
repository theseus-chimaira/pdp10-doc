# PDP-6 GCC Phase G residual lowering reachability v372

2026-12-08. Frozen v361 source, private v370 generated-emitter
observer. The new C fixture tests relational, wide arithmetic,
rotation, floating conversions, narrowing, clearing, and computed
control transfer. Compile for base/PDP-6, native71/raw72 and
O0/O1/O2/Os. Observer and plain assembly match exactly in all 16
profiles. Linker images and maps are independently reconstructed;
AAP and SIMH both halt with zero test result and fail ID in all 32
runs. Revalidate source, assembly, object, trace, image, map and
both model logs.

10456 generator returns, 48 null returns (code 543, variable wide
division; ordinary fallback passes). Fourteen previously unobserved
generators return nonnull RTL: 513, 515, 516, 518, 520, 526, 538,
539, 561, 562, 565, 567, 568, 574. Combined with v371, 82/104 have
bounded successful generation evidence; 22 lack such evidence in
this completed replay. This does not establish full operand/context
coverage, final-path identity, or unreachability of the remainder.

Fixture tests/semantic/regression/gcc-pdp6-lowering-residual-v372.c;
runner tools/test-gcc-pdp6-lowering-residual-v372.py. The expanded
v373 fixture is a separate defect investigation, not part of this
successful replay. No production source/binary or classification
change. Independent verification and report identity in testkit
PDP6-GCC-PHASE-G-LOWERING-RESIDUAL-20261208-V372.json,
SHA256 676b0d918fee9edfedb9ef4eb8243101574b251d8a0903b7a165674f13b429b9.
Raw residual-r4.json SHA256
3db74b031aa2212d0623bcca7147d83b19dcd1f09dd5400251d3693c024e5e52.
Evidence HOME/tmp/gcc-phase-g-lowering-residual-v372.axyMFdkY.
