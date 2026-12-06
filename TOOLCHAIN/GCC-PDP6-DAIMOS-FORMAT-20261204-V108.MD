# PDP-6 GCC DAIMOS formatter and console integration (F7.3, v108)

2026-12-04. F7.3 and F7 complete for the existing supported interfaces.
The DAIMOS native71 userspace library continues to expose its bounded
%.0f/%.0F formatter. The independent GCC console adapter v1 uses the
integer formatter v2, and the optional buffered formatter v3 supports
finite D-format output separately. Do not silently substitute one
interface for another or add another resident formatter.

## Correct the existing 36-bit conversion contract

DAIMOS/userland/libc/dformat-f0-v33.s previously limited the decoded
unbiased exponent to 35, although the documented rounded unsigned
magnitude can occupy all 36 bits. Raise the limit to 36. Replace the
rounding increment with AOJE to reject a carry out of the unsigned
word rather than returning a wrapped zero. Both signs retain the
original separate sign argument and ties-to-even policy. The calling
convention and stack use are unchanged. Object TEXT remains 95 words,
DATA and BSS zero; one additional relocation, not a resident word.
No common KCC library or compiler source change, no new precision
or printf conversion feature. Noncanonical D-format input is not
qualified by this test.

## Real DAIMOS guest verification

New daimos-testkit target test-daimos-float-libc-v107 builds actual
DAIMOS libc.a independently with KCC, GCC base and GCC PDP6, in fresh
private directories. Compile the client independently with each of
those choices. The nine external variadic caller/library combinations
and two existing GCC console adapter links run in a fresh, booted
256K PDP-6 DAIMOS image on the corrected Type166 SIMH. Verify actual
formatter and converter symbols in link maps and exact console output
with status zero. GCC clients perform runtime DF add, subtract,
multiply and divide before formatting; require the four actual libgcc
symbols in their link maps. Select the static native archive if either
GCC unit is explicitly PDP6; otherwise use the portable one. No runtime
CPU selection. All 11 final probes pass.

The exact raw operand witnesses cover ties-to-even at 2.5/3.5, both
signs of 2^35 and 2^36-1, overflow at +/- (2^36-0.5), 2^36, mixed
integer/string/promoted float arguments, zero-padding and unsupported
%.1f rejection. No cross-compiler va_list layout promise: external
variadic calls use the established native71 ABI. The assembler sprintf
entry and both compiled vsprintf variants interoperate in these cases.
The two console adapter guests retain their v2 integer behavior.

## Rebuild and limitations

Keep KCC and GCC native71 common representation and existing library
ownership. Do not infer raw72 DAIMOS OS support from freestanding raw72
library qualification. Use fresh build directories when changing the
compiler, target architecture or ABI. The three historical formatter
scripts now pass march=pdp6 to their libgcc query, matching compilation;
shell syntax checked, not individually rerun in this phase. Broader
legacy OS fixture migration, later-CPU and clean-toolchain acceptance
remain outside this focused check. No new library installation.

## Evidence

Private compiler prefix HOME/tmp/pdp6-task-f72-v105.XFlCniYq/prefix-v105.
Initial source/library builds and converter size comparison:
HOME/tmp/pdp6-task-f73-v106.OMasTKVg.
First real guest pass: HOME/tmp/daimos-float-libc-v107.4UMpjZ0g,
report-headless-v108.md and run-headless-v108/results.tsv, 11/11 PASS.
Initial SDL initialization stalled in the headless environment; using
SDL dummy video/audio drivers and isolated media resolved it, without
changing the guest. The expanded fixture initially failed nine probes
because a cleanup edit shortened raw octal constants (evidence
HOME/tmp/daimos-float-libc-v107.FeTVFygE). Restore exact constants
from the independent rational oracle, not the implementation.
Final expanded run HOME/tmp/daimos-float-libc-v107.kanK8hcd:
report.md, run/results.tsv, libgcc-v107.trace, link maps and build logs,
11/11 PASS including dynamic arithmetic and real console syscalls.

F7 complete. F8 compiler cost calibration, F9 final integration and
Task G remain open. No production installation, commits or pushes.
