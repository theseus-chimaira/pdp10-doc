# Repository build entry points and source audit (2026-12-01, v1)

## Build and installation contract

Every checkout under HOME/git has build.sh. Set PDP10_PREFIX to the
destination cross-toolchain prefix, TMPDIR to a writable temporary
directory (defaults to HOME/tmp), and optionally JOBS (default 2 for
the new scripts). Existing GCC build.sh is retained; when invoked from
the source directory it now selects a fresh versioned temporary build
directory. Explicit out-of-tree and regeneration modes remain available.

Bootstrap order: daimos-tools, DAS, KCC build.sh --host-only, PDP-10 GCC,
KCC build.sh, DAIMOS. The common runtime requires both compilers.
For a completely fresh installation use the usual host dependencies:
C compiler, make, Python 3, Node.js, Perl, Autoconf, Automake, Bison,
Flex, SDL2/SDL2_image, PCAP, PCRE and MagickWand as applicable.
Platform-specific flags from the existing host documentation still
apply; this acceptance run used Alpine x86-64.

DAIMOS owns the integrated object/link tools and filesystem headers.
Its Makefile records share/daimos/host-tools-owner-v1.txt. daimos-tools
owns the newer p10run, p10run-js-v1 and d6lz, and installs the remaining
standalone tools only when the integrated marker is absent (explicit
--bootstrap is for standalone/bootstrap use). A DAIMOS-only prefix
still receives its legacy p10run if missing. The legacy ownership
marker is cleared when daimos-tools installs the canonical runner.
Install, reinstall and uninstall preserve the other owner's files.
DAIMOS build.sh installs host utilities and distinct target libc;
kernel and boot images remain separate make build/boot operations.

PDP6 installs as pdp6-aap, not pdp6 (SIMS). KLH10 builds KL, KS and
KS-ITS and their auxiliary programs; KX10 remains interactive.
TS10 installs ts10 and dump10. SIMS builds five PDP and six IBM 7000
targets. Native test adapters remain owned by daimos-tools and can be
rebuilt via its build.sh --with-batch. PCjs and PDP10-JS validate syntax
and install versioned source snapshots plus launchers; no npm packages
are needed for the bare-metal cores. PCjs installs only its PDP10/v2
and shared v2 modules. Documentation and both testkits install tracked
source snapshots under share; tests run from their source checkouts.
Generated output is excluded in every repository; do not ignore
generic .c or .s source files. Existing intentionally tracked release
parser snapshots and historical media remain.

## Build acceptance

Fourteen new build entry points passed actual staging builds/install.
The existing GCC script was not fully rebuilt in this run; syntax,
regeneration and real configuration were checked in an isolated
architecture-pruning experiment. SIMS first outer test reached its
420-second limit while its child build finished; all eleven register
sanity checks passed and an incremental install retry succeeded.
KCC core archive matches installed reference. Both JS cores execute
the same arithmetic/HALT DXR request and return octal 14. The
registered shared-host-install-v1 regression and original stale-tool
cleanup test pass. Live host reinstall also preserves integrated
dlink/darc/objdump and header bytes and the canonical runner/d6lz.
Full operating-system boot and the entire compiler matrix are not
claimed.

## Dead-file census

Initial inventory counted 19,732 tracked paths and 16,239 materialized
files. PCjs is sparse: omitted upstream paths were not fetched.
The initial census and conservative cross-repository basename/object
reference scan produced the following counts. No-name-reference
candidates are NOT proven dead: generated dependencies, optional
targets, test ownership and historical diagnostic entry points are
not necessarily discoverable by literal filename matching.

| Repository | Tracked paths | Materialized | No-name-reference candidates |
| --- | ---: | ---: | ---: |
| DAIMOS | 1090 | 1090 | 6 |
| daimos-testkit | 4249 | 4249 | 806 |
| daimos-tools | 64 | 64 | 2 |
| das | 17 | 17 | 1 |
| kcc | 173 | 173 | 2 |
| klh10 | 209 | 209 | 1 |
| kx10 | 45 | 45 | 0 |
| pcjs | 3558 | 65 | 3 |
| pdp10-doc | 669 | 669 | 0 |
| pdp10-gcc | 2754 | 2754 | 77 |
| pdp10-js | 36 | 36 | 20 |
| pdp10-testkit | 5972 | 5972 | 419 |
| pdp6 | 145 | 145 | 15 |
| sims | 504 | 504 | 11 |
| ts10 | 247 | 247 | 15 |


Removed 14 proven obsolete/generated files:

- pdp10-gcc: gcc/core (32-bit ARM ELF crash dump).
- klh10: contrib/supdup/supdup (old FreeBSD i386 executable with
  source Makefile available), doc/kldiff.txt.orig (superseded text).
- sims: eight Python 3.10 bytecode caches in cmake/simgen/__pycache__.
- ts10: src/pdp10/disasm.c~, src/pdp11/Makefile~, src/vax/Makefile~.

Reviewed additional candidates without deleting potentially useful
source. DAIMOS legacy boot helpers and block decoder are versioned
native/historical implementations; keep until boot configuration
reachability is established. The native darc/objdump are referenced by
pattern rules, not dead. DAS single-phase native wrapper, KCC
kcc-data.s and p10bytes-v1.s are legacy source candidates; review
compatibility before deletion. JS DBK diagnostic files are loaded by
name and are not dead. TS10 old/experimental CPU and controller
implementations are not in the default build but may contain useful
device code; keep pending an explicit emulator-scope decision. PDP6
optional panel and conversion tools and SIMS alternate displays and
diagnostics are intentional. Testkit source ownership audits, not
basename references, govern test fixtures. The two empty SIMS QEMU
compatibility headers are deliberate stubs (error-report.h is included
by slirp/misc.c). Do not remove historical media or source fixtures.

## GCC architecture scope

44 non-PDP10 configuration subdirectories: 875 tracked files,
17,064,909 bytes (16.27 MiB). The PDP10 configuration has 44 files.
A temporary source copy with all other architecture subdirectories
removed successfully regenerated the core configure scripts and
configured GCC for pdp10-dec-none on Alpine x86-64. The generated
GCC Makefile selected config/pdp10/pdp10.c, pdp10.md, t-none,
t-pdp10 and generic t-install-cpp; host/build headers use
auto-host.h, ansidecl.h, PDP10 target headers and defaults.h.
The old top-level make has no configure-gcc target; this is normal,
because its configure already generates gcc/Makefile.

The actual GCC tree retains other backends. Before deleting, split
host/build configuration from target selection, preserve any
required host-specific support and generic code, explicitly reject
unsupported non-PDP10 targets, regenerate, fully rebuild and run
the compiler matrix. The host configuration probe found no separate
host architecture headers for x86_64-linux, aarch64-linux, arm-linux
or mips64-openbsd7.8 in the tested config.gcc cases; this is not
cross-host build certification. x86_64-openbsd8.0 is not accepted
by the current config.gcc alias. Do not remove C++/Fortran/ObjC
components or generic libiberty merely as part of target pruning.

Evidence: HOME/tmp/p10-build-entrypoints-v1.u6Ag69em (per-repo build
logs, results.tsv, sims-install-retry-v1.log, ownership-v1.log,
dead-file-census-v1.json, source-reference-candidates-v1.json,
gcc-prune-probe-v1). Live prior tools backup:
HOME/git-recovery/build-ownership-20261201-v1.R8X1T8mt.

PCjs is published at https://github.com/theseus-chimaira/pcjs.
Master 50b2c469a includes KA10 ASH fix 7983cce and the build entry
point. The local sparse checkout tracks origin/master on the fork;
upstream retains https://github.com/jeffpar/pcjs.git. The original
upstream repository was not modified. The push was verified against
the remote master ref.
