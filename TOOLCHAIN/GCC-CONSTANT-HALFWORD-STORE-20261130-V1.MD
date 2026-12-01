# GCC constant local halfword store selectors (v1)

Status: verified and installed, 2026-11-30.

## Root cause and repair

The remaining KS10 O2 and Os runtime-array-subword-ref.c cells
failed at octal assertion 0351. A store through p+11 selected the
left half of global_s18+5, but the subsequent load selected the
right half. The latter retained -07654 rather than -012345.

RTL dumps (-da) and annotated assembly (-dp) identify storehi.
The combined MEM:HI address contains global_s18 + 0x12000005,
the correct symbolic local POINT 18 right-half pointer. Thus the
error is not pointer arithmetic, reload or the earlier scalar
insert peephole repaired in v60t. In pdp10_output_movhi, the
constant native selector decoder handled loads only. Stores
fell through to a halfword choice using the global selector
encoding, which is not the local P/S representation.

Extend the existing decoding path to nonextended stores. Choose
HRLM or HRRM for the encoded aligned 18-bit field, or DPB for
the exact16 pointer. The load path, extended stores, and logical
bit-pointer handling remain unchanged. No new runtime dependency.
This is the store-side counterpart of the load correction in
GCC-PDP10-KS10-BYTEPTR-SIGNED-LOAD-20261124-V27.MD.

## Verification

- Both original historical cells reproduce at 0351 before the
  change; the unchanged full source passes 36/36 staged and
  36/36 installed.
- Original KS10 O2/Os assembly changes only HRLM to HRRM for
  the signed and unsigned 18-bit global stores (four total
  substitutions). All other 34 assembly outputs are unchanged.
- All 36 linked DXR image and BSS word counts are unchanged,
  measured against the preceding increment's identical compiler.
- New GCC-only gcc-constant-halfword-store-v1.c reduces the
  original fixture to signed/unsigned 16/18-bit cases and adds
  a neighboring-element preservation check. 42/44 before,
  44/44 staged and installed. An initial simpler probe lacked
  the startup exit symbol; its link failure is not counted.
- 404-cell guard comparison: 402 prior passes remain byte-for-byte
  assembly-identical; two new reducer failures change to PASS.
  No new failures or target RAM allocation in the measured cases.

Only cc1 was installed. SHA256:
18c0311f799dc932e40e775e9b5fd7b135b54c04643beff13c56d81bf1d073c8.
Evidence, old compiler, RTL dumps and build log:
$HOME/tmp/gcc-halfword-v1.mbC3yVTh/.

Testkit manifests:

- PDP10-GCC-HALFWORD-REPLAY-20261130-v1.tsv
- PDP10-GCC-HALFWORD-GUARDS-20261130-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261130-v7.tsv

Historical queue: 1403 cells across 41 sources, including 212
B02 cells across five sources. No KCC replay, DAIMOS modification,
extended-section execution, or full-matrix sweep in this increment.
