# DSH AST operand traversal and compact-layout experiments (V54)

Source-matched incremental qualification, 2026-12-07.
Current state: DSH.MD. Open work: DAIMOS TODO_USERSPACE.MD.

## Four-word trials

V53 was the control (matched private GCC v260). Three isolated
four-word native layouts were linked with a deliberately generous
2300-word experimental parser window. For comparison, normalize
each window to the linked parser length plus three spare words,
as in V53. These are size experiments, not semantic qualification.

| Layout | Resident image delta | Parser TEXT | Normalized initial delta |
|---|---:|---:|---:|
| V53 eight words | 0 | 1873 | 0 |
| Four-word scalar bitfields | +62 | 1905 | +94 |
| Reordered bitfields, shared clone destination | +47 | 1901 | +75 |
| Four-word typed child/redirect union | +48 | 1901 | +76 |

A four-word node saves four payload words. At the maximum
16 active plus eight stored nodes, this is at most 96 words.
The best trial adds 75 permanent words, so dense ASTs might
benefit, but ordinary small commands lose RAM. There is no
established runtime page reduction or native bitfield semantic
qualification. All three are rejected as production changes;
sources and linked objects are retained for further investigation.
No compiler defect was established.

## Accepted eight-word layout

Keep the original eight-word native stride, child indices, sentinel
and all fixed language limits. Represent the two child links and
type-dependent third operand as an actual contiguous array.
The third operand is SIMPLE flags or IF's third child.
Named indices distinguish these uses. A native compile-time stride
check prevents accidental layout changes.

The function-copy traversal computes the destination node once,
caches the argument count, and uses one loop for the two or three
child links. The third child is visited only for IF. Preflight and
copy preserve the original preorder, record ownership, failure
atomicity, and the separate argument/redirect copies. The source
and destination node arrays are disjoint.

| Component | V53 | V54 |
|---|---:|---:|
| Executor TEXT | 6058 | 6029 |
| Linked minimal image (octal) | 021321 | 021264 |
| Minimal BSS (octal) | 004065 | 004064 |
| Pinned parser TEXT | 1873 | 1872 |
| Parser window | 1876 | 1875 |
| Minimal initial words | 12055 | 12025 |
| Standard-111 initial words | 13649 | 13619 |
| Local function-copy frame | 11 | 13 |

Net 30 initial words saved, including one parser-window word.
The clone's local frame increases two words per recursion level.
No stack-reservation change. The actual manifest segment length
is the directory size, not the entry offset. Previous V51/V53
reports confused those fields: actual V50/V51/V53 parser TEXT is
1977/1893/1873, not 1921/1837/1817. The respective windows have
three spare words, not 59. The packer explicitly rejects overlay
BSS. This correction does not change any initial-image, VM or
load-volume measurement.

## Acceptance

Host compact-AST/function ownership fixture includes a new IF
three-child preorder copy with a SIMPLE redirection and flags,
source release and exact payload retention. Existing grammar,
RUN (4225 length pairs per profile), expansion and job-control
fixtures pass. Renewed V50/V54 parser differential covers 156186
cases (83860 parsed). Only the retained V50 source field spellings
are adapted to the same eight-word array layout; parser logic
remains unchanged. Renewed V52 expansion differential: 126016
cases PASS. Native in-place AST fixture passes GCC on SIMH/AAP
and portable host.

| Candidate guest suite | Probes |
|---|---:|
| V42 KCC kernel, chained minimal | 120/120 |
| V42 GCC kernel, chained minimal | 120/120 |
| V44 system, standard-111 | 139/139 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE/functions | 25/25 |
| Total | 414/414 |

Fresh matched V53 wide control 10/10. All six guest disks CLEAN
and orderly HALT, matching TX counts (27397 each minimal,
28212 standard, 985 each wide, 1772 nested) and empty output
queues. Logs do not independently expose stall/drop counters.
All shells GCC-built. No fresh native KCC shell build or separate
FG/substitution suite in V54.

| Observed parent metric | V53 | V54 |
|---|---:|---:|
| Wide BRK peak | 13064 | 13064 |
| Wide VM peak | 13312 | 13312 |
| Wide SP max | 11595 | 11595 |
| Nested BRK peak | 13016 | 13016 |
| Nested VM peak | 13312 | 13312 |
| Nested SP max | 12088 | 12088 |

Retained V53 nested measurement; fresh wide comparison.
Stack reserve remains 200 words. Matched wide worker user
instruction sum 112666 -> 112652 (-14), not meaningful timing
evidence. Exact v34 no-reload oracle passes all three observed
sessions: parent 2723 words/28 READ, workers 2289 words/22 READ.
No further VM page reduction.

The measured 13K peak is not an absolute bound. A hypothetical
full variable table with 64 64-character names and values has
64*(11+11+2)=1536 words of allocated payload/header space,
before fragmentation, optional pinned code and active scratch.
This is component arithmetic, not a measured full-pressure
result. Full pressure remains an acceptance task.

Evidence HOME/tmp/dsh-ast-layout-v54.j0M6r4 (retained V53 sources,
packed, packed-v2, typed, array, final, standard, observer-v54).
Native AST fixture HOME/tmp/dsh-inplace-ast-test-v22.Icrkid.
Guest directories:

    edcore-dsh-live-v4-kcc-off.3rpFE0
    edcore-dsh-live-v4-gcc-off.3Z0ZRU
    edcore-dsh-live-v4-gcc-on.mbAs14
    edcore-dsh-live-v4-gcc-off.4SThpM (V53 wide control)
    edcore-dsh-live-v4-gcc-off.AycTcq
    edcore-dsh-live-v4-gcc-off.Tqjp6Z

    minimal DXR 53a33f93a0414d3b84db6e86f9c85c280ea8c935e449cf4dd5a28c4b981dd548
    DSHOVL02    7e5727533d0e2e83153117719a0e66233e608a940bc1847a8aa894f422d78f25
    standard    ec8325e3f2ea9df7d777e9f0b542cb4334a7c4d2704c32bd125e8f1456beb87b

V54 accepted incremental candidate. No installation or commit.
Full pressure and DTFS/TSFS integration remain outside this scope.
