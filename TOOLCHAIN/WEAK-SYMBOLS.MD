# Weak symbols

For local-address targets (PDP-6 and KA10), GCC emits .weak for weak
bindings and .equ for fixed aliases. DAS accepts .weak in relocatable
object output only. A reference to a weak definition remains a named
relocation even when the definition is in the same object. A local
implementation used by an alias is bound by .equ, not .set.

DOBJ weak definitions and weak undefined symbols use symbol kinds 3 and
4, respectively. Undefined weak symbols have absolute section and zero
value. Weak-bearing objects have a W magic suffix (untagged) or X (ABI
tagged), rather than the legacy magic or A suffix. Old readers must
reject the new magic rather than mistake the binding for strong.
Native readers support the untagged weak format on the local targets.

A strong definition wins over any weak definition; the first weak
definition wins in the absence of a strong one. Multiple strong
definitions remain errors. A weak undefined symbol alone does not
cause archive extraction. Archive indices include weak definitions:
a strong reference can extract a member providing a weak definition.
The linker resolves weak references against definitions already linked,
or to zero when absent. Existing strong undefined references remain
errors. An unindexed, direct local POINT reference to a missing weak
symbol becomes an all-zero word, not a byte selector with address zero.
Its named RH18 relocation uses target section 4 to indicate whole-word
nulling on absence. Ordinary references retain their normal addends
and relocation semantics.

GCC must spell nonzero local POINT address addends with an explicit
radix: POINT takes an effective-address expression (octal default),
whereas .word takes a decimal data expression. The weak-pointer change
initially printed decimal POINT displacements without a radix, so
`rows+10` relocated to word 8 rather than word 10. The corrected
printer emits `rows+0D10` (and `-0D` for negative displacements),
preserving the existing null-weak relocation contract. This is a
compiler emission defect, not an assembler change. The original
registered dynamic-member-address oracle passes all 20 SIMH and 12
KA10 PCjs selected cells after correction, and the weak-binding suite
now checks a ten-word displacement with weak and overriding strong
array definitions (12/12 compiled runtime cases). The correction is
included in master aae5a12c and in the installed Charybdis compiler.

Host DAS, object tools and resident DLINK are covered by
pdp10-testkit/tools/test-weak-binding.py. The suite includes independent
archive fixtures and compiled C runtime tests on PDP-6 and KA10.
Extended global-address byte-pointer behavior is outside this scope.

Charybdis installed-toolchain verification (2026-12-21): clean host
builds from DAS 5a366fc5 and daimos-tools 6885722b reproduce all
installed executables; all 85 staged daimos-tools files match.
The DAS manuals were refreshed from the verified stage. Installed
GCC aae5a12c, KCC ea95f516 and the matching host tools pass the 12
independent host linker cases, 16 GCC alias assembly combinations,
12 compiled C guest cases, and 96 resident-linker checks (PDP-6
and KA10, optimized and unoptimized). This is scoped local-target
qualification, not an extended ABI or other-host deployment.

The native DAS six-overlay bundle uses a shared resident text packing
implementation and a pass-one-only layout resolver. The 10048-word
window, 273-word protected tail and 14336-word rounded user allocation
are unchanged; layout and cold overlays use 9726 and 9730 words.
The native relocation writer admits the weak direct POINT relocation.
In a PDP-6 DAIMOS guest, native DAS and resident DLINK generate two
objects and two linked images identical to host references, including
absent and overriding definitions; the filesystem is CLEAN after HALT.
The guest test is daimos-testkit/tests/validation/das-weak-binding/run.sh.

Basilisk installed-toolchain verification (2026-12-23): the eight
wkali-1.c failures in the GCC PDP-6 SIMH/AAP sweep were caused by an
outdated installed DAS that rejected .weak. Rebuilding and installing
DAS and DAS2 from 5a366fc5, with the already matching weak-capable
host object tools, resolves all eight. The existing independent
host linker checks (12), GCC alias assembly combinations (16)
and compiled GCC guest cases (12) also pass. The resumed sweep
has 41636 SIMH and 9267 AAP PASS checkpoints. Only the eight failed
cells were replayed after installing the new DAS; the other PASS
checkpoints used the earlier installed DAS.
