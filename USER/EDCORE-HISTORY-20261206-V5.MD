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

## V170 navigation/search follow-up

The indexed, prefix and interactive literal substring lookup now share
the same cache and disk reader. A miss scans the valid S6REC file once
and seeks only among the retained16 offsets in the requested direction;
no repeated scan for each candidate. Existing dirty-cache, damage and
close policy retained. VI j/k, /, ?, n are library actions interpreted
by DSH; draft and search query are caller-local stack storage. No new
heap allocation or persistent data. Host tests and GCC96K diagnostic
20/20 CLEAN; see EDCORE-20261208-V169.MD. The 16K release gate and
crash-atomic append qualification remain open.


## V185-V187: ordered persistent history

V184 supplies the explicit D6FS record-append ABI. DSH now issues exactly
one SYS_WRITE_WORDS with SYS_WRITE_RECORD_APPEND per S6REC (1..31 words),
not the generic retry-until-complete helper. The first append opens RDWR,
CREATE, APPEND and scans existing records on that descriptor using the
bounded shared S6REC reader. A damaged or unreadable suffix stops writes
for the session; no automatic repair or truncation. If found before any
local append, valid prefix entries remain recallable behind unpersisted
local cache entries. A later ambiguous cache/disk divergence preserves
the previous conservative disk fallback until cache discard. Exact
positive count means committed, -1 unpublished, -2 unknown. An unknown
or unexpected count or close refusal blocks further persistent writes
for that session; cache eviction/discard cannot reset the write block.
Known refusal retains RAM recall without retrying the failed command.
After discard the file can be read again; this does not authorize writes.
No external file replacement, rewriting or truncation while cooperating
shells are using it. First validation is once per session, not a rescan
on each append. Existing read/format errors share the damage diagnostic.
Persistence requires read and write access to D6FS; empty HISTFILE disables
it, unset uses HOME/.DSH_HISTORY. No format change or extra static words.
Existing cache16/512 retained. First validation uses 19-word reader state
and the existing record buffer; actual peak stack remains unmeasured.

| Standard DSH | Old image (octal) | New image (octal) | Delta words | BSS (octal) |
| --- | ---: | ---: | ---: | ---: |
| GCC | 043614 | 043773 | +111 | 000373 |
| KCC | 055146 | 055350 | +130 | 000373 |

Same-source, same-toolchain builds. GCC initial19718 rejected original
16K/image gate; KCC still oversized. Diagnostic links only. Minimal
history-off interactive DOBJ byte-identical with both compilers.
KCC V178 96K kernel, source-matched diagnostic GCC and KCC DSH:
29/29 probes each, offline extracted histories byte-identical, 29
complete records/558 words; all 16 long commands and evicted oldest
recall verified. PS samples logical VM21504 (GCC),25600 (KCC), not
physical residency or high-water. Host record outcomes, original
cache and VI19/19 pass; native GCC allocator pressure SIMH/AAP pass.

V186 starts with a valid record and truncated suffix, five words total.
Both compiler builds pass six probes over two boots each. Local RAM
recall and valid prefix recall work before and after reboot; exact
original file preserved, final filesystem CLEAN. V187 two real CTY/DCS
sessions submit both commands each round before waiting; eight rounds
per compiler, 16 exact appended records and HALT, unchanged original
prefix, fresh login recalls a persisted record and shuts down CLEAN.
Three-session CTY/DCS/GE first concurrent command stalls on both V185
and baseline GCC DSH; root cause remains open. This is not exhaustive
scheduler/lock coverage, nor physical torn-media immunity.

Exact V185 source adopted, no commit or installation. Tests in testkit:
`tests/host/daimos-dsh-history-record-20261209-v185.sh`,
`tests/validation/daimos-dsh-history-damaged-20261209-v186.sh`,
`tests/validation/daimos-dsh-history-sessions-20261209-v187.sh`.
Evidence HOME/tmp/dsh-history-v185.ovxwtCkD (all logs and paths),
including diagnostic shell links, before/after raw histories, source
and old/new cost evidence. Full standard/minimal RAM targets and
regular release qualification remain open.
