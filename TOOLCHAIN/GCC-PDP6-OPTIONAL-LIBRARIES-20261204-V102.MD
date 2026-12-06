# PDP-6 GCC optional libraries and DAIMOS static links (F7.1, v102)

2026-12-04. F7.1 complete. F7.2 and F7.3 remain open. The canonical
62-bit D-format and the static architecture/integer-ABI libgcc selection
from F6 allow the portable optional archives to remain shared across
architectures. No new runtime dispatch or floating ABI is required.

## Rebuild and source ownership

Use GCC's existing freestanding build scripts and the canonical KCC
runtime/libc checkout. Rebuild the native71 formatter v1/v2/v3,
DAIMOS console adapter and math archive; rebuild the raw72 formatter
v1/v2/v3, math and heap archives. All ten archive files and fourteen
assembly files are byte-identical to their previous portable versions.
Native71 heap and neutral core archives are unchanged. Keep one
optional archive build per integer ABI, not one per processor.
The v1/v2 formatters remain integer-only; v3 implements finite D-format
f/F/e/E/g/G using integer decimal conversion. Math retains independently
extractable floor, pow and errno members. The final link selects the
arithmetic runtime. The DAIMOS console adapter remains native71 only.
This does not qualify the DAIMOS OS for raw72 operation.

Actual archived TEXT totals (words):

| Archive | Native71 | Raw72 |
| --- | ---: | ---: |
| libp10stdio-v1.a | 894 | 894 |
| libp10stdio-v2.a | 928 | 928 |
| libp10stdio-v3.a | 1786 | 1786 |
| libp10math-v1.a | 746 | 746 |
| libp10heap-arena-v1.a | 285 | 283 |

These are archive totals, not the resident footprint of an arbitrary
application. No code change to the canonical library sources was needed
for this milestone.

## Archive qualification

The existing pdp10-testkit test-gcc-raw72-optional-v46.py now separates
the common optional-library directory from the architecture-specific
libgcc query. It independently replays archive extraction, relocation,
entry and final image; executes that same linked image on AAP and SIMH;
and checks normal HALT and exact result words. Both ABIs, O0/O1/O2/Os,
all five archive cases and both base/PDP6 selections pass: 80 linked
configurations, 160 guest executions. Each architecture selection
rejects 20 missing-library and wrong-integer-ABI links. Earlier AAP-only
60-configuration subset and 40 negative links also passed.
Math independent member extraction 4/4 passes. Stdio v1/v2 archive
extraction and 12 script selection negative controls pass. Testkit
inventory and script ownership audits report zero issues.

## DAIMOS static links

userland/Makefile previously queried the default libgcc archive despite
compiling with GCCFLAGS. Pass the same flags to the driver lookup and
reject an empty or missing archive. Boot KCORE link now likewise uses
the GCCFLAGS of the GCC kernel build; the KCC path retains explicit
base selection. Missing archive or failed query is fatal. Existing
unrelated boot and module-table edits are preserved. Userland make
queries resolve all four architecture/ABI combinations correctly.

New DAIMOS testkit target test-daimos-gcc-static-libgcc-v102 runs actual
fresh native71 init.dxr and KCORE builds with both base and PDP6 flags.
The wrapper logs the archive argument passed to real DLINK and verifies
it against the independent driver query. All four links pass. These
are build/link tests, not complete operating-system boot tests. Use
separate fresh build directories when changing compiler, architecture
or integer ABI; existing make rules do not invalidate every object
when GCCFLAGS alone changes. No production installation or shared
library machinery added.

## Evidence

Private HOME/tmp/pdp6-task-f7-v100.pYUe1AIP/prefix-v100, derived from
the four-archive v95 prefix; optional archives rebuilt into that
private prefix, unchanged libgcc files. Parent directory contains
optional-native71-v100, optional-raw72-v100, optional-*-v100.log and
optional-*-v101.log, userland-*-v101.log and kcore-pdp6-v101.log.
Direct archive evidence HOME/tmp/gcc-raw72-optional-v46._ibfy4t5
(native) and HOME/tmp/gcc-raw72-optional-v46.2pwtn09h (base).
DAIMOS link evidence HOME/tmp/daimos-gcc-static-libgcc-v102.oYOxDCt0,
including four actual linker argument traces and build logs.

F7.2 remains: cross-translation-unit float promotion and variadic
interfaces, public headers, conversion-archive inventory and detailed
math/formatter domain checks. F7.3 remains: DAIMOS-specific formatter
and console integration, migration and rebuild qualification. F8-F9
and G remain open. No production install, commit or push.
