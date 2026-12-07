# DSH: compact lexer and AST records (v27)

## Implementation

P1.2 of the small-shell research plan replaces fixed 17-word token
storage with a one-word record header, actual-length packed SIXBIT text,
only nonzero mask lanes, and one logical pointer-index word per input
token. Header RH is the counted SIXBIT length; LH bits 18..22 carry
the token type/quoted bit and bits 23..26 indicate four optional mask
lanes in literal-low, literal-high, quote-low, quote-high order (bit
numbers counted from the least significant bit). All 64 SIXBIT values
and the empty-quote marker are preserved. The fixed token structure
remains a bounded lexer/materialization scratch, not a stored vector.
The shared keyword classifier still rejects quoted reserved words.

The lexer count pass reports exact record words and token count. The
fill pass creates the pointer index and records in one allocation. The
script feeder extends that allocation in place where possible, moving
old payload backwards to accommodate the larger index and rebasing its
pointers. Otherwise it copies to a new exact allocation and releases
the old one on success. A failed fill restores the original in-place
layout or frees the new candidate; a failed count or allocation leaves
the old logical input unchanged. Comments/empty input allocate nothing.
No extra media pass; the second lexer pass is in RAM as in v26.

The pinned parser consumes packed records directly and compacts only
its pointer index. Redirects borrow the actual path record independently
of the argv index. Substitution joins a bounded worker command in scratch
and writes the resulting record at the consumed opening operator; the
contiguous consumed operator, words and closing delimiter have enough
space for the joined text, even with inserted spaces. The compact parser
contract requires a contiguous mutable input payload; separate output
indices do not imply immutable source payload. On parse completion the
resident compactor visits live references in increasing source address
order, moves only downwards, updates references and trims the unused
suffix. Empty nodes never dereference argv. The scan is quadratic in
the bounded token/reference count; no speed improvement is claimed.
The node array is trimmed as before. No new overlay load.

Stored functions now own a single allocation of nodes, pointer indices,
and exact packed records. The shared preflight/copy walk counts native
words, independently copies redirects and remaps children. Execution
materializes individual scratch tokens for expansion, FOR/CASE and
source emission. Redirect syscalls copy the counted path with the
metadata removed. Existing direct packed argv/RUN and function/SOURCE
positional views remain. All frozen language/resource limits unchanged.

## Memory trade-off

A syntax operator costs 2 words including index; an unquoted 1..6-char
word costs 3, 7..12-char word 4, and 64-char word 13. A 64-char token
with all four mask lanes costs 17, equal to the old fixed record.
32 short unquoted tokens cost 96 instead of 544 payload/index words,
448 fewer (before allocator header). This is an exact representation
calculation, not measured process peak. Actual multiline host fixture
retains 22 words for eight tokens including separators versus 136
before. A four-argument/two-redirect command compacts to 16 live words
before allocator header, versus 102 fixed record words in v26.
Stored functions no longer pay fixed 17-word padding per argument.
Additional scratch frames and resident access/compaction code offset
some of these savings; the final worst-case demand is not yet proven.

## Matched GCC v248 builds

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v26 monolithic minimal | 025271 | 001002 | 12491 |
| v27 monolithic minimal | 025656 | 001002 | 12736 |
| v26 overlay minimal | 021475 | 005113 | 12696 |
| v27 overlay minimal | 022242 | 004747 | 12953 |
| v26 standard, all features | 030034 | 001023 | 13887 |
| v27 standard, all features | 030421 | 001023 | 14132 |

Initial monolithic/standard +245, overlay +257. First packed trial
without in-place growth or live payload compaction: monolithic 12584,
overlay 12801 with 2020-word window; 33/33 expansion probes PASS.
Final parser payload 2016 (-104), startup 380 unchanged; default
window 2120 -> 2020, bundle 2512 -> 2408. Four words window headroom.
Matched pair verification PASS. Rounded initial overlay extent 13312.
Initial 12K deficit 665 words. No new rounded initial page saving.

## Matched high-water

Same private v23 multi-manifest observer rebuilt for the exact v26/v27
pairs, prebuilt 96K KCC diagnostic kernel, DAS V14 artifacts, private
GCC v248 DSH and identical test suites. No new KCC compilation.

| Parent observation | v26 | v27 |
|---|---:|---:|
| Initial VM | 13312 | 13312 |
| PS sample | 14336 | 14336 |
| Peak VM, 33 expansion probes | 14336 | 14336 |
| Peak VM, 19 positional probes | 14336 | 14336 |
| Max SP, expansion | 12785 | 12805 |
| Max SP, positional | 12871 | 12889 |
| Stack range violations | 0 | 0 |

Both measured peaks remain 14K. Highest parent SP 601 words above the
12288 stack-area base. Fixed 1024-word stack unchanged. Two pages to
12K under these workloads. Not a complete worst-case or physical RAM
proof. The compact representation is retained as a tested intermediate
architecture for further code reduction; no additional total RAM gain
claimed. Raw BRK high-water and allocation classes still need observing.

## Acceptance

New record fixture covers 65 lengths x 16 mask combinations (1040 per
run), exact size/headers/padding, guard words, all SIXBIT positions,
empty-quote marker and operator. Host/SIMH/AAP PASS. Updated v22
separate/in-place parser fixture (29 inputs x 17 capacities, 493 per
run) PASS on host/SIMH/AAP; independent redirect and diagnostic checks.
Updated v21 host fixture PASS (native v21 repeat not run). Direct
parser, both grammar fixtures, AST ownership/trim/growth/failure,
expansion, positional, builtin, sparse-state, RUN, cleanup, startup,
history and fixed-resource tests PASS. Standard GCC link PASS.

Final v27 AST/redirection/multiline SOURCE suite 23/23, matched
expansion 33/33 each v26/v27 and positional 19/19 each v26/v27 PASS.
Final v27 75/75 and v26 52/52, plus first v27 33/33 (160 total).
All six guest runs orderly HALT, D6FS CLEAN. Existing pipeline PID
warning remains. No new compiler or assembler fault demonstrated.
Full frozen-language/job-control, pipeline/root-I/O, full-GCC boot,
physical RAM and actual DTFS/TSFS integration remain open. No install,
kernel change, production simulator modification or commit.

Tests in daimos-testkit:

    tests/validation/daimos-dsh-records-20261207-v27.sh
    tests/validation/daimos-dsh-inplace-ast-20261207-v22.sh
    tests/host/daimos-dsh-compact-ast-20261206-v11.sh
    tests/validation/daimos-dsh-compact-ast-live-20261206-v11.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh
    tests/validation/daimos-dsh-compact-argv-live-20261207-v25.sh

Evidence under HOME/tmp:

    dsh-packed-tokens-v27.QqOBRg (v26 source backup, trial/final, observer)
    dsh-packed-records-test-v27.3JnDvb
    dsh-inplace-ast-test-v22.uHDkoT
    edcore-dsh-live-v4-kcc-off.olnIuF (first v27 expansion)
    edcore-dsh-live-v4-kcc-off.kbdYNc (final v27 AST)
    edcore-dsh-live-v4-kcc-off.eBmoiL (v26 expansion control)
    edcore-dsh-live-v4-kcc-off.uqRkiO (v27 expansion)
    edcore-dsh-live-v4-kcc-off.fPRcUv (v26 positional control)
    edcore-dsh-live-v4-kcc-off.os9V2r (v27 positional)

Next: reduce compact record encode/decode and live compaction resident
cost (native block operations, avoid redundant scratch materialization),
measure raw BRK and allocation high-water, then P1.3 typed AST nodes.
Do not confuse payload savings with total VM or lower limits.
