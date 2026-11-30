# KCC v65l: capacity-only PCODE continuations

KCC 51cb6f6; PDP10-testkit 815ac3b5; parent d99dd7e (v65k).

## Stream contract

KPCODED v23 adds STREAM_BEGIN_V65L (record kind 29, no payload).
The first optimized ring overflow opens a streaming region. Later
overflow drains serialize their finalized slots into that same
region. An explicit flush closes the region with FLUSH_END, even
if the allocator ring has become empty. Non-overflow flushes keep
their ordinary bounded FLUSH_BEGIN/END contract. Unoptimized output
retains its immediate emission path. A v22 reader rejects v23 and
the new reader rejects v22; deploy matched native phases together.

KOPT accepts only PCODE, symbol metadata, and the terminal flush
inside either block type. Ordinary blocks reject more than 256 slots.
Streaming regions drain a full 256-slot window before accepting the
next instruction. Every window uses the conservative all-ACs-live
mask; no lookahead across a consumer capacity cutoff is claimed.
No label, fixed expansion, volatile flush or external-definition
symbol lifetime boundary may be crossed. Symbol metadata is scoped
as before; producer label reuse is permitted only after semantic
flush. Deleted slots are canonical NOPs with no symbol or operands.
The integrated/reference backend uses the same post-finalization
order and window size; it has a separate 256-slot buffer. Production
native KGEN does not allocate that buffer, and native KOPT reuses its
existing record-storage union. An optional native integrated/core
build therefore has a higher buffer footprint than before; the four
production native phases are measured below.

## Verification

test-kcc-continuation-v65l.py drives 520 slots through the real
producer with MAXCODE=64 and 16 and replays with a KOPT built for
MAXCODE=16. Assembly is identical. Repeated TLZ pairs across producer
capacity boundaries fold; conditional pairs, a pair straddling a
256-slot consumer cutoff, and two copies separated by a semantic
flush retain their slots. A 16-slot case empties the producer by
dropping the sole remaining instruction after overflow; the explicit
empty flush still closes the streaming region. Stale deleted symbol
operands serialize as canonical NOPs. Both generated programs execute
on PDP-6 and check the final 36-bit result. Ten malformed-stream
rejections cover nested begin, invalid payload, incompatible version,
missing end and embedded text. The 82-case integrated/split-phase
suite, 32 address executions, v65j 15 valid/18 malformed tests, v65k
8 focused cases, and KPCODE format tests pass. Policy guard outcomes
remain 132 pass/260 policy_fail with identical failing keys/status.
No historical failure cohort was reclassified. Native build retains
the same seven existing warnings as v65k.

## Native static footprint and installation

Decimal 36-bit words, image plus BSS:

| Phase | Image | BSS | Total | Delta v65k |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31820 | 3464 | 35284 | 0 |
| KPARSE | 58222 | 3301 | 61523 | 0 |
| KGEN | 60407 | 1398 | 61805 | +32 |
| KOPT | 24958 | 3785 | 28743 | +44 |

KGEN BSS increases by seven words (stream state and canonical NOP).
KOPT BSS is unchanged. The production ring remains 64 slots. Static
KGEN still exceeds the 56K target by 4461 words; native guest
execution and dynamic memory peaks remain unverified. Native images
link and pass DXR validation, but were not installed. Host compiler
installed through local.tar.gz; prior binary backed up. Installed
SHA256 6225fea5cbeb70214ffe055c3978589991b29776e652edceba5867348f7c5b98.
Archive SHA256
7d146061ed34be071b7855f4a162d49ceaa3c530e8ccfc9a9d2647c16f5c8422.

Evidence: HOME/tmp/kcc-cont-v65l.NsEWoKla/ (continuation.log,
phase.log, policy-v65l/, ea.log, v65j/v65k and format logs, native-v65l/,
install-v65l/).

## Remaining work

The producer's foldtrna still runs before serialization; it may rewrite
successors and interacts with newskip/unskip. Transfer only after a
finalized matcher proves skip slots, instruction expansion, and incoming
edge behavior. Keep the generation-time shared conversions in KGEN
until their callers no longer require them. Register live-out remains
all-live; actual KGEN code removal and smaller production ring are
open. This increment improves optimization coverage, not native KGEN
resident memory.
