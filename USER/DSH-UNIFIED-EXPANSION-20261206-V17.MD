# DSH: single-pass argv expansion and ownership (v17)

## Implementation

The small and large simple-command paths now share one expansion
routine and one execution boundary. The caller owns four local
SIXBIT records; wider commands allocate exactly their initial
argument count. Every input argument is expanded once, including
command substitution. Alias expansion preflights its replacement
count, rejects empty/oversized results before mutation, and reports
required capacity when growth is needed. It reuses the existing
vector if possible; otherwise it allocates exactly the new count,
copies the live arguments and releases the previous heap vector.
The second alias pass is only needed after growth; it does not
repeat variable expansion or command substitution.

Wildcard expansion still uses a bounded 24-record result arena
because directory traversal can discover up to the existing
argument limit. It transfers ownership of that result directly to
the evaluator rather than copying back to the original vector.
Original argv storage is released before execution if heap-owned.
Quote masks are local to expansion and die before nested evaluation.
All failure paths leave the caller with ownership of either its
local vector or one live allocation. Existing native directory
order, unmatched pattern, quoted wildcard, alias and overflow
semantics and 24-argument limit remain. No new overlay transition.

## Memory trade-offs

Native SIXBIT record size remains 12 words. For an ordinary five-
argument command the initial heap payload falls from 288 to 60
words; for 24 arguments it remains 288. A small alias expansion
that fits the four local records needs no heap payload (previously
288). An expansion from three to five records needs 60 words.
A two-argument wildcard command no longer needs the original
288-word heap vector in addition to the 288-word result arena.
For wider commands both vectors can coexist temporarily; e.g.
five input records plus wildcard results cost 348 payload words
instead of 576. These figures exclude allocator headers, stack,
fragmentation and AST/variable storage.

The GCC v236 assembly frame reservation is 077 octal (63) words
for the unified simple-command evaluator and 075 (61) for its
expansion helper. The former small path reserved 014 + 0100
(12 + 64) words; the former large path reserved 014 + 015 (12 + 13)
plus 073 (59) words while expanding. The unified path retains four
local records even during a wide command. Thus wide-command stack
frames and common expansion-time stack demand increase despite the
heap savings. The actual worst-case VM and stack high-water have
not been measured. Keep the 1024-word stack reserve unchanged;
measure the trade-off before accepting a smaller reserve.

## Matched GCC v236 builds

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v16 minimal monolithic | 026755 | 001002 | 13311 |
| v17 minimal monolithic | 026637 | 001002 | 13233 |
| v16 minimal overlay | 023002 | 005303 | 13525 |
| v17 minimal overlay | 022664 | 005303 | 13447 |
| v17 standard, all interactive features | 031377 | 001023 | 14626 |

All profiles save 78 image words. BSS, 2240-word overlay window,
2230-word parser, 380-word startup payload and 2622-word bundle
remain unchanged. The packer verifies the resident/bundle pair.
Rounded initial overlay extent 14336 words, PS sample 15360.
Initial 12K deficit 1159 words, before heap; no new APR page or
measured high-water reduction. No instruction-speed benchmark.

## Verification

New host ownership fixture exercises all 24 initial argument
widths, exact payload sizes, local/heap alias growth, overflow,
empty replacement, wildcard output transfer, no-match/quoted
patterns and injected allocation failures. All PASS with no
leaked tracked payloads or open fake directory handles. Prior
sparse-state fixture adapted to the capacity-aware alias helper;
all previous grammar, RUN, builtin, AST, positional, startup
and resource contract tests PASS. Standard link PASS.

The host compiler reports a possible uninitialized pipeline pid
at the process-group assignment. The existing empty-argv success
branch does not publish pid, but the parser requires nonempty
simple commands and successful alias/glob expansion preserves
nonzero argc. No target failure or new compiler defect identified
from this warning; include the invariant and malformed-input
error behavior in pipeline qualification. Do not mask the warning.

33/33 real-DCS probes PASS: ordinary widths up to 24, alias growth,
full-limit/overflow/empty and quoted tail, wildcard matching with
small/wide/variable/quoted/alias inputs, no-match and overflow,
substitution with surrounding arguments and alias, wide function
call, nested SOURCE/SHIFT restoration, external execution, PS and
orderly HALT. D6FS CLEAN. The diagnostic uses the accepted prebuilt
96K KCC kernel, GCC v236 DSH and accepted DAS V14 artifacts. No
new KCC compilation. Pipeline/root-I/O, full-GCC boot, complete
conformance, strict peak memory and actual tape qualification
remain open. No installation, kernel change or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-expand-20261206-v17.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh

Evidence under HOME/tmp:

    dsh-expand-v17.gvdvVO
    edcore-dsh-live-v4-kcc-off.iWS87d

Next: measure compact executable representation and unused linked
library code before further small changes. Preserve complete
language limits and pinned-parser policy; no bytecode executor yet.
