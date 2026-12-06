# GCC PDP-6 typed local byte-pointer adjustment (v142d)

## Scope and implementation

G2.3e closes the remaining bounded typed-address obligation. The local
pointer result retains I/X and unused left-half bits, updates P/S as
appropriate to its canonical slot, and reduces Y modulo 2^18. This is
not an assertion that arbitrary C pointer arithmetic beyond an object
is defined. The assembly caller supplies synthetic encoded words and
does not dereference them. Ordinary object accesses are tested separately.

A full-word ADD/SUB can propagate address overflow into metadata.
On the 166 and KA10, native IBP can also carry into the left half.
The raw instruction semantics remain unchanged. For typed local
adjustments, split the signed count into floor word quotient and
nonnegative residual. Power-of-two slot counts use shift and mask;
other counts use signed division and normalize a negative remainder.
The residual loop is bounded by slots per word minus one (at most 35
for a logical S=1 pointer). Signed 36-bit counts, not host int counts,
are used throughout the existing v141a constant path.

For the bounded residual on pre-KI10 targets, HLLZ constructs a
zero-Y carrier with the original metadata. Fewer than one word's
worth of IBPs can advance that carrier by at most one word; its
Y therefore cannot overflow. Add its carry to the real address
and restore its updated left half with HLL. Later raw hardware
already preserves the left half. The word-add path updates only
Y using HRR or a constant-displacement HRRI. The new
pdp10_local_hrri_v142 pattern has an explicit nonzero index-register
constraint (x), an 18-bit immediate (I) and a local-only guard.
Numeric and symbolic constant construction retains canonical RTL.
Constant residuals greater than three use a bounded loop rather
than an unrolled instruction sequence.

## Candidate history

- v142: rejected during the private build because a noncanonical
  unsigned SI mask caused an unrecognizable AND instruction in calloc.
- v142a: canonical mask correction; 98,280 repaired synthetic cases
  plus ten expected old mismatches; 144 ordinary C guest checks.
- v142b: compact constant HRRI via the old address expression failed
  reload at O0 in four configurations (memory-held index); rejected.
- v142c: explicit index operand fixes the reload defect. All 116,856
  repaired synthetic checks and 144 C guest checks pass.
- v142d: zero-Y carrier replaces the saved-metadata mask sequence.
  Selected after the complete independent replay and size comparison.
  No general old-HRRI rewrite is implied.

## Qualification

Both AAP and SIMH, base and pdp6, native71 and raw72, O0/O2/Os:

- 4,869 synthetic cases per repaired profile/model: 116,856 passes.
- Five old failure controls on each model (ten expected mismatches).
- 2,352 direct numeric/symbolic constructor checks, three old
  constructor mismatch controls.
- 72 ordinary C cells, 144 guest checks, 36 unchanged assembly cells.
- Raw constant and dynamic ADJBP: 1,629 and 3,407 template cases per
  model, 14/14 configurations each, preserving native rollover.
- Optional heap/math/stdio archives: 40/40 configurations for each
  of base and pdp6 on both models; 20 negative links rejected for
  each architecture.
- 568 MD definitions, 563 generated rows, 64 profiles, 577 output
  paths and 104 lowering roots. All 567 surviving definitions and
  562 prior generated rows reconciled, including code ordinal shifts;
  132 output and 123 lowering function bodies unchanged. Six
  generator replays match. Two rebase runs identical; three negative
  ledger controls rejected. Inventory and ownership audits pass.

## Resident storage tradeoff

12 of 20 archives are byte-identical to v141a, including all four
libgcc archives. Eight optional archives change. Their DARC resident
word totals (text + data + BSS, not archive file length) are:

| Archive (per ABI unless noted) | v141a | v142c | v142d |
| --- | ---: | ---: | ---: |
| heap native71 | 287 | 307 | 303 |
| heap raw72 | 285 | 307 | 303 |
| stdio-v1 | 894 | 972 | 962 |
| stdio-v2 | 928 | 1006 | 996 |
| stdio-v3 | 1786 | 1992 | 1972 |

The final carrier saves 88 resident words across the eight archive
instances compared with v142c. It still costs more than the faulty
v141a lowering; the archives are not all simultaneously resident.
No runtime cycle estimate or exhaustive size proof is asserted.
Changed archive indices and member counts match the prior versions.

## Status and evidence

G2.3e and G2.3 closed in the bounded review scope. G3 (DAS/link
transformations), G4 (full archive/member/dependency audit), G5
(form and semantic/price gaps), G6 and G7 remain open. No arbitrary
noncanonical field pointer, later-CPU execution, physical hardware
or exhaustive input-space qualification. No production installation,
commit, or DAIMOS implementation change.

cc1 SHA256:
7997107ae1d4d161a25bcc6c2ec7632a0b9ec13c4f893daf3a52c84c8151cec2

Rebase SHA256:
48713f971fa5cc0ea3fe63f19c7a000b8a234eac2b5d9d6bb28d4e6708e0c22d

Manifests: PDP6-GCC-MD-INVENTORY-20261205-V142D.json and
PDP6-GCC-TYPED-WRAP-{REPLAY,CONSTRUCT,REBASE,RAW-CONSTANT,RAW-DYNAMIC}-20261205-V142D.json
in pdp10-testkit/manifests.
Source-bound private evidence: HOME/tmp/gcc-task-pointer-wrap-v142d.cFmaKNjs.
Earlier candidate evidence is retained in the versioned private
v142, v142a, v142b and v142c directories.

source_complete=false, deployment_ready=false.
