# PDP-6 GCC Phase H: packed aggregate address V791

2026-12-09. V776 independent byte oracle exposes a pre-existing dynamic
ADDR_EXPR bug for &g[i].a[j] of a continuous packed aggregate. Generic
EXPAND_CONST_ADDRESS may materialize a temporary aggregate, losing its
identity and correct stride. V778 minimal reproduction fails write-through
under installed V765 O0 (fail_id 2). V777 extends the existing native
record address walker to continuous packed aggregates in the local
address model. Accept only declared byte-aligned positions and strides;
accumulate actual array extents and use existing typed byte adjustment.
No optimization-level gate for correctness. Ordinary native scalar
address cases retain their previous path. No new pointer ABI.

V777 full H 984 exact, 40 changed smaller/faster, 26 lower stack;
-844 words summed over profiles, no absolute regression. Changed
families packed-element-address, packed-pair-embedded and
packed-pair-parameter v204. V779 462 additional G objects exact.
V778/V780 64 guest passes on candidate. V776 tests even/odd strides,
local/global, volatile/nonvolatile, side effects, assignment and
signed results, independent byte oracle and neighbor guards.
V781 clean runtime and 11 generated files exact. V784 1024 H and
V785 462 G exact. V786/V787 64 production guest passes. V788 installed
cc1 only, 12 postinstall exact, freestanding selector PASS. V790 both
fixtures registered, 16 regular SIMH passes. Commit 93ae8955b1e2b24aa8e8e974fda6dd2d78f6f465, not pushed.

H ranks O1 256/0/0, O2 92/12/152, Os 198/34/24. Two prior Os deficits
now ties. KCC unchanged; all 80 comparable O1 objects exact to V765;
V759 inventory still applicable, KCC smaller14/lower stack19.
No non-PDP6 requalification or new isolated physical rollover test.

Separate coordinate experiments V764/V766-V774: replace full MUL of
bounded residual with shift/OR; for proven even byte strides reuse
constant slices with shared array coordinate. V782 combines V774 with
V777, passes 1024 H and 462 extra G plus 32 byte-oracle guest runs.
52 smaller/faster, 38 lower stack, -5656 summed words vs V765;
coordinate-only -4812 vs V791. No absolute regressions. However Os
rank 194/34/28; four additional deficits. Not installed. Preserve
O2 improvements; seek genuine size lowering instead of weakening O2.
Phase H open.

Manifest PDP6-GCC-PHASE-H-PACKED-AGGREGATE-ADDRESS-20261209-V791.json
SHA256 3b8c22ec40370a6aa2bf67e6e2720445caef8e46a62ae388b3d8cec2de4efe4c.
