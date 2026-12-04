# Canonical PDP-10 freestanding libraries (2026-12-01, v3)

## Ownership and ABI

KCC 52e3729, GCC 41715a54, testkit 49c22a1f. The implementation
owner is kcc/runtime/libc; GCC no longer keeps duplicated common
assembly or portable C files. The GCC sibling checkout is configurable
with P10_FREESTANDING_KCC_ROOT. The common math, raw-byte and heap
headers are taken from kcc/self/include. Compiler-specific stdio,
string and errno declaration surfaces remain with their compilers.

The canonical build-core-v3.sh accepts an output directory and
all (default), core or heap. Core builds the common PDP-6-compatible
assembly members with DAS/DARC and the less-frequent string routines
with KCC. Heap builds the same arena C source once with GCC -Os.
The latter has no compiler-specific external helper dependencies.
Common member lists and archive names retain their established
versions; new builds do not reuse old checkpoint fingerprints.

Both existing compiler views receive identical copies of:

    libp10c-v2.a
    libp10ctype-c-locale-v1.a
    libp10fp36-pdp6-v1.a
    libp10fp36-signed-df-pdp6-v1.a
    libp10heap-arena-v1.a

install-core-v3.sh validates all required inputs before installation,
then replaces files atomically per file to avoid mutating hardlinked
historical installation snapshots. It does not install math/stdio
over the other compiler's ABI-specific binaries. A complete build
requires both host cross-compilers; core-only and heap-only builds
are independent. New prefix bootstrap: build host KCC with make cross,
use P10_CORE_KCC to select it during GCC build/install, then finish
KCC install. P10_CORE_GCC selects the GCC driver. GCC build.sh selects
the newly installed driver for all its freestanding builds.
No change to the default DAIMOS hosted libc or libgcc.

Math uses identical C algorithms but GCC-generated __adddf3 etc.
versus KCC __kcc_dfadd_rt_v62a etc. Formatters v2/v3 need each
compiler's va_list ABI. The GCC-only legacy formatter v1 and DAIMOS
console adapter remain separately owned. Compiler helper libraries
are not unified.

## Verified deployment

Both KCC make install-freestanding-libc and the actual GCC
freestanding install block were exercised in staged prefixes and the
live PDP10_PREFIX. The ordinary install path was tested; no complete
GCC rebuild or privileged branch execution is claimed. Final split
and all-part builds reproduce the installed common archives exactly.

The installed heap archive is 4368 bytes, down from 6736 bytes in the
previous KCC build (35.2% smaller archive). This is not a guest RAM
measurement. The same allocator passes both compiler guest suites on
PDP6, KA10, KI10 and KS10, two optimization modes each; extraction
and absent-provider negative controls pass.

Installed SHA256:

    c45afd2b2d1c14a4d1dc16089a777a8ff79c08c72e11d727277421d4fe2ebfef  libp10c-v2.a

    790b064ecef6857d98c9a30b326c638af839b70931b19fc603fbe9b10aee99a3  libp10ctype-c-locale-v1.a

    de4aa2f79db32c5c95747a658c2f4d6366e69efbb626b0f2ff3b21f847e2e7b2  libp10fp36-pdp6-v1.a

    fad2b3371567a2dde082bfbe2227220cd183ec9322eef6eaba763efd5f252b73  libp10fp36-signed-df-pdp6-v1.a

    14673f5d72e5d2830c448da65e1c9cd13c13eabda993a0ea3a06edd562c793ad  libp10heap-arena-v1.a

17/17 registered focused suites passed: installed archive/search,
both heap suites, both math archive suites, GCC/KCC stdio and float
archive checks, three mixed ABI suites, compiler runtime prefix and
dispatcher isolation, SOJA label regression and emulator backend
regression. The registered common-freestanding-install-v3 test
also passes, checking all/split builds, five installed archives,
two-view install, hardlink protection, ABI isolation and fail-closed
missing member. The installed archive audit and its 12 negative
controls pass. All 130 raw caller ownership records are reviewed and
the v3 census has zero issues; script ownership and source inventory
pass. Raw caller audit remains static, not evidence that every
historical caller has been run. No full compiler matrix rerun is
claimed; old checkpoints are bound to their old runtime fingerprints.

Evidence: HOME/tmp/p10-unified-live-v3.EuLYQNTe
(suite-results-v3.tsv, individual logs); staged
p10-unified-final-v3.RRcoYSVD and split p10-unified-split-v3.KIm3iPIX.

## v58 private successor

KCC 613877b reduces four common memory members by 29 resident words.
The shared native/raw candidates were rebuilt and qualified in the
private prefix; the production hashes above are unchanged. See
GCC-PDP6-SHARED-LIBC-20261204-V58.MD for the benchmark and identities.
