# DSH single compact IR execution: V58 experiment

V58 is a complete private experimental shell with one execution
representation. It is not accepted as a net memory optimization.
V54 remains the accepted baseline; the chained minimal initial
target is 10240 words including stack and load origin.

## Implementation

Integrate the V57 direct parser into the ordinary pinned overlay,
using a private parser request with the output extent and returned
root/length. The standard monolithic profile uses the same parser.
The trusted compact body uses relative child offsets modulo 1024.
No binary input or new syscall interface is introduced.

All structural execution, pipeline collection, function definitions
and calls, command expansion, redirections and source emission
consume the compact records. The existing expansion loop reads
inline records sequentially, with the redirect cursor passed to
the existing expanded-command path. There is no temporary AST
command view or fixed unexpanded argument index. The expanded
argv index is still necessary for alias/glob/RUN and is unchanged.

Function definition counts reachable nodes and finds the contiguous
subtree extent, then copies the exact slice without rebasing its
links. The first stored word is the relocated root offset, followed
by the copied slice and the counted function name. Existing name
lookup, active-call replacement refusal, slot count, aggregate
stored-node limit, positional view and return handling are retained.
The old function clone and node allocator are absent.

Parser output uses a separate bounded allocation, trimmed to exact
size after releasing the lexer arena. The old record compaction
and V56 lowering are absent. This does not yet solve all transient
parse pressure. Background groups still use the existing source
serializer adapted to inline records, and workers still parse
source. No alternate AST evaluator or fallback is linked.
No production DAIMOS source has been changed.

## Matched build and measurements

Private GCC v260, existing DAS and exact V54 source/build flags.
Fresh control images in both profiles match V54 byte for byte.
The final reproduction script independently rebuilds identical
candidate minimal DXR, bundle and standard DXR.

| Component | V54 | V58 |
|---|---:|---:|
| Executor TEXT | 6029 | 6043 |
| Executor DATA/BSS | 4/15 | 4/15 |
| Pinned parser TEXT | 1872 | 1977 |
| Parser window | 1875 | 1980 |
| Chained minimal image (octal) | 021264 | 021304 |
| BSS (octal) | 004064 | 004235 |
| Initial chained minimal words | 12025 | 12146 |
| Initial standard-111 words | 13619 | 13734 |
| Local argv expansion frame | 64 | 67 |
| Local SIMPLE executor frame | 64 | 66 |

The linked minimal image grows 16 words and the reserved parser
window grows 105, for +121 initial words. Compared with the
V56 dual-path experiment, the initial image shrinks 648 words.
Both overlay manifests verify. The initial rounded extent stays
12288 words. The previous V54 accepted deficit of 1785 words
to the 10 KW target remains; V58 itself is 1906 words above it.
An initial private relink failed because the dispatcher still
reserved the old window; recompiling that private object for
1980 words fixed the mismatch. No packer or compiler defect.

## Guest qualification

All experimental shells GCC-built; matched V42 KCC/GCC kernels,
V44 standard system and V40 private simulator. No new kernel,
native KCC shell build or separate actual-terminal FG suite.

| Candidate suite | Probes |
|---|---:|
| Minimal, KCC kernel | 120/120 |
| Minimal, GCC kernel | 120/120 |
| Standard-111 | 139/139 |
| Focused substitution | 17/17 |
| Focused IR storage and redirection | 16/16 |
| Observed wide RUN | 10/10 |
| Observed nested SOURCE/functions | 25/25 |
| Total | 447/447 |

Matched V54 controls: wide 10/10, storage 16/16. The storage
suite includes 11 new probes plus five base probes: relocated
IF/CASE/FOR function bodies, persistence across further parsing,
last redirect and sticky append, background CASE and WAIT.
All nine filesystems CLEAN and orderly HALT; output queues empty.
The logs do not independently expose stall/drop counters.

| Observed parent metric | V54 | V58 |
|---|---:|---:|
| Wide BRK peak | 13064 | 13106 |
| Wide VM peak | 13312 | 13312 |
| Wide SP max | 11595 | 11595 |
| Nested BRK peak | 13016 | 12901 |
| Nested VM peak | 13312 | 13312 |
| Nested SP max | 12088 | 12090 |
| Nested stack reserve | 200 | 198 |

V54 nested measurements retained, wide control fresh. Wide
dynamic demand above initial floor 776->818; nested BRK drops
115 words. Two matched wide worker user-instruction counts:
51646+61006 -> 52055+61452 (+855, about 0.76 percent).
No elapsed-time or full-pressure improvement asserted.
Exact V34 startup-only I/O passes all three observed sessions.
V58 parent 2828 words/29 READ, workers 2394 words/23 READ,
each 105 words and one READ more than V54, no reload.

V58 is a functional architecture checkpoint, not a smaller
accepted shell. Existing serializer and worker parsing remain;
the untrusted compact worker transport/validation design is
still outstanding. Full pressure and DTFS/TSFS integration
remain open. No installation or commit.

## Evidence

    daimos-testkit/tests/experiments/daimos-dsh-ir-integrate-20261207-v58.py
    daimos-testkit/tests/experiments/daimos-dsh-ir-integrate-20261207-v58.sh
    daimos-testkit/probes/daimos-dsh-ir-storage-20261207-v58.txt

    HOME/tmp/dsh-ir-integrate-v58.XQXM0i
    HOME/tmp/dsh-ir-integrated-v58.zcYtLw (independent reproduction)

    edcore-dsh-live-v4-kcc-off.60SzAu
    edcore-dsh-live-v4-gcc-off.HAl5Fn
    edcore-dsh-live-v4-gcc-on.2rfIdo
    edcore-dsh-live-v4-gcc-off.ulpELR
    edcore-dsh-live-v4-gcc-off.CQqmQC (V54 storage)
    edcore-dsh-live-v4-gcc-off.MIRepU
    edcore-dsh-live-v4-gcc-off.Z5Sz6j (V54 wide)
    edcore-dsh-live-v4-gcc-off.09mbtT
    edcore-dsh-live-v4-gcc-off.rKJo8n

    minimal DXR 9f9c99cf84f62f15fa482d5afa76811876ce2ad812f11dcdedda2589832e4ac1
    DSHOVL02    725e004c32e51215217bb6b88ff8b9055de4c5b01e8fef76d3f3f80690b7ce1b
    standard    c5d514be92bcee0035ef7721009ddee9e1f9bcaf091b19577c182ec74280ce57
