# PDP-6 GCC Boolean memory and both-destination semantics v256

## Scope and evidence

Private compiler v252, retained V8 DAS, v255 semantic ledger.
Close 28 bounded SI word-memory alternatives: 21 B and seven M.
For each exact MD definition, bind tied operands to old AC and old
memory values. Compare the four independent Boolean input-bit
combinations and all RTL SET destinations with the independent
architectural Boolean function and destination table. For PARALLEL,
all inputs and effective addresses refer to the preinstruction state.
112 truth-table cases. No scratch registers. Address formation and
operand fetch precede result update even when AC and index coincide.

1120 actual strict recognizer/constraint/printer cases across base
and PDP6, native71 and raw72. Ordinary and volatile MEM, direct
and nonzero index, including destination/index identity and signed
18-bit displacement. Independently decode all assembled words.
7000 positive fixture cases on each of AAP and SIMH (14000 model
result checks), 336 simulator runs including 112 deliberate wrong
result controls. Check all ACs, SP, target and adjacent memory.
The target address is ordinary core memory, not an AC alias or an
indirect-address chain; no claim for arbitrary I/O, flags or traps.

184 AAP observer runs including the 16 natural producer cells.
The 7056 synthetic marked intervals each contain exactly one
combined core read/write request at the original effective address.
For SETCAB the Boolean result does not depend on old memory, but
the hardware still requests the combined core cycle. This is not
a second independent C load. The observer derives from the exact
v202a read-only request-pulse instrumented CPU sources; two local
builds have independently bound binary hashes and identical model
identity. Timing is not qualified by counting requests.

## Volatile C producer boundary

Fixture tests/semantic/regression/gcc-pdp6-boolean-volatile-v256.c,
16 configurations, native71/raw72, base/PDP6, O0/O1/O2/Os.
32 guest outcomes and 224 marked C intervals, all matching:
11 read-modify-write expressions, each a separate read and write;
one pure store with only a write; one RMW followed by a separate
reread; and two independent reads. All final values and guard
words pass. Sixteen deliberately deleted-read traces reject.

The annotated natural corpus does not witness the B patterns.
These tests establish the access contract for the bounded C
producer fixture, not permission to combine separate volatile
source references or general proof of B-pattern lowering.

## Final consolidation

Initial tests completed before DevSpace connection failure.
Both reports and sources survived; no simulator reruns required.
Current final audit replays exact RTL truth tables, strict printer
logs/word encodings, regenerated guest oracle sources, independent
linked-image/map replay, guest logs and core request traces.
Checks compiler, generated tables, retained archives/tools, sources,
observer identity and manifest ancestry. Five new negative controls
(omitted/duplicate group, false closure, changed Boolean operation,
extra RMW read) reject. Two final audits byte-identical.
The producer test retains its original unused --observer argument
to preserve the executed script identity; it constructs its own
qualified observer. No compiler defect or repair in this checkpoint.

45/283 original semantic groups, 45/285 current paths reviewed.
238 groups / 240 paths remain. All 379 static candidate witnesses
remain current. 121 dynamic and 104 lowering roots, timing,
live DAS/KCC reconciliation and G6/G7 remain open.
Next: remaining Boolean register/immediate forms and halfword
semantics, keeping memory/volatile and multiword contracts separate.

Work: /home/theseus/tmp/gcc-boolean-v256.gZoM8oKL.
Manifest: PDP6-GCC-SEMANTIC-LEDGER-FINAL-20261207-V256.json.
SHA256: 6715d860cfe25e12d1789e8e0201f4f1eff315fa7bff7f7fb77cadc5d877bbb1.
Three tools registered; three reports published.
source_complete=false, deployment_ready=false.
No installation or commit by this checkpoint.
