# PDP-6 GCC Phase H: independent doloop spill regression V924

2026-12-10. Completes the independent forced-spill test left open by
V918. V919 derives a separate signed-counter fixture from the existing
packed-param-pair V196 test; original workloads and compiler flags are
unchanged. The signed counters trigger the old loop conversion without
requiring the experimental unsigned-loop analysis. Both 71/72 ABIs
and base/PDP6 targets, O0/O1/O2/Os, pass 32 AAP/SIMH guest runs. All
four O2 profiles emit SOSL on a stack slot followed by JRST. The
retained V910 cc1 fails all four O2 negative controls with the same
doloop_end find_reloads ICE. V920 registered SIMH 8/8 PASS.

Installed V918 cc1 and source remain unchanged. No new observer or
verification policy. The fixture is registered in COMPILER_MATRIX.tsv.

Manifest PDP6-GCC-PHASE-H-DOLOOP-PRESSURE-20261210-V924.json
SHA256 ce5a7be706465727a47f2af1a12df50780be14295eeb361334c8674b88cb8876. The same manifest records unpromoted V922/V923
optimization experiments separately from the completed regression.
