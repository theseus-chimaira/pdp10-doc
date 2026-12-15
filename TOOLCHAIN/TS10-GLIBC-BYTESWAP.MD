# TS10 glibc byte-swap compatibility

Historical source qualification: 2026-12-01, v1.

TS10 0d2e5b2 replaces the private byteswap header's reserved libc
guards, __bswap names and public bswap macro overrides with
TS10_BYTESWAP_H and typed ts10_bswap_16/32/64 inline functions.
No in-tree callers depended on the old names. Portable unsigned
shift expressions avoid architecture-specific assembly and evaluate
arguments exactly once. The historical GNU libc override is removed,
not hidden behind a Debian-only conditional.

The reported Debian build failure occurred when stdlib.h indirectly
included glibc's bits/byteswap.h before emu/byteswap.h.

Verified on Alpine GCC 15.2 and Debian 13.6 GCC 14.2:
the byte-swap coexistence regression in testkit d2b77b6b passes
in both system-header inclusion orders, including zero, all-ones
and side-effect arguments. The historical Debian native build.sh installed ts10 and
dump10, the installed startup/quit regression passed, and the KS10
batch adapter built and executed a smoke DXR with HALT and octal
14 readback. The live Alpine installation was not replaced.

Evidence: HOME/tmp/ts10-debian-fix-v1.Y3zISVWR
(native-build.log, batch-build.log, batch-smoke-v1.log).
No full guest OS or compiler-matrix certification is claimed.

## DTE20 compiler warning follow-up

TS10 f268867 removes the unused file-local incomplete fncExecute
array declaration from src/pdp10/dev_dte20.c. No references or
initializer exist, so assigning a size would retain dead code.
The translation unit compiles with -Werror on Debian GCC 14.2
in debug and non-debug configurations, and on Alpine GCC 15.2
in the normal debug configuration. No device behavior changes.
Evidence: HOME/tmp/ts10-dte20-warning-v1.Pw3mc91D.

The current TS10 build/install entry points are documented in
[EMULATORS.MD](../HARDWARE/EMULATORS.MD).
