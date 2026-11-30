# Shared exact-width codegen fixtures v61f

Parent testkit 4545ac56; testkit 3e3c920e. GCC remains a52f1321.

Eight codegen/kcc-ported fixtures were registered for both compilers but
used KCC-only type keywords or the C11 _Noreturn keyword. Seven now
use the existing support/common/pdp10-types.h exact-width typedefs;
the eighth retains _Noreturn on KCC and uses the equivalent GNU
noreturn attribute on GCC. No substitution of widened word types.
The shared typedefs promise value precision, not identical sizeof or
aggregate layouts between compilers. All original codegen directives,
expected diagnostics, matrix registrations and test operations remain
unchanged. No compiler or installed runtime changes.

## Verification

Fresh full registered replay of these eight sources, 182 exact cells:
- GCC: 128 compile_fail -> 128 PASS (codegen, not guest execution).
- KCC: 52 PASS -> 52 PASS; two pre-existing policy_fail unchanged
  (PDP-6 noopt adjbp-helper and gnu-packed-copy-stream-codegen).
- All 54 generated KCC assembly files byte-identical before/after.
- Original codegen directives compared verbatim; all identical.

Evidence under $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
shared-types-targets-v61f.txt, shared-types-before-v61f,
shared-types-stage-v61f. No installation archive required for test-only
source changes. Historical-closure audit historical-closure-v61f-audit-v1.tsv.

## Remaining compilation and linkage

Only 20 historical compilation cells remain. All 65 historical linker
failures now reach execution (62 PASS, three run_fail). Five remaining
source groups, four cells each:
- 980709-1.c: math.h and pow, including noninteger exponent.
- 990826-0.c: math.h and floor.
- gofast.c: stderr and fprintf.
- stdio-opt-1.c: FILE, stdout, fputs/fputc/fwrite.
- stdio-opt-3.c: FILE, stdout, fprintf.

The installed stdio.h is intentionally freestanding and buffered-only.
The v61e console backend can support a separate explicit standalone
output-stream interface for tests; it must not pretend to implement
arbitrary files or hosted I/O. Math requires real target implementations,
not declarations alone or input-specific results. These providers are
not implemented in v61f. Runtime-only compiler defects remain deferred.

Remaining historical cells by current category: 20 compile, zero link,
2418 runtime-related (436 confirmed, 1982 unreplayed), 17 policy, one
timeout; total 2456. 826 historical cells resolved or retired. These
counts are conservative historical tracking, not a fresh full sweep.
