# PDP-10 GCC 3.2 bootstrap experiment (v65c)

At user request, compile KCC v65b using installed GCC 3.2
(20020416 experimental), -Os -march=pdp6 -mcpu=pdp6,
-ffreestanding -fno-strict-aliasing -funsigned-char.
Use actual native 36-bit data paths instead of hosted LP64
paths, native GCC varargs, separately assembled arithmetic
overflow test, GCC-built DAIMOS libc and libgcc. Do not define
__COMPILER_KCC__ for GCC. The source experiment was isolated;
it is not accepted compiler source or installed bootstrap.

| Phase | KCC-built v65b | GCC experiment | Saving |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 26995 | 7957 |
| KPARSE | 61059 | 46592 | 14467 |
| KGEN | 61203 | 45797 | 15406 |
| KOPT | 28547 | 22534 | 6013 |
| Total distinct images | 185761 | 141918 | 43843 |

All four GCC DXRs linked and passed dxrcheck; these are initial
pre-diagnostic image+BSS sizes, not validated runtime figures.
The backend runtime mocked-I/O oracle passed both variants.
Full DAIMOS execution failed at KPT consumption. Standalone
GCC KCPP returned 0 and HEXDUMP showed a complete KPT stream,
but static and return tokens were emitted as identifiers rather
than cooked keyword IDs. GCC KPARSE also fails with an independent
host-generated KPT (Unexpected EOF). Replacing nonfatal error
reporting by fatal termination in the isolated reader stops the
diagnostic loop; it does not solve valid-input corruption.

Independently reproduced GCC static record padding: two-word
record containing pointer, char, short has correct sizeof but
emits a superfluous .space 1 after the initialized second word;
three-row array oracle returns 2. Testkit cf43f34,
tests/validation/gcc-kcc-bootstrap-v65c. Inspect varasm.c
output_constructor physical padding accounting; do not blindly
remove .space directives or change KCC record layouts to mask it.
Parser-side EOF and incorrect octal trace formatting are separate
observations, not established root causes. Trace formatting maps
octal digits 4..7 to 0..3, so raw printed values are unreliable.
No GCC source modification or compiler installation in this audit.
GCC worktree has pre-existing unrelated expr.c changes.

Evidence HOME/tmp/kcc-gcc-bootstrap-v65c.a8zYAR:
build-final.log, runtime-test.log, native-run/, diag-run/,
trace-run/, gold.kpt, gcc.kpt, record-padding-v65c.c/.s,
record-padding-guest.log, gcc-bootstrap-v65c-experiment.patch.
Experimental patch based on 26471a9, excludes trace instrumentation.
Do not install this candidate. Retain the verified v65a bootstrap.
