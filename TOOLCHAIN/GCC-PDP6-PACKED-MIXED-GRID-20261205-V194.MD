# GCC PDP-6 combined packed word/byte strides (G5a3d5k, v194)

## Scope and results

Qualify the v193a mixed-stride scalar coordinate path without
changing compiler implementation. Two new fixtures:
gcc-pdp6-packed-mixed-grid-v194.c combines independent variable
word and byte strides through a word-addressed enclosing array.
Its 54-bit packed element contains signed nine-bit, unsigned
16-bit and unsigned 18-bit fields, with non-byte-aligned positions,
crossing and noncrossing fields. Test two postincremented subscripts,
assignment results, distinct neighboring field values and enclosing
word guards over eight element positions and fourteen input values.
gcc-pdp6-packed-mixed-byte-v194.c exercises byte-aligned signed and
unsigned nine-bit fields in a volatile by-value enclosing parameter
with two independent array indices. Check truncation, signed result,
single evaluation, neighboring fields and preservation of the
caller's original copy across eight positions and nine input values.

32 new exact independently reconstructed image/map links,
64 AAP/SIMH guest executions PASS. Both architectures and integer
ABIs, O0/O1/O2/Os. Normal and GDB-traced assembly identical.
The byte fixture has 116 actual post-reload field-emitter calls.
The unaligned grid has none because the dynamic physical scalar
path emits ordinary word operations instead. Neither fixture
has a nested/derived reconstruction, late split or AC0-source
field-emitter store. Sixteen O2 function checks bind exact static
opcode counts: three grid assignment functions and one byte
parameter update in four profiles. The grid uses word slicing;
the byte update emits LDB/DPB. Static instruction counts are
not dynamic memory access counts or timing measurements.

Two retained-evidence audits reproduce the semantic manifest.
The v193a source, compiler, host tools and archive identities
are verified unchanged. Retain the previous 476 candidate links
and 952 guest results without rerunning them. The 32 new cells
are distinct: combined bounded domain 508 links and 1016
guest executions, not a fresh 508-cell replay.

## Remaining scope

No new compiler defect established. Mixed-stride pair fields
remain excluded by the current coordinate walker. Other narrow
layouts are not exhaustively verified. The original synthetic
nested-memory AC0 collision remains unresolved globally; natural
reachability of that collision and derived addresses is open.
Remaining scalar metadata/frame fallback, alias/interference,
pair operands, exceptional RTL and G2/G5-G7 remain open.
No new compiler build, runtime rebuild, measured RAM/speed claim,
full cross-CPU sweep, production installation or commit.
DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-mixed-stride-v193.D4Kn96qw/prefix-v193a.
Evidence: HOME/tmp/gcc-task-g5-mixed-grid-v194.cHiCCilo.
Final manifest: PDP6-GCC-PACKED-MIXED-GRID-FINAL-20261205-V194.json.
SHA256: 43f5ef21c1883c73679f77eb0d81491eafefa54b6d48387e56f7fe9cd4df34d3.
