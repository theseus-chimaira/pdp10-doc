# KCC live ABI register protection in foldplus (V174)

## Defect and repair

The DAIMOS V173 reproducer exposed a wrong-code regression with repeated
indexed stores through a live incoming word pointer. With full KCC
optimization, AC1 was incremented before the second store and reused as
though unchanged for the third. The third store therefore addressed p[8]
instead of p[7]. Both SIMH and AAP reproduced the error; -O=gen passed.

A PCODE trace identified the register-register ADD retargeting branch of
foldplus in ccopt.c: the source of a MOVE was AC1, while fnargkeepmask
was 2 (octal). The branch tested only Register_Preserve, which does not
include live incoming ABI registers. Correct both ADD retargeting branches
to require Register_Nopreserve and exclude R_SP. The observed branch is
covered by V173; the analogous second guard is a preventive correction,
not an independently demonstrated failure. No change to DSH, D6FS,
ABI, resource limits or optimizer settings is required.

## Verification

Clean host build from KCC 3f7bc1f plus the two guard changes:
SHA256 1d2d931937c2438e744e4330ca82d445aa9160ac09c6d8061c4c439a46be4503.
The checkout includes additional explanatory comments only.

- V173 native regression: -O=gen and -O=all, SIMH and AAP: 4/4 PASS.
- V172 original D6FS provider outcome injection: GCC and candidate KCC,
  both SIMH and AAP: 48/48 PASS (12 per compiler/emulator combination).
- Existing actual producer inactive-register regression V66X:
  MAXCODE 64 and 16, 64 inactive-field controls and one preserved-operand
  control each: 130/130 PASS.

Evidence: HOME/tmp/kcc-v174-clean.FNXgR0i2 (clean build and source patch),
HOME/tmp/kcc-index-store-v173.DaHC4i and
HOME/tmp/d6fs-record-outcomes-v172.fCa41a. The V172 runner was copied
privately with an explicit compiler override; original test logic and
provider snapshot retained. Installed KCC remains unchanged. Full native
split compiler, general compiler regression matrix and system promotion
are not established by this focused verification. V172 itself remains
private; crash/reboot and concurrent append acceptance are separate.
