# GCC legacy varargs cursor (v1)

Status: verified and installed, 2026-12-01.

## Repair

The canonical four-register external calling convention is unchanged.
An unprototyped caller can pass anonymous values in AC1..AC4.
A legacy callee must preserve unused incoming register words before
walking the caller's downward-growing stack argument area. A naive
reverse-order spill works for words but reverses complete multiword
values and cannot describe partially register-passed arguments.

The target homes remaining register words in increasing register
order, relocates the return word and preserves the original incoming
stack boundary. The compiler-private va_list remains one 36-bit word.
During the register phase bit 35 is set, bits 34..33 encode remaining
register slots minus one, bits 32..30 encode the distance from the
saved AC4 to the next stack boundary, and the low address bits name
the saved AC4. Complete register values have native word order;
split values use an aligned temporary. Fixed-size stack-only
aggregates consume their logical register slots and actual stack
words. Once the register window is exhausted, the cursor becomes
an ordinary downward stack pointer. The register homes are immutable,
so copies and restarts remain independent.

ANSI va_start produces an ordinary cursor. The C front end proves
local stack-only cursor provenance after tree inlining and before RTL
expansion. The fast path requires a private automatic variable whose
only references are direct start/end and fixed-size va_arg operations;
unproven assignments, copies, aliases and escapes retain the general
tag-aware path. Local flags are recomputed, not inherited ABI state.
This avoids substantial code growth for ordinary private ANSI lists.

Subsequent source qualification: direct va_copy operations between
private automatic cursors can now participate in the whole-tree proof.
All connected members must satisfy the same local-only constraints;
copying an incoming or register-phase cursor into any member invalidates
the entire group. This extends the fixed-size fast path without changing
the public ABI or the one-word representation. See P10PERF.MD for the
new measured acceptance evidence; the new compiler is not yet installed.

No new runtime helper or library dependency. Compiler-private lists
must not be exchanged between KCC and GCC. Rebuild GCC sources that
exchange va_list with separately compiled code when changing compiler
versions; interchange with older GCC's potentially noncanonical
stack cursor has not been validated.

## Verification

- All 308 historical B08 failures pass unchanged, staged and installed.
- gcc-legacy-varargs-cursor-v1.c and
  gcc-varargs-cursor-provenance-v1.c: 0/88 before, 88/88 staged
  and installed. Cover all register boundaries, full-width integers,
  nontrivial double values, immutable register homes, copied lists,
  named and unnamed fixed-size stack aggregates, named split values,
  an ANSI consumer of a legacy list, assignment, escaped address,
  indirect unprototyped calls and a non-returning legacy callee.
- All 396 installed replay cells match staged assembly byte for byte.
- 5053 accumulated guard cells: 2858 unique original compilation
  commands recompiled; all 5053 assembly-identical. Their existing
  execution evidence is retained, not a new simulator replay.
- 1553 additional matrix guard cells retain status: 1435 runtime
  pass, 36 compile_only, 82 existing B09 run_fail. Of these, 44
  assembly-identical. No new failures.
- Both existing mixed KCC/GCC variadic compatibility scripts pass,
  including the external wide/pointer/aggregate/float interfaces.

## Footprint

BSS unchanged across all 396 replay and 1435 newly executed passing
guard cells. Historical repaired image deltas: 991216-3 +82..+160,
va-arg-15 +59..+98, va-arg-16 -1..+23, va-arg-17 +283..+489,
va-arg-19 +139..+299, va-arg-3 +169..+307, va-arg-7 +1..+4 words.
The two new tests grow by +466..+953 and +216..+419 words,
respectively. Runtime guard image deltas range -1..+229 words.
The initial fully tag-aware candidate incurred up to 755 words
of growth in the focused ANSI comparison; the local proof reduces
those passing cases to +1..+4 words. Generic or escaped cursor
consumers still incur extra code and potentially extra stack
temporaries. Peak stack and execution speed not measured.

## Queue and limits

B08 closed; 1893/2280 historical cells resolved, 387 remain across
15 sources. B09 still has 82 failures. Optimized tmp.c aggregate
copy uses a raw stack pointer's left half in a byte-pointer selector
test; this is a preliminary diagnosis, not a repair.
Legacy variable-sized aggregate traversal, extended sections,
raw-72-bit mode and a full matrix sweep are not validated here.
No DAIMOS source modification.

Installed cc1 SHA256:
d825a30bca1bc8a7708e6c5c5f42e017dedc71f098acb4a7396c56456836f40f.
Previous cc1 SHA256:
6fc5848a951ec53ab3526d216b0c228b706b28665673b5b726e7bd30cbbd9641.

Evidence: $HOME/tmp/gcc-legacy-varargs-v1.s9jhMMAV/.
Testkit manifests:
- PDP10-GCC-LEGACY-VARARGS-REPLAY-20261201-v1.tsv
- PDP10-GCC-LEGACY-VARARGS-GUARDS-20261201-v1.tsv
- PDP10-GCC-RUNTIME-CLASSIFIED-20261201-v22.tsv
