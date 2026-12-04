# PDP-6 GCC raw 72-bit multilib integration v39

GCC 513e2e25, daimos-tools 9319047, testkit 6978f27b.
Continues v38. Complete bare-target archive construction and driver/runner
selection are integrated and validated in a private installation. No
production deployment or all-profile acceptance is claimed.

## Build and selection

The bare PDP-10 target uses the ordinary GCC 3.2 multilib machinery:

| Option | Directory | Integer representation |
| --- | --- | --- |
| Default or -mlong-long-71bit | . | 36+35 with sign copy |
| -mlong-long-72bit | raw72 | 36+36 |

An explicit raw option wins regardless of the ordering of the two flags,
matching the existing target and CPP contract. CPU selection remains
independent of integer ABI selection. Both archives target portable base,
with Type 166 tuning and unextended addressing.

The raw v36/v37 assembly sources are included by the corresponding
libgcc1.s member rules when the raw ABI is selected. The makefile generator
supports a directory/member exclusion list so the two raw shared reverse
conversion members do not also build the old unsigned-only native members.
Dependencies include the actual included assembly sources. Native member
boundaries and bytes are preserved. Generic runtime objects and soft DF
arithmetic are built normally for each multilib. The bare build script
enables multilib and refuses reuse of a configured single-ABI build tree.
The ordinary staged install publishes both archives, as well as the
included assembly source files for reproducibility.

The compiler-owned raw libc is built from the canonical common assembly
outputs. It contains the 12 ABI-neutral members and deliberately excludes
the combined __kcc_floatdidf/__kcc_fixdfdi member, which has an explicit
36+35 ABI. Raw GCC conversions use the eight v37 compiler-runtime entries.
The native common archive and KCC installation policy are unchanged.
Optional standalone formatter/math/heap libraries were not separately
qualified for the raw ABI by this milestone.

| Archive | Members | Exported symbols | Text words |
| --- | ---: | ---: | ---: |
| Native libgcc | 56 | 64 | 2348 |
| Raw libgcc | 54 | 64 | 2177 |
| Native core libc | 13 | 23 | 886 |
| Raw core libc | 12 | 21 | 770 |

Both libgcc symbol sets agree. All archive members have zero program
entry index and each archive's external references close internally.
Both native archives are byte-identical to their v37 reference archives.
The 12 common libc members are identical in both ABIs. The smaller raw
archive is a member-inventory comparison, not a resident application
size guarantee. No runtime ABI dispatcher or target storage is added.

## Driver and p10run

The driver uses the selected multilib for -print-libgcc-file-name and
the actual %G linker specification. If an explicit raw request cannot
find its archive, the driver rejects the link/query rather than falling
back to the default native archive.

p10run-backend-v5_20261204 accepts --gcc-extra -mlong-long-72bit for
C and for caller-labelled precompiled assembly input. It queries the
selected ABI's libgcc, checks the raw72 path, and locates the matching
freestanding/libp10c-v2.a beside it. Missing or native-only libraries
are errors for raw mode. Native mode retains the existing prefix/lib/libc.a
policy, including testkit's compiler-owned native overlay. Reports now
record integer_abi and the actual libc path. The bare GCC driver's direct
link still accepts explicit libc input; its existing empty LIB_SPEC is
not changed to introduce an OS library dependency.

There is no general DOBJ mixed-object ABI metadata or linker enforcement
in this milestone. An explicit ABI request selects matching libraries,
but independently compiled native and raw objects must not exchange wide
values without explicit adapters. Arbitrary precompiled assembly cannot
be inferred to have an ABI from its instructions. Link-time object ABI
validation remains separate from correct archive selection.

## Acceptance

Clean out-of-tree build and staged private installation via build.sh
--no-regen. The worktree includes the preserved, previously verified
native subtraction/division changes, not committed by v39. Driver
selection (default, both explicit choices, both conflicting orders) and
five actual C compile/link/run probes pass, with a quotient spanning the
35-bit seam and real libc memcpy extraction. All guest link maps, entry
and relocated images in the archive-backed suites are independently
replayed. Both libc suites compile C through p10run itself. The raw
regression scripts now propagate the ABI option for precompiled assembly
and check both runtime paths from the runner report where applicable.

| Suite | Result |
| --- | ---: |
| Raw v24 shift/rotate | 20/20 |
| Raw v35 arithmetic | 20/20 |
| Raw v36 direct division | 16/16 |
| Raw v36 compiled division | 20/20 |
| Raw v37 direct conversion batches | 272/272 |
| Raw v37 compiled conversions | 20/20 |
| Raw v38 generic helper configurations | 52/52 |
| Raw v38 direct overflow configurations | 52/52 |
| Raw v38 compiled checked arithmetic | 960/960 |
| Native v30 direct runtime (AAP/SIMH) | 56/56 |
| Native and raw v39 libc (AAP) | 42/42 |
| v39 compiled ABI selection probes | 5/5 |

Native v32 AAP tables and remaining compatibility helpers also pass.
All 12 raw libc members are extracted in the 21 raw libc cells; the
native 21 cells extract the same 12 neutral members, with the native
conversion member separately tested by v30. Script ownership: 715
scripts, zero issues. The raw special tests remain manual until the
production toolchain is installed.

Private negative controls: absent raw libgcc fails the driver query
and p10run; native lookup remains valid while raw libgcc is absent;
absent raw libc fails p10run; the old native-only driver is rejected;
the native KCC conversion name cannot be linked in raw mode. Files
were temporarily moved only in the disposable private prefix and
restored. An actual direct GCC link with explicit raw libc selects
the raw libgcc path and succeeds. The existing installed prefix was
not modified.

## Evidence and gate

HOME/tmp/gcc-pdp6-multilib-v39.lM2t2isA: fresh build, installation,
all regression logs, negative controls and runner. Registered tests:
HOME/tmp/gcc-multilib-v39.sx32v3bw (both libc suites) and
HOME/tmp/gcc-multilib-v39.wr4wmonm (selection probes). All other suite
paths are in the corresponding raw/native logs in the build directory.

Native libgcc SHA256:
c367541f8cc17ebcdacc3ad1c2c5870f16d040252c98103e40dd389ebcf00c3c
Raw libgcc SHA256:
2e86f464b34704132681dcdbec0cde6fb6a64a91703090bec2c913595e362254
Native libc SHA256:
c45afd2b2d1c14a4d1dc16089a777a8ff79c08c72e11d727277421d4fe2ebfef
Raw libc SHA256:
db07049c2a5e561bacb4148cfa2dfbedc5c6b9deb9549faee721f08f86359b3a
Driver SHA256:
a28426f64dba28a37745336e84985992c23acc2ac6d59fcb67b6e32f645b4ef1
cc1 SHA256:
318b8e6cfadb551a918a6d1b68ebe6ed460c8da1e0c01277c2613697b06465f8
p10run SHA256:
cb482899cfb42ad1f5a8b414305d844a116fd650128295f040e0c6e3525ee682
Pending native backend diff SHA256 (git diff -- pdp10.h pdp10.md,
using their gcc/config/pdp10 paths):
be3d377415d22a7ee5152da44bd9410cf80d67a0f5fcec54efad29ec260653d7

Next: decide/validate mixed ABI link boundaries without target RAM
overhead, review remaining Type 166 cost consumers and exceptional
runtime prices, integrate the pending native changes, refresh the
source/assembler/runtime reachability audit and run the comprehensive
regression gate. The 928-cell native timing matrix and complete GCC
matrix were not repeated in v39. No production installation, push,
DAIMOS source change or KA10-specific optimization. Deployment NOT READY.
