# GCC v60x: same-base pointer difference storage units

Compiler `197d392d`, testkit `64e13ead`, parent v60w.

The original sixteen failures of pdp10-aligned32-array-strides-v1.c
were reproduced on v60w. C front-end pointer_int_sum scales a PLUS_EXPR
offset into native address units (word, halfword, or unscaled units).
The same-base optimization in pointer_diff cancelled the bases but
then treated the offsets as C character units. For aligned records
of size 32, the old constant differences were 8 instead of 32 for
char pointers, 2 instead of 8 for int pointers and 0 instead of 1
for record pointers. Dynamic differences had the same factor error.
When both offset trees retained pointer type, the custom typed
subtraction could also prevent folding valid static same-base distances.

Restore C storage units before subtracting the two offsets: multiply
word offsets by four and native 18-bit offsets by two, using the
original arithmetic pointer type before the outer conversion. Other
widths retain their existing C-unit offsets. Strip an integer-to-pointer
wrapper from the numerical offset, convert to ptrdiff_type, and fold
ordinary integer multiplication. Only cancel a shared base across a
cast when its native coordinate is preserved: same-width representations
or finer native 36/18/9-bit pointers. Coarsening and mixed exact-width
representations retain the typed subtraction. No runtime helper,
mandatory stack allocation, writable global storage or ABI change.

The new gcc-same-base-pointer-units-v60x.c regression checks static
same-base differences and runtime differences across ordinary word,
halfword, byte, aggregate and aligned aggregate types, exact 6/7/8/16/32
widths, negative differences and single evaluation of side effects.
The original 16/16 and new 44/44 pass. On v60w the original 0/16
passed, and all 44 new cells rejected static initializers. A separate
runtime-only diagnostic (static checks removed solely to isolate the
runtime behavior) failed eight native O0/O2 executions at the halfword
assertion on v60w and passes eight on v60x. The unchanged original
alignment oracle validates strides, not physical global placement:
GCC still warns of maximum object-file alignment of four C units.

Guard replay: 1904 exact keys, 1476 PASS, 396 compile_only, 32
pre-existing run_fail (16 packed-complex, 16 byte-pointer-torture)
on each version. Every status matches individually. One initially
selected source, byteptr2/no-xkl2-byte-extend.c, was not registered;
the rejected guard invocation was replaced by a registered-only list.
No original matrix registrations or oracle expectations changed.

Extended KL10: all 48 existing gcc-global-* compilation checks at
O0/O1/O2/Os pass on both versions. The new fixture compiles in all
four profiles with eleven correct folded initializer values. Execution
was attempted, but installed dlink rejects --extended; no earlier
staged extended tools were located in HOME/tmp. This is a linker/tool
availability limitation, not evidence of extended runtime acceptance.
The full matrix, coarsening casts and arbitrary mixed packed logical
pointer cases have not been exhaustively tested.

Evidence $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
aligned-stride-probe-v60x (native runtime-only, extended compilation
and failed extended link), pointer-units-stage-v60x,
pointer-units-oracle-{before,stage}-v60x,
pointer-units-guards-{before2,stage2}-v60x,
pointer-units-installed-v60x.
Compiler-only install-v60x/local.tar.gz SHA256:
eade9380e8e2036aa5d59ca6e7bffa0af454a3bc2af7a931ba04e135ca2800ba.
Installed cc1 SHA256:
dcac2e4931e798e8e1f9a4fba9897c25be7dd6764fe9969ae99ef95816899f56.
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
No DAIMOS kernel changes.
