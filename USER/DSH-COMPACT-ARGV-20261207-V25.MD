# DSH: compact positional argv, first small-shell implementation (v25)

V26 supersedes post-expansion compaction with direct packed expansion.
See DSH-DIRECT-PACKED-ARGV-20261207-V26.MD for the matched one-page
runtime saving. V25 below remains historical evidence.

## Scope and policy

First stage of P1.1 in the small-shell research plan. Keep the existing
expansion, aliases, glob traversal and builtin/RUN interfaces. Reuse the
counted startup positional view for long-lived function and SOURCE calls.
This is an experimental intermediate candidate, not an accepted overall
RAM reduction. The v24 reference artifacts remain available.

## Implementation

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

## Matched GCC v248 builds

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

## Matched VM measurement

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

## Other validation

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

Next: produce actual-length counted records during expansion, not
post-expansion compaction. Replace fixed full-size glob result storage
with a single-pass compact builder; use the existing counted view and
RUN contract, materialize only necessary builtin operands. Avoid retaining
both representations across nested calls. Then address sparse token
metadata and typed AST. Require matched peak reduction and compare
resident cost before accepting the whole change as a RAM optimization.
