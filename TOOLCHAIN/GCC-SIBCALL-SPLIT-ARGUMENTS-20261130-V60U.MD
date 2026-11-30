# GCC v60u: physical sibling-call argument ownership

Compiler `5c31c152`, testkit `f90cabe9`, parent v60t.

The eleven O2 failures of upstream wide-int/20020404-1.c were caused
by sibling-call placement, not 71-bit arithmetic. A split DImode
incoming parameter has one private register home. The prologue moves
the return word upward to make that home contiguous with the caller's
stack part. The ordinary incoming argument pointer then describes the
homed parameter image, not the physical entry argument block. The old
sibling path wrote the outgoing stack words one word too high; its
zero offset argument could overwrite the original return word, later
restored by the epilogue instead of delivered to the callee.

SIBCALL_PRIVATE_ARG_SIZE describes this extra area in C storage units.
Exclude it from the caller-owned capacity test, displace both outgoing
argument and slot offsets in the sibling expansion, and restore the
unshifted offsets before constructing the normal-call alternative.
The overlap bitmap includes the displacement and uses C units, not
native word offsets. BLKmode references use their known extent or a
conservative unknown-size test; register-argument loads are also
checked for overlap with earlier stores. The existing normal call is
selected when there is insufficient caller-owned space or a sequence
cannot safely reuse it. No global tail-call disable, ABI change,
additional target runtime function, or mandatory frame allocation.

Independent regression gcc-split-sibcall-v60u.c covers full and split
outgoing wide arguments, insufficient physical incoming space, and
reordered register/stack arguments. Both original and regression
44-cell runs were 33 PASS / 11 run_fail before and 44 PASS after.
The separate code-generation oracle checks four native CPUs at O2:
three safe forwarding functions must use JRST, while the growing
signature must use PUSHJ. Before 8/16, after 16/16. In particular,
the old forward_split emitted a corrupt tail transfer, and old
forward_full/forward_overlap missed valid tail transfers. Not every
possible overlapping or extended-section argument layout is tested.

Guard comparison: 1240 exact cells, identical per-cell outcomes:
1080 PASS, 72 compile_only, 88 pre-existing run_fail on each version.
No test exclusions or changes to original upstream sources.

Next group: all twelve original wide-shifted-accumulator-v1 failures
reproduce. Initial assembly evidence points to the 71-bit low-limb
carry handling in adddi3_71_no_dadd (JCRY0 instead of the carry into
the redundant sign position). Verify signed normalization and hardware
flag semantics before any arithmetic repair. No arithmetic change here.

Evidence $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
sibcall-rtl-v60u, sibcall-probe-v60u, sibcall-asm-v60u,
sibcall-original-before-v60u, sibcall-oracle-before-v60u,
sibcall-{stage,installed}-v60u, sibcall-guards-{before,stage}-v60u,
sibcall-codegen-{before,stage,installed}-v60u.log, replay-12-before-v60v.
Compiler-only install-v60u/local.tar.gz SHA256:
de27bcfa38f3529cedf33d3b8ac43b62c894064073b1f34e97706288fa4f067f.
Installed cc1 SHA256:
0c9d851010a80cc82b25b7f74f9569b1ddb061325726faff4832c75c1a6c3104.
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
No DAIMOS kernel changes or full-matrix sweep.
