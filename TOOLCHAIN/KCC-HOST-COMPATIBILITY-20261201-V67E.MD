# KCC host compatibility cleanup v67e (2026-12-01)

## Scope

Remove the obsolete DOS/Turbo C/Windows port from compiler sources.
Keep the Unix-hosted cross compiler functional, but prevent its host
personality from being selected in the native DAIMOS compiler.
Retain existing PDP-10 target dialects and historical host paths
where they are not specific to the removed DOS/Windows port.

The v67d native builds already used HOST_DAIMOS=1 and HOST_UNIX=0.
The DOS branches were already excluded from those builds; deleting
inactive preprocessor branches is source maintenance, not a native
memory saving. Unix-only branches were likewise already excluded.
Several branches shared by Unix and DAIMOS implement actual DAIMOS
runtime services, including slash-separated include lookup, binary
fopen/stat and file handling. They must not be deleted.

## Changes

- Remove DOS/Win32 conditional code, environment defaults and macro
  definitions, compiler stack configuration, DOS unsigned constant
  handling, DOS header search paths, DOS filename splitter and
  DOS .OBJ extension handling. Historical revision-log entries
  remain unchanged.
- Remove the now-unreferenced rad50 string encoder and avoid emitting
  its unused native character conversion functions. The hosted
  RAD50 symbol encoding remains in use by legacy hosted output.
  Native symbol handling retains SIXBIT.
- Remove Windows backslash-as-directory-separator logic in output
  pathname extension handling. The historical PDP filename quoting
  logic is not Windows path handling and remains intact.
- Select HOST_UNIX=0 automatically whenever HOST_DAIMOS is selected.
  Explicit contradictory host personality definitions are rejected.
  The Unix cross compiler and Unix-hosted DAIMOS phase simulation
  retain their respective inline-spool contracts.

## Native measurements

All counts are decimal 36-bit words, measured with an instrumented
linker whose output was compared byte-for-byte to the ordinary DXR.

| Phase | TEXT | DATA | BSS | Static | Saved vs v67d |
|---|---:|---:|---:|---:|---:|
| KCC/KCPP | 32691 | 794 | 3125 | 36610 | 152 |
| KPARSE | 57162 | 1075 | 2283 | 60520 | 0 |
| KGEN | 54652 | 588 | 1063 | 56303 | 0 |
| KOPT | 25421 | 765 | 3805 | 29991 | 0 |

KPARSE, KGEN and KOPT are byte-identical to their v67d native images.
KCC and KCPP remain byte-identical to each other. All five DXRs
pass dxrcheck. Native assembly no longer contains rad50,
fromrad50 or torad50 definitions/references.

The 55K total-static KPARSE target remains 4,200 words away.
Native KCC/KCPP has 19,710 words of headroom below 55K static.
No intermediate stream or ABI change was made.

## Tests and evidence

- New PDP10-testkit host personality regression v67e: six valid
  host profiles, two rejected contradictory profiles and two real
  KCC preprocessor checks pass.
- Existing Unix pathname regression, using the freshly built
  candidate host compiler: ten pathname forms and three
  missing-module guards pass.
- Full hosted phase byte identity passes (138 input/mode cases,
  24 separate-TU, 24 identifier and 24 UCN profiles, 180 constraint
  and 40 translation-limit diagnostics).
- Native build and five DXR checks pass. No installed toolchain
  or DAIMOS source changes. Native execution, full matrix, peak
  RAM and performance are not measured by this compatibility audit.

Evidence: TMPDIR/kcc-compat-v67e.q8REZt (baseline images, v67d.patch,
native-v67e.log, final images/maps, unix-path-v67e.log,
host-personality-v67e.log, identity-v67e.log).
