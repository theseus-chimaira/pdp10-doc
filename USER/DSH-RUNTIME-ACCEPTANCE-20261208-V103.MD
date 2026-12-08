# DSH V102 runtime acceptance witness (V103)

Result: production acceptance BLOCKED. The initial 10 KW target is met,
but the independent 12 KW runtime ceiling is not. No install or commit.
The V102 executable and overlay pair are unchanged.

## Workload

Real 96 KW disk-root guest, corrected V91 GCC kernel, private V102
normal image (SHA256 d498bf86a054f0d4695e3d2dd0adf075e120fd326384e2a368519804815e8899),
matching bundle b70ce3ac7db3e804b44d1cea31fd75ff210fce345f51982fd90aeb372eca3c8b.
Injected S6REC source files create 55 distinct 64-character variable
names with 64-character values, one short name with 64-character value,
and eight aliases. All 64 assignments/alias creations must return zero.
Define F, then invoke nested SOURCE twice with a 24-argument expanded
command (23 positional arguments). Assert N:23 and RC:0. No reduced
limits or artificial allocator failure. Existing startup environment
retained. This is a legal stress witness, not full maximum occupancy
of all resource tables.

V103 observer uses the V32 read-only CPU instrumentation, exact kernel
map and resident manifest, and handles absent unused syscall wrappers
via the existing direct-UUO detection. No guest or installed simulator
modification. All nine terminal probes PASS, all 64 assignment status
witnesses present, orderly HALT, D6FS CLEAN. V34 no-reload check PASS:
2343 startup words, 25 READs, one interactive lifetime, no workers.
No stack-range or BRK-invalid marker.

| Measurement | Words |
|---|---:|
| Initial linked extent | 10233 |
| Initial rounded VM / BRK floor | 10240 |
| Runtime ceiling | 12288 |
| Peak raw BRK | 12883 |
| BRK extent above floor | 2643 |
| Peak rounded VM | 13312 |
| PS logical VM | 13312 |
| Excess over runtime ceiling | 1024 |
| Raw BRK excess over ceiling | 595 |
| Maximum observed SP (absolute) | 9962 |

The first BRK growth reserves 426 words for interactive overlay.
The remaining growth includes live payloads and temporary arenas,
plus any free-list holes. The trace alone does not distinguish them.
The measured 595-word raw excess is a lower bound on the improvement
needed for this exact workload, not a sufficient worst-case bound.
The 1024-word stack reserve remains unchanged.

## Reproduction and diagnostic limitations

Testkit tests/validation/daimos-dsh-accept-pressure-20261208-v103b.py
produces the three S6REC files and probe stream. Inject with D6FS_EXTRA_ARGS
as /CONFIG/V103FILL, /CONFIG/V103IN and /CONFIG/V103OUT, mode444,
binwords, and run the existing EDCORE live harness with the exact V102
normal DXR/bundle and V91 GCC kernel. Set SIMH_PDP6 to the private
instrumented simulator from daimos-dsh-io-observer-20261208-v103.py.
The independent daimos-dsh-accept-check-20261208-v103.py checks the
completed results, CLEAN, assignment witnesses, PS parent and trace.
It returns 1 for the actual runtime ceiling failure, 2 for invalid
measurement evidence. Exit0 for a passing workload is not a general
worst-case proof.

The old v4 harness's final PS summary uses NF==10; a COMM field containing
spaces excludes the relevant parent row (actual row starts 3 1 3 13312).
All nine probes and filesystem postflight succeeded; the final summary
was absent. The independent acceptance checker parses nine numeric
columns and the remainder as COMM and confirms the same 13312 from
both PS and the observer. This is a test-reporting limitation, not the
cause of the VM failure. The first terminal-only fixture was stopped
before completion because its quoted ECHO operand exceeded 64 chars;
no results claimed from that run. Direct S6REC injection fixes the
fixture rather than changing the language limit.

Evidence HOME/tmp/dsh-accept-v103.nbJu3H,
edcore-dsh-live-v4-gcc-off.vIiQLd (complete),
edcore-dsh-live-v4-gcc-off.4RJTLj (abandoned).
Observer SHA256 94ccd4ee17fd6b6a9131189a64d6bd8d778b514a05361e2acd912cffe499d73c.
CPU source SHA256 ac4ca13a0a1c6f80f7fd25712517ab1dcb11ff9fab94d17e44abf93d7dfde8fd;
DCS source SHA256 364fe827f21888cb58d5001a82a8e6c1c68834bdca4f81c958e01254cd9e9478.

Next: classify live heap versus fragmented free extents and actual
simultaneous lifetimes, then reduce RAM without reducing limits.
Repeat V103 and complete broader pressure, standard/tape, production
source integration and native KCC acceptance. V54 remains the prior
accepted experimental checkpoint. Do not deploy V102 as a release.

## Intermediate checkpoint decision (V104)

The user explicitly authorizes V102 commit, push and intermediate
installation despite the failed 12 KW runtime gate. This is not a
change to the runtime ceiling, production source acceptance, or
standard/tape qualification. Preserve the exact qualified DXR/bundle,
matched kernel and simulator, with a separate versioned bootable
snapshot. The ordinary DAIMOS source build remains unchanged.
Fresh minimal disk-root smoke: 5/5, PS11264, CLEAN, evidence
HOME/tmp/edcore-dsh-live-v4-gcc-off.9xDV5z. Testkit commit 9360e95
retains V94-V103 source/test and replay evidence. Installer is
DAIMOS/scripts/install-dsh-checkpoint-v104.sh. Further optimization
continues from V102, not from a lowered resource contract.
