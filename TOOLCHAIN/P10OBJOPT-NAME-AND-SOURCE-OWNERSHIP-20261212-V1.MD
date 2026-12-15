# P10OBJOPT production naming and shared-source audit V1

2026-12-12. Renamed both identical production P10SUPER source copies, build targets and diagnostics to P10OBJOPT, installed p10objopt, removed p10super, and removed the two empty former standalone workspace directories. No executable alias. Both host builds and V291 pair/peephole acceptance pass; the installed name also passes. P10FOLD remains the separate established fold-plan producer; the experimental V78 unified dispatcher is not claimed to be integrated.

Canonical DXR writers now use the literal DXR rather than DXR2; the encoded left-half magic is unchanged. Current format documentation and native DLINK/DXRINFO manuals match the three-word header. V300 and V301 active test scripts use the maintained DAIMOS frame scripts, not deleted research directories. V300 8/8; V301 12/12 including an independent fixed-two-register fixture so a new GCC choice of PUSH frame does not remove coverage. Historical research references and manifests remain historical, not active tool names.

The existing host-tool ownership agreement distinguishes the integrated DAIMOS tools from the independent bootstrap copies in daimos-tools. The audit found twelve divergent same-named source files before the rename: dlink.c, dobj.c, dobj.h, pdp10-objdump.c, d6fsck.c, d6maint.c, mkd6fs.c, mkdsk.c, p10run.c, sixmd-check.c, tsfs-format.h, tsfscheck.c. Integrated object/link tools contain extended-address/WORD36 and other current functionality absent from the bootstrap copies; p10run is deliberately owned by daimos-tools, not the older local runner. Filesystem copies differ in layout/geometry, repair and extent handling; documentation checker differs in parser features. Do not copy one whole tree over the other. Consolidation needs explicit producer/consumer and bootstrap qualification for each domain. P10OBJOPT and the new stack policy module are byte-identical across their respective copies. No source functionality was dropped to make these inventories equal.

Installed p10objopt SHA256 3c0bb3690f46617d2f53fcce2e27976e6cd4246445c9eb6b95186f9f0b0cb602. Evidence HOME/tmp/p10objopt-rename-v20261212-1.79s9yH.

## Current independent host-tool regression

2026-12-15: the eight independent bootstrap tool cases pass after
building the exact clean daimos-tools HEAD 1d2ac3f6ba53e78de9829a8c243e6764ac5c1c61.
The CFG and rewrite fixtures use P10OBJOPT names, not an old alias.
The DOBJ oracle checks the current 1024-word DXR stack reservation;
absolute AC0 writes are accepted under PURE while a relocated TEXT
write is rejected. MRES-only output preserves both halves of LH18/RH18
relocation; a simultaneous relocatable DXR request must fail. No linker
or optimizer implementation change. Installation/uninstallation checks
preservation of the separately owned CSIX and removal of p10super.
The DAIMOS CSIX source is separately rebuilt and its original oracle
passes. The active dirty OVLPACK work is not included in this committed
snapshot qualification. Evidence HOME/tmp/tools-harness-consolidation.wJwa0F.
