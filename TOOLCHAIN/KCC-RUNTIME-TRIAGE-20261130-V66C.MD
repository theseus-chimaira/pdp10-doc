# KCC v66c: historical runtime triage and offsetof repair

KCC 70bd446; PDP10-testkit c459c6d7; parent 8964532.
Branch kcc-repair-20261130-v65s. Runtime correctness now takes
precedence over policy optimization and static size reduction.

## Historical runtime cohort

All 132 original run_fail cells across six sources replayed on v66b
and v66c. Exact same failure keys, all 132 assemblies byte-identical.
The original source files and matrix rows are retained unchanged.
Twelve diagnostic executions on PDP-6, opt/noopt, replace only
the failure action with source line exit; device test additionally
observes the encoded argument.

| Source | Cells | First failed line | Classification |
| --- | ---: | ---: | --- |
| bf64-1.c | 22 | 36 | 64-bit signed-value oracle |
| 991118-1.c | 22 | 68 | 64-bit signed-value oracle |
| bf-sign-2.c | 22 | 57 | 32-bit promotion oracle |
| 991014-1.c | 22 | 46 | byte count compared to raw word pointer |
| 980526-2.c | 22 | 21 | 32-bit encoding and undefined signed shift |
| eeprof-1.c | 22 | 22 | missing instrumentation feature |

The 52/53-bit signed field ports retain original static/automatic
initializers, by-value structure arguments and returns, field
operations, and pad checks, using independently derived negative
decimal constants instead of 64-bit sign-extension patterns. The
promotion port retains the original member layout and adds upper
value tests, using the documented 36-bit signed int policy.
The device port retains the nine-register arithmetic expression
and nested callback path with defined unsigned arithmetic and
real filename pointer rather than an arbitrary integer-derived
pointer. Exact observed original device value is d15800078 hex,
not 15800078. The large-layout port retains the original
1073741568-element extent, checks exact C-byte size and offset
constants, and uses an actual representable object to distinguish
word pointer integer coordinates from char pointer differences.
Five ports: 110/110 executions. Eight existing target companion
sources: 150/150 executions. These establish target-correct
obligations, not 110 repaired compiler miscompilations or raw passes.

eeprof requires GCC-style -finstrument-functions and the
no_instrument_function attribute. The original no-extra-flags
matrix is not a valid profiling test even for GCC; GCC has a
separate registered instrumentation suite. KCC rejects the
instrumentation option (unknown -f); historical function profiler
options are not equivalent, and native DAIMOS excludes them.
No new profiling subsystem was added just to pass the fixture.
Retain all 22 unresolved original cells; feature scope requires
a separate decision.

## Standard header defect and implementation

The large-layout port exposed missing offsetof in installed
self/include/stddef.h (22/22 compile_fail on v66b). Expose the
existing _KCC_offsetof operator as the standard macro and repair
its incomplete simple-struct-only parser. Resolve complete
structure/union member identities, nested dot selectors and
constant array indices, using exact C-byte strides. Decode packed
offsets through the existing stmtpackedbit helper, accumulate
sub-byte phase until final selection. Reject bitfields and final
non-C-byte-aligned selections. Check size_t range using unsigned
36-bit arithmetic, and avoid multiplying large word offsets by
36 before conversion to bytes. Preserve wide constant indices
that fit size_t. Reject malformed or nonconstant designators.
No KIR/KPCODE record format or permanent allocation change.

New member-designator fixture (22 execution profiles) exercises
ICE use, unions, nested arrays, wide indices, packed byte offsets,
and actual object pointer differences. 72 invalid designators
rejected with expected diagnostics. 16 actual split-pipeline
executions of both layout fixtures and 82 phase identities pass.
The initial focused split invocation incorrectly passed -I to
KPARSE; corrected KCPP-only include handling, final PASS.
392 policy guard replay: 244 pass, 148 fail, all assemblies
byte-identical to v66b, exact same failure identities.

## Size and installation

| Phase | Image | BSS | Total | Delta v66b |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31843 | 3464 | 35307 | 0 |
| KPARSE | 59556 | 3301 | 62857 | +583 |
| KGEN | 59306 | 1400 | 60706 | 0 |
| KOPT | 26064 | 3785 | 29849 | 0 |

All native images link/DXR validate. Full native execution and
dynamic RAM remain unverified. The parser increase is accepted
for correct standard header functionality; size optimization
remains suspended.

Historical raw ledger: 280 (132 runtime, 148 policy, zero
compilation/link/timeout). 110 runtime obligations now have
verified native ports; 22 profiling cells remain feature-dependent.
No raw failure reclassified as pass or unsupported. Unsupported
2008 unchanged. No full matrix replay. The remaining policy
audit stays suspended while runtime requirements are assessed.

Manifest:
pdp10-testkit/manifests/PDP10-KCC-RUNTIME-TRIAGE-20261130-v66c.tsv.
Evidence: $HOME/tmp/kcc-runtime-v66c.BwqfJ0kA/.
Archive install-v66c/local.tar.gz SHA256:
c8f7387d265d251516e28adac3c4ee76c7cc4a97b70dd5d76f6c34c1946f966d.
Compiler SHA256:
7e4945ef28b82585ca20c64a869869aeda34b83426ef7476d7f50ae571d34d6e.
stddef.h SHA256:
815fe5d08d50d0d348e14d0cf4e2f8157e16c4c95348b116e81499dfa90f116b.
Installed compiler and header only into isolated prefix-v66c;
shared v65q untouched.
