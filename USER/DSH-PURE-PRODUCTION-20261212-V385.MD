# DSH PURE production checkpoint V385

2026-12-12. Operator-approved intermediate production integration.
DAIMOS commit `9c4861c3886f701152c24d729557ffb0716442ab` retains the
current V37 kernel and INIT changes while integrating V384 for the GCC
minimal profile. Other profile and kernel defaults are unchanged.

## Memory and ownership

The PURE image is 10487 words (TEXT 10486, DATA 1), BSS 83, initial
unrounded VM 11610, rounded VM 12288. The exclusive BSS-end marker
admits 678 words of already owned APR alignment space as the lower
heap. Startup/stack remains 1024 words. Sparse variable descriptors use
four stable 16-word chunks with four halfword pointers in two words;
chunks are allocated on assignment/LOCAL, never on a read, and stay
owned until process exit. Limits and LOCAL pointer stability remain.
Borrowed identity records retain their owning startup or worker
snapshot. Text sink allocation uses the existing heap when attached.
The PURE prefix is 10496 words, leaving 1792 words at 12 KW VM. This
is address-space geometry, not an actual RAW swapless DROP measurement.

## Qualification

Fresh full-system build on V37 and post-install DSH rebuild reproduce
V384 byte-for-byte, SHA256
53c94a4c747573ebd984487bdd18aaa70d4ae114aa43a59a0108f5023e08e0f7.
96 KW PDP-6 SIMH: profile56/56, depth12/12, identity10/10, GETOPTS24/24,
verified regular swap11/11, all filesystems CLEAN. The swap run reports
three pressure children, DSH PID3 swapped, SWAPRC0. Native variable
regression on SIMH/AAP and dynamic text-sink ownership tests PASS.
Testkit main `131e5da459c11b97fdc1f0ec637ab12c091cbe8a`.

## Compiler dependency

The corrected native constant bitfield fallback compiler V375 replaces
installed V1454 cc1. The offset is converted from native physical word
units to GCC storage units at the two fixed-field fallback boundaries.
Native regression: eight expected failures of the old compiler and
eight passes of the correction, O0/O1/O2/Os on SIMH and AAP. Production
cc1 SHA256 be26e59121359055c6cd719bdd101de4354ca4dcd8e2bf5dae63a65091c85053.
Exact release sources: pdp10-gcc branch `release/pdp6-v1454-bitfield-v385`,
commit `cfd635efdba6b4fc540f3a7a5ab628b8d8073d3f`. The local compiler
master also contains fix `28a55998`; unrelated unpublished compiler
experiments are excluded from this release branch.

## Scope and remaining work

Build with `COMPILER=gcc DSH_PROFILE=minimal`. Actual swapless RAW
DROP/restore, 32 KW boot/operation, fresh exact V384 peak trace, full
standard-profile qualification and broad compiler release matrix
remain open. No remote hardware deployment is claimed. Evidence
`$TMPDIR/dsh-integration-20261212-v385.yqqeqZ`; full build
`$TMPDIR/edcore-dsh-live-v4-gcc-off.pgTC0e/build`; previous compiler
`compiler-install-backup/cc1-v1454` under the evidence directory.
