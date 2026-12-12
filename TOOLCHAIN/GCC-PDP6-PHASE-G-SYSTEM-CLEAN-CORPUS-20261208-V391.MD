# PDP-6 GCC installed v382 clean build and corpus rebind v391

2026-12-08. Independently build consolidated source commit
550d35f51cec0c9ff89e09794f8cf0064893a6db from git archive, using the
canonical build script and an isolated copy of the live prefix. No
installed compiler, library or tool changes.

All eleven generated backend files and all four libgcc archives are
byte-identical. Of 48 installation files in the v389 manifest, 44 are
exact; the four host executable differences are gcc, cc1, collect2,
and tradcpp0. The independent clean cc1 and installed cc1 have
different hashes. Loadable cc1 sections have identical sizes and
addresses. All 31 changed text bytes are in 29 RIP-relative LEA
instructions referencing identical strings or absolute source paths
with the same basename. The build-id and rodata also differ; do not
claim a byte-identical host binary or exhaustive rodata attribution.
All six architecture/ABI selector checks pass.

Reconstruct the original v382 backend link exactly before substituting
the generated-emitter observer. Recompile all 924 natural, 130 lowering,
300 floating-point and 32 residual translation units through the live
driver, the independent clean driver and the observer. All 1386 cells
pass. 1374 assemblies are exact; the 12 known host floating-point debug
annotation differences are object-identical after independent assembly.
There are no changed target objects. 963845 observer events are recorded.
The 87 historical nonnull generator witnesses are now rebound to the
installed compiler. The remaining 17 codes are 496, 497, 503, 534, 560,
577, 597, 598, 599, 601, 602, 604, 612, 617, 619, 620, 623.

This is a current-compiler equivalence and bounded reachability result,
not exhaustive operand/context qualification. The producer/context/price
joins and residual supported-domain dispositions remain open. No new
guest runs were needed for the identical-object corpus.

Manifest PDP6-GCC-PHASE-G-SYSTEM-CLEAN-CORPUS-20261208-V391.json.
SHA256 dd3eae5751a4d8416282ebbeaa3dc9eec79984c9b57628f91f747b6ee8d14991.
Evidence HOME/tmp/gcc-phase-g-clean-v390.JdS98zgT.
