# System consolidation 20261212 V1

The synchronized canonical DXR toolchain uses the three-word TEXT,,STACK
header (1..1024 stack words). EXEC V2 is the active native ABI; legacy
SYSCTL and ignored MAKE -J are retired. DAS, both host tool copies,
native KCC bootstrap, D6FS image generation and batch readers are aligned.
GCC V2214 and the qualified freestanding compiler archives are unchanged.
The ordinary DAIMOS libc and native KCC bootstrap archives were rebuilt.
P10FOLD V35 retains the I/O skip/XCT guard; P10SUPER V293 is report-only.
Physical MEMINFO V16 accounts actual process extents and published uareas.

## Qualified installed configuration

PDP-6 SIMH, 96KW, GCC, minimal DSH; initial DSH VM 11598/16384 words.
Installed under `$PDP10_PREFIX/share/daimos/system-consolidated-20261212-v1`;
`current-system-v1` selects it. Boot with `pdp6` and the installed
`boot.ini`. The installed disk image is pristine (not the test copy).
The 31 changed installed tool/runtime artifacts and image hashes are in
pdp10-testkit/manifests/PDP10-SYSTEM-CONSOLIDATION-20261212-V1.json.

## Acceptance

- 88 backend cases, 21 malformed canonical-header controls PASS.
- EXEC rollback V200 8/8 and V1719 stage-owner regression PASS.
- V16 MEMINFO on PDP-6 SIMH/AAP and KA10 SIMH PASS.
- Native KCC guest source compilation, output listing and HALT PASS.
- P10FOLD skip and V35 selection, P10SUPER V291/V293 admission PASS.
- Final image seven guest checks PASS; D6FS CLEAN after HALT, 179196
  blocks and 808 FCBs. All five installed native KCC DXRs pass dxrcheck.

Full-profile DSH exceeds its 16KW limit; the qualified configuration is
explicitly minimal. Comprehensive RUN/EXEC/BRK/PURE/swap/MonitorFS and
compiler sweeps remain open, as do the DTFS migration and optional RAW
PURE and physical PROCINFO V17 experiments. No hardware verification
claim. Historical research is preserved in Git history or local recovery
bundles, not active source branches.
