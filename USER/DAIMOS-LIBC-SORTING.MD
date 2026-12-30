# DAIMOS native qsort

The DAIMOS libc exports the ordinary four-argument C qsort entry point:
an array base, element count, element size in C character units, and a
comparator. Both GCC and KCC use the same public calling convention.
Ordering is in place and is not stable. The comparator must implement a
consistent ordering; it can itself call qsort.

The implementation in userland/libc/qsort.s uses the PDP-6/KA10 local
nine-bit character-pointer format. For a valid array in the local
address space, convert the base to a linear character coordinate
(word address times four plus byte position). A one-word coordinate
holds the full range, including the doubled child position used for
the heap. Convert only at the two callback arguments and the exchange
boundary, using the four canonical POINT 9 position fields. No
ADJBP, extended addressing, recursion, globals or auxiliary heap
storage are required by the sort.

The seven preserved accumulators hold base, stride, comparator, last
element, heap-construction cursor, parent and selected child. The first
phase sifts the internal nodes in descending order; the second exchanges
the largest element with the end of the remaining heap and sifts the
root. Every comparison uses the original element addresses. Bytewise
exchanges support arbitrary element widths and starting alignments.

A shared pointer conversion tail-dispatches directly to the C callback
or a private exchange loop. The original PUSHJ return address is
preserved, and the callback's normal callee-save contract protects the
heap state. Only the seven caller register values are saved; there are
no spill slots, frame-local coordinates or hidden ABI changes.

## Measured qualification

2026-12-30: the 90-word native link unit replaces 139 words of PDP-6
GCC -Os C sort code and 193 words of KA10 KCC code. The GCC reference
frame decreases from nine to seven words exclusive of return addresses.
The swap and callback dispatch do not allocate additional frames.

Matched complete PDP-6 AAP workloads (identical drivers, instruction
counts rather than calibrated physical timing):

| Workload | Previous C | Native |
|---|---:|---:|
| Mixed widths and alignments | 1131727 | 1065460 |
| Word-aligned four/eight-character records | 257808 | 253059 |
| One- to three-character records | 302265 | 284860 |

The native fixture in daimos-testkit tests arbitrary byte widths and
alignments, duplicates, ascending and descending orders, payload
preservation, guard bytes, early returns and a nested comparator.
The fixture covers counts 2, 3, 36 and 37, including native ninth-bit
payloads and a structure-pointer callback. GCC and KCC callers pass
on PDP-6 AAP and KA10 SIMH. The portable
former C implementation is retained in the testkit as a reference.
The DAIMOS libc archive supplies the native qsort symbol; no common
compiler-specific libc member is required for it. MAKE and DLINK have
no qsort references and no longer carry the previously inseparable
sort code from stdlib.c.
