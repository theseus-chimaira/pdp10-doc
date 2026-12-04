# GCC variable argument and lexical scope corrections

GCC 56e328d3; testkit 7efce1ef.

The compile-only 20020210-1.c fixture failed all 44 GCC profiles with
a size_diffop ICE. Downward-growing argument offsets now negate the
complete signed args_size expression, consistently with the constant
case. The incoming stack slot calculation converts both constant
and variable C-byte offsets to word addresses.

A nested function taking a variable-sized structure by value
exposed a second ICE in fix_lexical_addr. Parameter expansion accessed
a saved enclosing VLA bound before the lexical display was built.
Initialize the display before assigning parameters, using the
dedicated PDP-10 static chain register. The new runtime regression
checks three members, the following scalar, and by-value isolation.
The original compiler reproduces the ICE; the repaired one passes.

External declarations retained outside lexical scope are still used
for linkage consistency but no longer supply an invisible prototype.
Visible enclosing external prototypes still constrain calls.
The existing sibling/expired positive cases and visible/enclosing
negative cases cover the distinction. No existing cells disabled.

Verification: 212/212 focused compile/rejection cells, 488/488
nested/ABI runtime cells across seven backends (including 112 new
VLA record cells). Final removal of dead small-register-class
branches was checked by identical generated assembly or equivalent
rejection for 356 GCC cells; 48 KCC cells were unchanged.
Inventory audit passed. Evidence HOME/tmp/gcc-variable-parms-v1.3VTHzmhL.
The live installed compiler was not overwritten. Full matrix execution
and general GNU variable-sized aggregate coverage are not claimed.
Historical and unused-test cleanup remains open.

## Exact full-sweep failure replay (2026-12-02)

The 242361-cell full sweep used the previous installed compiler.
All 156 ICE cells reduce to the two already repaired sources:
112 nested VLA record argument cells (fix_lexical_addr) and
44 20020210-1.c compile-only cells (size_diffop). All 16 ordinary
compile failures are the sibling-scope expired prototype fixture.

The final previously built cc1 was selected through COMPILER_PATH;
its path was verified using the installed driver's -print-prog-name.
The candidate SHA256 is
4be4d8efa786a7c45bb71dd4e6cd8a2c49dbdfe929ff7617955d4bd70b2387c1.
Exact replay against the current registered matrix and repaired
emulator backends passed 156/156 ICE cells across all seven backends
and 16/16 ordinary compile-failure cells under strict policy.
No further compiler source changes or test exclusions were required.
The installed cc1 was not replaced during the concurrent AAP replay.
Evidence: HOME/tmp/p10-ice-exact-replay-v1.WHJ8bv.

The subsequent verified PDP-6 subtraction-carry compiler build includes
these fixes and has now replaced the installed cc1. The 428-cell guard
set included the VLA and prototype cases. See
GCC-PDP6-SUBTRACTION-CARRY-20261202-V1.MD for installation and evidence.
