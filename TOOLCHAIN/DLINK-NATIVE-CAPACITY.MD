# Native DLINK capacity and DOBJ1 relocation handling

## Current source ownership (2026-12-15)

This capacity contract refers to DAIMOS/userland/toolchain/dlink.c
and its shared dobj.c reader, selected by DAIMOS/userland/Makefile.
The current native DARC/DLINK/OBJDUMP path accepts DOBJ1 and DOBJ3;
DARC produces DARC1 archives. The native DLINK uses demand-allocated
metadata, limits 512 global definitions and 16 archives, and has no
fixed 48-object array. It retains a bounded static relocation bitmap.
The canonical native manuals are in DAIMOS/userland/manual.

The old daimos-tools/native DOBJ1-only implementation and its three
manuals are retired. They remain recoverable from daimos-tools Git
`dde0fb9a765670096919aafd710f6dd079a4e608`. The daimos-tools `make
native` target delegates to DAIMOS/userland/Makefile with KCC and
checks the canonical manuals. Both entry points now produce identical
DARC, DLINK and OBJDUMP DXRs and symbol maps. DLINK also matches the
previously guest-qualified executable byte for byte. The independent
host build and the shared native OVLPACK core remain supported.
The existing large-DXR regression checks the canonical native source;
historical native DOBJ experiments obtain their original header from
Git. No native object format, memory limit or DAIMOS production C
source changed. The guest qualification below remains scoped to native
DLINK; no new complete guest boot is implied.

Native DLINK allocates local symbol records, reference bitmaps,
name storage, global definitions, objects and archive tables on demand.
Global definitions are limited to 512 and input archives to 16. The
local symbol record uses one word rather than four. DOBJ1 interleaved
TEXT/DATA relocations are filtered by section; a section with decreasing
offsets is processed in original order per bounded output window.
DOBJ3 retains its required strict order. No whole-image buffer or
object-format change is introduced.

## Adjacent heap growth correction

The GCC native DLINK integration failure was traced to the common
DAIMOS realloc split (one-word advance into a free neighbor), not
a compiler defect or an undersized stack. The new tail size
overwrote the old next field before it was read. The correction
in DAIMOS 6b35ff89 preserves next first.
Both host fragmentation modes and the real-BRK GCC Os guest pass;
the full native-tools guest passes 7/7 including link and execution.
The earlier KCC native outputs with both parsers matched the host
unrelaxed output byte for byte with identical base/stack options.
See PDP10-COMMON-FREESTANDING-LIBC.MD for evidence and size effects.

## Unreferenced external declarations

A DOBJ undefined declaration without a symbol relocation does not
require a provider or archive extraction. The current host linker in
daimos-tools scans the relocation array; the native file-backed
linker streams relocation records into two reusable, demand-sized
36-bit reference bitmaps. These distinguish all referenced symbols
from references that require a definition when veneer relaxation is
enabled. The output relocation bitmap is separate and bounded.
The former three-word temporary reference bitmap was historical,
not the current native memory layout.

The existing source-linked EXTERN/expiry suite passed on both current
host source copies on 2026-12-15: unused declarations, actual missing
providers, selective archive extraction and both relocation halves.
This is host evidence; the independent native capacity regression
below does not certify every historical EXTERN control on the guest.

The original November 22 reports are preserved in DAIMOS Git
`a95e09152d841f2e1aa89094263cc539914fa2d7`, path design/toolchain-extern-expiry-v1812.md,
and pdp10-doc Git `03e8ef0a0431021f9bcec7ff678a8af2224f3539`, path
TOOLCHAIN/DLINK-UNUSED-EXTERN-P10RUN-EXPIRY-20261122-V1812.MD.
See P10RUN-EMULATOR-BACKENDS.MD for the runner contract.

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
