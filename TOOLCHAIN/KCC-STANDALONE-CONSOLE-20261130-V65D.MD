# KCC standalone console support, v65d (2026-11-30)

KCC commit 5d461d9, pdp10-testkit commit 64f0f26b.

The standalone semantic runner selects only required console entry
points (printf, vprintf, puts, putchar). The existing device console
adapter is compiled with the same compiler as the selected formatter,
preserving KCC's variadic ABI. PDP-6, KA10, KI10 and KS10 use the real
console backends. Local definitions take precedence; character-only
output does not require the formatter. This is test support, not a
new hosted stdio implementation. Adapter compilation failure is a
setup failure, not a pass.

KCC self/include/stdio.h now declares vprintf(const char *, va_list).
This fixes a declaration mismatch exposed by the console regression;
it does not add a hosted vprintf implementation to the compiler itself.

## Verification

- Exact historical link replay: 32 pass, 8 link_fail, of 40 cells.
- KCC console regression: 22/22, with exact console transcripts.
- GCC console guard: 44/44, with exact console transcripts.
- Prototype checks: 320/320 with both source and installed headers.
- Freestanding member selection controls passed.
- Existing unsupported matrix cells and original audit manifests retained.
- Source-matched compiler: e3d97f9, staged binary SHA256
  1b0aa682f3d2783536de823f34f0c7908566e6c0e7491234a3f5ca4056f60fd7.

Transition manifest:
pdp10-testkit/manifests/PDP10-KCC-LINK-REPLAY-20261130-v65d.tsv.
Local evidence: $TMPDIR/kcc-link-console-v65d.RI9VyL41/
(replay-v1, oracle-v2, gcc-guard-v1, prototypes-v1.log).

## Installation and memory impact

Header-only local.tar.gz installed in PDP10_PREFIX from
$TMPDIR/kcc-link-console-v65d.RI9VyL41/install-v65d/.
Previous header retained in backup/stdio.h.
Archive SHA256:
ce13265d68fcb3c16ed106aa0d0bf3656c6c8682c4a91baf9256977f43fce02c.
Installed header SHA256:
2c3e5a1f5ab4af04ba3c3856351838f985a73c143c3b766990cd49aefe89d2a2.
Installed KCC binary SHA256 remains
98c6baf40d1b7641561f0a05e90e8509e8990fecd9dc18a40083dfe0666b4799.
No compiler-phase implementation, GCC, assembler, linker, or DAIMOS
code changed. Existing phase memory work is preserved. No new native
build or memory measurement was performed; total fit in 64K words is
not established by this increment.

## Outstanding work

KCC historical failures: 82 compile, 8 link, 260 policy, 133 runtime,
1 timeout (484 total). Original runtime failures were not replayed.
The eight link failures are stdout (4), stderr (2), and
__builtin_printf (2). The 44 symbolic integer initializer compile
failures remain blocked on full-word relocation support. See
KCC-EXTERNAL-VOID-20261128-V61P.MD and
DOBJ1-RELOCATION-BOUNDARY-KCC-INDEX-20261128-V61QRS.MD.
No object-format encoding has been selected in this increment.
