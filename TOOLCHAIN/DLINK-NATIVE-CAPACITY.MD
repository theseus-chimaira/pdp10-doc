# Native DLINK capacity and DOBJ1 relocation handling

## Current source ownership (2026-12-15)

This capacity contract refers to DAIMOS/userland/toolchain/dlink.c
and its shared dobj.c reader, selected by DAIMOS/userland/Makefile.
The current native DARC/DLINK/OBJDUMP path accepts DOBJ1 and DOBJ3;
DARC produces DARC1 archives. The native DLINK uses demand-allocated
metadata, limits 512 global definitions and 16 archives, and has no
fixed 48-object array. It retains a bounded static relocation bitmap.
The canonical native manuals are in DAIMOS/userland/manual.

The separate daimos-tools/native implementation is older: fixed
48 objects, eight archives, 384 definitions, 96 local symbols and
DOBJ1-only reader. Its separate Makefile native build is not the
DAIMOS boot-build implementation. Its old manual limits therefore
describe that reference, not current DAIMOS. Do not mix the builds;
source reconciliation and fresh native qualification remain separate.
The current-source guest qualification below is scoped to native DLINK.

Native DLINK allocates local symbol records, reference bitmaps,
name storage, global definitions, objects and archive tables on demand.
Global definitions are limited to 512 and input archives to 16. The
local symbol record uses one word rather than four. DOBJ1 interleaved
TEXT/DATA relocations are filtered by section; a section with decreasing
offsets is processed in original order per bounded output window.
DOBJ3 retains its required strict order. No whole-image buffer or
object-format change is introduced.

## Current guest regression

Use `make test-daimos-native-dlink-capacity` in daimos-testkit. It
shares the native fixed-symbol export/re-import runner and fresh 256K
PDP-6 disk/drum build. The native linker is built from the current
DAIMOS source with KCC. The fixture includes the nine original KCPP
link inputs and the historical reference image, compressed in
`tests/validation/native-dlink-symbols/kcpp-link-inputs.tar.gz`.
The archive is 198165 bytes; SHA256:
e49501b8e68b0e5c8d5f81dd57b6e64d490f9e169c839b0584ca2cbb2081b31a.

The 512/513 definition and 16/17 archive fixtures are generated from
the original source patterns; both objects and all 17 archives match
the historical bytes. The current test accepts 512 definitions and
16 archives, rejects 513 and 17, and links the original KCPP objects
and archives with status zero. Both guest CMP and independent host
extraction compare the complete 35195-word canonical DXR exactly.
The original eight guest probes and six symbol/HALT probes remain.
Fresh stable runner: 14/14 PASS, orderly HALT, D6FS CLEAN.

The historical 2026-12-02 KCPP image (the corrected link after 8666
wrong output words) is retained byte-for-byte, SHA256:
6af4885f94f62b36e35dc0dcf04526b87ca4a7ac467c85bdcf8657b2eefa7953.
It uses the retired third-word header encoding. Current DXR word 2
is TEXT_WORDS,,STACK_WORDS (see USER/DEX0R.MD). Only its right half
changes from octal 647022 to 002000 (1024 decimal stack words).
The other header fields, payload and relocation bitmap match exactly.
The current host and native output SHA256 is:
9332fa5fd5e81d9e3eebe57d7e30ca865ea9f44c29002f54c31c3bb7e5cd68d6.
The test verifies both reference identities and exact guest output;
the old image is not executed. No loader relaxation or format change.

Historical checkpoint script remains recoverable from daimos-testkit
05c61f0bd3bb93485d1f28ada2321c63ee0b0790 at
`tests/validation/daimos-native-kcc-resume-dlink-v9.py`.
Current evidence: HOME/tmp/native-dlink-guest.Kqb0YA/report.md.
No claim of a completed KCC self-host or KGEN capacity validation.
