# DSH for DTFS/TSFS: minimal profile and overlay design (v7)

The v8 experimental implementation of the actual DSHINIT/DSHPARSE
pair is documented in DSH-TAPE-OVERLAY-20261206-V8.MD. The design
requirements below remain binding; v7 implementation evidence is
historical.

## Binding design requirements

The target compiler is GCC. One shell source tree supports both the
standard profile (16K-word goal including editor) and the tape profile
(12K-word first goal, 8K-word ambitious goal). These budgets include
initialized code/data, BSS, stack, heap and reserved overlay windows;
measure rounded logical VM, physical residency and kernel-side costs
separately. No language feature or existing resource limit may be
removed or reduced to meet the tape budget. Preserve the full scripting
language, startup modes, variables, expansion, functions, control flow,
substitution, pipelines, redirection, SOURCE and job control.

The tape profile is selected explicitly with DSH_PROFILE=minimal in
the userland or boot-image build. All three interactive switches are zero:

    DSH_ENABLE_EDITOR=0
    DSH_ENABLE_HISTORY=0
    DSH_ENABLE_COMPLETION=0

The standard profile retains separately selectable switches. The tape
profile omits EDCORE link units, history implementation, completion
code, DSHCOMP helper and its private command index. Basic raw line input
retains append, erase-last, CR/LF, local Ctrl-C cancellation, Ctrl-D
and bounded SIXBIT input; TAB is a separator. Existing cooked foreground
job policy remains unchanged. Do not duplicate the shell interpreter.

## Required overlay organization

DSHINIT is a mandatory one-shot startup overlay: environment import,
initial state, argument decoding, startup mode and login preparation.
After it returns, its window is available for reuse. Resident startup
continuations execute login profiles and select the next phase. The
system profile can change HOME, so user-profile path resolution must
occur after executing it. No return address or retained pointer into
DSHINIT may survive overlay replacement. Independent system INIT and
LOGIN programs are outside this DSH split.

DSHPARSE contains lexer/parser and eventually compact bytecode emission.
Keep its loaded code as long as it is useful; do not reload on every
command. The resident DSHCORE owns shell state, bytecode evaluation,
variables, expansion, descriptors, process execution and status.
Once translated, loops and stored functions must execute without
overlay reads, except where explicitly dynamic source requires parsing.
The bytecode representation must preserve existing semantics and limits.
Editor/history may be optional modules of the standard profile; neither
is present in the tape profile. Completion is not a tape overlay.

Reuse the verified DAS fixed-address overlay contract and evolve it
into shared userland infrastructure rather than invent a private DSH
loader. Use one read-only, preferably contiguous bundle, stable resident
entry points, direct verified reads and an open descriptor. No writable
scratch or swap backing is required. Existing DAS loader retains one
loaded overlay and has a reserved BSS window; adaptive eviction or
returning a window to the heap is not yet implemented. In particular,
retaining one parser window is different from caching multiple overlays
and its RAM must be charged. Startup-to-parser replacement should
normally require only one load of each. Avoid recurring overlay
transitions between common evaluation operations.

On TSFS/DTFS measure logical READ_WORDS calls, bytes/words read, actual
media positioning/movement, overlay misses and elapsed/instruction
time, together with RAM. Require zero overlay reads inside already
compiled loops/functions and preserve all existing 115 shell conformance
tests. Neither a low static image count nor a disk-only test proves
tape-profile acceptance.

## First implementation stage

The shared feature policy lives in userland/dsh/dsh_features.mk and
the C defaults in dsh.h. The userland build omits editor objects when
disabled and selects optional completion packaging. Both boot and
userland build feature stamps invalidate old profile outputs; a
standard-to-minimal rebuild in the same directory matched a fresh
minimal DXR byte for byte. Boot make policy confirms empty DSHCOMP
build, root and command-index arguments in minimal mode.

Startup is isolated in dsh_init.c and dsh_init.h. The one-shot
dsh_start_prepare returns a caller-owned plan; it never enters the
parser/executor. main remains resident and dispatches -C, -S, script,
login and ordinary input after the initializer returns. Login profile
execution and HOME-dependent continuation remain resident for now.
The startup link unit is 396 TEXT words, zero DATA/BSS in the minimal
GCC object. This is an overlay-ready boundary, not a loaded overlay:
no actual window reuse or bytecode conversion is implemented yet.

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

## Verification and open defects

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
004545 (kcore_critical_device_lost_v1515 + 3). The cause has not been
classified; the remaining function/redefinition probes and clean
shutdown are not reached. The older function failure remains open.
This is not a full shell or tape acceptance. The independent full-GCC
boot failure is not retested here.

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
