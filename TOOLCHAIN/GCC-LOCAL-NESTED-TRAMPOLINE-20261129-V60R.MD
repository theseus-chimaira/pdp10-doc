# GCC v60r: preserve AC14 across local nested callbacks

GCC `da5d1847`; testkit `e406ffad`; parent GCC v60q.

The local two-word nested-function trampoline previously replaced AC14
with the static chain before the callee could preserve AC14. Ordinary
indirect callers rely on AC14 being callee-saved. This broke optimized
callers that kept live loop indices or other values in AC14.

The local trampoline now loads AC0 and enters at function+1. The direct
entry transfers AC14 to AC0 in one instruction, maintaining the direct
nested-call convention. The common prologue saves the incoming AC14 in
its ordinary register-save slot before transferring the chain from AC0,
and before block saves or return-address relocation can reuse AC0.
Register block saves skip that already saved slot; the normal epilogue
restores it. The direct-entry instruction must precede the RTL prologue.
No register is globally reserved, the trampoline remains two words, and
no additional persistent data or unconditional chain save slot is needed.
Nested entries can require additional instructions and split block saves.

Early candidates incorrectly forced a save for unused context and caused
flow ICEs. The accepted version uses the existing AC14 save decision and
marks an unused chain transfer as potentially dead. Extended addressing
is unchanged and not covered by this acceptance. Heavy nested variadic
prologues and arbitrary nesting depths are not exhaustively tested.

Exact 208-cell replay: 123 PASS / 85 run_fail before, 175 PASS / 33
run_fail after. Captured-sum regression recovers 8, nestfunc-2.c 22,
nestfunc-3.c 22. Remaining 33 failures are unchanged nestfunc-4.c deep
recursion failures. The historical nestfunc-3 fixture has signed-overflow
concerns; the independent defined-arithmetic captured-sum and callback
oracles are the stronger correctness evidence. All 328 separate ABI and
stack-frame guard cells remain PASS. No new failure keys.
Independent assembly caller checks AC14 preservation, seven arguments,
direct nested calls, separate captures and unused context. Before: 0/16
with exact sentinel failure; accepted candidate and installed: 16/16.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h,
nested-before-v60r, nested-stage3-v60r, nested-guards-{before,stage}-v60r,
nested-abi-{before2,stage3,installed}-v60r.log.
Installed compiler-only install-v60r/local.tar.gz SHA256:
89afd8b8fd8b00c6e808815b0aadef2755d93659abdcc399a55895f6e8e4984a
cc1 SHA256:
c91cc8b38df724e452b9fcb580f1aa016ae0f051dd03c6df7293bcc1ab7f0663
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77
No DAIMOS changes or whole-matrix rerun claimed.
