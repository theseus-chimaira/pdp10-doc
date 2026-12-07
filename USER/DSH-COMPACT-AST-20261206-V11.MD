# DSH: exact token arenas and compact AST nodes (v11)

V21 reuses the lexer token arena at the parse boundary; see
DSH-INPLACE-AST-20261207-V21.MD. The original v11 measurements
below describe the earlier separate argument arena.

The subsequent sparse alias/job implementation is documented in
DSH-SPARSE-STATE-20261206-V12.MD; the measurements below describe v11.

## Token lifetime and allocation

The existing lexer accepts a null token-array argument to count
and validate the source using one temporary token. The same lexer,
not a separate approximation of the grammar, performs the fill pass.
The caller allocates exactly the counted token records plus any
previously collected tokens and inter-line separator. Both passes
enforce the existing 32-token bound and use the resident parser
overlay; neither requires additional overlay or media reads.

An empty or comment-only line allocates nothing. A lexical failure
does not replace unfinished input. On successful growth the old
tokens are copied and the old allocation released. The resulting
arena is freed before AST execution as in v9. The 17-word token
representation is unchanged: a two-token command now requires 34
payload words, rather than the old fixed 544-word allocation.

Counting adds a second in-memory lexical pass. For multiline input
the old and new allocations briefly coexist; allocation accounting
must include this transition and heap fragmentation. In-place
growth and compact token payloads remain useful follow-up work.

## AST path storage

The fixed AST node shrinks from 31 to 9 native words. Instead of
two embedded twelve-word SIXBIT paths, the node holds two path
pointers. Ordinary argument records grow from the front of the
existing argument arena, and paths grow from its back. Every
allocated record corresponds to a distinct consumed source token;
the existing ntokens-record allocation is sufficient. Repeated
redirections of the same kind reuse their path record, preserving
the previous flags and last-path selection semantics. The parser
does not create references into the temporary token arena.

Function copying counts actual argument and path records and clones
the latter into the function's owned allocation. The emitter and
executor follow these pointers. No grammar, node count, argument
count or function limits are reduced. A path uses one sixteen-word
argument slot even though only its twelve-word SIXBIT field is
needed. Stored nodes with two paths can therefore occupy more
payload than before; ordinary nodes and single-redirection nodes
occupy less. The temporary AST benefits from the smaller node
array without increasing the existing argument-arena capacity.

## Matched GCC v236 build measurements

| Minimal profile | Image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v10 monolithic | 027551 | 001454 | 13989 |
| v11 monolithic | 027705 | 001454 | 14081 |
| v10 overlay | 023364 | 006265 | 14265 |
| v11 overlay | 023503 | 006215 | 14304 |

The extra allocation and ownership code grows the initial
monolithic image by 92 words. The measured parser payload is
2383 words, startup payload 380, bundle 2775. Reduce the verified
window capacity from 2440 to 2400; the packer still rejects an
oversized payload. The overlay build increases initial demand by
39 words but remains rounded to 14336. The standard GCC build with
all interactive features links at 15474 initial words.

## Verification

The new host collector/AST test compares count and fill results
for every capacity 0 through 32 and representative valid and
invalid lexical input. It checks full token capacity, exact
allocation, empty input, growth, preservation on lexical failure,
interleaved and repeated redirections, and independently owned
function copies after source storage is destroyed. PASS.
The existing direct parser, minimal startup, EDCORE input, history,
positional expansion and fixed-limit checks also PASS.

The v11 GCC overlay shell passes all 23 DCS probes on the accepted
96K KCC diagnostic kernel with the accepted DAS V14 artifacts.
The suite covers direct input/output redirection, function
definition/redefinition with redirection and append, simultaneous
input/output paths, multiline SOURCE with a blank line, external
commands, PS and orderly HALT. D6FS postflight CLEAN.
PS reports 15360 logical words, as in the v10 sample (different
workloads). The extra matched high-water observer builds were
cancelled under host CPU contention before either run completed;
no measured reduction of the VM high-water is claimed. The
calculated data-structure savings are not a physical RAM trace.

The previous pipeline root-I/O blocker has not been retested here.
No new compiler fault observed; GCC v236 remains private.
Full conformance and physical tape I/O acceptance remain open.
No new overlay transition, kernel change, installation or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-compact-ast-20261206-v11.sh
    tests/validation/daimos-dsh-compact-ast-live-20261206-v11.sh
    tests/validation/daimos-dsh-vm-observer-20261206-v11.py

Evidence under HOME/tmp:

    dsh-compact-ast-v11.o3het5
    edcore-dsh-live-v4-kcc-off.XPCTFF
    dsh-vm-observer-v11.UM88PV (cancelled build)

Next: improve token growth, then reduce resident code and fixed
state. The 12K and 8K goals still require structural savings;
do not lower limits or add frequent overlay transitions.
