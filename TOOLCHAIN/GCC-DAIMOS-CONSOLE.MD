# GCC DAIMOS console integration

Historical reports from 2026-11-20 and 2026-11-23. The early unverified guest status is superseded by the later historical guest PASS; neither is a fresh guest qualification. Current source-matched runtime evidence follows.

<a id="initial-integration"></a>

## DAIMOS GCC stdio console integration (2026-11-20, v1)

The two DAIMOS-specific tests are owned by this repository.
Generic GCC standard-library buffer-formatting tests belong
in pdp10-testkit.

* daimos-gcc-stdio-console-abi.c/.sh: test GCC-compiled
  printf, vprintf, putchar and puts against a recording
  dsys_writechar implementation. Validate the native GCC varargs
  ABI, archive extraction, output, return counts, and failure
  handling. This test uses a bare-metal PDP10 testkit crt0.
  It is NOT proof that the monitor WRITECHAR syscall works.
* daimos-gcc-stdio-console-guest-v1.c/.sh: link the real DAIMOS
  syscall veneer and both GCC archives, install the resulting
  program in a boot image, and verify the actual console transcript
  and process status through the DAIMOS PTY harness.

The OS-specific archive is libp10stdio-daimos-v1.a and contains
real dsys_writechar calls. The independent portable formatter
is libp10stdio-v2.a; it has no DAIMOS syscall dependency.

### Observed result and open gate

The recording-sink test passes on PDP-6, KA10, KI10 and KS10
under GCC O0 and O2. A separate production-linker check resolves
the expected symbols from both installed GCC archives. These are
DAIMOS backend ABI checks, not real monitor I/O executions.

The first full-guest attempt reached INIT V1 and LOGIN but halted
in boot/root critical I/O before the test program ran. There
is NO accepted real-console PASS yet. The boot error remains
an explicit prerequisite and was not hidden or worked around.

### Opt-in execution

    make test-daimos-gcc-stdio-console-abi
    make test-daimos-gcc-stdio-console-guest-v1

Set PDP10_PREFIX and DAIMOS_REPO as for other DAIMOS tests.
The recording-sink suite also uses the sibling pdp10-testkit
support/crt0-upstream-v1.s fixture; override PDP10_TESTKIT_REPO
if needed. Neither test is included in automatic check or
regression sweeps.

The historical 25-suite NATIVE-TOOLCHAIN-TESTS-v1.tsv registry
remains unchanged. These new tests have separate explicit
Makefile targets, with the real guest acceptance status unresolved.

<a id="archive-linkage"></a>

## GCC PDP-10 DAIMOS console link verification (2026-11-23 V1)

The installed GCC `libp10stdio-daimos-v1.a` provides `printf`,
`vprintf`, `putchar`, and `puts` separately from the OS-independent
`libp10stdio-v2.a` formatter. These libraries are optional; the
freestanding compiler does not automatically select DAIMOS I/O.

`pdp10-testkit/misc/compat/test-gcc-p10stdio-daimos-link-v1.sh`
compiles a real GCC client, assembles the current production
`DAIMOS/userland/libc/syscall.s`, and links both GCC archives
against that real WRITECHAR veneer. The linked symbol map must
contain `printf`, `vprintf`, `putchar`, `puts`, `dsys_writechar`,
and `__p10stdio_vformat_v2`. A negative control excludes the
monitor veneer and requires link failure. Both controls PASS,
including the registered testkit dispatcher invocation.

This is a **link-only** test. It does not establish GCC program
execution under DAIMOS, GCC/KCC varargs interoperability, or a
GCC DAIMOS process startup ABI. Existing KCC/DAIMOS libc guest
validation is a separate test. The standalone GCC arena allocator
remains explicitly initialized by its caller and is not selected
by this console test.

Inventory, raw-P10RUN and fixture-integrity audits PASS. The
script-ownership audit currently reports an unrelated existing
`misc/das/symbol-difference-v1817/run-v1453.sh` registration issue;
this new test does not use that script.

<a id="guest-and-abi"></a>

## GCC/DAIMOS console and argument guest validation (2026-11-23 V1822)

Status: PASS on a booted PDP-6 DAIMOS guest and in eight independent
CPU/optimization ABI simulations.

### Real DAIMOS console integration

`daimos-testkit/tests/validation/daimos-gcc-stdio-console-guest-v1.sh`
builds a GCC C89 program, links the installed GCC formatter and optional
DAIMOS console archives against the actual `userland/libc/syscall.s`
veneer and DAIMOS `crt0.s`, and boots a fresh PDP-6 image with the
program installed under `/CONFIG/GCCSTDIO`. The guest verifies
`sprintf`, `printf`, `vprintf`, `putchar`, `puts`, the actual WRITECHAR
monitor output and shell process status zero. PASS on 2026-11-23.

The existing guest script had omitted the installed freestanding header
include path. This caused `p10stdio-daimos-v1.h` lookup to fail before
the test could execute. The explicit header include path fixes the
test harness, not production GCC or DAIMOS code.

### Variadic ABI matrix

`daimos-testkit/tests/validation/daimos-gcc-stdio-console-abi.sh`
tests the GCC `printf` and `vprintf` ABI through a deliberately
test-owned recording sink. The linked production archives must be
extracted, and output-error behavior must terminate immediately.
After correcting the same installed-header include path in both the
direct compiler invocation and P10RUN, all PDP-6, KA10, KI10 and KS10
`-O0`/`-O2` cells passed (8/8). This test does **not** exercise
the actual DAIMOS monitor; the separate guest does.

### Process entry and arguments

`daimos-testkit/tests/validation/daimos-gcc-startup-argv-v1822.sh`
builds and boots another GCC native program. Running
`/CONFIG/GCCARGV ARG1 ARG2` verified the native `main` register
entry: `argc == 3`, a valid `argv` vector, and two exactly matching
length-prefixed SIXBIT arguments. It verified real GCC `printf`/`puts`
output and process exit status zero. PASS on 2026-11-23.

DAIMOS command-line arguments are **not** hosted-C `char *` strings.
Its process ABI supplies pointers to length-prefixed 36-bit SIXBIT
word arrays. A GCC client that needs command-line text must interpret
that representation or call a separately defined conversion routine.
The guest probes intentionally decode SIXBIT without assuming a
hosted `char **argv` layout.

No GCC compiler, DAIMOS kernel, or runtime library changes were needed.
The tests do not establish complete GCC/KCC object ABI equivalence,
general environment-variable handling, or GCC `malloc` using DAIMOS
BRK. The standalone GCC arena allocator remains a separate opt-in
facility, not a replacement for DAIMOS process `malloc`.

## Current source-matched runtime replay (2026-12-14)

The canonical `test-daimos-gcc-stdio-console-abi` target uses the actual
installed archives and header by default. To qualify a private candidate,
set both P10_STDIO_LIBDIR and P10_STDIO_INCLUDEDIR. No fallback aliases
for old archive/header names. A source-built candidate was produced by
GCC's existing build-stdio-integer.sh from the current shared KCC
p10stdio-format-integer.c and GCC p10stdio-daimos-console.c, using the
installed cc1 f9c50a0bbb874759c71bea47817942fd77f43b9c54a5ec2602cda2fe97aa0f55.
Actual archive extraction and all eight PDP-6/KA10/KI10/KS10 O0/O2
recording-sink cases pass, both before and after the canonical file
rename. The initial naming edit accidentally shadowed the fixture's
write limit with the reset parameter; native observation showed zero
accepted writes and one attempt. Renaming that global to write_limit
restored the original behavior; no production/compiler fix was needed.
All six original assertion groups are unchanged.

Candidate archive SHA-256:

- libp10stdio-integer.a: 80eb439ce92559c1844e2fafc426e8335aa00d7b19507db1648592662414ae2a
- libp10stdio-daimos.a: 53f29df23c42d774977fd731a486498b00ba0f2b2ac1abb6c24950aa6ddd41fa

Default installed gate still fails: the canonical p10stdio-daimos.h and
matching runtime are absent from the installed prefix. Private candidate
qualification does not publish runtime artifacts. Complete installation,
real monitor I/O and a fresh guest replay remain separate. The historical
2026-11-23 guest PASS above is retained; no new guest PASS claimed.

## Isolated canonical GCC runtime installation (2026-12-14)

Rebuilt the shared core, buffer, integer, console, float and math members
using the existing production builders, and the raw72 libc and optional
archives. A private copy of the installed GCC prefix has ten native and
six raw72 archives with canonical names and matching headers; obsolete
formatter/core archive and header names are not present in the new GCC
freestanding directories. The driver selects the copied cc1 with SHA-256
f9c50a0bbb874759c71bea47817942fd77f43b9c54a5ec2602cda2fe97aa0f55.
The ordinary console ABI target passes all eight CPU/optimization cells
without explicit candidate archive/header overrides. Both buffer and
integer memory-format runners pass 16 cells each and real archive
extraction. The existing compiler-library ownership gate passes both
archive links and all twelve negative controls. The optional archive
runner passes all 40 native71/raw72 cells on both PDP-6 AAP and SIMH,
including independent linked-image replay, exact symbols/words and 20
negative links. Replayed again after the canonical runner rename using
the private prefix's default paths. No fresh DAIMOS boot/monitor I/O,
KCC installation qualification, full release or live runtime publication.
