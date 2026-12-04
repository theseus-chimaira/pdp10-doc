# PDP-6 GCC optional runtime and DAS relative-layout correction v46

GCC 05e2bb81; DAS 363fb58 and manual 3af8215; testkit bb0856ff.

## Optional raw-72 libraries

The bare-metal GCC build installs the independently selectable v1/v2/v3
formatters, finite math archive and arena allocator in raw72/freestanding
as well as the existing native view. The build compiles their canonical
sources with explicit -mlong-long-72bit, rather than retagging native
objects. No change to common source ownership, default libc, libgcc,
KCC's native shared view or the DAIMOS console adapter contract. The
optional archives are not automatically extracted into other programs.

Actual installed archive tests pass 30/30 on AAP Type 166: two ABIs,
three optimization levels, five libraries. Exact link map and relocated
image replay, selected archive provider, entry and result words checked.
20 negative links reject missing archives and opposite-ABI archives.
Existing formatter limitations remain (no new long-long format support).

| Library | Native text words | Raw-72 text words |
| --- | ---: | ---: |
| stdio v1 | 894 | 894 |
| stdio v2 | 928 | 928 |
| stdio v3 | 1786 | 1786 |
| math | 746 | 746 |
| heap | 285 | 283 |

## Assembler correctness

The initial archive tests failed even in native71: DAS -F merged
SETZ 10 / MOVE 3,10 into SETZB 10,3 within a GCC unsigned-divide
instruction template containing fixed JRST .+n branches. The branch
then skipped the first instruction after the intended destination.
The identical source assembled without folding passed. This isolates
an assembler layout bug, not an integer representation mismatch.

Host DAS now derives inclusive section-local spans from the original
unoptimized expanded IR. Overlapping spans are merged. Guarded source
records preserve the instruction positions and prevent incoming or
outgoing cross-word peepholes. Simple signed octal displacements,
including implicit-AC JRST and explicit-AC conditional branches,
are handled in both directions. Unknown relative expressions and
spans crossing layout-dependent padding conservatively preserve the
expanded unit. Unaffected source regions still fold. The host-only
IR guard is carried through both phase transports; resident builds
omit the optimizer. Reset also clears stale shift-fold state.

The first candidate overprotected a whole formatter due to implicit-AC
operand parsing and included the preceding word at the interval boundary.
The refined span analysis fixes both. Each formatter retains just one
more word than the unsafe optimized baseline. Seven independent fixtures
pass DOBJ execution and matching DXR file/pipe phase transport: forward,
backward, overlapping spans, skip target, macro, symbolic displacement,
and alignment. Five ordinary cases retain a word of folding outside the
protected span. The exceptional two preserve the original layout.

DAS fast suite and phase transport checks pass. The complete historical
DAS suite stops at the KCC branch-corpus profile check, reporting entry
19, image 21, BSS 0, relocs [9,14,20]. This exact failure is reproduced
with unchanged DAS, not a regression from the v46 correction. No claim
of exhaustive arbitrary assembly layout semantics, notably conditional
expansion depending on location, or complete native phase validation.
Existing native scratch-path changes were kept out of the committed patch.

## Comprehensive compiler sweep

The full GCC PDP-6 AAP suite (eight base/native optimization profiles,
all selected test kinds) completed 8810 cells on v45 compiler/runtime:
8751 pass, 59 WALL_TIMEOUT, no compiler crashes or reported wrong guest
results. Retrying precisely the 59 timed-out cells with two workers and
unchanged guest limits recovered ten. Latest AAP status 8761 pass,
49 timeout. Remaining cells:

| Source | Count |
| --- | ---: |
| tests/semantic/kcc-libc-memcmp-words-v2.c | 1 |
| tests/todo/generic/20011008-3.c | 8 |
| tests/semantic/upstream/generic/961017-2.c | 8 |
| tests/todo/generic/memcpy-1.c | 8 |
| tests/todo/generic/memcpy-2.c | 8 |
| tests/todo/generic/wide-int/strcmp-1.c | 8 |
| tests/todo/generic/wide-int/strncmp-1.c | 8 |

All 49 exact cells pass on SIMH PDP-6 using the private v46 installation.
This covers all selected cells on at least one backend, not a complete
AAP pass. Wall-clock timeouts are unresolved on AAP. No guest limits or
assertions were relaxed. The broad sweep predates the final DAS change;
the normal non-folding build path is independently checked by the final
928-cell native/base timing suite, not by claiming a new full 8810 sweep.
All 928 final assembly files, DXR images and timing records are identical
to v45. Both integer ABI libgcc archives and both core libc archives are
byte-identical to v45. No ordinary target RAM or performance regression.

## Evidence and gate

HOME/tmp/gcc-pdp6-optional-v46.OdFg85xK contains the initial full sweep,
retry, remaining-simh-v46, DAS source/build evidence and final logs.
qualified-prefix-v46 is the private installation using the final host
DAS pair, from the official GCC build/install path. The final install
reuses the clean v46 compiler build directory. Optional execution:
HOME/tmp/gcc-raw72-optional-v46.q8scxmod. Relative layout fixtures:
HOME/tmp/das-relative-layout-v46.sdricpv_.

cc1 SHA256:
d9b17952a5b8492a18c6d49718bd24ec61cb52142775e511da3540d46ded973e
DAS SHA256:
73b36be25918db5aada90a5269fc26f31fd9eeffda044fd071eea7bfec63aa41
DAS2 SHA256:
3ed4d4fc17e543f1ac6aaa0ba16a625a4e0310e67bf9b3caef86d3992feaf83a

Script ownership 722, zero issues. Remaining: final source-bound
reachability revalidation after DAS changes, AAP long-running cells,
complete installed-tool gate and coordinated deployment. No production
installation or push. Deployment NOT READY.
