# Local pointer-to-integer representation (v60i)

GCC `0006e0ce` preserves the full materialized pointer word at a
runtime conversion to a 36-bit integer. The new RTL conversion is an
identity on the register bits, but not a symbolic relocation. It
coalesces to no instruction when input and result use the same AC.
Subsequent integer ADD/SUB operations can therefore carry or borrow
between halves instead of being folded into an RH18 relocation that
changes the byte-pointer selector. Absolute integer constants need no
materialization. Scope: local pointer representation only.

Testkit `f6c56341` adds gcc-pointer-integer-runtime-v60i.c, comparing
byte, halfword and word pointers converted to integers against volatile
reference words, including actual carry/borrow. The original volatile
short-offset regression failed three PDP-6 optimized cells on v60h;
all four original and all 44 new regression cells pass on v60i.
The old compiler failed 33 of the new cells at link time. Candidate
and installed acceptance: 48/48 PASS. Broad comparison, 836 cells:
676 PASS, 144 compile_only, 16 pre-existing run_fail on each version,
identical per-cell status. No ABI or runtime library changes.

This does not implement full-word symbolic integer initializers or
new relocation kinds. See KCC-EXTERNAL-VOID-20261128-V61P.MD and
DOBJ1-RELOCATION-BOUNDARY-KCC-INDEX-20261128-V61QRS.MD.

Evidence under $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
pointer-integer-before-v60i, pointer-integer-stage-v60i,
pointer-integer-guards-before-v60i, pointer-integer-guards-stage-v60i,
pointer-integer-installed-v60i, install-v60i.
Compiler-only local.tar.gz SHA256:
793a49b7a7366aa638c7aecdd32dbe59b57215b3ff3417e2388cd1fe5982bbe6
Installed cc1 SHA256:
b01f17253ba25db1f1db492a2440782b3c7647d49c7508db70e8af78579aea0a

## Four-cell harness corrections (v60j)

Testkit `26685864` explicitly selects ISO C99 for c99-scope-1.c,
matching its original language-mode oracle. Optional simulator
observations now require a public definition in the linker symbol
map; private `static got` remains verified by the unchanged program
itself. Required exit status and failure-ID assertions are untouched.
Host runner-accounting tests and exact 8-cell replay pass.
Evidence: harness-replay-v60j. No DAIMOS kernel changes.
