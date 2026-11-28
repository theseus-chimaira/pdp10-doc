# KCC v61w/v61x: parameter objects, VLA entry and phase ownership

## Accepted changes

KCC 5236697 (v61w) distinguishes declared old-style parameter objects
from default-promoted incoming ABI slots. Only differing types receive
a private promoted incoming symbol and a declared-type automatic object
initialized at entry. Hidden prototypes describe promoted ABI types.
Ordinary parameters keep their existing calling convention.

Array parameter adjustment preserves the original outer VLA bound
temporarily until entry statements are constructed. Evaluate its effects
without reserving a frame word for its discarded value. Evaluate remaining
VLA bounds through pointer and array types; retain needed dimensions for
stride and sizeof. Prototype-only declarations do not execute bounds.
The first-call lifetime analysis now checks the sibling suffix when
descending into an initial nested statement list.

Double-to-single conversion shares the guard/sticky/ties-to-even path
on PDP-6, KA10, KI10 and KS10, using the appropriate pair negation.

KCC d2d5f81 (v61x) fixes two split-phase defects found during verification.
KGEN no longer links parser-only automatic-object materialization code.
The KIR reader restores exact canonical built-in types from the generator's
type table, rather than retaining separately allocated equivalents.
Matching includes type specifier, flags, size, bytes and null subtype.
Shared types are not overwritten or freed by graph fixup/cleanup.
Qualified or noncanonical types remain graph-owned. No KIR format change.
The integrated binary is byte-identical with and without the phase changes.

## Verification

Focused baseline 18/110 passes; final 110/110. The original 950605-1.c
and 970217-1.c each pass all 22 configurations. New regression fixtures
cover parameter object identity/size/address/mutation, VLA entry effects,
and 120 independently computed raw D-format rounding cases per profile.
Existing hidden-prototype diagnostic checks: 320 passed.

| Cohort | Cells | Pass | Compile only | Run fail | Timeout | Policy fail | Compile fail |
|---|---:|---:|---:|---:|---:|---:|---:|
| Runtime v61v | 416 | 215 | 0 | 189 | 12 | 0 | 0 |
| Runtime v61w | 416 | 259 | 0 | 145 | 12 | 0 | 0 |
| Guard baseline | 1414 | 1240 | 36 | 136 | 0 | 2 | 0 |
| Guard v61w | 1414 | 1332 | 36 | 44 | 0 | 2 | 0 |
| Historical v61w | 1042 | 892 | 0 | 66 | 0 | 0 | 84 |

Exact failure identity comparison: runtime removed 44, guard removed 92
(includes new regression cells), historical unchanged; none added.
Remaining runtime manifest:
pdp10-testkit/manifests/PDP10-KCC-RUNTIME-REMAINING-20261128-v61w.tsv.

Three new fixtures compiled through host-built integrated KCC, KCPP/KCC1,
and KCPP/KPARSE/KGEN/KOPT in optimized/unoptimized modes. Integrated and
KCPP/KCC1 assembly identical; full phase assembly identical without
optimization. KPCODE2 exact 27-bit float transport also passed in both
modes. All six full-phase output programs executed successfully on PDP-6.
Full native phase self-hosting and broad phase replay not measured.
VLA fixture still emits two implicit pointer conversion warnings.

## Native footprint and installation

PDP-6 object text words, same compiler before and after v61w:

| Unit | Before | After | Delta |
|---|---:|---:|---:|
| ccdecl | 14262 | 14363 | +101 |
| ccgen1 | 4315 | 4310 | -5 |
| ccout | 7523 | 7447 | -76 |
| Total | 26100 | 26120 | +20 |

Data and BSS unchanged. Phase-only v61x footprint not measured.
A three-function entry probe shrinks from 53 words in the first
fully correct implementation to 20 words in the accepted version.
The outer-only increment bound generates ADDI and POPJ without a frame.
Converted old-style objects still require local storage; peak RAM and
execution timing have not been measured.

Installed integrated compiler in PDP10_PREFIX from local.tar.gz.
SHA256 cb83ee4b05fd38ac711c1793b9c630334b5518885ef4afc74d6158aab7524851.
Archive SHA256 68d318793e9a4bd19a2442371aa8a006fd4260f3d7719a310195abe6c75e3ef4.
Native phase executables were not installed.

Evidence: HOME/tmp/kcc-oldstyle-scope-v61w.u1OwtJ.
Tests: pdp10-testkit 7a81095c and a1e01a5f.
Remaining: block-scope extern shadowing (scope-1.c, scope-2.c), large
structure/null-member address test 991014-1.c (requires target-aware
analysis), other runtime failures and timeouts. No oracle changes or
scope repair included in this revision.
