# GCC PDP-6 symbolic indexed store pricing (G5a3d4, v182b)

## Cost correction

A shared local word-address predicate in pdp10.c admits ordinary
nonzero index plus SYMBOL_REF, or CONST of SYMBOL_REF plus integer
in the existing bounded signed local displacement domain. The
printer emits the existing symbolic Y syntax. No output template,
MD definition or general scalar predicate changes. Preserve all
previous storage, alignment, mode, side-effect and declaration
guards; no new arbitrary constant expression, byte-selector
constant or indirect symbolic pointer location is admitted.

The relocated Y is not known at compile time. Reuse the existing
1350 index allowance (645 + 705) for ordinary word/halfword
core overlap; literal DPB retains its indexed timing envelope.
The nominal core-target estimates are 6031 ticks for scalar QI
MOVEM, 8296 for scalar HI HRRM, HI-to-SI HRRZM and HI subreg
insertion, and 14578 for masked QI and QI subreg DPB.
GCC units are 6, 8 and 14 respectively. These are conservative
single-bank fast-AC timing envelopes, not measured performance.
Actual link representability is governed by the unchanged linker,
not established for every synthetic symbol/addend combination.

## Qualification

1080 recognition and cost records per compiler: fifteen
address/metadata shapes, six store forms, twelve profiles.
Five symbolic indexed shapes (bare symbol, +/-1 and +/-262143)
times six templates in four active profiles give 120 new prices.
Twelve further HRRZM prices cover missing expression, offset
and unflagged controls, where ordinary SI storage requires
neither narrow declaration metadata nor a scalar flag. Eight
further narrow QI/HI prices cover unflagged genuine frame
declarations: the existing scalar fallback accepts these.
All 940 other records unchanged, including alignment, volatile,
encoded pointer, out-of-range absolute index, indirect symbol
location, direct and ordinary register controls. The original
v182a audit incorrectly expected the eight frame-fallback
cases to remain unpriced. All 24 GDB logs completed; v182b
validates those retained logs with the corrected expectation,
without changing the candidate compiler. Both later audits
match exactly. No new natural reachability claim.

Independent word model validates 62496 samples and 336 EA
bounds. Byte model validates its 266400 samples and 400
components. 120 exact links and 240 AAP/SIMH runs PASS;
all 120 prior assembly/object/image/map identities retained.
All 20 archives and all 263 member instances source-rebuilt
byte-identically, all 72 G3 objects recompiled identically.
568 MD definitions, 563 generated rows, 64 profile states and
six generated tables unchanged. Two retained-evidence audits
of each semantic and G3-rebase manifest also match.

Indirect reconstruction, other excluded scalar/field shapes,
metadata and general fallback reachability remain open, as do
alias/interference, pair operands, exceptional RTL and G2/G5-G7.
No dedicated new guest matrix for every synthetic address,
v176a/v177 replay, measured speed/RAM change, installation or
commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate:
  HOME/tmp/gcc-task-g5-symbol-index-v182.9g7JEj9s/prefix-v182a
Saved old backend: before-v182-pdp10.c in the same work root.
Final manifest: PDP6-GCC-SYMBOL-INDEX-FINAL-20261205-V182B.json.
SHA256: 15f3b6826a21bff0afc11481d7fab678737fa41fd6ccdf5a56f471f68f860413.
