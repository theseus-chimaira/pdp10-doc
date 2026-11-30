# GCC v60y: physical origins of nested aggregate constructors

Compiler `9d0ec77f`, testkit `67a57cd6`, parent v60x.

The original compound-literals-semantic.c failed all sixteen native
cells. Recursive store_constructor_field passed a C nine-bit-unit
offset to the word-addressed adjust_address interface. An aligned
nested record beginning one word into its parent was written four
words into it. Divide by REAL_BITS_PER_UNIT at the aligned boundary.

Simply correcting that division does not represent packed subobjects
which start within a word. The accepted implementation retains origin
and extent in bits relative to the containing MEM and passes them
through recursive constructors. Partial clears preserve neighboring
fields; aligned interiors use existing block clear, and physical
integer/pointer and double stores reuse the existing packed scalar
and double access paths. No new target runtime helpers or static
writable storage. The new scalar and packed test includes nested
records, unions, multidimensional arrays, partial initialization,
cross-word stores, neighbor checks and side effects.

The C front end expands a GNU range initializer into consecutive
entries sharing a saved value, sometimes wrapped in separate narrowing
conversions. Recover such runs (or equal integer constants) and emit
a bounded group of stores with the correct repeating physical bit
selector. Materialize the value once before the loop. The initial
range implementation did not recognize the narrowing wrappers and
still unrolled; the final candidate recognizes the saved expression.
For the 70-element fixture, PDP-6 O2 and Os check_range instruction
lines decrease from 145 to 90 and frame size increases from 43 to 45
words relative to the unrolled v60y candidate. Actual linked PDP-6 O2
DXR image decreases from 542 to 436 words, BSS unchanged at 515.
This is a fixture measurement, not a universal saving. Execution
speed has not been measured. No global ABI change.

Final focused tests: original 0/16 -> 16/16 and new 0/44 -> 44/44.
Installed compiler 60/60 PASS. Guard replay: 2652 exact cells,
2280 PASS, 252 compile_only, 120 pre-existing run_fail on each version;
all per-cell results identical. New regression compiles in four KL10
extended optimization profiles; execution remains unverified because
installed dlink lacks extended image support. Arbitrary packed BLKmode
non-constructor leaves, nonconstant subobject extents and all extended
layouts were not exhaustively audited. No full-matrix sweep.

The separate designated-initializers-semantic.c still fails all 16
cells at exit 011 octal (sparse static byte array). The emitted data
for char bytes[5] = {[3] = 7} is .space 3 followed by a left-aligned
nonzero word, not a zero-padded fourth byte followed by the fifth
zero byte. An assembly-only diagnostic correcting that data passed
the complete original source on PDP-6 O0. No assembly workaround was
installed; the static constructor emitter is the next repair.

Historical failure audit (unique source, CPU, compiler, profile keys,
latest selected accepted replay; no new full sweep): original GCC
2947 runtime, 244 compile, 65 link, 25 policy, 1 timeout. Through
v60y, 439 runtime cells and 8 compile cells have passed; 8 policy
cells were retired as inapplicable in v60p. Outstanding 2508 runtime
(440 replay failures, 2068 not individually replayed), 236 compile,
65 link, 17 policy, 1 timeout = 2827 total. These are conservative
historical outstanding counts, not a measured current full-sweep
failure total. See historical-closure-v60y-audit-v1.tsv.

Evidence $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
nested-constructor-probe-v60y, nested-ctor-stage5-v60y,
nested-ctor-oracle-final-before-v60y,
nested-ctor-guards-{before,stage}-v60y, nested-ctor-installed-v60y,
historical-closure-v60x-audit-v1.tsv,
historical-closure-v60y-audit-v1.tsv.
Compiler-only install-v60y/local.tar.gz SHA256:
be31a229eb93f38978c28c3ecc064ee7f28af5ee6b0694883a5083984bc36a56.
Installed cc1 SHA256:
b867d01bbfee3367c13d8351f63505ada1898457970c8277c3dfb6ed9e4a16e7.
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
No DAIMOS changes.
