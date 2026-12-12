# DSH heap compaction (V96 and V97)

Private V95-derived compact minimal shell. C-only changes; no new
hand-written assembler, kernel ABI, stack reserve or language limits.
Regular production heap source remains unchanged. Exact old heap objects
reproduced before replacement, retaining V77 removal of the unused
minimal-profile try entry. Public try remains available in source.

## V96: bounded native arithmetic

Heap extents and addresses fit the PDP-6 18-bit word address space and
signed native 36-bit int. Preserve unsigned admission checks and BRK
failure/overflow checks. Signed internal extents, ordered address scans
and remaining-page calculations reduce unsigned comparison sequences.
Allocation policy, two-word header, free-list order, optional allocation
policy, cache eviction and coalescing unchanged. Shared split/scan trials
were no smaller; predecessor-rescan free was larger. Not selected.

## V97: one-word live header

A live block stores its total extent immediately before the payload.
The next-pointer word of the free block is the first payload word while
live, and becomes a link only after release. Minimum allocated extent
is two words (size plus at least one requested word), so a free header
always fits. Splitting/trim can release a two-word free extent; a single
remaining word is absorbed. The grow split reads the old successor
before overwriting an overlapping header, preserving a one-word shift.
Keep public admission limits unchanged. Native var/argv helpers use
only public heap calls, not private header offsets. All callers and
owned heap blocks must use the same layout; no live migration.

| Private minimal | V95 | V96 | V97 |
|---|---:|---:|---:|
| Heap TEXT, unused try removed | 290 | 264 | 262 |
| Heap DATA/BSS | 0/1 | 0/1 | 0/1 |
| Resident image octal | 017011 | 016757 | 016755 |
| Resident BSS octal | 003403 | 003403 | 003403 |
| Parser window | 1578 | 1578 | 1578 |
| Initial VM words | 10524 | 10498 | 10496 |
| Live allocation header words | 2 | 2 | 1 |

Net -28 initial words, remaining256 to10240. One less header word per
live allocation, less internal fragmentation possible. Native fixture
64 simultaneous one-word allocations:192->128 actual BRK words, fully
reclaimed. This is a controlled workload, not a whole-shell peak bound.

## Qualification

V96: actual old/new allocators, existing V19 growth, V22 trim and V5
pressure fixtures on GCC/KCC SIMH/AAP,24/24 executions PASS including
controls. Frozen V95 source byte-identical to commit67b7bdb7. Matched
AAP whole-fixture instruction counts:

| Fixture | GCC V95 -> V96 | KCC V95 -> V96 |
|---|---:|---:|
| Growth | 3718 -> 3485 | 4705 -> 4485 |
| Trim | 6320 -> 6007 | 8007 -> 7699 |
| Pressure | 1370 -> 1324 | 1596 -> 1548 |

V97: independent word-occupancy model (not free-list links),640 mixed
alloc/try/grow/trim/free iterations per native configuration, plus 64
minimum extents, exact addresses/BRK state, invalid sizes including
high-bit unsigned request, refused BRK, live payload checks and full
reclamation. Separate targeted boundary fixture checks actual cache
release on allocation and growth across page boundary, minimal free
remainder, one-word overlapping header split with successor retained,
refused shrink/grow/query and exact tail reuse. Both V96 control and
V97 pass GCC/KCC SIMH/AAP,16/16 executions including controls.
Matched boundary AAP whole fixture GCC2452->2440, KCC3111->3084;
model fixture GCC1586833->1497545, KCC1935321->1817077. Model counts
include reference work and layout-dependent paths, not pure allocator
or whole-shell timing. Injected BRK failures are mocked syscall returns,
not full actual kernel global-memory exhaustion.

V96 and V97 full149/149 each on V91 GCC/KCC kernels (596/596 total),
all four root images CLEAN, orderly HALT. PS12288 words for all four,
not peak. Both complete overlay manifest pairs and all four original
DXR/bundle hashes reproduced exactly per version. No installation or
commit. Native full KCC compact shell, full standard/tape and pressure,
actual runtime high-water and production integration still open. The
regular layout-dependent V19/V22/V5 checks remain unchanged; integrate
V97 with generalized new tests rather than altering old measurements.

## Identity and reproduction

V96 normal DXR f12d444811acf1393452c445f508280cf76899c1d50b2aa3ef8ff5d1b614ba40
V96 normal bundle d9586a57b9321ec9e41d359a88806271970844ed2c2a310f4fef1dc67bdec18d
V96 STRIP DXR 45f10aebe481a649069838750b801fe23f00b2037fe12b42c3e8adac0a95f827
V96 STRIP bundle 0db73319f007fd58dbc05e98ceaa4f25950d3d0b817f64e847eaad162e618864
V97 normal DXR af17192170487b5d676e2cfebc673c33fd3ce2923efdde82f64284e8ff999086
V97 normal bundle 2cf0922cacd8b74c199c9730e233996a4711cc435f4bb3c0aa609f4be56a9bcb
V97 STRIP DXR 584fa59a8a16d759f7c5165f2f769b73be10db480cce3988ca7b8d025da865a0
V97 STRIP bundle 85cdc3dac29f51e4bccb344ee51ba401e23332c561ff912b80247cb42219890d

Testkit tests/experiments/daimos-dsh-heap-20261208-v96.c and v97.c,
heap-control-20261208-v96.c, heap-test-v96.sh, heap-layout and
heap-boundary-v97.c/.sh (full names prefixed daimos-dsh and dated),
heap-link-v96/v97.py and dsh-v96/v97-replay-20261208.
Evidence HOME/tmp/dsh-heap-v96.c8IvxU,dsh-heap-test-v96.d01EAz,
dsh-heap-layout-v97.KdomnU,dsh-heap-boundary-v97.WbVdw5,
dsh-heap-link-v96.sgitowt3,dlink-strip-dsh-v76.2s6uq8eb,
dsh-heap-link-v97.j32fb5_i,dlink-strip-dsh-v76.rk5j0b9x,
dsh-v96-replay.je56j3o7,dlink-strip-dsh-v76.7jdp749h,
dsh-v97-replay.acfbf2v6,dlink-strip-dsh-v76.rxpzeyiu,
edcore-dsh-live-v4-gcc-off.bpCzON,kcc-off.3i9pLv (V96),
gcc-off.nkKDJ8,kcc-off.H9NtF8 (V97).

## V199 production integration (2026-12-09)

The regular allocator now matches the tested V97 source byte for byte.
See DSH.MD (V199) for source-matched production measurements and
qualification. The earlier private-shell measurements above remain
historical.
