# KCC: consolidated native implementation reference V15

DAIMOS-C-LANGUAGE.MD, DAIMOS-CALL-ABI.MD and DAIMOS-DATA-ABI.MD own the
language/ABI contracts. KCC-NATIVE-SOURCE.MD owns source packaging.
DAIMOS TODO_USERSPACE.MD phase 5 owns the planned single native compiler
process with internal overlays. This summary does not alter compiler
implementation, toolchain selection or any GCC integration record.

## Native compiler backend v67b

KPCODED33 unchanged; KPARSE unchanged. KGEN/KOPT stream strings directly,
decode into final storage, avoid duplicate global symbol records, reuse
the 2051-word KOPT record union for switch vectors, release KIR
type/symbol scratch before node allocation, retain global trailer
tail for linear traversal. Remove dead native-only helpers without
removing hosted dependencies or optimizer features.

| Phase | v67b TEXT words | DATA | BSS | Static words |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 32843 | 794 | 3125 | 36762 |
| KPARSE | 60510 | 1075 | 2283 | 63868 |
| KGEN | 55502 | 886 | 1433 | 57821 |
| KOPT | 25421 | 765 | 3805 | 29991 |

704 TEXT words removed versus v67a, no DATA/BSS growth. Native
instrumented DLINK relinks matched normal DXRs, all five DXRCHECK PASS.
These are dated phase-split builds. A 64K process budget is not a
64K physical-machine claim. Initial KGEN59392, KOPT31744 words
under 1024-word APR rounding. NODE7, TYPE5, SYMBOL27, VREG7,
PCODE6, tref3, sref6, switch-entry2 words in measured native layout.
A 1023-case fixture requires 4105/4106 KIR nodes, disproving universal
64K fit. Keep memory bounded through lifetime analysis, streaming,
scratch reuse and measured overlays, not smaller semantic limits.

## Acceptance

Retain current source-bound native/compiler regressions and accepted
version-specific compiler records. Hosted phase equivalence is not
native self-hosting acceptance. The 0.9 clean native kernel/toolchain
and userland rebuild, image source packaging and actual peak RAM
remain required; no host-only utilities in the shipped image.

Original historical documents: local Git ref `archive/documentation-before-v15-20261209` in the
corresponding repository. Browse that snapshot for exact original
reports, provenance, measurements, commands and negative results.
