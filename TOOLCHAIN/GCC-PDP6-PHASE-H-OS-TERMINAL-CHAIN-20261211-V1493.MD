# PDP-6 GCC Phase H: size terminal chain V1493

2026-12-11. V1486 retains V1476 and adds a late CFG size
rotation. RH18 had a redundant dispatch JRST in each of four
accessors. Diagnostic -freorder-blocks removes all four, but
global speed-driven reordering remains disabled for Os.

Use the existing CFG layout infrastructure for a terminal pair:
last block has explicit return with sole normal EXIT edge;
preceding block has sole fallthrough to return; its old physical
predecessor has no fallthrough. Find an earlier simple side-effect-
free unconditional jump with sole edge to the pair, prefer higher
frequency. Rotate pair immediately after that jump; no existing
fallthrough is broken. Reject abnormal/EH/complex edges and
computed/table jumps. Existing cleanup removes the adjacent JRST
and may simplify/invert subsequent conditional branches. No new
branch policy, no changes to register allocation or ABI. Target
feature guard limits default invocation to local Type166 Os.

48 focused cases pass. Both H1024 DAS modes pass,24 changed vs
V1476, -104 words/-1544618 ticks/0 stack, no absolute loss.
RH18 -4 each (four profiles), wide-grid -12 each, narrow-stack
-5 each, indirect record -2 each, fixed SC root -2 each, fixed
SC parameter -1 each. Assembly differences outside JRST and
labels consist only of condition inversion in indirect record and
narrow-stack cases. No new physical access claim. G462 exact
assembly bytes, retain V1482 cross-mode audit with identical
assembler hashes and V1492 corpus rebinding.

Cumulative vs production V1454: -292 words, -8145414 no-fold
/-8141414 legacy ticks, unchanged stack. Actual Os8/256 from10
(strict36 from38), O2 160/256 (strict172), KCC26/814 unchanged.
Remaining Os: unaligned complex4x2 and dynamic scalar4x1.
V1486 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-OS-TERMINAL-CHAIN-20261211-V1493.json
SHA256 fbcf73e00dd08579952e99b335efea2420a235189ae25fcc928e8d8d3c2464d2.
