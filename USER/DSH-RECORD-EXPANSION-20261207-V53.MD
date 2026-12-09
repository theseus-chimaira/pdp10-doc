# DSH direct record expansion and sparse mask decoding (V53)

Source-matched incremental qualification, 2026-12-07.
Current state: DSH.MD. Open work: DAIMOS TODO_USERSPACE.MD.

## Implementation

Expansion and masked source emission borrow the original packed
record. Only the four sparse literal/quote mask lanes are decoded
into local storage. The new native dsh_record_masks primitive uses
the existing record layout and scratch ACs only; its portable
reference accesses typed mask members. It reads only present lanes,
writes zero for absent lanes and preserves the empty-quote marker.
The unused full-token unpack API and its implementations are removed.

Ordinary argv expansion, FOR and CASE share dsh_expand_record.
Value-only callers still ignore quote marks but honor literal
marks. The positional argument views and quote propagation,
including failure prefixes, remain unchanged. The capture worker
copies its already bounded, unmasked command record into the
existing buffer, removes the token-type header bits and reuses
the buffer for output after RUN. The header length and absence
of mask lanes are checked before copying. The parser joins
substitution words with the V52 packed append primitive rather
than extracting and appending each character through a fixed
temporary. No new language feature or representation.

## Matched build and measurements

Private GCC v260, same profiles and system fixtures as V52.

| Component | V52 | V53 |
|---|---:|---:|
| Executor TEXT | 6115 | 6058 |
| Environment TEXT | 372 | 368 |
| Native SIXBIT TEXT | 285 | 265 |
| Chained minimal image (octal) | 021442 | 021321 |
| BSS (octal) | 004111 | 004065 |
| Initial chained minimal words | 12155 | 12055 |
| Initial standard-111 words | 13749 | 13649 |
| Parser image | 1893 | 1873 |
| Parser window | 1896 | 1876 |
| Local argv expansion frame | 84 | 64 |
| Local environment expansion frame | 11 | 15 |

Net 100 initial words saved in both profiles: 80 linked resident
words and 20 parser-window words. The parser window retains three
spare words. Manifest relinks and final bundle verification pass.
The 426-word optional interactive window, 1024-word stack reserve
and language/resource limits remain unchanged. The primary bundle
is 2290 words, the combined file 2724 words.

## Acceptance

New host differential fixture compares the retained V52 evaluator
with V53: 126016 comparisons across both positional views and
value-only/quoted-output paths, all lengths, mask-lane patterns,
empty-quote marker, malformed variables, overflow and deterministic
mixed-token inputs. Return codes, full output buffers, partial
failure prefixes and propagated quote masks match; source records
remain unchanged. Existing bracketed/positional, expansion,
RUN (4225 length pairs per profile), compact AST/function,
job-control and grammar/emitter host fixtures pass. Renewed V50
lexer/parser differential: 156186 cases, 83860 parsed; identical
records, AST and error diagnostics. The migrated record fixture
checks all 1040 length/mask combinations, exact mask lanes,
counted text, guards and record copy. Portable host and native
GCC on SIMH/AAP pass. No fresh native KCC caller test of the
new mask-only entry or full KCC-shell build in this slice.
No compiler defect discovered.

| Candidate guest suite | Probes |
|---|---:|
| V42 KCC kernel, chained minimal | 120/120 |
| V42 GCC kernel, chained minimal | 120/120 |
| V44 system, standard-111 | 139/139 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE/functions | 25/25 |
| Focused substitution (including base probes) | 17/17 |
| Total | 431/431 |

Fresh matched V52 wide control 10/10. All seven guest disks
CLEAN, orderly HALT. TX totals 27397 each minimal, 28212 standard,
985 each wide, 1772 nested and 1389 substitution, identical to
the preceding V52 results. The output queues are empty at HALT.
The recorded simulator output does not independently expose
stall/drop counters in these runs; no stronger counter claim.
All guest shells GCC-built. No fresh kernel, actual-terminal
or separate FG-specific suite.

| Observed parent metric | V52 | V53 |
|---|---:|---:|
| Wide BRK peak | 13064 | 13064 |
| Wide VM peak | 13312 | 13312 |
| Wide SP max | 11600 | 11595 |
| Nested BRK peak | 13016 | 13016 |
| Nested VM peak | 13312 | 13312 |
| Nested SP max | 12088 | 12088 |

Nested V52 measurement retained, wide comparison fresh. The
nested stack reserve remains 200 words. The two matched wide
worker user-instruction counts are 52006+61368 -> 51653+61014
(-707, about 0.62 percent). Not whole-system elapsed-time evidence.
Exact v34 no-reload oracle passes all three observed sessions:
V53 parent 2724 words/28 READ, workers 2290 words/22 READ.
No further VM page reduction.

Evidence HOME/tmp/dsh-record-expand-v53.0hqdcw, including frozen
V52 source, build/direct/final/standard and observer-v53.
Guest directories under HOME/tmp:

    edcore-dsh-live-v4-kcc-off.ef4Dtv
    edcore-dsh-live-v4-gcc-off.i3sR2a
    edcore-dsh-live-v4-gcc-on.3cVgRw
    edcore-dsh-live-v4-gcc-off.in9EqV (V52 wide control)
    edcore-dsh-live-v4-gcc-off.FsX3h6
    edcore-dsh-live-v4-gcc-off.f1kME6
    edcore-dsh-live-v4-gcc-off.yWVR5E

    minimal DXR c067aa89523214c5b50f6b8dbd5bdfd3a232835bfadf2c841f16160c48078a2d
    DSHOVL02    6126ef4a29874891e10a71dbb8ff2ce75144a63ade1e34b59dd1b85570c4760c
    standard    bffb1e22d5110870c2e012000bc54ccfb33a1abc675857f6b836c54cc27387ef

V53 accepted incremental candidate. No installation or commit.
Full pressure and DTFS/TSFS integration remain outside this scope.
