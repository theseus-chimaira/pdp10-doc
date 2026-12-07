# DSH compact worker transport and shared extents (V59/V60)

Private, source-matched experimental shells. V54 remains the
accepted production size baseline. The 10 KW initial target is
10240 words including stack and load origin.

## Implementation and validation

V59 removes the complete background source emitter. The existing
word pipe carries two header words (body length including word
zero and relocated root), then a contiguous relative-link subtree.
The private versioned -IR-V59 startup mode accepts exactly one
complete frame followed by EOF. Short reads/writes are handled
without assuming a transfer size. No new syscall, kernel interface,
public language, native pointer or machine code is transported.
The worker validates the complete frame before any evaluation.

The validator bounds length to 529 words (32*16+16+1), nodes to
16, records to 32, checks type/argc/flags, substitution shape,
required/optional links and CASE_ARM context, and validates every
record extent. Child intervals must be adjacent in the original
grammar allocation order. This excludes overlap, cycles, gaps,
out-of-body references and trailing payload without a bitmap.
The recursive node budget is consumed on entry. The standalone
codec is 358 native TEXT words, DATA/BSS zero, frame 16 words.
This is structural and memory-bound validation, not a proof of
all lexer canonicality or full contextual grammar equivalence.

The host differential reuses the V57 comparison: 165183 cases,
31770 successful parses, 58710 separately relocated subtrees.
All whole successful bodies and non-CASE_ARM root slices validate;
every truncation and invalid root is refused. Native GCC curated
matrix passes SIMH/AAP. Actual guest tests accept two valid streams
(one longer than an eight-word pipe transfer), reject nine malformed
streams: truncation, trailing word, bad root/length, aliased child,
cycle, invalid mask bits, CASE_ARM root and reserved header bit.
No malformed command marker is executed.

V59 originally evaluated the entire received tree under one active
node reservation. A thirteen-node LIST followed by a five-node
SOURCE demonstrated the regression (status 2, no expected output).
V60 validates the entire received frame, then executes top-level
LIST elements with their own active-node counts, as the former
source worker did at record boundaries. Compound children remain
whole. The exact previously failing foreground fixture passes.
V60 uses the same bounded extent traversal for function storage,
worker sending, receiving and record execution; the old separate
extent walker is removed. Stored functions use a combined length
and root word, so the shared checker can bound subsequent copies.

The -IR-V59 mode is an experimental reserved filename spelling.
The worker drains the transport to EOF before execution, unlike
the former source reader's interleaving with evaluation. Complete
compatibility of command stdin, former source emitter line limits,
and unusual quoting/record boundaries is not established by this
matrix. No public binary language or stable protocol commitment.

## Size and runtime

Matched private GCC v260, DAS and V54 controls. The control DXRs
match the previously accepted minimal and standard images.

| Component | V54 | V58 | V59 | V60 |
|---|---:|---:|---:|---:|
| Executor TEXT | 6029 | 6043 | 5870 | 5838 |
| Executor DATA | 4 | 4 | 7 | 7 |
| Executor BSS | 15 | 15 | 15 | 15 |
| Startup overlay TEXT | 405 | 405 | 422 | 422 |
| Parser TEXT | 1872 | 1977 | 1977 | 1977 |
| Parser window | 1875 | 1980 | 1980 | 1980 |
| Initial chained minimal words | 12025 | 12146 | 11986 | 11954 |
| Standard-111 initial words | 13619 | 13734 | 13592 | 13560 |

V60 linked initial net -71 vs V54, -192 vs V58, -32 vs V59.
The initial target deficit for this experimental candidate is
1714 words. V54 accepted deficit remains 1785. Both manifests
verify, rounded initial VM still 12288. No new page saving.

| Observed parent metric | V54 | V60 |
|---|---:|---:|
| Wide BRK peak | 13064 | 13106 |
| Wide VM peak | 13312 | 13312 |
| Wide SP max | 11595 | 11595 |
| Nested BRK peak | 13016 | 12901 |
| Nested VM peak | 13312 | 13312 |
| Nested SP max | 12088 | 12090 |
| Nested stack reserve | 200 | 198 |

V54 wide control fresh in this experiment; V54 nested evidence
retained. Two wide worker instruction counts sum 112652->113936
(+1284, 1.14 percent); not an elapsed-time comparison.
Observed compact background CASE worker: initial VM12288, peak
13312, SP11557; parent BRK12903, SP11732. No full-pressure bound.
Exact v34 startup-only I/O passes V54 wide and all three V60
observed sessions: parent2845 words/29 READ, workers2411/23.
Includes the actual compact background worker. Relative to V54
startup +122 words, +1 READ. No reload.

## Guest matrices

V59 regular minimal/standard, focused storage, valid/malformed
wire, and observed wide/nested suites pass; separate record budget
7/8 exposes the above regression. V59 is superseded, not accepted.

V60 repeats the full affected matrix:

| Candidate suite | Probes |
|---|---:|
| Minimal KCC kernel | 120/120 |
| Minimal GCC kernel | 120/120 |
| Standard-111 | 139/139 |
| Storage/redirections | 16/16 |
| Substitution | 17/17 |
| Wire and corrected record budget | 19/19 |
| Observed wide | 10/10 |
| Observed nested | 25/25 |
| Observed storage/background | 16/16 |
| Total | 482/482 |

Nine V60 disks CLEAN, orderly HALT. No new KCC shell build or
actual-terminal FG suite. Shells are GCC-built. Full pressure
and DTFS/TSFS integration remain outside this scope.

Separate background SOURCE stress (seven command list, SOURCE
three-command file) fails on both V54 and V59 after background
launch, at exact V42 GCC kernel PC 004366, the root-specific
critical-device fail-stop in kcore_critical_device_lost_v1515
(entry004363). SIMH exits before WAIT is completed. This is
a matched baseline reproduction, not evidence that V59 caused
the root I/O failure. The failed I/O origin is not diagnosed.
The successful foreground record-budget regression isolates the
shell issue without claiming a kernel fix. V60 did not rerun
the separate failing background stress. Keep the kernel gate open.

## Evidence

    daimos-testkit/tests/experiments/daimos-dsh-ir-wire-20261207-v59.h
    daimos-testkit/tests/experiments/daimos-dsh-ir-wire-20261207-v59.c
    daimos-testkit/tests/experiments/daimos-dsh-ir-wire-test-20261207-v59.c
    daimos-testkit/tests/experiments/daimos-dsh-ir-wire-20261207-v59.sh
    daimos-testkit/tests/experiments/daimos-dsh-ir-wire-files-20261207-v59.py
    daimos-testkit/tests/experiments/daimos-dsh-ir-worker-20261207-v59.py
    daimos-testkit/tests/experiments/daimos-dsh-ir-worker-20261207-v59.sh
    daimos-testkit/tests/experiments/daimos-dsh-ir-worker-20261207-v60.py
    daimos-testkit/tests/experiments/daimos-dsh-ir-worker-20261207-v60.sh
    daimos-testkit/probes/daimos-dsh-ir-wire-20261207-v59.txt
    daimos-testkit/probes/daimos-dsh-ir-record-budget-20261207-v59.txt
    daimos-testkit/probes/daimos-dsh-ir-bg-source-20261207-v59.txt

    HOME/tmp/dsh-ir-wire-v59.4LaAbv
    HOME/tmp/dsh-ir-wire-tests-v59.g0UBxv
    HOME/tmp/dsh-ir-worker-v59.sbojd4
    HOME/tmp/dsh-ir-worker-v60.xIdYpz

V60 guests:

    edcore-dsh-live-v4-kcc-off.JLqTHh
    edcore-dsh-live-v4-gcc-off.5WZvTQ
    edcore-dsh-live-v4-gcc-on.pGAHsm
    edcore-dsh-live-v4-gcc-off.eon8JW
    edcore-dsh-live-v4-gcc-off.T5rr1J
    edcore-dsh-live-v4-gcc-off.xvoKbG
    edcore-dsh-live-v4-gcc-off.8In24U
    edcore-dsh-live-v4-gcc-off.9tKeIU
    edcore-dsh-live-v4-gcc-off.LooQtF

Other retained runs:

    edcore-dsh-live-v4-gcc-off.B12y4O (V54 wide)
    edcore-dsh-live-v4-gcc-off.ABbEfj (V54 root HALT)
    edcore-dsh-live-v4-gcc-off.9KsrQb (V59 root HALT)
    edcore-dsh-live-v4-gcc-off.FCojhO (V59 record budget regression)

V60 SHA256:

    minimal DXR c1ee0dfd67e6ea496024c191c0384f9f5f0260a2db848c5294daa156aa9c4ddd
    DSHOVL02    7db3e7ab2120951a39b559918269f355518ac0f7e2e49e93adc2219b72e2475b
    standard    377c5236fa138c439c8b5866ab1ccab74c0208cbb0a2efbbaa6c9b9844749be8

Functional private architecture candidate and first demonstrated
net linked saving. V54 remains accepted pending full compatibility,
kernel gate and production integration. No production shell,
kernel/compiler source change, installation or commit.
