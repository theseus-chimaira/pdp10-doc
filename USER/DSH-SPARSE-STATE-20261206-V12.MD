# DSH: sparse alias/job records and direct alias expansion (v12)

The fixed-capacity tables now contain pointers to live records.
Unused slots are null. Alias allocation occurs at definition,
replacement reuses the record, and UNALIAS releases it. The job
table preserves four numbered slots, process-group association,
serial ordering, status, command label and saved TTY mode.
An existing job is updated in place; a completed job releases
its record after JOBS or WAIT consumes it. Allocation failure
returns the existing store-failure result. No language or
resource limits are lowered.

The alias name lookup is shared by definition, deletion and
expansion. Expansion counts replacement words before moving
the original argument tail backwards (including quote masks).
It then fills the replacement slots directly from the owned
alias text. Empty and oversized expansions fail before modifying
the original argv. No second 24-record expansion array is used
for aliases; wildcard expansion retains its existing scratch.

## Native word costs

| Structure | v11 | v12 empty |
|---|---:|---:|
| Alias slots | 200 | 8 |
| Job slots | 68 | 4 |
| Additional alias expansion argv | 288 | 0 |

Each active alias allocates 24 payload words and each active job
16, plus two allocator header words. At full occupancy the
two tables therefore use 24 more words than the former embedded
records, before fragmentation, but avoid the old unconditional
reservation. The alias expansion scratch saving remains. The
existing heap allocator's mandatory BRK failure behavior is
unchanged; sparse records do not guarantee success under global
physical-memory exhaustion. The shell's stable slot numbers and
table-full behavior remain intact.

## Matched GCC v236 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v11 minimal monolithic | 027705 | 001454 | 14081 |
| v12 minimal monolithic | 027404 | 001054 | 13632 |
| v11 minimal overlay | 023503 | 006215 | 14304 |
| v12 minimal overlay | 023202 | 005615 | 13855 |
| v12 standard, all interactive features | 032144 | 001075 | 15025 |

Both minimal profiles save 193 image and 256 BSS words, 449
total. Standard saves 449 compared to v11. The fixed 2400-word
overlay window, startup/parser payload lengths and 2775-word
bundle size are unchanged. The packer verifies the new pair.
Initial rounded overlay extent remains 14336 words. The 12K
target is still 1567 initial logical words away, excluding heap.

## Verification

Use the same private GCC v236 compiler as v11 for matched size
comparison. No new compiler defect identified; newer private
compiler candidates and the installed compiler were not
requalified here.

Host sparse-state test covers all alias lookups, direct expansion,
quoted tail masks, empty/overflow rejection, full 24 arguments,
job allocation failure, four slots, table exhaustion, in-place
stopped-state update retaining serial/label, release and slot reuse.
PASS. Existing compact AST, startup, positional, EDCORE, history
and resource checks PASS; standard profile linked successfully.

Two real-DCS diagnostic runs using the accepted 96K KCC kernel,
GCC-v236 overlay DSH and accepted DAS V14 artifacts pass 19/19
and 39/39 probes respectively. The extended run covers all eight
alias slots, ninth-entry rejection, replacement at full capacity,
deletion and reuse, complete release, background job completion,
JOBS consumption, WAIT and reuse. D6FS CLEAN both runs. PS samples
15360 logical words, not a VM high-water measurement. No complete
FG/BG or pipeline qualification, full 115-case conformance or
physical tape-I/O trace. The prior independent pipeline root-I/O
failure is still open. No additional overlay reads are introduced
by the new state/expansion algorithms.

Tests in daimos-testkit:

    tests/host/daimos-dsh-sparse-state-20261206-v12.sh
    tests/validation/daimos-dsh-sparse-state-live-20261206-v12.sh

Retained evidence under HOME/tmp:

    dsh-sparse-state-v12.JKDTDg
    edcore-dsh-live-v4-kcc-off.O6lFbI
    edcore-dsh-live-v4-kcc-off.I35klC

Next: reduce resident executor code, then compact the remaining
SIXBIT payloads and improve heap growth. Keep language limits,
stable job semantics and the pinned parser. No production install,
kernel change or commit.
