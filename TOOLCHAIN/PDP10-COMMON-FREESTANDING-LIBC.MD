# Canonical PDP-10 freestanding libraries

## Current source and archive names

KCC owns the ABI-neutral common implementation in runtime/libc.
GCC builds its own stdio and math members from the shared portable
sources with the appropriate compiler ABI. GCC's DAIMOS console
adapter remains GCC-owned. The GCC 3.2 installation directory denotes
the compiler ABI and is not a development revision suffix.

Use runtime/libc/build-core.sh and install-core.sh for the common
archive build and two-view installation. The same core/heap assembly
members and archives are installed into both compiler views:

    libp10c.a
    libp10ctype-c-locale.a
    libp10fp36-pdp6.a
    libp10fp36-signed-df-pdp6.a
    libp10heap-arena.a

The remaining archive names describe their function:

    libp10math.a
    libp10stdio-buffer.a    (GCC, buffer only)
    libp10stdio-integer.a   (GCC/KCC, integer formatting and sink)
    libp10stdio-float.a     (GCC/KCC, finite D-format formatting)
    libp10stdio-daimos.a    (GCC, DAIMOS console adapter)

The integer and float profiles share one formatter engine.
Keep their separate archive boundaries and compiler-specific va_list
ABI. The common raw-byte entry points are p10bcopy, p10bfill, p10bcmp
with p10_byte_pointer in p10bytes.h. The heap initializer is
p10heap_init, declared in p10heap-arena.h. The sink entry point is
__p10stdio_vformat. KCC D-format helper entry points are
__kcc_dfadd_rt, __kcc_dfsub_rt, __kcc_dfmul_rt and __kcc_dfdiv_rt;
build the matching compiler and runtime together. Old development
suffixes are not compatibility aliases.

The native KCC bootstrap uses crt0.dobj, daimos-bootstrap.dobj,
syscall-helpers.dobj and fp36-conversions.a. DAIMOS source staging
consumes these names. p10run's compiler-specific archive selection
uses freestanding/libp10c.a. The installed compiler and its runtime
must be deployed as a matched set, not independently mixed.

The following section records the earlier implementation and
qualification under its historical names and fingerprints. Those
archive hashes do not identify the renamed candidate archives.

## Unified memory and string implementation

KCC runtime/libc is the source owner for all 15 formerly duplicated
DAIMOS memory and string routines. DAIMOS assembles the installed
common sources using its existing member names; native KCC bootstrap
builds select the matching KCC source checkout. GCC raw72 excludes
the native double-integer conversion member as before. Eight separate
assembly members replace the former combined C string member, reducing
its 290 words to 109. The exported symbol set is unchanged and the
eight native/raw72 member objects match. The installer retires the
combined source name. Compiler-specific stdio/math and OS-specific
syscalls remain separate.

Final memory member sizes (36-bit words), former DAIMOS to common:
memcpy 37 to 35, memset 47 to 36, memmove 79 to 61, memcmp 42 to 36.
The compact memcpy BLT end address is indexed, and memset uses a
replicated 18-bit half and shorter BLT setup. Memmove shares its reverse
byte loop; this saves six words at a 1.1 percent modeled aggregate
time cost relative to the preceding 67-word candidate. All selected
variants passed the existing direct benchmark: 744 paired scenarios,
256 additional copy/move cases, 296 indexed BLT cases, 96 reverse-loop
cases. No new oracle or emulator implementation was introduced.
Some individual cases are slower. Memory is the primary objective.

The current common libp10c.a has 20 members, 663 words versus 13
members and 866 words before. SHA256:
d51c9d3b61bd6aae8921c7f8eab0ee9ad8e12ec73b10c61f1f04485f7c6a851e.
Raw72 libp10c.a has 19 members, 546 words, SHA256:
69bca6fe89609143e9025ac26edc5217eab5ff31aca3acd7069bb920a9351e31.

The private matched prefix passes the existing common install/split
build test, freestanding selection controls, 12 compiled memory guest
configurations (GCC O2/Os native71/raw72 and KCC opt/noopt on AAP/SIMH),
four native string guest configurations, eight exact selective string
member links and both installed archive extraction/ABI tests.
Fresh native KCC bootstrap and GCC/KCC MAKE, DLINK and DSH builds
pass DXR validation. MAKE saves 19 and DLINK 13 words for each compiler;
DSH is unchanged with GCC and saves 11 words with KCC. GCC standard-101
DSH initial VM remains 16301 words. These are scoped library and build
results, not native self-host or complete system acceptance.
Evidence: HOME/tmp/libc-source-consolidation.ojUENMuG.
The private candidate is qualified for the coordinated installation;
the live prefixes have not yet been migrated.

## Compact string comparisons and GCC size policy

The common strcmp implementation uses AC2/AC3 as the advancing
pointers and AC1/AC4 for unsigned 9-bit comparison. No stack frame.
The member shrinks from 12 to 10 words. Existing AAP benchmark
48 paired alignment/content cases pass with the exact difference,
7959770 to 7227230 modeled ticks, no slower case. Native common
archive now 20 members, 661 words; raw72 19 members, 544 words.
SHA256 native:
e4eeeeedde14fb68016c351e2992e2cd9c83ed7f7c12fcaf015f52da8e9a5c61.
SHA256 raw72:
00684272a7df68fa684532701bee8c81db142cd1d2b508be28bbf9c48941ac09.

PDP-10 has no enabled cmpstrsi pattern. GCC -Os retains strcmp
and strncmp calls rather than replacing them with memcmp and
additional length setup. Constant, empty, zero-count and one-byte
folds are retained. The O2 policy is unchanged. Existing declared
codegen Policy verifies the two references and rejects memcmp in
all eleven applicable GCC Os profiles. The old PDP-6 native Os
compiler fails the same policy. 12 compiled memory configurations
pass. Of 32 existing O2/Os string-constant guest cells, 31 pass;
the PDP-6 native O2 strcpy volatile readback failure (fail_id 17)
also reproduces with byte-identical assembly on the old compiler.
The subsequent alias correction resolves this defect (see below).

DAIMOS MAN/HELP use the actual common strcmp. GCC MAN 1866 to
1856 and HELP 1956 to 1946 words; KCC 2486 to 2484 and 2611
to 2609. Four existing Libhelp guest configurations pass on
SIMH/AAP. All 100 regular DXRs build with each compiler in the
current userspace working tree. Other ongoing userspace changes
are not part of this individual MAN/HELP acceptance.
Evidence HOME/tmp/strcmp-consolidation.BfPnrfyC.
Private matched prefix only; no live installation or full release
qualification.

### Local symbolic byte/word alias coordinates

The first constant strcpy word store was moved behind its volatile
byte readback in GCSE store motion, because generic PLUS displacement
analysis interpreted the encoded P/S selector as an address offset.
For same-base local symbolic addresses with a byte selector, alias.c
now calls the PDP-10 physical interval helper before generic recursive
offset subtraction. The helper reuses the symbolic 36-bit and P/S
decoders, checks valid widths and selectors and compares intervals
modulo the local address space. Unknown encoded accesses conservatively
retain dependence. Ordinary word-only and extended-address cases
retain their existing behavior.

The original fail_id 17 regression passes. All 36 focused string and
halfword cells, eight existing storage-unit alias cells on AAP/SIMH,
150 registered alias/volatile/string cells on PDP-6/KA10/KI10/KS10 and
12 compiled memory cells pass. All 100 regular GCC userspace DXRs are
byte-identical to the preceding comparison build. Store motion and
inline strcpy remain enabled. Evidence HOME/tmp/gcc-store-order.q6gVG0vz.
The historical performance matrix requires an exact older installed
prefix; its hash-bound replay is not claimed. Full platform deployment
and broader release qualification remain separate.

## Four-host installation of the consolidated toolchain

GCC fa78b6c1 and KCC 6a5aede, including the compact common
native71/raw72 archive and the local byte/word alias correction,
are installed on Alpine, Basilisk (Devuan), Android (Termux) and
Kerberos (OpenBSD 8.0 octeon). The three secondary hosts reused
configured host build trees; their 81 target comparison files
match the qualified Alpine compiler before and after production
publication. The 14-file native KCC bootstrap is installed on all
four, built from committed DAIMOS 712a02ac sources, and all five
DXRs pass validation. Target archives match the native71/raw72
hashes above on all hosts. The previous qualified libgcc, stdio and
math runtime set is retained. The DXR readers on Basilisk, Termux
and Kerberos were built from DAS a2658ee; archive extraction and
PDP-6 libc ABI tests pass for both compilers on each host. Alpine
also passes the original O2 store-order fixture and the three
ADJBP guest cells. Previous installed files are backed up.

Host cc1 SHA256:
- Alpine: 5484171745dfb1cc36eb5b6ea714ec0436e85c0bc87abe49c6f6daa3752ffa89
- Basilisk: f4c9348c9fc515f7c1f63845fc7ec2aab4916b4cb14cee550922e86f166cdde6
- Termux: 923d51950a183c44571994b254979e03ea9bfcb94104c8dfad99269c5f575f55
- Kerberos: 40e7ca6a803955cdab3887724abf8a443f72e924c16e9d2026a5f733dad60e4e

Kerberos installation completed 2026-12-16. The existing GCC
build tree was reused with the current source deltas, whose hashes
match the committed Git differences. Use GNU make (gmake) and the
installed Autotools selectors AUTOCONF_VERSION=2.72 and
AUTOMAKE_VERSION=1.18 (Automake 1.18.1). Only GCC-required tools
were built; the unrelated img2dpic ImageMagick dependency was not
needed. The native common archive build matched both reference
hashes. The missing KCC common installation and stale headers
were corrected using install-core.sh and install-host-built.
The 99-file common target manifest matched in staging and in the
installed prefix. All 81 comparison files match the current
reference (49 DOBJ, 16 DXR, 16 maps); 232 installed files/links
match the release tree. Both installed archive ABI guest tests and
all five bootstrap DXR checks pass. The retired separate PDP-6 and
KA10 ADJBP sources were moved into the backup. The unrelated SIMS
build remains paused. No emulator installation is changed.

Evidence HOME/tmp/toolchain-deployment.R4SLel0p and
HOME/tmp/gcc-store-order.q6gVG0vz on the coordinator; remote
evidence is in the existing gcc-four-host-install directories.
Kerberos: HOME/tmp/gcc-four-host-install.hHMHDnm8, including
publish.log, current-objects.sha256, installed.sha256,
installed-archive.log and previous/. This is scoped four-host
development installation acceptance, not full native self-host,
historical performance replay or system qualification.

## Consolidated GCC compiler deployment (2026-12-17)

GCC c118d416 replaces cc1 on all four hosts, retaining the preceding
common libc, libgcc, optional runtime, driver and tool installation.
Each host passes all 81 target comparison files after installation.
The private canonical 58-file archive/assembly set also matches
on all four hosts; this is not acceptance of a live runtime migration.
The old cc1 files are backed up. Current host hashes, scoped regression
results and evidence paths are in TOOLCHAIN/GCC-CLEANUP.MD. The host
hashes above describe the preceding fa78b6c1 installation.

## Native userspace reuse of common string and SIXBIT primitives

DAIMOS source 3cbe0a8830b7ad608ce5d19b075922323b142da7 reuses
the common strlen/strcmp in MAKE (retaining NULL contracts), LOGIN,
MOUNTALL and SORT; LOGDRAIN calls the existing bounded u_s6_uint
member. LOGIN additionally rejects complete overlong lines rather
than authenticating a truncated credential; the old LOGDRAIN
unsigned bound subtraction is replaced by a checked parser result.
The guest fixture uses the current three-argument word-write ABI.

Compared to the original pre-migration userspace builds, including
the already committed MAN/HELP change, GCC/KCC resident savings
are MAKE 98/111, LOGIN 74/82, MOUNTALL 82/94, SORT 67/73,
LOGDRAIN 15/32, MAN 10/2 and HELP 10/2 words. Aggregate 356/396,
93 other DXRs byte-identical per compiler. Both complete regular
100-DXR builds pass. Extended LOGIN (31/63 limits, overlong refusal,
empty root password, DATE), MAKE lazy depth/cycle, SORT exact
ordered duplicate output, LOGDRAIN sink/resume/follow and invalid
numeric arguments pass. The original full native-tools guest
reported 6/7; its independent allocator defect is resolved below.
Evidence HOME/tmp/toolchain-deployment.R4SLel0p/userspace.

### Overlapping realloc split

DAIMOS 6b35ff8916ddb7eec5a5c4793966b27300663464 fixes the adjacent-free growth
case. The old size/next header overlaps the new header when the
growth is exactly one word. Read and store next before writing
the remaining size, preserving the existing two-word layout.
The original GCC DLINK trace shows old next replaced by 4, then
a later malloc returning byte pointer 331100,,6 and memcpy writing
into the AC area. APR status 202116 includes pushdown overflow.
No compiler miscompilation or insufficient stack is established.
KCC happened to avoid the faulty sequence; its success is not a
correctness guarantee for the old source.

Existing host fragmentation test now reproduces the old next-link
assertion failure at O0. Both O0/O2 pass after correction. Extended
real-BRK guest uses a GCC Os allocator and O0 client, checks one-word
growth, unchanged break, both free blocks and preserved contents.
It passes using the source-built canonical integer/console archives
and header via P10_STDIO_LIBDIR/P10_STDIO_INCLUDEDIR. These stdio
archives are not installed as part of this test.
The native-tools guest passes 7/7 including successful DARC/DLINK
exit statuses and execution of the linked program. Two full
100-DXR builds pass. GCC MAKE/DLINK are size-neutral, KCC gains
two words in each, all other regular 98 DXRs per compiler are
byte-identical. No additional allocator metadata or stack reservation.

Evidence HOME/tmp/toolchain-deployment.R4SLel0p/userspace/
link-full-history and realloc-overlap; complete native-tools
guest HOME/tmp/daimos-native-tools-v1-30099.
This is scoped allocator/native-link qualification, not full release.

The per-function diagnostic and full word-count data are in
GCC-KCC-USERSPACE-COMPARISON.MD and its two TSVs.

## Shared KCC software ADJBP helper

KCC source `07a922c30f3616149f0d7ccc54807dff96a1e370` consolidates
byte-identical PDP-6 and KA10 software ADJBP fragments into
runtime/kccrt-adjbp.s. KS10 retains its separate hardware helper;
CPU-specific floating-point fragments and the compiler's existing
inline ADJBP expansion are unchanged. The new installed filename is
lib/kcc/kccrt-adjbp.s. The runtime install removes the two retired
CPU-specific software filenames, and uninstall removes all three
names. Use the matching KCC and testkit revisions with this layout.

The original and canonical DOBJ outputs match exactly (SHA256
`e79ff27f0c8a29f75cf43dd70ca09ded88d058e16b466209fba02ed1a47d8883`).
The KS10 object also matches. Both original and staged canonical
runtime layouts pass the existing signed ADJBP guest regression on
PDP-6, KA10 and KS10, including register preservation. All runtime
fragment assembly checks and isolated install/uninstall checks pass.
No guest instruction sequence, stack use, ABI or compiler code changed.
Evidence: HOME/tmp/kcc-runtime-consolidation.fIUktfJg.
The current live installation has not been replaced; the canonical
names require the next coordinated KCC installation. The existing
three identical DAIMOS/KCC string routines remain separate for now;
common archive ownership and independent DAIMOS libc builds are not
changed by this task. No full compiler matrix or four-host rebuild
is implied.

## Live KCC installation (2026-12-15)

Current KCC and its matching canonical runtime are installed in
PDP10_PREFIX. Both compiler views of libp10c.a are byte-identical
(SHA256 b09e178244a6cd7088cebce4c7dca8ccbe97dd94ed3eb54250dda2c6c55d8a2a).
The installed KCC binary SHA256 is
3c22dd517919785dada72be6458b3830e05a34fb0cf6db8f88585874e71d89b9.
GCC cc1 is unchanged; GCC-specific math/stdio and raw72 migration
remain outside this qualification. The private KCC/PDP-6 sweep was
deliberately stopped after 45 PASS, no FAIL and one interrupted cell.
Live runner accounting and bounded SIMH/AAP tests (4/4) pass.
Evidence: HOME/tmp/kcc-pdp6-sweep.fDhj0lV3. Previous binaries and
affected library directories: HOME/tmp/kcc-p10run-install-backup.6Wt6ogYE.
No complete compiler sweep or native self-host qualification implied.

---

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
PDP10-COMMON-FREESTANDING-LIBC.MD#pdp6-shared-libc-optimization for the benchmark and identities.

## Matched private KCC/GCC runtime installation (2026-12-14)

The current KCC runtime was built and installed with the existing
production targets into a copy of the previously qualified private GCC
prefix. The five common archives match between compiler views, and
all sixteen previously qualified GCC archives remain byte-identical.
The complete KCC rebuild from current sources produces the same host
compiler binary as the prior installation. The compiler already emits
canonical D-format helper symbols, but the prior installed helper
assembly still used obsolete names. The matched private installation
resolves this mismatch without aliases.

All six registered runtime suites pass after canonical renaming:
installed-freestanding-archive, common-freestanding-install,
kcc-p10stdio-integer, kcc-p10heap-arena, kcc-math-archive and
p10stdio-float-archive. Both compilers pass selective core archive
extraction and PDP-6 execution. KCC integer stdio and heap each pass
eight CPU/optimization cells; KCC math archive extraction passes eight
cases. Native KCC math and float-format oracles each pass all eight
selected SIMH cells. Float archive extraction and negative links pass
for both compilers. The installed-selector audit passes 33 exports and
16 members. The common-install test also checks split/all builds,
hardlink protection, ABI isolation and missing-member rejection.

No live installation, native KCC self-host, whole compiler matrix or
fresh DAIMOS monitor/guest qualification is claimed. Evidence is in
HOME/tmp/kcc-runtime-consolidation.ENzY2f. See
KCC-RUNTIME-AND-LINKAGE.MD and PDP10-STDIO-IMPLEMENTATION.MD for the
consolidated historical reports.

<a id="historical-string-search"></a>

## Freestanding PDP-10 String Search (2026-10-19, v1)

### Implemented ABI

The shared KCC/GCC PDP-6-compatible freestanding archive `libp10c-v2.a`
contains `strstr`, `strpbrk`, and `strspn`. Each function has a separate
archive member so the linker does not include unrelated string routines.
The 9-bit `char *` calling convention uses accumulator 1 for the first
argument/return value and accumulator 2 for the second argument. Byte
pointer operations use `LDB` and `IBP` on the PDP-6 instruction subset.

The three hand-written assembler routines require no stack or writable
library data. The implementation contains 28, 13, and 14 instruction words,
respectively; equivalent KCC-compiled C routines contain 38, 27, and 29.
This is a static instruction-word comparison, **not** a cycle measurement.
The algorithm retains linear constant-space set scans for `strpbrk` and
`strspn`, and a no-allocation first-byte-filtered candidate scan for
`strstr`, keeping typical searches compact and the resident RAM minimal.

Both KCC and GCC compiled and executed the same PDP-6 test vectors; tested
profiles are KCC optimized/unoptimized and GCC `-O0/-O1/-O2/-Os`. Both distribution
archives are byte-identical, with independent member extraction verified.
The regressions reside only in `pdp10-testkit`.

### Confirmed GCC initialized-data repair

GCC's GAS-style PDP-10 emitter previously left a partial 36-bit word
pending when completing a 9-bit initialized object. The pending word could
be emitted after the section switched from `.data` to `.text`, corrupting
data layout. The compiler now flushes subword initializer state at the
object boundary. A PDP-6 execution regression passed at GCC `-O0`, `-O1`,
`-O2`, and `-Os` using the rebuilt compiler.

### Confirmed GCC 9-bit stack ADDRESSOF repair

The distinct GCC `-O1` optimization ICE involving address-of cleanup of
PDP-10 subword stack slots is now repaired in `gcc/function.c`. The compiler
shares the existing byte-pointer construction with the late ADDRESSOF
cleanup, rather than attempting to stack-allocate a byte that is already
represented as `SUBREG(ZERO_EXTRACT(MEM))`. The unchanged ICE reproducer
compiles at `-O0/-O1/-O2/-Os`, and the full libc regression executes
successfully in SIMH PDP-6 for all those profiles. Independent compilation
also succeeds at `-O1` on KA10, KI10, KS10 and KL10 (execution unverified).

### Memory and speed measurements

Three independent assembler members now require 55 instruction words
in total versus 94 for the equivalent KCC-compiled C reference (39 fewer
words, 41.5%). The routines allocate no stack or writable library data.

For 16 searches per paired workload, including identical CRT and caller
overhead, the executed SIMH PDP-6 instruction steps were:

| Routine | ASM, KCC -n | KCC C -n | ASM, GCC -O2 | GCC C -O2 |
| --- | ---: | ---: | ---: | ---: |
| `strstr` | 71,243 | 198,011 | 59,626 | 65,770 |
| `strpbrk` | 54,315 | 132,123 | 42,538 | 42,618 |
| `strspn` | 21,771 | 42,939 | 12,954 | 20,714 |

The optimized GCC `strpbrk` C reference is essentially tied in executed
steps; static code size and stack use remain valuable differences.
These are simulator instruction counts, not wall-clock time, PDP-6 memory
cycle timing or AAP logical ticks. The user-space benchmarks live in
`pdp10-testkit`. GNU `__builtin_*` optimization regressions remain a
separate compiler-feature problem rather than a missing-libc dependency.


<a id="pdp6-shared-libc-optimization"></a>

## PDP-6 Task D: shared libc benchmarking and optimization v58

Task D CLOSED after the focused qualification below. Canonical source
owner KCC 613877b; testkit ee1a1fd0 and b5461985;
GCC task status e1ed3a3c. No compiler implementation change,
no native KCC self-host rerun and no full GCC/KCC compiler sweep.
Production installation is unchanged. Current combined candidate is
HOME/tmp/pdp6-task-d-v58.IcyjCe3U/prefix-v58.

### Scope and selection policy

Benchmark the ten hot assembly routines of the common freestanding
core: memcpy, memset, memmove, memcmp, strlen, strcmp, strncmp, strstr,
strpbrk and strspn. The eight less-frequent C string functions remain
in the existing common member. Other raw-byte operations (p10bytes-v2)
and BLT crossover are Task E scope; compiler conversions, math, heap,
formatters and all remaining emitted form classes are Task G scope.
Optimize resident words first, modeled speed second; retain fast aligned
word paths rather than force all transfers to byte-only loops.

All optimized routines preserve the existing ordinary local 9-bit C
pointer ABI, return values, unsigned comparison, overlap handling,
call-clobbered register usage and independent archive extraction. No
new stack, writable library data, helper dependencies or new public
symbols. Noncanonical global/extended or wrapping pointer ranges are
not the supported domain of these local-pointer routines. The memcmp
full-left-half comparison preserves the original P/S/I/X check for the
word path; unequal halves take the byte loop. All four routines remain
compatible with the existing native/raw integer ABIs. The threshold
remains four complete words for BLT; Task E will measure it separately.

### Changes and measurements

| Routine | Old member words | New member words | Old ticks | New ticks | Cases |
| --- | ---: | ---: | ---: | ---: | ---: |
| memcpy | 51 | 46 | 93612091 | 92503381 | 160 |
| memset | 46 | 40 | 10641512 | 9948918 | 40 |
| memmove | 79 | 67 | 60444793 | 52109092 | 96 |
| memcmp | 42 | 36 | 334530900 | 248132727 | 448 |
| Total | 218 | 189 | 499229296 | 402694118 | 744 |

29 resident words saved (13.3%) when all four members link. The total
native archive member extent is 887 -> 858 words, not the resident size
of every program. A memmove-only caller extracts memcpy as well; the
combined dependency shrinks 130 -> 113 words. Aggregate logical ticks
fall 19.3% over this fixed scenario mix, including identical caller
and return overhead. Not a general workload speed guarantee. All 160
memcpy and 40 memset cases improve. Memmove has 77 faster and 17 slower
cases (two equal); memcmp has 333 faster and 99 slower (16 equal). See
per-case evidence; individual short cases can lose to dispatch cost.
The permanent aggregate manifest is
pdp10-testkit/manifests/PDP6-LIBC-BENCHMARK-20261204-V58.tsv.

- memcpy: keep count in AC3, share byte tail, remove redundant register
  copy and invert the peel test to avoid TRNA.
- memset: build replicated word only on the word path, keep AC2's
  original fill, share tail and simplify peel check.
- memmove: combine endpoint remainder loops, defer copies until reverse
  path, and reverse canonical P by adding nine. When P becomes 36,
  reset it to zero and move to the preceding word. Existing forward
  memcpy and backward complete-word path remain.
- memcmp: one-time alignment classification, fixed local loop target in
  AC7, keep pointers canonical while advancing complete equal words,
  compact normalized mismatch result. The indexed SOJN has only two
  local loop targets, both set within the member. Preserve equal-offset
  peeling rather than sacrifice the unaligned-but-compatible word path.

The byte-only assembly references occupy 8/7/39/18 words for
memcpy/memset/memmove/memcmp respectively (memmove additionally needs
8-word memcpy). They use 104862256/17110523/73851802/266767584 ticks.
Although smaller, they discard large aligned word transfer advantages;
all four final candidates improve aggregate ticks versus the scalar
reference. The initially smaller memcmp hybrid without equal-nonzero
alignment peeling was rejected after measuring the regression on long
same-alignment comparisons. The final dispatch preserves that path.

| Routine | Assembly words | GCC -Os words | KCC opt words | Assembly ticks | GCC ticks | KCC ticks |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| strlen | 7 | 10 | 15 | 16884501 | 16827759 | 27807661 |
| strcmp | 12 | 12 | 26 | 7959770 | 8188621 | 14312996 |
| strncmp | 14 | 19 | 32 | 7883153 | 9428110 | 15924925 |
| strpbrk | 13 | 17 | 30 | 22767234 | 25361509 | 43441302 |
| strspn | 14 | 19 | 32 | 25318825 | 34160040 | 54336905 |
| strstr | 28 | 29 | 41 | 25144662 | 41807850 | 73959139 |

48 cases per string routine; all six existing assembly implementations
retained. GCC strlen's minor aggregate speed benefit costs three words.

### Qualification

- Permanent benchmark-pdp6-libc-v58.py: 1032 scenarios, 3096 real AAP
  executions of actual DARC members, final candidate/old native/scalar
  for memory; assembly/GCC/KCC scalar for strings. Host checks initial
  linked data, exact return value, every source/destination physical
  word and guards, HALT and reconciled interval counts/ticks.
- Final 744 memory and 288 string scenarios include offsets, zero and
  partial lengths, four-word crossover vicinity, long aligned/unaligned
  transfers, overlapping forward/backward/self and disjoint memmove,
  first/last mismatch, high-bit bytes, search hits/misses/empty patterns.
- Permanent test-pdp6-libc-memory-v58.py: 12/12 compiled C configurations
  on AAP/SIMH. GCC O2/Os native71/raw72 and KCC opt/noopt. Each executes
  144 length/alignment combinations, both comparison signs, upper-bit
  fill, overlap and guard checks. Exact selected archive paths and
  paired linked images checked. Repeated after final memcmp guard.
- Common core build, split/all equivalence, two compiler-view install,
  hardlink preservation, ABI isolation, missing-member rejection PASS.
- Installed selective archive extraction and GCC/KCC callable ABI PASS
  on the first compact version; final full archive tests above pass.
- Five final compiled multilib selection probes PASS. All common raw
  member objects equal native counterparts; native/raw export sets
  unchanged. Exactly four native archive members differ from production.
  The native/raw libgcc archives are unchanged.
- Reference C files reformatted after the benchmark; all 12 assembled
  GCC/KCC reference objects reproduced exactly. Script ownership 729,
  zero issues.

Initial benchmark harness corrections: assembler data directives use
explicit leading-zero octal constants; adjacent labels require separate
lines; a scalar memmove reference initially lacked the endpoint label.
The private raw archive selection initially resolved the libgcc symlink
back to production, selecting its old raw libc sibling. Copy both
unchanged libgcc archives into the private compiler directory to keep
its actual sibling selections consistent. None of these corrections
changed production. Initial experiments and final benchmark retained.

Final native archive SHA256:
372adc4e00d2c475da9be5d8eac638c4360b1eadf80776f4263443a8ed302bbb
Final raw72 archive SHA256:
4eead0084dd1ad980f496ec6db92d5dbe594ea9957bdd458594f13ef6e173b4b
Production native archive remains:
c45afd2b2d1c14a4d1dc16089a777a8ff79c08c72e11d727277421d4fe2ebfef

Evidence HOME/tmp/pdp6-task-d-v58.IcyjCe3U: stage-final-v58,
raw-final-v58, prefix-v58, original/candidate/scalar/hybrid/dispatch
experiments, permanent-final-v58.log, c-callers-final-v58.log,
common-install-final-v58.log and multilib-guard-v58.log.
Final benchmark HOME/tmp/pdp6-libc-benchmark-v58.2ouvt_z2/results-v58.tsv
SHA256 d819dc5c7c062581169bd9e3378f8a8c9c74994f407b780aadce8e0e336ee8cf.
Final compiled fixture HOME/tmp/pdp6-libc-memory-v58.3oj5rfyl.
V10 source ledger binds 76 identities (ten additional common routines).
Bounded audit PASS: 1324/1324 ordinary forms, 32 special formulas,
928 exact historical link reconstructions and 4493020 priced intervals.
The retained v46 corpus remains historical evidence, not a new sweep.
Task G source-complete supported-domain coverage is still open.
V10 review SHA256:
27ba9d2a43f1dcd1ab833738a5ca13ece3006c474ea9d4260ccee3d11e35619b
Audit SHA256:
74d048bcbbe90637f8c03928cb9f6e74b70a4d062ac4f495371f2e00e934d51a

Next Task E: BLT threshold selection with direct and compiled comparisons.


## Canonical runtime test helper modules (2026-12-14)

The active Python modules are now compiler_stdlib_prefix.py and
freestanding_selection.py. Both implementation bodies are byte-identical
to their pre-rename sources. Existing runtime policy identifier and
checkpoint overlay paths remain unchanged to preserve their meaning.
Seven registered test IDs now use canonical names. The GCC buffer and
integer stdio runners each pass all 16 native executions and actual
archive extraction with the matched private compiler prefix. The KCC
integer stdio and heap runners each pass eight cells after the import
rename. The native KCC math and float formatter oracles each pass all
eight selected SIMH cells. Existing selector audit passes 33 exports
and 16 members. No production library or compiler modification.
