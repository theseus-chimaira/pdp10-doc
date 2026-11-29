# Native KCC v64v: compact backend bootstrap runtime

Compiler 863abb7, parent 49070a6. DAIMOS-testkit 9f5873f.

KGEN and KOPT link a private shared runtime variant compiled from
runtime/daimos-bootstrap.c. Both use exactly two file streams
(binary input and binary or packed ASCII7 output), plus the three
console handles. Omit source-text input decoding, seeking, pushback,
unused console convenience functions and time routines. Retain bulk
read, output buffering, existing formatting and console diagnostics.
Share the parser's counted allocation of argument strings instead of
the full runtime's fixed worst-case array. The full preprocessor
runtime and the parser variant retain their existing contracts.
No KIR, KPT or KPCODED version change.

| Phase | v64u | v64v | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 65423 | 64417 | -1006 |
| KOPT | 29416 | 28410 | -1006 |
| Total distinct images | 190712 | 188700 | -2012 |

Image plus BSS in 36-bit words. KGEN has 1119 words of static
headroom within 64K and requires another 2977 words removed
for 60K, or 7073 for 56K. The argument allocation is proportional
to the actual command line. Peak runtime RAM and execution
speed remain unmeasured.

Native full and specialized backend runtime passed the same
PDP-6 simultaneous binary I/O, bulk read, packed ASCII7 output,
counted argument and formatting fixture. Backend rejects text
input. The existing full/parser runtime fixture also passed
for both variants. All 80 integrated/split compiler comparisons
and native links passed. Native runtime fixtures use mocked
DAIMOS I/O syscalls, not a complete native compile under DAIMOS.

Evidence HOME/tmp/kcc-backend-runtime-v64v.SfynAL
(native.log, test.log, parser-runtime.log, phase.log, stage.log,
local.tar.gz).
Archive SHA256:
5006750eed2f0e425298a300b6a7d69fc39aa18e02831eeb04a369bb84fef853.
Installed matched development bootstrap into PDP10_PREFIX.
All five DXRs matched staged files and passed dxrcheck.
Rollback HOME/tmp/kcc-bootstrap-before-v64v.1Gyfwh/local.tar.gz.
The backend object is installed separately, not a general libc
replacement.
