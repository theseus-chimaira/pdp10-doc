# DSH: packed RUN environment and shared scratch (v14)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Implementation

The RUN V2 environment encoder reads the existing two-word variable
metadata/payload descriptor directly. It concatenates the packed
SIXBIT name, equals sign and value at word granularity, including
unaligned boundaries and canonical zero padding. The C descriptor
constants match dsh_var_pdp6.s (seven-bit lengths, export flag).
The 102-character RUN record limit, 192-word shell RUN request
capacity, environment ordering and kernel ABI are unchanged.
Unexported variables are skipped without materializing either value.
SET listing uses its existing local name/value records instead of
separate global enumeration buffers.

The 18-word path scratch shares the 192-word RUN buffer. All path
operations and RUN consume their input synchronously; the path
argument itself is a separate SIXBIT record. No nested evaluation
occurs during request construction. The failure-only STAT check
can reuse the request buffer after RUN returns. This preserves the
126/127 distinction. PATH search copies a directory component directly
into the output path before appending the command, removing a
12-word intermediate stack record. SET, EXPORT, ALIAS and bare
assignments share a split helper while retaining their separate
empty-name and error policies. No extra heap or overlay reads.

## Matched GCC v236 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v13 minimal monolithic | 027230 | 001054 | 13524 |
| v14 minimal monolithic | 027214 | 001002 | 13470 |
| v13 minimal overlay | 023026 | 005615 | 13747 |
| v14 minimal overlay | 023012 | 005543 | 13693 |
| v14 standard, all interactive features | 031754 | 001023 | 14863 |

Each profile saves twelve image and 42 BSS words, 54 total.
The parser window remains 2400 words, the bundle 2775 words.
Initial rounded overlay extent remains 14336 words. The initial
12K deficit is 1405 words, excluding heap. PS samples 15360 logical
words. No measured peak reduction, physical residency or instruction
speed claim. Direct word packing removes character-by-character
reconstruction and duplicate materialization, but execution speed
has not been benchmarked.

## Verification

Host packed RUN fixture checks all 4225 pairs of lengths 0..64;
3847 accepted records and 378 overlong records. It compares all
payload characters and padding, exact request-buffer fit, one-word
overflow rejection, guard words, request header/FD mapping, export
selection, failure STAT and path joining. PASS. The length-zero
name cases exercise the encoder, not a change to variable-name
validity. Prior builtin, sparse-state, compact AST, positional,
startup and fixed-limit host tests PASS. Standard profile links.

The GCC-v236 overlay shell passes 26 real-DCS probes in the accepted
96K KCC diagnostic kernel with accepted DAS V14 artifacts. Tests cover
all six name/value packing alignments, empty exports, existing-value
export, SET listing, assignment syntax, aliases, PATH fallback,
explicit paths, 126/127 statuses, external execution, PS and orderly
HALT. Postflight D6FS CLEAN. No new KCC compilation. No new compiler
fault identified; installed GCC not requalified. Existing pipeline
and full-GCC boot failures, full language/job-control conformance,
peak memory and DTFS/TSFS I/O remain open. No new overlay transition,
kernel change, installation or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-run-packed-20261206-v14.sh
    tests/validation/daimos-dsh-run-packed-live-20261206-v14.sh

Evidence under HOME/tmp:

    dsh-run-packed-v14.2XNR92
    edcore-dsh-live-v4-kcc-off.hiOMCE

The RUN request capacity remains fixed because external command
execution needs it and removing it from BSS alone does not establish
an improvement in maximum memory demand.
