# PDP-6 GCC annotation and changed-object producer rebind v289

The v288 natural grid is the input. All 924 old/current annotated
outputs are hash checked. For 844 identical plain assemblies the
annotation-free payload is also identical, with 675813 paired
annotations: 599235 exact, 69548 changed UID, 5340 changed length,
1396 same MD identity with changed definition, and 294 moved
anonymous MD names. No unresolved changed-record name remains.
For 80 changed objects retain old/new form/alternative/length
multiset differences instead of pairing unrelated instruction
sequences (48108 -> 48172 annotations).

The generated MD output and code table are reproduced from source;
630 definitions, 625 generated rows. Anonymous shape successors
are recorded only as candidates, not semantic equivalence.
The initial classification left 1400 *HLL records ambiguous;
the actual -dp rule prints the alternative only for a multi-
alternative definition. /1 identifies the two-alternative *HLL
row unambiguously; reject the nonexistent /3 alternative.
The 5340 length deltas include the eight v275 storehi corrections
from 1 to 75 words, not eight newly discovered overestimates.

Fresh producer traces on the 80 changed objects, including 56
scalar observer cells, reproduce the v288 assembly. All complete.
The old source snapshot is exact v261; regenerate the current
recognizer. Five derived and four scalar sites have exact matching
call/condition text. After applying these specific mappings, the
residual is 88 added 18-bit field inserts and 88 retired gen_movhi
scalar predicates, counts match per observed cell. This is the
expected removal of the unjustified whole-word store shortcut
(v267); retain actual contexts and do not claim new semantic group
closure. Early split counts are identical. 36 cells retain late
alternative deltas (80 removed, 56 added observations) for review.
The first site audit used splitlines rather than physical newline
numbering; form feeds displaced locations. Corrected and replayed.
All old and new trace records and site contexts are retained.

The remaining 844 producer traces / 320 scalar observers are not
yet rebound, even where object identity holds. Ordered requests,
static/dynamic form, cost/timing and runtime/FP dependencies remain
open. No compiler change, installation or commit; three manual
audits registered, 36 pre-existing ownership issues remain.

Private work HOME/tmp/gcc-pdp6-annotation-rebind-v289.259fMsoU.
Manifest PDP6-GCC-ANNOTATION-PRODUCER-20261207-V289.json.
SHA256 0a2c069e957a2d5f5534da44ee2c7e06190f5b14604b26cb0cafaf2906ecfb2a.
G2/G5-G7 remain open; v287 private candidate, v261 last integrated.
