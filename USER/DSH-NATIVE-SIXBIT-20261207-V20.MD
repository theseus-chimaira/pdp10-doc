# DSH: native packed SIXBIT primitives (v20)

## Implementation

GCC DSH builds link dsh_s6_pdp6_v20.s and select DSH_NATIVE_S6 for
only the dsh_s6.c object. The portable C functions remain available
for host and non-GCC builds. The native implementation shares fixed
object clearing (overlapping BLT), bounded character addressing,
character extraction/insertion, counted-record transfers and mask
operations. The native ABI uses scratch AC1..AC7 and preserves
AC10..AC15. No change to public record layout or valid-input
semantics. The shared transfer routine copies actual used words,
then zero-pads the remaining capacity. Counted source length uses
the right half of the header, as before. Source/destination are
separate objects except self-copy of a fixed SIXBIT record.

The native routines reject negative/out-of-range indices before
signed IDIVI and guard malformed length where applicable. A valid
word still holds at most 64 characters, a line 180, and the mask
lanes 32 bits each. The quote metadata bit 35 remains untouched
by character mask operations. The C text comparison now advances
its character pointer rather than indexing repeatedly. These are
native size optimizations, not source-level bypasses for compiler
defects. No new overlay load, heap allocation, or kernel ABI.

## Matched GCC builds

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v19 minimal monolithic, GCC v236 | 025555 | 001002 | 12671 |
| v20 minimal monolithic, GCC v236/v248 | 025257 | 001002 | 12481 |
| v19 minimal overlay, GCC v236 | 021602 | 005303 | 12885 |
| v20 minimal overlay, GCC v236/v248 | 021302 | 005303 | 12693 |
| v20 standard, GCC v248, all features | 030020 | 001023 | 13875 |

The monolithic profile saves 190 image words and the overlay profile
saves 192; BSS is unchanged.
The standard v248 build is 189 words smaller than v19's v236
build (not a same-compiler standard comparison). Parser 2230,
startup 380, window 2240, bundle 2622 unchanged. The packer
verifies the matched pair. Rounded initial overlay extent 13312,
PS sample 14336 unchanged. Initial 12K deficit 405 words before
heap. No measured complete VM high-water or execution-speed
improvement. Fixed 1024-word stack remains unchanged.

The concurrent GCC v248 carry-overlap correction was reviewed.
Private v248 and v236 minimal builds produce byte-identical
monolithic DXR, overlay DXR and DSHOVL02. This demonstrates that
the changed compiler does not change this particular shell image;
it does not establish full compiler/runtime qualification. No
new compiler or assembler defect identified in these tests.

## Acceptance

The new target fixture checks lengths 0..64, each SIXBIT position,
expected packed words, all destination capacities 0..18, guard
words, padding, counted-header masking, self-copy, null/invalid
arguments, all 180 line positions, full token clearing, all
64x64 mask pairs, quote marker preservation and case-insensitive
C-text comparison. Both portable and native variants compiled
with GCC v236 pass under SIMH and AAP (four target runs). Prior
host packed output/text, expansion, grammar, packed RUN, builtin,
sparse state, AST, positional, startup, history and resource
contract tests PASS. Standard link PASS. The existing host
pipeline PID warning remains.

33/33 real-DCS v17 expansion probes PASS on the private GCC v248
v20 image: small/wide argv, aliases, wildcard expansion and limits,
substitution, nested function and SOURCE/SHIFT behavior, external
execution, PS and orderly HALT. D6FS CLEAN. Diagnostic guest uses
prebuilt 96K KCC kernel and accepted DAS V14 artifacts, not a
new KCC compilation. Pipeline/root-I/O, full-GCC boot, complete
conformance, actual VM/stack peak and DTFS/TSFS remain open.
No bytecode executor, installation, kernel change or commit.

Tests in daimos-testkit:

    tests/validation/daimos-dsh-native-s6-20261207-v20.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh

Evidence under HOME/tmp:

    dsh-native-s6-v20.M9BMhZ
    dsh-native-s6-test-v20.FqOjMi
    edcore-dsh-live-v4-kcc-off.4FG7UD

Next: reduce duplicated resident executor operations and evaluate
compact executable representation with actual peak-RAM measurements.
Keep the parser pinned and all frozen language/resource limits.
