# DSH argument ownership and expansion

Current execution uses immutable postfix operands and a bounded argument index. Each expanded counted argument has its own heap extent, freed at the command boundary. Alias expansion precedes wildcard expansion. The earlier local, contiguous, hybrid and nested arena proposals below record their own historical results; they are not current implementation contracts.

Current source-linked host qualification (2026-12-14): `make test-daimos-dsh-executor` in daimos-testkit runs Expand, Sparse-State and Cleanup in standard and minimal profiles (6/6 PASS). Current implementation overview: [DSH.MD](DSH.MD). Historical records preserve their measured candidate identities and evidence, not current release qualification.

## Unified expansion

Historical record: DSH: single-pass argv expansion and ownership (v17).

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

### Implementation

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

### Memory trade-offs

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

### Matched GCC v236 builds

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

### Verification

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

    tests/host/daimos-dsh-executor.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh

Evidence under HOME/tmp:

    dsh-expand-v17.gvdvVO
    edcore-dsh-live-v4-kcc-off.iWS87d

## Compact argv

Historical record: DSH: compact positional argv, first small-shell implementation (v25).

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

V26 supersedes post-expansion compaction with direct packed expansion.
See DSH-ARGUMENT-OWNERSHIP.MD#direct-packed-argv for the matched one-page
runtime saving. V25 below remains historical evidence.

### Scope and policy

First stage of P1.1 in the small-shell research plan. Keep the existing
expansion, aliases, glob traversal and builtin/RUN interfaces. Reuse the
counted startup positional view for long-lived function and SOURCE calls.
This is an experimental intermediate candidate, not an accepted overall
RAM reduction. The v24 reference artifacts remain available.

### Implementation

After successful expansion, trim heap argv to the actual argument count
(in particular unused slots from the 24-slot glob result arena). On a
function call retain the fixed name record for $0; on SOURCE retain the
command and path records. For the private heap-owned suffix, preflight
actual SIXBIT lengths and compact only when counted payload plus a
one-word pointer per record saves at least three words. The native
routine dsh_s6_compact_argv_v25 copies the counted header and used words
forward with BLT; destination never reaches unread source records.
Append the pointer index after all source records are consumed. It uses
scratch AC1..AC7, no temporary stack/heap vector, and no syscall. Dense,
invalid or nonbeneficial vectors are unchanged. Portable C reference
uses one scratch record for safe overlapping transfer. The execution
boundary publishes counted_args and trims the same original allocation;
SHIFT and parameter expansion reuse existing counted-view operations.
The original owner frees it when evaluation ends. Ancestor records and
$0/SOURCE path remain unchanged; caller views restored on return. Local
four-record argv is left alone. No new overlay loads or media access.

For a 24-record function call with 23 arguments of 1..6 chars, fixed
payload 288 words becomes 12 + 23*(2+1) = 81 (207 released). SOURCE
with 22 such arguments retains 24 fixed words + 66 = 90 (198 released).
These are native payload calculations, not measured process high-water.
Expansion still allocates fixed records before compaction; the initial
expansion peak is not removed. Allocator headers and unsplittable tails
can affect actual released space. No new language or resource limit.

### Matched GCC v248 builds

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v24 monolithic minimal | 025024 | 001002 | 12326 |
| v25 monolithic minimal | 025171 | 001002 | 12427 |
| v24 overlay minimal | 021230 | 005113 | 12531 |
| v25 overlay minimal | 021375 | 005113 | 12632 |
| v24 standard, all features | 027565 | 001023 | 13720 |
| v25 standard, all features | 027732 | 001023 | 13821 |

Initial all-C prototype added 188 words; native primitive reduces the
increase to 101 words (+101 in all three profiles). BSS unchanged.
Parser 2120, startup 380, window 2120, bundle 2512 unchanged. Matched
packer verification PASS. Rounded initial overlay extent 13312 words.
Initial 12K deficit 344 words before heap. The permanent increase can
outweigh savings on small/non-nested workloads. Do not count as a net
RAM optimization until direct packed expansion reduces peak.

### Matched VM measurement

Private v23 multi-manifest observer rebuilt for exact v24/v25 pairs.
Same prebuilt 96K KCC diagnostic kernel, DAS V14 artifacts, private GCC
v248 shell, separate copies of media and identical 19-probe workload.
The newer unrelated toolchain changes are not substituted into this
matched comparison. No new KCC compilation.

| Parent observation | v24 | v25 |
|---|---:|---:|
| Initial logical VM | 13312 | 13312 |
| PS sample | 14336 | 14336 |
| Maximum observed logical VM | 15360 | 15360 |
| Highest observed SP | 12791 | 12804 |
| Stack range violations | 0 | 0 |

Both pass 19/19, orderly HALT, D6FS CLEAN. The extra argument compaction
has not reduced rounded peak in this workload; SP is 13 words higher.
Physical RAM, worst-case stack and total raw BRK high-water not proven.
No stack reservation change. The 12K runtime target remains three APR
pages away on this workload. No execution-speed claim.

### Other validation

New compact argv fixture exercises every count 1..24 and length seed
0..64 (1560 cases), mixed lengths, fully dense 64-character vectors,
exact index, counted roundtrip, untouched suffix/guards and invalid
inputs. Host portable and target portable/native SIMH full matrix PASS.
Original full portable AAP run hit STEP_LIMIT, not a confirmed compiler
or primitive error; reduced AAP matrix retains every count and nine
length seeds (216 per portable/native variant), both PASS. Prior
expansion, grammar, positional, builtin, sparse-state, AST, packed RUN,
cleanup and fixed-limit host suite PASS; standard GCC link PASS.
Uninstrumented candidate 33/33 expansion and 19/19 compact-argv DCS
PASS; both D6FS CLEAN. Existing pipeline PID host warning remains.
No new compiler/assembler defect demonstrated. Pipeline/root-I/O,
full-GCC boot, full conformance, physical RAM and tape acceptance open.
No install or commit. Candidate retained in working tree for direct
packed expansion, not as a release-qualified RAM improvement.

Tests in daimos-testkit:

    tests/validation/daimos-dsh-compact-argv-20261207-v25.sh
    tests/validation/daimos-dsh-compact-argv-live-20261207-v25.sh

Evidence under HOME/tmp:

    dsh-compact-argv-v25.p5wpUX (C prototype, native build, observer)
    dsh-compact-argv-test-v25.ZcutKV (original AAP step-limit control)
    dsh-compact-argv-test-v25.bUcadH (final primitive fixture)
    edcore-dsh-live-v4-kcc-off.o3mofw (33/33 candidate)
    edcore-dsh-live-v4-kcc-off.EkfEIk (19/19 candidate)
    edcore-dsh-live-v4-kcc-off.gxn8bH (19/19 v24 observed)
    edcore-dsh-live-v4-kcc-off.7mtMu7 (19/19 v25 observed)

## Direct packed argv

Historical record: DSH: direct packed argument expansion (v26).

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

### Implementation

P1.1 of archived historical report (V1) now produces actual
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

### Matched GCC v248 builds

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

### Matched high-water measurements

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

### Verification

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

    tests/host/daimos-dsh-executor.sh (updated for v26)
    tests/host/daimos-dsh-executor.sh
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

## Expansion reuse

Historical record: DSH immutable operand expansion reuse and direct pinned parser (V109-V114).

Private minimal experiments derived from V108, GCC V322/V325 cc1
de3b1fa515fba2cb970c81f70f114146caff54d8be6756fab378f320f58d7403.
No new handwritten ASM, public ABI, language/resource limits or
1024-word stack reserve changes. Regular DAIMOS build and installed
V104 checkpoint unchanged. Existing V107 source-matched kernel fixtures.
All source and executable experiments belong to daimos-testkit.

### Representation and rejected alternatives

V109 searches existing long (>6 chars) packed ARGV records for exact
value equality. Shared indices refer to immutable owned copies, never
live variable storage. Erase removes payload only at its last reference;
native V87 grow/rebase still updates every index. Eight GCC/KCC SIMH/AAP
native vector tests PASS including moved growth, shared erase, refusal,
24 repeated long arguments and independent logical-value oracle.
Executor4818->4912; linked initial10230->10319 crosses the 10 KW floor.
Do not select V109 alone.

V110 replaces the two private parser call-record dispatch wrappers
with typed lex/parse entries returned by the checksum-verified pinned
parser. Publish after successful bundle close; ordinary function ABI,
not a new wire format. Generic diagnostic API unchanged; private parser
continues using its existing null diagnostic contract. Move interactive
BRK reservation, including all original checks, into INIT APPLY before
environment import. INIT grows420->465 but is overwritten as before.
Parser1477->1446, window1480->1449; resident dispatch192->147;
interactive dispatch102->68. V110 initial10210, both pairs validate.
Real V103 pressure passes; V111 distinct-operand counterexample fails.
Exact source controls reproduced and all four frozen replay hashes match.

V112 checks only the adjacent long value and records extra-reference
count in one additional stack word; native arena prefix offsets unchanged.
Eight native tests PASS. Executor4913, initial10211, no live qualification.
V113 compares identical logical-oracle work (12 rounds, 24 64-char
arguments, append/decode/erase, mock allocation). GCC AAP instructions:

| Workload | V108 native arena | V109 all-value search | V112 adjacent |
|---|---:|---:|---:|
| Identical | 147278 | 157010 | 157142 |
| Different first character | 148862 | 218534 | 158222 |
| Different last character | 150374 | 518126 | 184574 |

All nine native timing executions PASS. Whole-fixture counts include
value construction and oracle, not whole-shell elapsed time. The
original V109/V112 vector tests have unequal reference-checking work;
do not infer operation speed from those counts. Do not select V109,
V110 full value-search or V112 as the next executor.

### Selected V114 private development candidate

Retain V110 direct pinned parser and INIT reservation. Restore the
unmodified V87 native ARGV insertion/erase functions. Only during
ordinary argument expansion, consecutive identical complete IR tokens
(header, packed text and all mask lanes) can reuse an already expanded,
owned immutable record. The original command word is never shared;
it can be erased during alias replacement. Share only non-globbing
operands (test once per equal run); their identical quote masks mean
neither can be erased by glob replacement. Native rebase still adjusts
every index, including shared indices. Commands with a substitution
retain independent original expansion order. No borrowed pointers into
variables, no change to function/SHIFT semantics or wire record formats.
Equal short tokens also benefit; different tokens may produce equal
values without sharing. C-only change, no extra arena field.

Native differential uses actual V100 expansion and extracted V108/V114
argv loop with mock variable lookup, allocator, substitution and
downstream boundary. Six cases: repeated, distinct, unquoted wildcard,
quoted wildcard, substitution, shared records with later moving growth.
Validate values, masks, lookup counts, unique command, erase/rebase
and allocation ownership. GCC/KCC SIMH/AAP old/new 8/8 PASS. Initial
oracle repeatedly scanned wildcards for shared pairs, biasing its
instruction count; corrected fixture tests each operand once for both
variants. Matched whole-fixture AAP GCC592220->549255 (-7.25%),
KCC629265->583022 (-7.35%). Not whole-shell speed proof.
Real focused guest14/14 PASS on V107 GCC kernel: variable mutation
snapshot, SHIFT, alias command and cleanup, mixed quoted/unquoted and
repeated glob, substitution, basic TTY, PS and orderly HALT/CLEAN.
Ordinary PS11264. V114 exact frozen replay normal and STRIP four
hashes PASS; controls from V110 source reproduced.

### Size and real pressure

| Private minimal | V108 | V109 | V110 | V112 | V114 |
|---|---:|---:|---:|---:|---:|
| Executor TEXT | 4818 | 4912 | 4912 | 4913 | 4877 |
| Parser TEXT/window | 1477/1480 | 1477/1480 | 1446/1449 | 1446/1449 | 1446/1449 |
| Initial words | 10230 | 10319 | 10210 | 10211 | 10180 |
| V103 raw BRK peak | 12497 | - | 12208 | - | 12208 |
| V103 rounded peak | 13312 | - | 12288 | - | 12288 |
| V111 raw BRK peak | - | - | 12497 | - | 12497 |
| V111 rounded peak | - | - | 13312 | - | 13312 |

V110 and V114 original pressure: each 9/9 real guest probes, all
64 assignment/alias status witnesses, D6FS CLEAN. Initial rounded
10240, raw12208, heap1968, VM12288, PS12288, absolute SP9959.
V34 no-reload:2357 startup words,25 reads, one interactive lifetime,
zero workers, no invalid markers. Net V108 raw peak -289 and
rounded -1024;80 raw words margin for this workload only.

V111 stronger witness changes A to63 chars and the 23 arguments to
A$A through W$A. The 23 different expanded values are each64 chars.
All other variables/aliases, function, nested SOURCE and limits retained.
V110 and V114 both 9/9 and all64 statuses/CLEAN, raw12497, VM13312,
PS12288, SP9959. Independent V103 checker rejects both:209 raw
words deficit, one rounded page excess. No general12 KW acceptance.
Both repeated and distinct workloads must remain regression tests.
Initial 9 KW floor target would require at least964 further linked
words from V114 (10180->9216), before layout/runtime remeasurement.
This is a proposed architecture target, not proof of achievable saving.
Do not reduce resource/stack limits. Next: distinct wide argv lifetime,
RUN staging, startup-only loader reclamation and executor consolidation.
Full356-probe regression, source integration, native compact KCC,
standard/tape, broader pressure and full-shell timing remain open.

### Reproduction and identities

Testkit experiments:
daimos-dsh-executor-shared-argv-20261208-v109.c/v110.c/v112.c
(versioned full filenames), daimos-dsh-shared-argv-link/test-*v109/v112,
daimos-dsh-parser-entries/dispatch/interactive-dispatch/overlay-stage-
20261208-v110, daimos-dsh-parser-direct-link-20261208-v110.py,
daimos-dsh-argv-timing-20261208-v113.c/.sh,
daimos-dsh-executor-expansion-reuse-20261208-v114.c,
daimos-dsh-expansion-reuse-link/test-20261208-v114,
dsh-v110-replay-20261208 and dsh-v114-replay-20261208.
Validation: daimos-dsh-accept-pressure-distinct-20261208-v111.py,
existing V103 checker and V105 observer. New probes
daimos-dsh-expansion-reuse-20261208-v114.txt.
Focused probe creation initially used nonexistent tests/probes path;
corrected to testkit probes/. No target defect.

V110 normal DXR 634b2499a439185f3dfcf8cd3df06c0dabb2fc9b47eb2b7a7bd9e5ecb744a6db
V110 normal bundle 836b19814fe5a6bf07eb3780d902fc5bfb50472e7eca82a13cd022710100460e
V110 STRIP DXR 22d9311295f9753ed208466f54a17e5e753b7595da4f6eff9877fbe3356f54d6
V110 STRIP bundle bbc4953713b612a5a16b82db0d5cf0f85f2140ebc4a9f8bc5d8f5e7f340ee7cc
V114 normal DXR a8168801bbb981d51106864cdabfd0a55757b7a9d085040fd2237b3808124be3
V114 normal bundle e3193c617d1232342a05b723b0f9fdbc056f5ff5950d1b5ede19d3f87f7a3ba0
V114 STRIP DXR 36199669543ab27f4700746c64b10701af43965272a663836fd2eb7ee265fb5a
V114 STRIP bundle 6d7eab2f37be93298765a9511186b047eab8a1bb7ace7f2bacd132f650dd8c1f

Evidence HOME/tmp/dsh-heap-source-v109.5_qwistq,
dsh-parser-direct-v110.1q2vvmrp,dsh-heap-source-v112.sw8wznes,
dsh-heap-source-v114.nnv3l89_,dsh-shared-argv-test-v109.u8ubfy,
dsh-shared-argv-test-v112.JoRBcY,dsh-argv-timing-v113.7FVmsy,
dsh-expansion-reuse-test-v114.azMYMW (corrected oracle),
dsh-v110-qualification.YPP5Z0,dsh-v114-qualification.dLG845,
edcore-dsh-live-v4-gcc-off.AjDDNT,.Ow8KeS,.3pBvI3,.dL1N2w,.aJ9DGj,
dlink-strip-dsh-v76.jpf4g7gw,.6xh7_y99,.216widl2,
dsh-v110-replay.86le9efu,dsh-v114-replay.cy0o_15x.
No install, commit or push.

## Contiguous heap argv

Historical record: DSH contiguous reserve and argument ownership V306-V308.

Private C-first experiments on V303 c6bb078f and exact V305 retained
inputs. No new handwritten assembly, feature or resource limit change,
KCORE, compiler or linker change. No production integration.

### V306 contiguous reserve

Move the one-shot initializer's explicit instructions into the last
DATA object, leaving its four implicit literal words in TEXT. Place
reserve in a separate C array as first BSS object. Existing DAS/DLINK
and frame transforms unchanged. Ordinary non-PURE private image only.
Adjacent DATA/BSS boundaries are 10367..10636 and 10637..12072 decimal.
Reclaim 270 startup words, merge through ordinary free/coalescing. A
separate initialization flag replaces the first-reserve-word sentinel:
a merged block can contain that address as payload. V305 gap169;
V306 separate control gap123. Both controls have identical image size
10621 and BSS1650 at reserve1436, initial13311/floor13312. Unretuned
reserve1439 crosses the page (initial13314), not a viable candidate.
V276 existing C two-pool model PASS on SIMH/AAP. Actual registration
and cross-boundary use tested by native guest, not independent proof.
Both adjacent V245 cases11 PASS, BRK13601/external live289/VM14336/
SP13020,888 returns, free199/4 holes/largest138 at peak. Separate
control distinct11 PASS, same BRK, free199/5 holes/largest140.
Adjacent profile57 PASS. No additional peak reduction vs V305.

### V307 individual argv allocations

Replace native128-word argv routines with C ownership of one counted
record per argument. No rebasing, copying entire arenas or backing
compaction. Logical order in index only; partial expansion and alias
slots cleaned before returning. Struct52->25 words. Executor6559->6634
TEXT, actual linked gain63 vs V306. Image10558/BSS1713/initial13311,
reserve1499. Both V245 cases11 PASS, BRK13664/external live352/VM14336/
SP12912,1688 returns. At first peak590 lower free words in38 holes,
largest28. Short-lived argv records interleave with long-lived records;
parser grow52 reaches peak. Profile57 PASS. Reject on RAM objective,
not behavioral failure. Smaller stack and code do not compensate.

### V308 hybrid argv

Keep24 local payload words per frame, bump allocate until full, use
individual heap records thereafter. Erased local holes die with command;
heap records individually released. Native flat word-address comparisons
are target-specific; no hosted portability claim. Struct50 words, remove
native argv128 TEXT, executor6662 TEXT, linked gain35 vs V306. Retuned
reserve1471, reclaimed270, image10586/TEXT10310/DATA276/BSS1685,
initial13311/floor13312. Both independent V245 cases11 PASS, BRK13390,
external live78/VM14336/SP13012,909 stable returns each. At peak26 lower
free words in4 holes, largest11. Profile/startup57 PASS,79 native checks
in total, no invalid observer diagnostics. All ten guest runs across
V306-V308 PASS (248 checks), V276 model both emulators PASS. Exact V306,
V307 and V308 replay byte-identical; V308 DXR SHA256
6eb407671d3f5b49b697cdffe49e575b38d4e38b0fa219e5f2b18e3e796e50dc.

| Variant | Image | Fixed reserve | Reclaimed | BRK peak | Rounded VM |
| --- | ---: | ---: | ---: | ---: | ---: |
| V305 |10619|1439|270|13601|14336|
| V306 |10621|1436|270|13601|14336|
| V307 |10558|1499|270|13664|14336|
| V308 |10586|1471|270|13390|14336|

Best private experimental peak:211 raw words saved vs V305,944 vs
V287; 78 remain to13KW,1102 to12KW. Actual mapped peak still14KW.
At V308 peak combined live1793 (1741-26+78). Code size and peak are
separate objectives; no whole-shell timing or universal memory bound.
V308 uses320 fewer handwritten native words than V303 (192 heap plus
128 argv). Retain as research; V303 source branch unchanged. Existing
Policy coverage of post-init reachability, ordinary mutable image swap
and DATA execution must be established before integration. No new
verifier, PURE admission change, install or merge. Full release,
physical, standard/KCC/overlay, allocation-refusal and swap tests open.

Research source, input hashes, scripts, TSV and SQLite evidence in
DAIMOS tools research/p10super-v306-v308/. Exact evidence directories
HOME/tmp/dsh-contiguous-20261210-v306.Xt8EsI,
HOME/tmp/dsh-per-record-20261210-v307.B1laJm,
HOME/tmp/dsh-inline-record-20261210-v308.QL5D0m.

## C argv buffer

Historical record: DSH C-only argument buffer V309/V310.

User explicitly excludes further C-to-assembly conversion. Private
experiments based on V308, V303 c6bb078f source branch unchanged.
No new native ASM or toolchain transforms; reuse existing V300/V301.
No resource-limit, fixed1024-word stack reserve, kernel or linker change.

V309 local buffer census (exact V308 24-word control object reproduced):

| Local words | Image | BRK peak | Rounded VM | SP peak |
| ---: | ---: | ---: | ---: | ---: |
|24|10586|13390|14336|13012|
|48|10586|13364|14336|13108|
|72|10586|13338|14336|13204|
|96|10586|13312|13312|13300|

Each new distinct V245 case11 PASS, no invalid observer diagnostics.
96 reaches13KW but only12 words observed stack margin; reject as
selection, no full depth guarantee. 48/72 leave204/108 words margin.

V310 uses one120-word automatic extension in main plus24 local words
per command. Two BSS pointers for storage and current owner. One owner
at a time; nested nonowners use the ordinary heap. All cleanup paths
release ownership after freeing heap records. No extra per-frame
storage or reduced argument bound. Native flat pointer comparison as
V308; startup reclaim and DATA execution caveats remain.
Image10633/TEXT10357/DATA276/BSS1638, initial13311/floor13312;
+47 image/+2 non-reserve BSS, retune reserve1471->1422. Combined lower
reserve1692. Both V245 cases11 PASS, BRK13312/external live0/VM13312/
SP13132,889 stable returns, min lower free29, no invalid diagnostics.
Observed stack margin180. Actual mapped peak drops14KW->13KW for both
workloads. 78 raw words saved vs V308, 1022 vs V287; remaining1024
words to12KW. This trades otherwise unused stack capacity for heap
payload, not a smaller executable. No universal peak bound.

Existing V208 LOCAL and nested SOURCE scope run40 checks PASS,
BRK/VM13312,SP13003,542 returns, no invalid diagnostics. Profile run
38 PASS then bg-source-wait-03 timeout; no invalid observer diagnostics.
Historical WAIT timeouts occur also in older baselines; attribution
unresolved. No full profile acceptance. Exact independent V310 replay
SHA256 db86e2e83e5433d5579d41d6b3208e4e98c8848aa3210560cfc235607e8261cb.
Full stack depth, allocation refusal, swap, post-init reachability,
standard/KCC/overlay, physical and release acceptance remain open;
existing Policy coverage required before integration. No install or merge.
Research sources, input hashes, scripts and SQLite/TSV tables in
DAIMOS tools research/p10super-v309-v310/. Evidence HOME/tmp/
dsh-c-pressure-20261210-v309.5FC6FE and
dsh-shared-argv-20261210-v310.gKLEsF.

## Nested argv arena

Historical record: DSH 12KW census and nested argument arena V315/V316.

Private C experiments on V314. No new handwritten ASM, toolchain,
kernel, resource-limit or stack-reserve change.

V315 reduces the fixed reserve612->409 with identical C source.
Image10623/BSS625, initial12288. Both V245 cases11 PASS, BRK12471,
external live183, VM13312, SP12108,891 returns, min lower free7.
PS after completion reports12288 but misses the mapped peak.

V316 replaces24 local payload words per command plus exclusive120
main extension with one312-word main-owned LIFO arena. Each nested
command saves a mark and owns its allocated suffix; fallback remains
individual heap records, released through common cleanup. Arena holes
die with the frame. Active records never move. Structure50->26 words.
Image10587 (-36), TEXT9501, BSS661, fixed reserve445 plus1080 reclaimed
startup words, initial12288. Exact independent replay SHA256
3b68d15fb9dcb5b0f9ddae76869de271905953f7cb8776e32eed37c4a3440413.

Both V245 cases11 PASS, BRK12341, external live53, mapped peak13312,
SP12204,871 stable returns, min lower free25, no invalid diagnostics.
At BRK peak71 lower words free in3 holes, largest45. Parser growth
52 payload+1 header accounts for all53 external words at peak.
Profile57 PASS, BRK/VM12288, external live0, SP11990,866 returns.
Observed stack margin84 vs180 in V315. No maximum-depth guarantee.
79 native checks PASS; the 12KW target is still not reached under
both maximum-pressure fixtures.

Next examine allocator fragmentation and parser relocation rather than
larger stack buffers; existing V243 historical allocator variants
did not show a mapped benefit on the old allocation topology.
No new verifier. Existing Policy coverage of startup reachability,
mutable private DATA execution and swap must be established before
integration. Full-depth/refusal/other-profile and release qualification
remain open. V303 source c6bb078f unchanged; no install or merge.

Research sources, scripts, TSV and SQLite evidence in
daimos-tools/research/p10super-v315-v316/.
Evidence HOME/tmp/dsh-12kw-census-20261210-v315.ncrXi1 and
HOME/tmp/dsh-argv-arena-20261210-v316.KBTI8T.

## Argv ownership

Historical record: DSH argument ownership simplification V340-V342.

Private V339 GCC continuation, p10fold -m1. All argument limits
unchanged. V340 varies the main-owned LIFO arena capacity. V341
removes arena and dynamic vector promotion; V342 retains a smaller
payload arena and removes promotion. Each command owns a fixed
24-pointer array. All remaining records use the original heap
fallback with exact cleanup. No new ASM or allocator change.

| Variant | Arena | Image | BRK peak | VM peak | SP peak |
| --- | ---: | ---: | ---: | ---: | ---: |
| V339 | 360 | 10477 | 12288 | 12288 | 12245 |
| V340-288 | 288 | 10477 | 12288 | 12288 | 12173 |
| V340 heap-only | 0 | 10447 | 12547 | 13312 | 11879 |
| V341 | 0 | 10388 | 12463 | 13312 | 11987 |
| V342-192 | 192 | 10418 | 12301 | 13312 | 12185 |
| V342-216 | 216 | 10418 | 12288 | 12288 | 12209 |

Five new combined runs twelve probes each PASS, no heap-invalid
or stack-range diagnostics. Arena312 and360 size-only/replay.
V342-216 lower free min39, observed stack margin79, initial12288,
TEXT9339, BSS830, reserve614, reclaimed1073.
V342-192 exact replay; arena216 separate image identity SHA256
4da8917bd4db30a9a2c4c59e180df84d364cdde253cb82c8399fcd654b2e6876.
KCC executor compile/assemble TEXT8508->8452, DATA5 BSS18.
V342-216 full profile36 PASS then incomplete input
at bg-source-wait-02; VM12288, SP11879, no invalid diagnostics.
Remaining DCS/WAIT failure not diagnosed. Full qualification
not accepted. V342-216 measured 12KW, image deficit178 to10KW.
Full depth/SOURCE, DSH swap, DATA reachability, allocation
refusal, KCC/standard-111 and timing remain open. No install or
merge. Research daimos-tools/research/p10super-v340-v342/.
