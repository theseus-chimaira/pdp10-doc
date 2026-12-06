# DSH: discardable packed history and heap-tail release (2026-12-06, v5)

## Cache and persistence

The shared EDCORE line editor is unchanged. History is still optional
at build time (DSH_ENABLE_HISTORY=1). The old eagerly allocated
sixteen-by-31-word cache is replaced by variable-length SIXBIT records.
Each record has a next pointer, character count and ceil(length/6)
payload words. The existing heap adds two header words and can absorb
up to two unused words when a free block is too small to split.

The cache retains at most sixteen records and charges the conservative
payload-plus-six cost against its 512-word ceiling, including allocator
overhead. A 30-character command normally costs nine words in the heap
instead of its former 31-word slot; sixteen such commands cost 144
instead of 498 words (including the old block header).
Oldest entries are evicted first. Without a file, discarded entries are
lost; with persistence, they can be retrieved on demand.

History is no longer eagerly read at login. A cache miss scans the
S6REC file using the existing bounded reader, keeping only the last
sixteen nonempty record offsets in a stack array. It seeks to the
requested record and copies it into the caller's line without using
the heap. A corrupt tail preserves valid-prefix recall and produces
the existing diagnostic at recall rather than startup.
An append failure preserves any cached local command and suppresses
disk fallback until the divergent cache is discarded. The history
file is not rewritten or truncated. Cache hits reflect recent local
commands; disk misses observe the current file, not a transactional
snapshot across simultaneous appenders. Long history files can make
uncached recall slower than the previous eager-load implementation.

## Pressure and physical pages

The DSH shared heap now offers dsh_heap_try for optional allocations:
it can reuse free blocks or extend the exact break within the current
1024-word APR allocation, but cannot request another physical page.
This matters because actual BRK NOMEM may terminate the requester.
When a required allocation cannot use a free block and would cross
a page boundary, the allocator discards history once and retries
before requesting growth. This is a local allocation-pressure hook,
not an asynchronous system-wide memory-pressure notification.

Free blocks are coalesced as before. If the merged block is exactly
at the current break, BRK returns its tail to the kernel and removes
the free-list link only after success. Failed shrink preserves the
free-list entry. Interior holes remain available to the allocator.
No new syscall, kernel structure, or change in OOM policy is needed.
Mandatory allocation is not artificially capped at 16K: the existing
shell-language contract must be preserved while reducing actual demand.

## Measured GCC sizes

Installed GCC 3.2, PDP-6, -Os. The existing 16K initial-VM and 036000
image gates were unchanged. Counts are decimal words except octal columns.

| Profile | DXR image octal | BSS octal | Initial VM request | Margin |
|---|---:|---:|---:|---:|
| History off | 031650 | 002751 | 15777 | 607 |
| History on | 032727 | 002772 | 16353 | 31 |

With history enabled, the linked image grew by 213 words and BSS by
two relative to v4. The actual logical VM during PS in the 96K live
fixture fell from 19456 (v4) to 17408 words (v5), saving two APR
pages. Both the original twelve-probe v5 run before the budget guard
and the final 29-probe run report 17408. This is a sampled logical
VM extent, not physical-residency or high-water proof. The strict 16K
runtime target remains one page away in this sample. The initial
request is within 16K, but only 31 words of initial margin remain.
Further savings should focus on AST/argv and resident code.

## Acceptance and evidence

All automated tests are in daimos-testkit:

- tests/host/daimos-dsh-history-cache-20261206-v5.sh: packed cache,
  oldest eviction, zero optional budget, conservative 512-word limit,
  persisted recall without cache, failed append and corrupt suffix PASS.
- Updated history source contract and unchanged shell resource contract PASS.
- Existing six-case DSH input transcript test PASS.
- tests/validation/daimos-dsh-heap-pressure-20261206-v5.sh: native GCC
  SIMH and AAP PDP-6 tests of the production allocator with a simulated
  BRK. Optional refusal without growth, cache eviction before growth,
  coalescing, preservation of live data, failed shrink and tail return PASS.
- tests/validation/daimos-dsh-history-live-20261206-v5.sh: 29 DCS probes
  PASS, including sixteen long commands and recall of the sixteenth
  newest, which cannot fit in the bounded cache. GCC DSH runs on the
  pre-existing accepted KCC 96K kernel image for isolation only.
  Final D6FS check CLEAN. No KCC recompilation or production workaround.

Retained evidence under HOME/tmp:

    edcore-history-v5-gcc.h7UvB2              final history-on build
    edcore-history-off-v5-gcc.r2wPy0          history-off build
    dsh-history-cache-v5.dbS6IM               host cache tests
    dsh-heap-pressure-v5.EB537K                native allocator tests
    edcore-dsh-live-v4-kcc-on.RbYO6K           first v5 live comparison
    edcore-dsh-live-v4-kcc-on.je72df           final 29-probe run

No new compiler defect found. The known full-GCC root failure before
DSH starts was not retested in this focused stage. Full shell
conformance, concurrent append ordering, execution speed, and the
strict 16K runtime limit remain unverified. No commit or production
installation. Elvis and EDCORE's editor implementation are unchanged.
