# GCC PDP-6 invalid scalar POP repair (G2.3, v131)

2026-12-04. Private compiler repair and bounded validation.

## Defect and repair

The SI and SF load/copy/decrement peephole2 rules matched ordinary
scalar pointer decrements at -Os and replaced them with POP. A local
PDP-6 pushdown pointer decrements both halves, unlike a scalar address;
POP can also signal pushdown overflow. Independently, the peephole
discarded a loaded temporary without establishing its death. Both
failures are reproduced through ordinary supported C, without inline
assembly, on both retained PDP-6 emulators.

Remove the two invalid peephole2 rules and the corresponding
*popsi_combine and *popsf_combine recognition/output patterns.
Adding only liveness or alias restrictions would not correct the
ordinary pointer-update semantics. Genuine stack POP remains supported
by the existing stack mechanisms. The repaired ordinary load/copy/
decrement requires three instruction words instead of one; this is a
necessary correctness cost, with no added permanent writable storage
or runtime helper.

## Qualification

Three isolated old-compiler negative controls reproduce the integer
pointer, float pointer and live-value failures (6/6 across AAP/SIMH).
The fresh private v131 compiler passes 32/32 guest checks across
base/native166, native71/raw72, O0/O1/O2/Os, and AAP/SIMH. No general
register POP occurs in the new regression assembly. The existing
packed-pointer guard passes 4/4 guest checks, with four actual POP 17
instructions in each of two compiled size-mode fixtures. This is a
positive stack execution guard, not a proof of every stack lowering.

## Source rebase

Exactly four MD definitions removed; 571 surviving definitions and
566 generated rows. All 64 actual compiler profile states unchanged.
All surviving definitions match modulo generated ordinals/locations.
Compare actual generated functions through stable IDs: 132 dynamic
output bodies and 123 lowering bodies (including excluded roots) are
byte-identical. Two rebase generations agree; negative controls reject
an omitted survivor and retention of an invalid pattern.

G2.2 remains fully mapped at the template-family level: 391 static
and 189 dynamic paths, 580/580 total, 119 dynamic roots. G2.3 now has
47/104 reviewed surviving lowering roots; 57 remain. The two removed
lowering roots were previously counted among the 49/106 reviewed in
v130. Earlier source ledgers remain immutable, and earlier execution
evidence is historical unless replayed on v131.

## Reproducibility

Tools in pdp10-testkit/tools: rebase-gcc-pdp6-pop-v131.py and
test-gcc-pdp6-pop-scalar-v131.py. Regression source in
tests/semantic/regression/gcc-pdp6-pop-scalar-decrement-v131.c.

Manifests in pdp10-testkit/manifests:

* PDP6-GCC-MD-INVENTORY-20261204-V131.json
* PDP6-GCC-POP-REBASE-20261204-V131.json
* PDP6-GCC-POP-REPLAY-20261204-V131.json

Rebase SHA256:
04eed4a537649a96fd44d72d11383f797259f1ae2dbe70bc7cd4aa1f71fed8ff.
Compiler SHA256:
3c077a7b9a41128d166a9644d869b371a01fb796d0b41282e20b1cb4d61e9a56.
Evidence: HOME/tmp/gcc-task-pop-v131.7Yg0QHs7.
Ownership audit: 777 scripts, zero issues.

Remaining movement semantic obligations and arithmetic lowering are
not closed by this repair. G2.3 and G3-G7 remain open; the 147 direct
and 254 other stream-writer site inventory remains open. No production
installation or DAIMOS source change. source_complete=false,
deployment_ready=false.
