# DSH: syscall selection and compact node experiments (v24)

## Implementation

DSH selects its syscall veneer subset at build time from the authoritative
libc/syscall.s using syscall-select-v1.awk. The selector checks the source
layout, declarations, unique labels and termination by POPJ; unknown or
duplicate requested names and invalid source forms are rejected. The
selected instruction sequences are unchanged. The explicit shared profile
contains 20 of 50 veneers, including the conservative GETCWD entry (not
referenced by the current GCC DSH objects). The separate unused mkdir
helper object is no longer linked. The compiler-generated references in
both profiles and the overlay loader/stages are covered; missing selected
symbols cause link errors. This is a DSH build-time profile, not a general
linker dead-code elimination implementation. All other programs retain
the full assembly and helpers. No syscall ABI, kernel, shell grammar,
resource limit or overlay load changes.

## Compact AST experiments

Three private C bitfield builds were compared against v23 with the same
GCC v248. The native object allocation arithmetic confirms node sizes
of 5, 4 and 7 words respectively, versus the original 9. The 4-word
variant fits all scalar control fields into one word by using a 5-bit
NONE sentinel and moving the substitution index to bit 4. The other
variants pack two words of scalar fields or just the child indices.
All use a local child index for function cloning instead of taking the
address of a bitfield. Build/link feasibility is established, not
semantic equivalence or native bitfield correctness qualification.

| Variant | Node words | Monolithic initial | Parser payload | Resident overlay image delta | Minimum extra overlay capacity |
|---|---:|---:|---:|---:|---:|
| v23 | 9 | 12441 | 2120 | 0 | 0 |
| Two scalar words | 5 | 12594 | 2193 | +80 | +73 |
| One scalar word | 4 | 12488 | 2132 | +35 | +12 |
| Links only | 7 | 12508 | 2145 | +42 | +25 |

The trial windows were 2600/2240/2240 rather than the minimum capacity.
Even at exact minimum windows, two-word and links-only variants cost
more permanent storage than they save on a full 16-node temporary AST.
One-word packing can save net payload on dense ASTs or with stored
functions, but adds 47 permanent words before heap, loses on small
commands, and no whole-process peak reduction was established. None
was retained; all source changes to the node format were restored.
The underlying packing idea remains valid and is worth reassessing with
native compact execution rather than assuming C bitfields are optimal.
No compiler fault was established by these size experiments.

## Accepted GCC v248 builds

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v23 minimal monolithic | 025207 | 001002 | 12441 |
| v24 minimal monolithic | 025024 | 001002 | 12326 |
| v23 minimal overlay | 021413 | 005113 | 12646 |
| v24 minimal overlay | 021230 | 005113 | 12531 |
| v24 standard, all features | 027565 | 001023 | 13720 |

115 image words saved in each profile. BSS unchanged. Parser 2120,
startup 380, window 2120, bundle 2512 unchanged. Matched packer verification
passes. Rounded initial overlay extent 13312; PS sample 14336. Initial
12K deficit 243 words before dynamic demand. The v23 observed 15360-word
peak is historical; v24 was not instrumented for a fresh high-water
measurement. No new APR-page saving, speed claim or worst-case RAM proof.

## Verification

Host selection test compares all 50 original instruction bodies with
full selection and the 20 selected bodies with their exact originals.
Negative controls cover missing, duplicate and empty selections,
unknown labels and invalid terminal control flow. PASS. Final selector
validation hardening reproduces both monolithic DXR hashes. Prior
expansion, grammar, builtin, sparse-state, compact AST, packed RUN,
cleanup and fixed-limit host tests PASS. Standard GCC link PASS.
33/33 real DCS expansion and nested SOURCE/function probes PASS on the
private GCC v248 shell with accepted prebuilt 96K KCC kernel and DAS V14
artifacts. D6FS CLEAN. No new KCC compilation. Existing host possible
uninitialized pipeline PID warning remains. No new compiler/assembler
fault identified. Bytecode, full pipeline/root-I/O and full-GCC boot,
complete conformance, peak RAM and tape acceptance remain open. No
production installation or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-syscall-selection-20261207-v24.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh

Evidence under HOME/tmp:

    dsh-node-packing-v24.cpv0CN (three trial builds and accepted subset)
    edcore-dsh-live-v4-kcc-off.to9Zo7 (33/33)

Next: compact executable representation with direct native decoding,
reduce transient argv/RUN storage and measure matched process high-water.
Do not treat a small initial image as proof of the 12K runtime limit.
