# KCC v65j: independent finalized PCODE capacity

KCC 3f9e768; PDP10-testkit d0d91349; parent de735e5 (v65i).

## Implementation

KGEN retains its circular allocator-visible ring (64 native slots,
256 in the ordinary hosted profile). The finalized KPCODED v22 flush
contract now has its own fixed maximum of 256 slots. KOPT uses linear
indexing for the existing late matcher; the integrated backend retains
ring indexing. A producer with MAXCODE above the wire bound is rejected
at build time. Existing record layouts and version are unchanged.
The consumer's existing union of a 2048-word record buffer and short
record buffer plus PCODE array accommodates 256 native six-word slots
without growing BSS. This does not make arbitrary flushes joinable.

## Verification

The registered test-kcc-finalized-block-v65j.py builds actual hosted
DAIMOS KOPT variants with MAXCODE=16, 64 and 256. Each accepts the same
five finalized blocks (2, 64, 65, 129 and 256 slots); output is identical
across variants. Repeated TLZ pairs crossing the old 64/128-slot
boundaries and at the final two slots fold; a skip-controlled pair does
not. Each rejects six malformed streams (257 slots, unmatched end,
nested begin, missing end, a non-PCODE barrier inside a block, and
invalid begin payload). The v65i consumer with MAXCODE=16 fails the
valid 64-slot control. The existing 82-case integrated/split-phase
suite passes without relaxing any comparison or transport oracle.

## Native static footprint

Decimal 36-bit words, image plus BSS:

| Phase | v65i | v65j | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 35284 | 35284 | 0 |
| KPARSE | 61523 | 61523 | 0 |
| KGEN | 61766 | 61766 | 0 |
| KOPT | 28721 | 28699 | -22 |

KOPT image 24914, BSS 3785. Native images link; live memory peaks and
native guest execution have not been measured. Hosted KCC binary is
byte-identical to installed v65i. No installation change needed; native
images were not installed. No historical failure cells reclassified.

Evidence: HOME/tmp/kcc-finalized-v65j.j3OAekiZ/ (block-test.log,
block-baseline.log, phase-v65j.log, native-v65j.log, native-v65j/).

## Remaining boundary constraint

Overflow output still bypasses the explicit-flush optimizer; the
producer's output function can still mutate successors through
foldtrna. Before merging any overflow chunks, fix the ring lifetime
contract: currently mincode is advanced before realcode examines the
current instruction, and maxcode includes an uninitialized slot during
overflow. Skip metadata must survive a previously emitted predecessor.
Do not treat explicit volatile/label/fixed-expansion barriers as ordinary
capacity boundaries. The KGEN ring remains unchanged; no further
optimizer code has been relocated in v65j.
