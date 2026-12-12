# DSH tape profile: startup boundary (V7, 2026-12-06)

This report records the V7 profile selection, first startup split and
the diagnostic run at that revision. It is not the current shell
layout. Current design and measured state are in DSH_DESIGN.MD and
DSH.MD; all pending DSH work is maintained in DAIMOS TODO_USERSPACE.MD.

The frozen tape-profile contract uses the full shell language and
existing resource limits, with editor/history/completion disabled.
The RAM budgets include initialized code/data, BSS, stack, heap and
overlay windows. A disk-only run does not establish tape acceptance.
Physical or simulated tape-motion measurement is not a DSH acceptance
requirement (later project decision, 2026-12-07).

## First implementation stage

The shared feature policy lives in userland/dsh/dsh_features.mk and
the C defaults in dsh.h. The userland build omits editor objects when
disabled and selects optional completion packaging. Both boot and
userland build feature stamps invalidate old profile outputs; a
standard-to-minimal rebuild in the same directory matched a fresh
minimal DXR byte for byte. At V7, boot make policy excluded the then-existing DSHCOMP helper
and command index from minimal builds. V44 subsequently removed
DSHCOMP entirely.

Startup is isolated in dsh_init.c and dsh_init.h. The one-shot
dsh_start_prepare returns a caller-owned plan; it never enters the
parser/executor. main remains resident and dispatches -C, -S, script,
login and ordinary input after the initializer returns. Login profile
execution and HOME-dependent continuation remain resident for now.
The startup link unit is 396 TEXT words, zero DATA/BSS in the minimal
GCC object. This is an overlay-ready boundary, not a loaded overlay:
V7 did not yet implement actual window reuse or bytecode conversion.

Matched GCC v221 prefix (v220b compiler) builds:

| Profile | DXR image octal | BSS octal | Initial VM words |
|---|---:|---:|---:|
| Standard, history off | 031327 | 002111 | 15152 |
| Minimal | 027667 | 002111 | 14352 |

These counts include the 02020 octal stack/origin reservation, not
heap or eventual overlay overhead. Existing 16K initial gate and
036000 image gate are unchanged. Minimal saves 800 words compared
with the matched standard profile but is still 2064 words above 12K
before dynamic allocations. The earlier unseparated experimental
minimal build was 14287 words; the new startup boundary and common
feature code add 65 words. Actual overlay and interpreter shrinkage
must be measured rather than assuming the 396-word unit is all saved.

## V7 verification and diagnostic failures

New 12-case host startup/basic-input fixture passes; existing six-case
EDCORE input, history-cache, direct parser, bracketed expansion,
literal and resource contract checks pass. Both GCC links pass the
existing size gate. Minimal map has no EDCORE, completion or history
recall/add symbols. Boot recipe selection and profile switching pass.

The original indexed native aggregate-copy reproducer returns 2 on
both SIMH and AAP with the installed compiler; with private v221 it
returns 0 on both. No application workaround or compiler installation.
Compiler identities (cc1 SHA256):

    installed 58d7d66b6c749b31f87ebd2453e8f2d4f1c0f4735a30b360d3817fb8d21dd8e0
    v221      7c44cb77d3875906857462f7922366800730e5f903a3be7748da8a1d12f24f74

The minimal GCC shell ran in the existing accepted 96K KCC kernel
fixture (no new KCC compilation). Seven DCS probes pass: erase,
TAB separator, IF, FOR, CASE, -C and command substitution. The
pipeline probe then encounters the selected-root failure HALT at
004545 (kcore_critical_device_lost_v1515 + 3). The V7 run did not classify the cause or reach the remaining probes
and clean shutdown. This was not full shell or tape acceptance.
The full-GCC boot failure was not retested in V7. V9, V39, V40 and
V42 later repaired the function/pipeline/root-I/O and terminal
regressions; see the dated reports and DSH.MD.

Tests reside in daimos-testkit:

    tests/host/daimos-dsh-minimal-start-20261206-v7.sh
    tests/validation/daimos-gcc-dsh-aggregate-20261206-v7.sh
    tests/validation/daimos-dsh-minimal-live-20261206-v7.sh

Retained build and test evidence under HOME/tmp:

    dsh-minimal-start-v7.WTxSaG
    dsh-gcc-recheck-v221.NzOf7m
    edcore-dsh-live-v4-kcc-off.U4PLzf

The mixed diagnostic uses the accepted matched DAS V4 driver/bundle
because the old root fixture predates that bundle; no source or
production image was changed to evade a test failure. No compiler
installation, production installation or commit was performed.
