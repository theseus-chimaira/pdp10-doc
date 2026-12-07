# DSH: direct packed argument expansion (v26)

## Implementation

P1.1 of DSH-SMALL-SHELL-RESEARCH-20261207-V1.MD now produces actual
length counted SIXBIT records at expansion time. The temporary argv
builder has a 24-word local payload, a 24-pointer index and four
control words. A single fixed scratch record receives each expansion
or command substitution exactly once. The counted result is appended
without retaining the fixed record. The builder grows in 16-word
increments, uses in-place heap growth when possible and otherwise
relocates the packed payload and all live internal pointers before
freeing the old allocation. This keeps small commands allocation-free
and bounds unused heap capacity. The index is not borrowed until all
expansion and relocation is complete. Final heap capacity is trimmed.

Alias expansion retains the existing one-level replacement semantics,
counts replacement words before changing argv, preserves the original
tail and its quote masks, and stores the replacement words directly.
Wildcard traversal inserts each result into the same index in native
directory order; no second directory scan or fixed 24-record result
vector. The replaced alias/pattern record is removed physically from
the arena and every following pointer adjusted. A no-match pattern
is inserted unchanged. The original quote masks are read in original
argument order. If allocation or argument-count expansion fails, the
entire private arena is released; no partial command executes. An
overflow can be detected earlier than the former output-vector path,
because every remaining input argument must produce at least one
output argument. Directory traversal and replacement can shift packed
records, so no execution-speed improvement is asserted.

Function calls borrow the final counted argument index; the function
name is materialized in a bounded caller scratch record for $0.
SOURCE borrows the counted suffix and retains its bounded path record.
SHIFT and parameter expansion reuse the existing startup counted-view
implementation. Other builtins receive only the first three fixed
records; their existing argument-count validation remains unchanged.
External launch consumes counted payload directly in the RUN request,
materializing only the command name for path lookup and job labels.
Small internal worker launches retain their existing fixed local argv
interface through the shared RUN builder. The v25 post-expansion
compaction routine is no longer linked; its historical fixture and
reference code remain in daimos-testkit. No changed language or resource
limits, no new overlay transition, no kernel change.

At 24 short arguments of 1..6 chars the live payload is 48 words
plus 24 pointer words. The 24-word local buffer and four control
words remain on the execution stack, so total builder storage is
100 words before heap header, versus 288 fixed-record payload words
plus the previous local workspace and control words. At 24 maximum
64-character arguments the packed payload is 288 words, plus the
index and local workspace: this representation is not universally
smaller. Relocation can briefly retain old and new packed payload;
in-place growth avoids this when available. The quote mask array is
still fixed and exists only during expansion. Native counts remain
24 arguments, 64 chars and unchanged RUN request capacity.

## Matched GCC v248 builds

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v24 monolithic minimal | 025024 | 001002 | 12326 |
| v26 monolithic minimal | 025271 | 001002 | 12491 |
| v24 overlay minimal | 021230 | 005113 | 12531 |
| v26 overlay minimal | 021475 | 005113 | 12696 |
| v24 standard, all features | 027565 | 001023 | 13720 |
| v26 standard, all features | 030034 | 001023 | 13887 |

Initial minimal image grows 165 words over v24, 64 over v25. Standard
v26 grows 167 words over v24. BSS unchanged. Parser 2120, startup 380,
window 2120 and bundle 2512 unchanged; pair verification PASS.
Rounded overlay initial extent 13312. Initial deficit to 12K 408 words.

## Matched high-water measurements

Private v23 observer recognizes exact v24/v26 manifest pairs. Same
prebuilt 96K KCC diagnostic kernel, DAS V14 artifacts, private GCC v248
DSH, same simulator binary, isolated media/ports. No new KCC compile.

| Parent observation | v24 | v26 |
|---|---:|---:|
| Initial VM, both suites | 13312 | 13312 |
| PS sample, both suites | 14336 | 14336 |
| Maximum VM, 19 positional/recursive probes | 15360 | 14336 |
| Maximum VM, 33 expansion probes | 15360 | 14336 |
| Max SP, positional suite | 12791 | 12871 |
| Max SP, expansion suite | 12767 | 12785 |
| Stack range violations, both suites | 0 | 0 |

One 1024-word APR page saved in both matched workload sets. The largest
observed parent SP is 583 words above the stack area's lower boundary
12288, an increase of 80 compared with the matched positional control.
The 1024-word reserve is unchanged. 12K runtime target is still two pages
away for these workloads. Not a worst-case or physical-residency proof;
raw BRK, peak heap classes, full resource pressure and actual tape
positioning remain open. No execution timing measurement.

## Verification

Updated existing host expansion fixture checks every width 1..24,
packed payload length/index, short/dense 64-character vectors, alias
replacement, quote masks, multiple wildcard patterns, no-match,
overflow and injected allocation failures through forced relocation.
PASS. Sparse alias/job test adapted to counted vector; packed RUN
fixture compares fixed and counted request word sequences. Both PASS.
Prior grammar, positional, builtin, AST, cleanup and fixed-resource
checks PASS. Standard GCC link PASS. The removed v25 primitive's
historical source is retained in two test-only reference files; host
fixture re-run PASS. Archived native fixture script syntax checked;
not rerun on SIMH/AAP after extraction. Existing pipeline PID warning
remains; no new compiler/assembler defect demonstrated.

Uninstrumented v26 DCS expansion 33/33 PASS; matched positional suite
19/19 each v24/v26 and matched expansion suite 33/33 each v24/v26 PASS.
137/137 total probes, 85/85 on v26. All five guests orderly HALT and
D6FS CLEAN. Full frozen-language/job-control and pipeline/root-I/O,
full-GCC boot, physical RAM, maximum stack/VM and DTFS/TSFS acceptance
remain open. No production install or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-expand-20261206-v17.sh (updated for v26)
    tests/host/daimos-dsh-sparse-state-20261206-v12.sh
    tests/host/daimos-dsh-run-packed-20261206-v14.sh
    tests/validation/daimos-dsh-compact-argv-live-20261207-v25.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh
    tests/validation/daimos-dsh-vm-observer-20261207-v23.py

Evidence under HOME/tmp:

    dsh-direct-argv-v26.iCcNHA (v25 source backup, final candidate, observer)
    edcore-dsh-live-v4-kcc-off.29Ljw5 (v26 uninstrumented expansion)
    edcore-dsh-live-v4-kcc-off.EV9Qoe (v24 positional control)
    edcore-dsh-live-v4-kcc-off.clclDP (v26 positional)
    edcore-dsh-live-v4-kcc-off.L2cDJL (v24 expansion control)
    edcore-dsh-live-v4-kcc-off.aYeky0 (v26 expansion)

Next: P1.2 compact lexer/AST argument records with optional masks.
Retain direct packed argv and single-pass glob results. Evaluate
packed type/length metadata and exact payloads at lexer/parser boundary;
ensure ownership of nested and persistent functions. Compare code,
heap, stack and matched VM; do not lower any frozen limit.
