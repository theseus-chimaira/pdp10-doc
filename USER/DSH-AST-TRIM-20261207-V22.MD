# DSH: release unused AST capacity before evaluation (v22)

## Implementation

The parser now reports the actual compact argument/path prefix count
on success, in addition to the used node count. The output count is
optional and is not published on failure. The resident and pinned
parser overlay call records carry the same additional output pointer.
The existing separate/in-place parsing contracts and all limits are
unchanged.

The shared allocator gains dsh_heap_trim. It releases a suffix of a
live allocation through the existing sorted/coalescing free path,
without moving the live prefix. A remainder must hold the two-word
header and at least one payload word. Null, zero, oversized and
nonshrinking requests are ignored. A failed BRK shrink retains the
reclaimed suffix on the free list. No new allocation, no copy of live
records and no additional file or overlay access are required.

After a successful parse and before expansion/evaluation, DSH trims
the node arena to used nodes and the token arena to the exact compact
argument count. Both existing pointers remain stable. Zero-argument
nodes do not dereference their argument pointer; they may retain a
pointer at the end of the compact live prefix. The script descriptor
is already empty and available for nested evaluation. Functions still
copy and own their persistent records independently. No change to
syntax, maximum arguments, global node limit or stored function limits.

## Memory trade-off

Let T be input token count, A compact live argument/path count,
N allocated node capacity and U used nodes. V21 retained 17*T + 9*N
payload words during evaluation. V22 can reduce this to 17*A + 9*U,
subject to the small unsplittable allocator remainder and fragmentation.
For example, the native allocator fixture allocates 544 token payload
words and 144 node payload words, then trims them to 102 and 27.
This releases 559 payload words (688 -> 129, 81.25 percent). In that
synthetic layout the program break decreases by 117 words and 440
payload words become available in an interior free block (two words
for its header). A subsequent 288-word allocation uses that space
without increasing BRK. This is a controlled allocator example, not
a measured shell workload. Parsing itself still requires the original
capacity, so the parse-phase high-water is unchanged. Whole-process
peak savings depend on subsequent expansion and allocation order.

## Matched GCC v248 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v21 minimal monolithic | 025126 | 001002 | 12392 |
| v22 minimal monolithic | 025216 | 001002 | 12448 |
| v21 minimal overlay | 021345 | 005113 | 12608 |
| v22 minimal overlay | 021422 | 005113 | 12653 |
| v21 standard, all features | 027667 | 001023 | 13786 |
| v22 standard, all features | 027757 | 001023 | 13842 |

Monolithic and standard images grow 56 words; resident overlay
image grows 45 words. BSS unchanged. Parser payload grows from 2106
to 2120, startup remains 380, bundle 2498 -> 2512. The 2120-word
window is exactly occupied by the parser, with no remaining headroom.
The packer verifies the matched pair. Rounded overlay extent remains
13312, PS samples 14336 in both live tests. Initial deficit to 12K is
365 words excluding dynamic demand. The 1024-word stack reservation
is unchanged. There is no measured new APR-page saving, full-process
high-water or performance improvement. The resident cost is accepted
for this stage because reclaimable dynamic capacity substantially
exceeds it in larger compound commands; that benefit is workload
dependent, and small workloads can have a net cost.

## Acceptance

Native trim fixture includes all v19 grow/pressure checks plus
terminal shrink, tiny/no-op requests, interior coalescing, payload
preservation, refused BRK shrink, reuse and full reclamation, and
the two-arena example above. GCC v248 on SIMH and AAP PASS.
The v22 parser fixture repeats 29 inputs x 17 capacities (493)
for separate/in-place mode, checks count against the sum of each
node's argv and path records, verifies no count publication on error,
overwrites the unused prefix suffix and checks retained AST data.
Host/SIMH/AAP PASS. Direct parser, compact AST ownership, grammar,
expansion, RUN, builtin, sparse-state, positional, startup, history
and fixed-resource tests PASS. Standard GCC link PASS. The existing
possible uninitialized pipeline PID warning remains. No new
compiler/assembler fault identified.

Two real-DCS diagnostic runs using the accepted prebuilt 96K KCC
kernel and DAS V14 artifacts, private GCC v248 DSH: 23/23 AST,
redirection, multiline SOURCE and stored function tests; 33/33
expansion, alias/glob, substitution and nested SOURCE/function tests.
Both orderly HALT, D6FS CLEAN. No new KCC compilation. Pipeline
root-I/O, full-GCC boot, full language/job-control conformance,
maximum stack/VM and DTFS/TSFS acceptance remain open. No bytecode
executor, kernel change, installation or commit.

Tests in daimos-testkit:

    tests/validation/daimos-dsh-heap-trim-20261207-v22.sh
    tests/validation/daimos-dsh-inplace-ast-20261207-v22.sh
    tests/validation/daimos-dsh-compact-ast-live-20261206-v11.sh
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh

Evidence under HOME/tmp:

    dsh-trim-v22.O4DLYK
    dsh-heap-trim-native-v22.Kt1WPu
    dsh-inplace-ast-test-v22.gYvQIJ
    edcore-dsh-live-v4-kcc-off.YLxAuq
    edcore-dsh-live-v4-kcc-off.JVyLJ9

Next: reduce resident size and measure whole-process high-water under
matched workloads. Evaluate a compact executable representation,
including the cost of the interpreter and its stored functions. Keep
pinned parser and complete resource limits; no unmeasured stack cut.
