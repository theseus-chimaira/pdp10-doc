# GCC switch entry into variably modified scopes (v1)

Status: verified compiler frontend correction, 2026-11-30.

The GCC 3.2 C frontend accepted a case label after a VLA declaration
inside a switch body. The tree-based `do_case` / `c_add_case_label`
path bypassed the older RTL `pushcase` scope-entry check. A dispatch
could consequently skip the declaration and its runtime size setup.
ISO C99 6.8.4.2 requires the entire switch to be within the scope of
any variably modified identifier whose scope contains an associated
case or default label.

`gcc/c-decl.c` now tracks a declaration serial per active lexical
binding level. Only named local variable and typedef declarations
with variably modified types advance the serial. Type inspection
follows derived types, including pointers to variable-length arrays.
Popping a scope removes its serial from the active chain; reused
binding levels are cleared. `gcc/c-tree.h` declares the two scope
query functions. `gcc/c-typeck.c` records a snapshot and the owning
function in each active switch. A case, default or GNU case range
entering a newer active variably modified scope is rejected with a
source-located diagnostic. Nested functions cannot borrow an outer
function's switch. Legal switches wholly within a VLA scope and
labels following an already closed scope are unaffected.

No PDP-10 backend, target ABI, VLA allocator or runtime change.
The added state is compiler-host bookkeeping only, not target RAM.

## Validation

- All 16 historical GCC policy failures reproduced with the original
  compiler and passed with the installed corrected compiler.
- Registered `pdp10-testkit/tools/test-gcc-vla-switch-v1.py` covers
  four CPUs, O0/O1/O2/Os, GNU89 and GNU99: 256 legal compilations
  and 352 invalid compilations. Old: 352 failures; new: 608/608 PASS.
- Six existing VLA/scope/goto/static test sources: 108/108 PASS
  both before and after the change, with all 76 emitted assembly
  files byte-identical.
- Original matrix and negative source are unchanged. No KCC changes.

Installed cc1 SHA256:
`2cf25d9cdcf75ac6a3a475cdd2d9b55baf0fffe0f85888d3f53e2975a3c9010d`.
Previous cc1 SHA256:
`06d8e0b91a310f4cce0c2375eed841e886d17ae37386c8aeb1a8af8d2fd23386`.
The previous executable is retained in the evidence directory.

Evidence: `$HOME/tmp/gcc-vla-switch-v1.7CQPfQp8/`.
Exact transition manifest:
`pdp10-testkit/manifests/PDP10-GCC-POLICY-REPLAY-20261130-v1.tsv`.
No full compiler matrix or unrelated runtime cohort was replayed.
