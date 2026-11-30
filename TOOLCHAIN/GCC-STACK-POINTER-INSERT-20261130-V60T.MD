# GCC v60t: right-half insert in outgoing argument slots

GCC `9f4cf29e`; testkit `a6a9f207`; parent GCC v60s.

The original va-arg-2.c, va-arg-9.c and va-arg-10.c each had ten
historical O0 runtime failures. Instrumentation of va-arg-2.c identified
f5: strlen(format) returned 2 instead of 11. The caller correctly
expanded f+5 as a one-word address adjustment and one IBP, but stored
the updated address into the left half of the outgoing argument slot.
The first RTL dump contains a SET of ZERO_EXTRACT:SI, width 18,
position 18, and an AND with RIGHT_HALF. The final RTL recognizes the
older scalar-memory pattern (pdp10.md:799), whose output is HRLM rather
than HRRM. Anonymous outgoing slots satisfy pdp10_scalar_mem_p even
though they lack a pointer-valued MEM_EXPR. The physical extraction
position is already explicit; the scalar-memory predicate cannot
legitimately change it. Remove the conflicting redundant pattern and
use the existing HRR instruction pattern, which emits HRRM for memory.
No change to the ABI, runtime library, argument layout, or stack size.

Independent gcc-stack-pointer-insert-v60t.c checks positive and negative
constant steps with byte and halfword pointers, fifth and later
arguments, adjacent sentinel values, pointer equality and dereference.
Old compiler 34/44; candidate 44/44. All three original fixtures pass
132/132 applicable cells, including all 30 historical failures.

Separate guard comparison: 656 cells, identical per-cell statuses:
568 PASS, 72 compile_only, 16 pre-existing byte-pointer-torture failures.
The unrelated scalar-extension peepholes were not changed or claimed
fixed by this patch. No new exclusions or test modifications.

The next eleven-cell group was replayed against the candidate: 22/33
pass (990324-1.c and memcpy-1.c already repaired); all eleven O2
20020404-1.c failures remain. A diagnostic PDP6 O2 build with
-fno-optimize-sibling-calls passes, which isolates the next investigation
to the sibling-call path. That flag is diagnostic only, not a repair.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h,
varargs-probe-v60t, varargs-rtl-v60t, replay-10-before-v60t,
varargs-stage-v60t, stack-pointer-{before,stage,installed}-v60t,
stack-pointer-guards-{before,stage}-v60t, replay-11-before-v60u,
sibcall-probe-v60u. Compiler-only install-v60t/local.tar.gz SHA256:
dea9255a2e773c94515b2d96a6ce435f7f47c021ba3e960483e82dfa9d1105db.
Installed cc1 SHA256:
eef2f57688f290499847833638c694ec037af3189d6eb23f374569029c0b85ac.
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
No DAIMOS change or whole-matrix rerun. Extended-section execution is
not newly verified.
