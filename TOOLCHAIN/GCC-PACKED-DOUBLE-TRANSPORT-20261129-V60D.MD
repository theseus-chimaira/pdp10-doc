# GCC packed double physical transport (v60d)

GCC `bfa8899c` extends the packed reference recognizer and scalar
transport in gcc/expr.c to 72-bit DFmode fields in nonextended mode.
Transfer the two physical 36-bit words independently, preserving
D-format representation rather than interpreting the value as a
71-bit arithmetic integer. For continuous byte-addressed records,
both limbs retain the same residual bit coordinate. For word-addressed
records, use the physical word displacement and field position.
Assignment returns the DFmode register pair when its value is needed.
No new target runtime routine, fixed storage, ABI or archive change.

## Acceptance

Testkit `497ddeac` registers two independent regression programs:
`gcc-packed-double-words-v60d.c` and
`gcc-packed-double-continuous-v60d.c`. The former checks physical
word representation, neighboring fields, variable indices, indirect
access and assignment results. The latter checks continuous packed
record arrays and their neighbors. Both reproduce a failure with
v60c on PDP6 O2 and pass with v60d.

Original strct-pack-1.c: 44/44 PASS; new regressions: 88/88 PASS.
Separate 556-cell guard: 556 PASS (v60c: 512 PASS, 44 run_fail).
Installed compiler acceptance: 132/132 PASS. No regression in this
selection. The historical full sweep was not replaced or rerun.

Separately, testkit `4b29cf49` selects GNU99 for the two historical
C99 compile-only fixtures that require that language mode. Exact
replay: 8/8 PASS. No source or expected-result changes.

## Scope and evidence

No general claim for volatile packed fields, extended-section
DFmode accesses, native self-hosting or full-matrix acceptance.
No DAIMOS kernel changes.

Evidence under `$HOME/tmp/gcc-failure-audit-v60e.lckVueFD`:
`packed-stage-v60d-v2`, `packed-guards-v60d`,
`packed-installed-v60d`, `c99-replay-v60e`, `install-v60d`.
Compiler-only install-v60d/local.tar.gz SHA256:
`0f9f6bd46d96ad0d05729753d4f42269f63d2d4e6e510d0cabc89576cda7dd3a`.
Installed cc1 SHA256:
`ddf58acee203b8d8988d31600d07137d86e93ebe4af83cbaa278c18dc71d373b`.
