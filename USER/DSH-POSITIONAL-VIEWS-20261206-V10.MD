# DSH: borrowed positional argument views (v10)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

The subsequent token and AST allocation changes are documented in
DSH-COMPACT-AST-20261206-V11.MD. The v10 measurements below are
retained for comparison.

## Representation and ownership

The 24 fixed twelve-word argument slots in dsh_state are removed.
The shell keeps two mutually exclusive argument views, one pointing
at the counted startup record vector supplied by EXEC and the other
at an expanded argument vector owned by an active evaluator. argc
continues to bound the active view. No new allocation is needed.
Startup validates every length against the existing 64-character
limit before publishing the view. The original kernel startup
records are below the initial stack pointer and remain valid until
process exit, including across physical relocation by BRK.
The shell/script identity is held in its original twelve-word
storage, with a pointer for the active $0.

Functions temporarily borrow argv, including its command name as
$0, and restore the caller's pointers and count on return. This
preserves the current implementation's function-name $0 behavior
(an older DSH_DESIGN paragraph describes a constant shell identity;
that semantic discrepancy is not changed by this optimization).
SOURCE with explicit operands borrows those arguments; without
operands it inherits the caller's view. In either case SOURCE
restores the complete previous view. SHIFT changes the active
pointer/count only and never modifies the caller's arguments.
The old swap-based restore could lose values when SHIFT reduced argc
inside a function or sourced script. No grammar or limit reduction.

Expansion reads the original SIXBIT startup records directly or
uses the existing expanded-value path. Both respect the unchanged
output bound; empty, missing, and too-long values are tested.
The argument owner must outlive the borrowed view. There are no
references into replaceable overlay code or data.

## Matched GCC v236 build measurements

| Minimal profile | Image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v9 monolithic | 027753 | 002111 | 14404 |
| v10 monolithic | 027551 | 001454 | 13989 |
| v9 overlay | 023530 | 006722 | 14650 |
| v10 overlay | 023364 | 006265 | 14265 |

The state saves 285 BSS words (288 removed, three pointers added).
Monolithic code saves another 130 words, overlay resident image
another 100 words. The startup/parser window remains 2440 words;
the overlay bundle decreases from 2792 to 2762 words. Rounded
initial VM for the overlay decreases from 15360 to 14336 words.
The 1024-word stack reserve and image limits are unchanged.
Standard GCC with editor, history and completion enabled also
links: image 032311, BSS 001475, initial VM 15382 words.

## Acceptance

Host tests: existing 12-case startup fixture updated to check
borrowed record identity, direct lexer/parser, bracketed expansion,
resource contract, EDCORE input and history cache all PASS.
New positional expansion fixture compares both representations,
all 24 slots, 64-character values, empty/missing values, and
overflow rejection. No new compiler defect identified.

The GCC v236 overlay build on the existing 96K KCC diagnostic
kernel passes all 20 real-DCS probes in the final run. Tests cover
-C arguments, $0/$1/$2/$#/$@, SHIFT including zero, all and too many,
nested functions, sequential and redefined calls, SOURCE with and
without explicit arguments, outer-frame restoration and orderly
HALT. D6FS postflight CLEAN. The first run failed a test that
passed unquoted END as an argument; END is an existing reserved
word in the source-depth scanner. The test was corrected to LAST
and rerun; production grammar was not changed.

PS reports 15360 logical words, one page below the v9 sample.
No runtime high-water measurement or strict 12K fit is claimed.
The earlier root-I/O pipeline failure has not been retested in
this focused stage. Full language conformance, standard-profile
live acceptance and physical DTFS/TSFS I/O measurements remain
open. No production installation or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-positional-expansion.sh
    tests/validation/daimos-dsh-positional-live-20261206-v10.sh

Evidence under HOME/tmp:

    dsh-positional-v10.zJWfcN
    edcore-dsh-live-v4-kcc-off.3eyqbi
    edcore-dsh-live-v4-kcc-off.6N75Kb

2026-12-14 test consolidation: The current positional fixture preserves the supported counted-view cases in both profiles; the retired expanded view is historical.
