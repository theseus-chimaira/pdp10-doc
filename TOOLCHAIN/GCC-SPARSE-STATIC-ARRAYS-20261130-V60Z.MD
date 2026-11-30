# GCC v60z: sparse static narrow-array emission

Compiler `4cfbd214`, testkit `687b986b`, parent v60y.

The original designated-initializers-semantic.c failed all sixteen
native cells at the sparse static character-array assertion. Generic
assemble_zeros emits a .space reservation; DAS rounds that reservation
to complete words. A gap of three 9-bit elements at the beginning of
an array was consequently a full word, followed by a left-aligned
nonzero element rather than the intended fourth byte.

The array constructor now emits omitted elements using the native
scalar width (including flattened narrow arrays). The target packing
stream fills any partially occupied word first, reserves complete zero
words only at a physical word boundary, and retains the final group
in the byte stream. This preserves leftover bits for subsequent fields.
The constructor handles initial, interior and trailing gaps, missing
rows, zero constructors and string tails. The range-expression path
accounts for its initial index; nested constructors restore the prior
packing width. Generic assembler reservation semantics remain unchanged.
No target runtime code, extra registers or stack storage are required.

The independent generator gen-gcc-sparse-static-v60z.py checks 27
layouts by comparing every physical word with host-computed expected
words. Tests cover native 6/7/8/9/16/18-bit array elements, GNU ranges,
large gaps, sparse multidimensional arrays and padded strings. The
first integrated oracle exposed two independent direct-indexing bugs:
local dynamic exact16 ARRAY_REF reads a full word and shifts rather
than using its encoded byte selector; dynamic multidimensional char
indexing also fails on correctly initialized dense data. The accepted
initializer oracle retains all raw-word checks, uses a typed pointer
consumer for exact16 and inspects the complete matrix representation
as character data. Direct indexing remains unresolved and is not
claimed as repaired. Original diagnostic copies and independent dense
native-narrow-index-v61a.c are preserved in sparse-static-probe-v60z.
The dense diagnostic returns fail_id 6 (both direct indexing defects)
on PDP-6, KI10 and KS10 at O0/O2 in the completed observations;
indirect exact16 and flat character reads pass there.

Original 0/16 -> 16/16, final independent oracle 0/44 -> 44/44.
Installed compiler 60/60 PASS. The complete PDP-6 O2 oracle linked
image decreases from octal 4331 to 4265 (36 decimal words saved),
BSS remains octal 1002. This is a fixture measurement, not a universal
size saving. Guard replay: 1152 exact keys, 980 PASS, 36 compile_only,
120 pre-existing run_fail and 16 pre-existing compile_fail on both
versions. Every individual status matches. Extended KL10 compilation
passes all four optimization profiles; execution remains unavailable
because installed dlink lacks extended image support. No exhaustive
arbitrary mixed packed-record layout validation or full-matrix sweep.

Deduplicated historical audit through v60z: 455 runtime and 8 compile
failures have passed; 8 policy cells were retired as inapplicable.
Outstanding 2492 runtime (467 observed failures, 2025 not individually
replayed), 236 compile, 65 link, 17 policy, 1 timeout: 2811 total.
The conservative outstanding count is not a current full-sweep result.

Evidence $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
sparse-static-probe-v60z, sparse-static-stage-v60z,
sparse-static-oracle-final-{before,stage}-v60z,
sparse-static-guards-{before,stage}-v60z, sparse-static-installed-v60z,
historical-closure-v60z-audit-v1.tsv.
Compiler-only install-v60z/local.tar.gz SHA256:
b65802e8ccb5d257d6d168b7ad6a99510527f11f61fb03db91f57e48907490f2.
Installed cc1 SHA256:
23886fe70c970c7260a3b358b681530293d37af414c961da5aa2cb74c3872f1d.
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
No DAIMOS kernel changes.
