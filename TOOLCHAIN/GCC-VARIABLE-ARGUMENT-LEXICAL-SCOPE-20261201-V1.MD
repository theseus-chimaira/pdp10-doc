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
