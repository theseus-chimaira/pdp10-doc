# DSH: in-place heap growth and direct packed output (v19)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Implementation

The shared DSH allocator can extend a live block in place. It first
checks existing capacity and the adjacent free-list entry. It can
split that entry, absorb a remainder of at most two words, or extend
an adjacent terminal span through BRK. Metadata is changed only after
successful extension. Before requesting another APR page it invokes
the existing allocation-free history-pressure hook once and recomputes
the free-list state. The mandatory BRK failure policy is unchanged;
this is not a guarantee of survival under physical memory exhaustion.
The old allocation remains valid on a returned growth failure.

The multiline token collector attempts this extension before allocating
and copying a replacement. Fragmented or nonterminal allocations use
the existing allocate/copy/free path. The validated counting pass
precedes allocation; the existing logical token prefix and count remain
valid on a returned fill error. An ordinary three-line IF with 3, 6,
and 8 accumulated tokens previously reached 14 simultaneous 17-word
payloads (238 words), now 8 (136) when in-place growth is available.
This is the token-collection peak, excluding AST allocation, allocator
headers, other live records, and fragmentation. Fallback retains the
old peak. Both paths and failed fallback allocation are host-tested.

SIXBIT output now uses the existing packed accessor and u_putc directly,
without repacking to a separate counted record. The DSH-only packed
library profile omits the now-unused u_put_s6; the full default
library retains that interface. No additional media access or overlay
transition, no lowered grammar/resource limit. The v18 full text
object growth of ten words remains open.

## Matched GCC v236 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v18 minimal monolithic | 025442 | 001002 | 12596 |
| v19 minimal monolithic | 025555 | 001002 | 12671 |
| v18 minimal overlay | 021467 | 005303 | 12810 |
| v19 minimal overlay | 021602 | 005303 | 12885 |
| v19 standard, all interactive features | 030315 | 001023 | 14064 |

Heap-growth-only candidate adds 112 image words. Direct output
saves 37 of these; final net increase 75 words in each profile.
BSS, fixed stack, parser 2230, startup 380, window 2240 and bundle
2622 unchanged. The packer verifies the final pair. Rounded initial
overlay extent remains 13312 words. Both v19 PS samples 14336 words.
Initial 12K deficit 597 words before heap. No reduction of complete
VM high-water or execution speed has been measured. The smaller
collector peak is workload-dependent and does not by itself prove
a net total-memory saving in every workload.

## Verification

Native allocator fixture built with private GCC v236 and executed
under both PDP-6 SIMH and AAP: PASS. Covers tail growth, adjacent
split and absorption, insufficient adjacent space, refused BRK
extension and shrink, retained payload and free-list reuse, full
reclamation, and optional cache eviction on a mandatory page-crossing
extension. All injected BRK failures are simulated returns, not
actual kernel global-memory exhaustion. Updated host compact AST
fixture compares in-place and relocating token collection, ownership,
failed allocation and both peaks. Direct packed output fixture tests
2145 length/write-failure combinations and invalid inputs. Existing
packed-text, expansion, grammar, RUN, builtin, sparse-state, AST,
positionals, startup, history and resource contract checks PASS.
Standard GCC link PASS. Existing possible pipeline PID warning remains;
no new compiler fault identified.

Both initial and final v19 real-DCS diagnostic runs pass 23/23
compact AST/redirection/multiline SOURCE probes, including stored
function path ownership, append, combined redirection, external
execution, PS and orderly HALT. D6FS CLEAN twice. Prebuilt 96K KCC
kernel and accepted DAS V14 artifacts, GCC v236 shell. No new KCC
compilation. Full language/job-control conformance, root-I/O pipeline
and full-GCC boot blockers, actual maximum RAM and tape I/O acceptance
remain open. No bytecode executor, kernel change, install or commit.

Tests in daimos-testkit:

    tests/validation/daimos-dsh-heap-grow-20261207-v19.sh
    tests/host/daimos-dsh-diagnostics.sh
    tests/host/daimos-dsh-compact-ast-20261206-v11.sh
    tests/validation/daimos-dsh-compact-ast-live-20261206-v11.sh

Evidence under HOME/tmp:

    dsh-heap-grow-v19.jp6W67
    dsh-heap-grow-native-v19.ZRlzfm
    edcore-dsh-live-v4-kcc-off.rQuEWN
    edcore-dsh-live-v4-kcc-off.eOMFdk

2026-12-14 test consolidation: The current diagnostics fixture contains all 2145 historical packed-output checks plus its diagnostic comparisons.
