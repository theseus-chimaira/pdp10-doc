# P10OBJOPT V385 allocated heap profile V107

2026-12-12. Preserve the integrated V385 PURE image and V37 kernel,
identical to V106 reference. Re-enable the existing V105 allocator
return-boundary observer using the V106 map-bound observer. The local
free-list pointer is independently identified by two linked direct
instruction pairs (allocation/free), at 024411 octal. The lower
heap begins at exclusive BSS end 10586 decimal and ends at initial
VM minus the unchanged 1024-word stack. In this workload that gap
has 678 words. The upper arena starts at the initial BRK floor12288.
No guest writes, new admission verifier, kernel or policy change.
Physical-accounting hooks remain disabled.

## Measurements

| Profile | Pass | VM peak | BRK max | Allocated peak | Lower free at allocated peak | Upper free |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Depth |12/12|14336|13572|1956|6|0|
| Swap |11/11|14336|13515|1900|5|0|

Stable allocator returns1704/1691 (3395 total), including allocations
558/553, grows463/459, frees683/679. All non-null free events match
earlier allocation returns; no unknown callers or invalid heap,
BRK or stack markers. Existing swap/Depth probes reproduced V106
reference BRK/VM maxima and SP11990/11812. Upper free maximum zero at
observed stable returns. The allocator has virtually no free space at
the pressure maxima; changing first-fit alone is not the answer.
This is observed heap allocation extent size, including headers and
absorbed residuals, not necessarily every word of meaningful payload.

## Allocation origins at maximum allocated heap

Track original successful allocation requests (+1 size header), not
a reconstruction of exact block sizes after grow. Grow logs requested
size but not pointer; leave the residual unattributed. Caller return
addresses checked against the exact V385 linked direct PUSHJ to
dsh_heap_alloc and classified using bound ASM/C source.

| Class | Depth | Swap |
| --- | ---: | ---: |
| Variable payloads (61 extents) |1300|1300|
| Four descriptor chunks |68|68|
| Eight alias pairs |120|120|
| Counted argv records |356|324|
| Parser storage |31|35|
| Function body/name |31|8|
| Unattributed extent overhead/growth |50|45|
| Total allocated |1956|1900|

At both peaks 55 long variables account for 1265 words
(55*(11 packed name + 11 packed value + 1 header)). Fixture supplies
distinct 63-character names and 64-character values. The observed
persistent variable/descriptor/alias requests alone are 1488 words.
At current representation this exceeds the 678-word APR gap by810,
before transient allocations. Cannot achieve 12KW merely by allocator
placement or deleting a few instructions. Depth requires at least254
less allocated words for a 13KW fit (1702 heap words), or 260 less BRK
overhang; 1278 allocated words for a 12KW fit.

## Prior evidence and next decisions

V98 fixed 14-word alias pairs deliberately preserve allocation-free
replacement with all slots occupied and allocator refusal; do not
shrink these into reallocating pairs that change failure behavior.
V342 measured a bounded main-owned 216-word argv arena on a different
startup-reuse image (12KW pressure, SP12209, incomplete full profile).
It is a candidate for re-evaluation on V385, not a qualified result.
Preserve the fixed stack reserve and existing Policy/test contracts.
A 13KW target is a useful intermediate experiment, not a change to
the user's 12KW goal.

V365/V366 already evaluated PURE with mutable startup DATA reclamation,
while V367 returned it to TEXT for retained-RAM geometry. V385 uses
that latter architectural choice. Do not silently restore the old
layout or claim V100 versus V385 causal comparison. If considering
selective startup reclamation or overlays, compare active VM against
actual PURE retained suffix and startup/worker lifetime constraints;
no new loader/verifier without checking existing facilities and
operator agreement. Current source retains no startup reclaim region.
Existing 2KW retained goal and 12KW active goal require joint work.

Evidence: research p10super-p10fold-20261212-v107, heap summary/events/
distribution TSV, full logs, cumulative SQLite, exact observer
binding in daimos-testkit tests/experiments/
daimos-p10objopt-heap-observer-20261212-v107.py.
No production source edit, install, new candidate, timing, physical
RAW DROP measurement or full workload upper bound. Current V385
remains unchanged. Historical manifest retained, not fully rehashed.
