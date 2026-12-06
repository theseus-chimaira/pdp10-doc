# GCC PDP-6 DARC member framing (G3c3d2a, v162a)

## Correctness

Host DARC readers now validate the declared member count, complete
archive framing and stored length of each payload before extraction.
Selected index offsets must identify actual member boundaries.
Selected DOBJ consumption must equal its declared member length.
The resident reader performs equivalent framing checks by streaming
headers and reading payload endpoints, then checks the selected
DOBJ length. It retains no additional archive-sized table.

Host and resident writers preflight 18-bit member lengths and
indexed member offsets. v162a preserves large unindexed tails:
unindexed offsets need not fit an index field that is not emitted.
The resident framing scan skips name payloads by their encoded
length instead of retaining a second name buffer under lookup.
No change to the DARC1 on-disk format.

## Qualification

36 host archive cases, 22 old incorrect acceptances reproduced.
18 variants at zero and fixed base cover valid single and multiple
members, count mismatch, invalid/truncated/padded lengths, trailing
words, invalid selected index offsets and malformed unselected
member framing. Two host writer overflow controls and a positive
large unindexed-tail compatibility control pass.

72 resident candidate cases (18 fixed-base configurations, normal
and short reads, optimized/unoptimized PDP-6 builds). The old
resident subset reproduces both original v161 malformed count and
length acceptances in both read and build modes. This harness uses
mock word-file services, not a booted DAIMOS session.

All 20 shipped archives reconstructed byte-identically by DARC
from the actual 263 member instances. Five integrated host tools
rebuild identically. Prior paired UUO, PURE, WORD36, LH18, fold,
absolute-map, DXR limits, DOBJ1/2/3, driver, integration, and XIP
replays pass. Both archive suites: 80 positive cells and 40 negative
links pass. 1398 previous linked images and 72 GCC objects unchanged.
Two byte-identical source-bound acceptance ledgers.

Native DLINK: 7203 image words (+153), BSS unchanged 2803,
estimated process 11030 words including assumed 1024-word stack.
Native DARC 3208 image words, 557 BSS; OBJDUMP 3610 image words,
45 BSS. All three native executable rebuilds byte-identical.
No stack high-water or execution-cycle measurements.

## Scope

G3c3d2a closes the identified count/length framing defects in the
tested domain. Archive loading remains lazy: validation of every
unselected member's internal DOBJ semantics and all unselected
index-to-symbol relationships is not asserted. Native DARC writer
overflow guards were compiled, not independently executed in a
resident writer harness. The complete historical native v158
reference matrix still needs replay. Final G3 reconciliation and
G4-G7 remain open. No production install or commit. DAS size work
deferred. source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-darc-v162.57Zi9DBY.
Ledger: PDP6-GCC-DARC-FRAMING-REBASE-20261205-V162A.json.
SHA256: 2fedab9b4d5b3daaa53fd5b43adce4014f8a84d3dd033bc0190e7715e4b2a61c.
