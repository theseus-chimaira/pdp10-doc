# Final backend consolidation (v67b)

Consolidate native KGEN and KOPT following v67a. No new wire
version: KPCODED33 remains the contract. KPARSE is unchanged.

## Changes

- Stream packed string records directly instead of allocating an
  intermediate word vector; eliminate duplicate global symbol records.
- Decode replay strings into existing record storage and symbols into
  their final destination. Preserve symbol links. Validate legacy
  OUTSCON length and byte size before overwriting its prefix.
- Reuse the 2051-word KOPT record union for the switch vector. Forward
  conversion consumes each input before overwriting it; the five-word
  prefix provides slack. The native case entry occupies two words.
  Avoid up to 2046 words of heap payload (plus allocator header).
- Resolve KIR type and symbol references and release their scratch
  vectors before allocating the node arena. Cache the global trailer
  list tail for linear rather than quadratic traversal.
- Remove the unreferenced foldrcse wrapper; exclude dead native
  diagnostic, parser, and legacy string producer helpers. Keep hosted
  dependencies and old stream readers. Use GEN-specific ccoututil and
  ccvla native objects. An intermediate hosted link failed because
  binexp is used by hosted cceval; restrict that exclusion to native
  KGEN and rerun the complete gate. No optimizer features removed.

## Native linked sections (36-bit words, decimal)

| Phase | v67a TEXT | v67b TEXT | DATA | BSS | Static |
| --- | ---: | ---: | ---: | ---: | ---: |
| KCC/KCPP | 32843 | 32843 | 794 | 3125 | 36762 |
| KPARSE | 60510 | 60510 | 1075 | 2283 | 63868 |
| KGEN | 55974 | 55502 | 886 | 1433 | 57821 |
| KOPT | 25653 | 25421 | 765 | 3805 | 29991 |

704 words total TEXT reduction, no DATA/BSS growth. Native
instrumented DLINK relinks match normal DXRs, all five pass dxrcheck.
KGEN has 1842 TEXT words below 56K and exceeds 56K static by 477.
KOPT has 31923 TEXT words below 56K.

## RAM budget and stack analysis

DAIMOS v1991 sources: system/kernel/proc/exec.h, exec_load.s,
vm_pdp6.s, proc_run.s, exec_lowmem_pdp6.s, and
userland/libc/stdlib.c. Origin 16 words, startup and stack reserve
1024 words, APR alignment 1024 words. Initial allocation is
ceil((static+1040)/1024)*1024. Heap starts at its upper boundary.

| Phase | Initial words | Alignment padding | Heap at 64K process budget |
| --- | ---: | ---: | ---: |
| KGEN | 59392 | 531 | 6144 |
| KOPT | 31744 | 713 | 33792 |

The 64K process budget is a planning assumption, not a 64K physical
machine or an OS-imposed 64K address limit. Resident OS, u-area,
other allocations and contiguous extent availability reduce physical
capacity. The PDP-6 BRK path checks the aligned extent against the
arena. Free coalesces blocks but does not reduce BRK; realloc may
temporarily retain both old and new allocations.

Startup uses one metadata word, argc+envc pointers, an extra null
pointer if envc is nonzero, and one count word plus ceil(length/6)
words per SIXBIT string. For example, three argument lengths
29,19,16 with no environment consume 19 words and leave 1005 stack
words. Heap growth does not enlarge the intended stack reservation.
This is a safe layout budget, not evidence of a separate hardware
stack guard at the heap boundary.

Cross-compiled native sizeof probe: NODE 7, TYPE 5, SYMBOL 27,
VREG 7, PCODE 6, tref 3, sref 6, switch entry 2 words.
Allocation headers are two words. Runtime read/write buffers
are 128 words each, allocated on demand.
KGEN node arena alone takes 7*N+2 words; type and symbol
objects, vectors, string data, VREGs, scratch edges, buffers and
allocator fragmentation must be added. Edge scratch payload
3*(T+1)+6*S no longer overlaps node arena lifetime. Released
space may not all be reusable, depending on allocation order.

KOPT retains a symbol ID vector (power of two, starting at 64,
strictly greater than max ID) and 29 words per allocated SYMBOL
including malloc header. Replay storage is already counted in BSS.
The actual 1023-case fixture has 4105/4106 KIR nodes, 28735/28742
node words, and 1026 simultaneously live replay symbols. The node
arena alone disproves universal KGEN fit in 64K. KOPT's corresponding
symbol payload plus headers is 29754 words; with a dense 2048-entry
vector and two buffered streams the estimate is 32064 heap words,
excluding allocator fragmentation, realloc overlap, argv and other
transient allocations. Thus KOPT is near the 64K process limit on
that example, not proven to fit.

Native assembly prologues (increment beyond caller return word):
KGEN kir_read_next 97, readgraph 82, main 11, bootstrap 13.
Their nested path reserves roughly 207 words including return PCs
before callees. Binary expression recursion genexpr/gexpr/gbinary
uses roughly 39 words per level including return PCs. A deeply
nested tree can exceed the 1K stack; no general source-independent
stack bound has been established.
KOPT main 9, replay 29, switch_emit 67, switch_plan 17 plus
return and fifth argument. Balanced recursive switch planning has
at most nine levels for 1023 cases. Budget roughly 300-450 words
for that path including output callees, not a certified maximum.
KGEN graph/statement traversal and KOPT other output paths still
require native high-water measurements.

## Verification

Full phase byte-identity gate PASS (final hosted build). New
PDP10-testkit test-kcc-consolidation-v67b.py: 16 fixture/CPU/mode
assembly identities plus one max-size legacy packed-string replay
identity against v67a, 10 generated-program guest executions,
12 malformed records rejected. Actual 1023-case switch, long
and wide strings, all four packed tail alignments and 2051-word
maximum TEXT record are exercised. Candidate streams no larger
than baseline. Native DXRs linked and validated; these tests
execute compiler output, not the native compiler itself.

Evidence: TMPDIR/kcc-consolidation-v67b.SwFuX0/ (native-third-v67b.log,
identity-final-v67b.log, consolidation-regression-v67b.log,
native-layout-v67b.c/.s and final DXRs/maps). No native DAIMOS
stack watermark, peak BRK or elapsed-time measurement; no commit
or installation performed. Further work should prioritize
dynamic memory and depth bounds rather than additional speculative
static-code relocation.
