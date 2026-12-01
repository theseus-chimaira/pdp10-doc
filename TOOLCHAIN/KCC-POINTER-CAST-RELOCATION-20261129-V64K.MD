# Native KCC v64k: finalized pointer casts in KOPT

Compiler 081542a, parent e8c2d71. DAIMOS-testkit f347e85.

KGEN retains type classification, expression evaluation and physical
register allocation. Representation-dependent gcastptr paths and
gptrcanoncmp now emit a typed ASM_PTRCAST_V64K record; the integrated
compiler and KOPT share its expansion. Internal branch labels are
not visible to the VREG allocator. AC16 is the reserved scratch
register for S-field tests. Null handling and native or S=1
representation selection are preserved. No temporary stack slot
is required by the relocated conversion itself.

KPCODED version 14 rejects version 13 streams and vice versa.
Keep the phase executables as a matched set. KPT and KIR5 are
unchanged.

## Static native DXR image plus BSS (36-bit words)

| Phase | v64j | v64k | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 35106 | 34922 | -184 |
| KPARSE | 60961 | 60887 | -74 |
| KGEN | 69830 | 69218 | -612 |
| KOPT | 29257 | 29481 | +224 |
| Total distinct images | 195154 | 194508 | -646 |

KGEN remains 7778 words above the 60K static limit. KPARSE
has 553 words of static headroom. Preferred limit remains 56K.
These figures do not establish peak physical memory or speed.

All native phase links passed. Integrated/split phase gate
passed 80/80 before final tightening of record bounds.
Final focused tests passed 24 PDP-6 guest executions (baseline
and candidate, optimized and unoptimized), five malformed records
and both mixed-version directions. Actual split host executables
produce the guest code. Full native compiler execution under
DAIMOS remains unverified.

Tests: DAIMOS-testkit tests/validation/kcc-pointer-relocate-v64k.
Evidence: HOME/tmp/kcc-ptrcast-v64k.yeOVt3 and
HOME/tmp/kcc-pointer-relocate-v64k.zvt7grtp.

Current test location (2026-12-01): `pdp10-testkit/misc/validation/kcc-pointer-relocate-v64k` (previously `tests/validation/kcc-pointer-relocate-v64k` in daimos-testkit).
