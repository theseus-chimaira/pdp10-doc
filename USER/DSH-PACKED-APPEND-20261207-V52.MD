# DSH direct packed SIXBIT append and record access (V52)

Source-matched incremental qualification, 2026-12-07.
Current state: DSH.MD. Open work: DAIMOS TODO_USERSPACE.MD.

## Implementation

The native dsh_s6_append_s6 and dsh_s6_append_record entries share
one leaf implementation. Source and destination are disjoint; the
destination is canonical (unused bits zero). The counted source may
carry token header metadata and contain up to 66 characters, as
returned by the text reader. The fixed buffer physically contains
eleven SIXBIT words. The destination limit remains 64 characters.
Overflow appends only the fitting prefix and returns -1, matching
the previous character-by-character behavior. Source padding is
ignored. Bounded signed IDIVI computes the destination word and
byte position once, then local six-bit byte pointers use ILDB/IDPB.
Only scratch AC0..AC7 are used, with no stack frame.

Both environment/positional argument representations use this
primitive; the portable reference uses typed members rather than
assuming native structure layout on the host. The record getter
shares the existing native character extraction tail, validates
its index and masks the header to obtain the counted length.

Substitution output uses the packed append routine and pending
record separators. Once overflow is detected, the pipe is still
drained through EOF, closed and the worker waited for. Failure and
partial-prefix behavior are retained. The pipeline label directly
appends counted records. The background source emitter reads
substitution and literal redirection characters directly, without
materializing a fixed SIXBIT copy; the ordinary masked-word emitter
still unpacks its record. No language, resource limit, record ABI,
overlay layout or kernel change.

## Matched build and measurements

Private GCC v260, same profiles and system fixtures as V51.

| Component | V51 | V52 |
|---|---:|---:|
| Executor TEXT | 6199 | 6115 |
| Environment TEXT | 454 | 372 |
| Native SIXBIT TEXT | 244 | 285 |
| Chained minimal image (octal) | 021637 | 021442 |
| BSS (octal) | 004111 | 004111 |
| Initial chained minimal words | 12280 | 12155 |
| Initial standard-111 words | 13874 | 13749 |
| Local substitution frame | 48 | 40 |
| Local simple emitter frame | 17 | 4 |

Both profiles save 125 initial words; no BSS change. The 1896-word
parser window, 426-word optional window and 2310/2744-word startup
bundle volumes are unchanged.

## Acceptance

New testkit fixture daimos-dsh-packed-append-20261207-v52 checks
all 65 destination lengths and 67 source lengths (4355 pairs)
per entry point, all alignments, fitting prefixes and truncation,
source metadata/dirty padding, untouched destination words, source
record preservation, guard words and invalid input. Portable host,
actual native assembly with GCC and KCC caller ABIs all PASS.
Existing host grammar (21 emitter cases), expansion, RUN (4225
length pairs each profile), AST/function ownership and job-control
fixtures PASS. No compiler defect discovered.

| Candidate guest suite | Probes |
|---|---:|
| V42 KCC kernel, chained minimal | 120/120 |
| V42 GCC kernel, chained minimal | 120/120 |
| V44 system, standard-111 | 139/139 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE/functions | 25/25 |
| Focused substitution (including base probes) | 17/17 |
| Total | 431/431 |

Matched V51 wide control 10/10 and substitution control 17/17.
The additional substitution probe file contains 12 checks:
single output, failed/missing worker, overflow, unclosed syntax,
empty output, 64/65-character boundaries, multiple records at
exact limit/overflow, internal empty record and cleanup.
Both versions pass. All eight guest disks CLEAN, orderly HALT,
zero DCS stalls/drops. TX 27397 each minimal, 28212 standard,
985 each wide, 1772 nested, 1389 each substitution run.
All shells GCC-built; the native leaf fixture separately tests KCC
caller ABI. No fresh kernel, KCC-shell or actual-terminal FG suite.

| Observed parent metric | V51 | V52 |
|---|---:|---:|
| Wide BRK peak | 13064 | 13064 |
| Wide VM peak | 13312 | 13312 |
| Wide SP max | 11600 | 11600 |
| Nested BRK peak | 13016 | 13016 |
| Nested VM peak | 13312 | 13312 |
| Nested SP max | 12088 | 12088 |

V51 nested measurements retained, wide comparison fresh.
Stack reserve 200 words. The two matched wide worker user-instruction
counts are 57232+67169 -> 52006+61368 (11027 fewer, 8.86 percent).
Not whole-system elapsed-time evidence. Exact v34 no-reload oracle
passes all three observed sessions: parent 2744 words/28 READ,
workers 2310 words/22 READ. No further VM page reduction.

Evidence HOME/tmp/dsh-packed-append-v52.MCW4YT, native fixture
HOME/tmp/dsh-packed-append-v52.6yZQYg. Guest directories:

    edcore-dsh-live-v4-kcc-off.si81uy
    edcore-dsh-live-v4-gcc-off.ktRvyJ
    edcore-dsh-live-v4-gcc-on.cHGkjW
    edcore-dsh-live-v4-gcc-off.9ccJ4l (V51 wide control)
    edcore-dsh-live-v4-gcc-off.9OIijQ
    edcore-dsh-live-v4-gcc-off.Ovejn5
    edcore-dsh-live-v4-gcc-off.nRQftZ (V51 substitution control)
    edcore-dsh-live-v4-gcc-off.KeRFhN

    minimal DXR a8a7e3faa0d37579aea6c009f4f56f3e8ebebfbb9ec4a396266236a385ec755c
    DSHOVL02    de120ea34509e760c06ce8a5cb2e13f35eee5500e28b08d72b6fa950f0e463c4
    standard    6d31fc27c8d7a2e39de16e2c6b67d17a18b0d340057bd2bb25172c9bb0e1d06a

V52 accepted incremental candidate. No installation or commit.
Full pressure and DTFS/TSFS integration remain outside this scope.
