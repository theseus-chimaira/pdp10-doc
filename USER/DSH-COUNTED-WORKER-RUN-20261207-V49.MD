# DSH counted worker RUN and active argv indices (V49)

V49 consolidates the executor's two previous RUN argument
representations. This dated report records its own matched test scope.
Current state: DSH.MD. Open DSH work: DAIMOS TODO_USERSPACE.MD.

## Implementation

Ordinary commands and both private shell-worker modes use one counted
argv interface. The worker path, identity and -S argument are fixed
SIXBIT values. The background-group worker uses one argv entry;
substitution uses three. The substitution record buffer first holds
the command and then receives output, because RUN synchronously copies
the command before returning. Normal external paths still pack directly
from the bounded dsh_s6 value. The short 48-word request, exact wide
allocation, 192-word maximum, descriptor map and failure-time STAT
distinction remain unchanged.

Plain counted argv records use the existing dsh_record_words and
dsh_record_copy primitives (native BLT). The builder never copies a
partial record past its capacity. Only bounded nonnegative character
counts use signed division, not arbitrary 36-bit operands. This permits
ordinary native signed division without a full-word unsigned dividend.

The argv index is initialized only for live slots. Insertion initializes
the new hole, alias expansion initializes all replacement holes, growth
relocates only the live prefix, and erase shortens that prefix. No
uninitialized inactive slot is read or exposed. Heap ownership and
failure atomicity are unchanged.

## Matched build comparison

Private GCC v260, same compiler and profiles as V46. Three trials:

| Trial | Chained minimal initial words |
|---|---:|
| V46 control | 12454 |
| V49 all counted paths | 12431 |
| V49 direct SIXBIT path | 12443 |
| V49 final (direct path + record copy + live indices + bounded division) | 12421 |

The first trial added a 21-word wrapper frame to normal command
launches. The final variant avoids that extra path-conversion buffer.
Executor TEXT 6290 -> 6253, DATA 0 -> 4, BSS 15 unchanged.
Linked minimal image 021771 -> 021730 octal, BSS 004235 unchanged.
Standard-111 initial 14048 -> 14015. Both initial savings are 33 words.
The local GCC frames for substitution and background group shrink
100 -> 48 and 54 -> 24 words; the shared worker helper adds eight
words on that path. These are local frame counts, not full call peaks.
Parser window 1980 and optional interactive window 426 unchanged.

## Acceptance

Source-linked host RUN checks pass all 4225 environment length pairs
per completion setting (3847 admissible), exact 192-word boundary,
short/wide requests, refusal, guard words and RUN failure release.
Both worker modes compared word for word with independently built
expected RUN records including path, argument list, environment and
descriptor map. Direct expansion tests poison the unused argv slots
and pass dense input, alias/glob, growth/relocation and failure
ownership. Compact AST/function ownership and group/FD rollback/BG
recency host fixtures pass. Existing possible-uninitialized pipeline
PID warning remains; no new compiler defect found.

| Guest fixture | Probes |
|---|---:|
| V42 KCC kernel, chained minimal | 120/120 |
| V42 GCC kernel, chained minimal | 120/120 |
| V44 standard-111 system, V49 standard | 139/139 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE/functions | 25/25 |

414/414 candidate probes plus 10/10 matched V46 wide control.
All six isolated filesystems CLEAN, orderly HALT, zero DCS stalls/drops.
TX bytes 27397 each minimal, 28212 standard, 985 each wide, 1772 nested.
The shell is GCC-built in both KCC/GCC system tests; reused matched
kernel/system fixtures, no fresh KCC shell build or kernel change.

| Observed metric | V46 | V49 |
|---|---:|---:|
| Wide BRK peak | 14088 | 14088 |
| Wide VM peak | 14336 | 14336 |
| Wide parent SP max | 12625 | 12624 |
| Nested BRK peak | 14040 | 14040 |
| Nested VM peak | 14336 | 14336 |
| Nested parent SP max | 13118 | 13112 |

Nested V46 comparison uses the retained V46 run. V49 has 200 words
remaining before the measured 13312 stack boundary (V46: 194).
Fresh matched wide worker user-instruction counts 61206 + 71287
versus 60758 + 70694: 1041 fewer, about 0.79 percent. This is the
observer's counted user instructions in two worker lifetimes, not
whole-system elapsed time or a general throughput claim.
V34 no-reload oracle passes all three observed runs: parent startup
2828 words / 29 READ, workers 2394 words / 23 READ, no reload.

Evidence HOME/tmp/dsh-worker-run-v49.rSuDDB, including build,
path-s6, compact, standard and observer-v49; host logs and guest logs.
Guest directories under HOME/tmp:

    edcore-dsh-live-v4-kcc-off.zdEOZP
    edcore-dsh-live-v4-gcc-off.CAcgJ5
    edcore-dsh-live-v4-gcc-off.COR5Ol (V46 wide control)
    edcore-dsh-live-v4-gcc-off.x6fkdZ (V49 wide)
    edcore-dsh-live-v4-gcc-off.plqWlB (V49 nested)

    minimal DXR 78e88d3aac0c1c760cf55b0bb45313896d48aadd6c9995f6546e28c633840844
    DSHOVL02    3c9ee99f81dc0d0841aa327c4586fea9029551cacdebd1870bb31bd54ccb6905
    standard    f77ed914a7d493ff61088f6c10383ac289efcc08bbb3471ce3b8eef4ec29c20e

No installation or commit. V49 is the accepted incremental shell
candidate; full memory-pressure, tape integration and release gates
were not exercised by these fixtures.
