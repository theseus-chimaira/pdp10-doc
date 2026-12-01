# KGEN static budget and shared node storage (v67c)

The target is 55K (56320) words of TEXT+DATA+BSS, leaving at
least 1K below 56K (57344). Native DXRs were rebuilt and the
linker section census was checked against byte-identical ordinary
DXRs. Final decimal word counts:

| Phase | TEXT | DATA | BSS | Static |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 32843 | 794 | 3125 | 36762 |
| KPARSE | 60210 | 1075 | 2283 | 63568 |
| KGEN | 54652 | 588 | 1063 | 56303 |
| KOPT | 25421 | 765 | 3805 | 29991 |

KGEN saves 1518 words against v67b (850 TEXT, 298 DATA, 370 BSS).
Headroom below 56K is 1041 words; 17 below 55K.
KPARSE also saves 300 words; its static size still exceeds 56K.

## Changes

Consolidate packed aggregate copy/store, compound assignments,
pointer conversions, wide integer constant identities, induction
predicates and register eligibility. Native word masks use unsigned
INT, not unsigned long long: each component is one target word.
Explicit unsigned comparison preserves the all-ones bit pattern.
Do not change KIR/KPCODED formats, target selection or optimization
features. Keep frontend-only storage and token precedence out of
native KGEN; a packed operator-class table retains the original
token ordering. Drop the unused character classifier and native
GEN-only unused bootstrap/chain entry points. Pack EXEC arguments
directly into the reserved launch block. KIR reading and KPCODED
writing use bounded octet loops; output avoids nested writer calls.

Fix the native variant dependency inventory, including the previously
missing cckirread-gen entry. Before that correction a reader-only
edit did not trigger an incremental rebuild. Rebuild and remeasure
after correction. Initial data pruning omitted a still-used vrbfun
definition; restore live storage rather than supplying a stub.

## Static storage reuse

The existing 32-entry synthesis node array (224 words on PDP-10)
also holds an imported graph if its node count fits. Reserve that
prefix until graph cleanup; synthesis uses the remaining entries
and its usual dynamic overflow path. Larger imports retain their
dynamic arena and the whole synthesis array. Release per-node
string allocations in both cases; never free the static array.

No new static storage, no new input-size ceiling. A small graph
avoids one allocation of 7*N+2 words, at most 226 words including
allocator metadata. This is a local allocation saving, not a
guaranteed peak saving: a synthetic-node overflow block can offset
it. Large input graphs remain dynamic. Fixed-size allocations can
benefit from lifetime sharing and recycling; converting arbitrary
heap allocations to dedicated BSS is not a reduction in total RAM.

## DAIMOS memory budget

As in v67b, initial allocation rounds (static + 16 origin + 1024
startup/stack) to a 1024-word boundary. For KGEN, 56303+1040=57343,
so the initial extent is 57344 words with one padding word. At
a hypothetical 65536-word process budget, 8192 heap words remain,
up from 6144. KOPT remains at 31744 initial and 33792 heap words.
The extra 1K allocation quantum was reached by just one word;
future static growth must account for the boundary. Stack reservation
is unchanged; physical RAM must also hold DAIMOS and other residents.

The largest v67b switch test still has a 28742-word node arena
alone, so this is not universal 64K compilation. Next investigate
compact graph records/arenas, allocation lifetimes and actual
native high-water marks rather than large fixed arrays.

## Verification

Native DXR validation: five images pass. Hosted phase byte-identity
gate passes on the final candidate; final
focused consolidation (10 executions, 17 assembly identities,
12 malformed records rejected) and static-pool regression (8
executions and 8 baseline assembly identities) exercise final
KGEN, including alternating small/large graphs and exact 32/33
node boundaries. Earlier focused compact and arithmetic passes
cover 96/32 executions, respectively, and 296 malformed arithmetic
records. Testkit executes generated programs on PDP-6, KA10, KI10,
KS10, not the native compiler process itself.

Evidence: TMPDIR/kcc-static-v67c.gb2xsQ/ (native-twelfth-v67c.log,
final DXRs/maps, identity-final-v67c.log, compact-v67c.log,
arithmetic-v67c.log, consolidation-final-v67c.log,
static-pool-edge-v67c.log). Native peak heap, stack and elapsed time
remain unmeasured. Changes not installed or committed.
