# DSH shared transient scratch and direct completion (V43/V44)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## V43 shared scratch

The interactive input line is no longer live after script feed has
copied the tokens. V43 uses the same union for the 31-word packed input
line and the 48-word short RUN block, when completion is disabled.
RUN still accepts up to 192 words and allocates an exact-sized block
for larger requests. The minimal chained shell changes from 12617 to
12586 initial words (-31 BSS, no additional code). The rounded floor
remains 13312. Both completion configurations pass the host RUN test
(4225 length pairs, bounds and failure cleanup); startup and group
publication tests also pass. The new host BG check verifies recency
after slot reuse and selection of the next stopped group.

V43 on the V42 GCC system: 120/120 conformance, 10/10 wide RUN,
25/25 nested SOURCE/function/loop tests. Matched instrumented wide
controls V42 and V43 each 10/10, BRK peak 14088, VM peak 14336,
SP max 12625. Matched V43 nested 25/25, BRK 14038, VM 14336,
SP 13118. All successful media CLEAN. No 12K page-boundary gain yet.
The VM observer used here does not emit overlay I/O events; the V43
startup-only I/O proof is not renewed by these runs. The historical
V34/V37 no-reload evidence remains separate. Live multi-job default
BG and the external-stop/device-blocked TTY case remain open.

## V44 direct completion

The old DSHCOMP executable scanned the generated command index or
directory in a separate process. Its linked image is 2160 words,
BSS 45, initial with stack and origin 3245, rounded 4096 words.
The parent used PIPE, RUN, WAIT and a counted result transfer.

V44 removes that executable, its source, build rules, manual and
image entry. A new small dsh_complete_v44.c module streams packed
SIXBIT candidates using the existing S6REC reader and directory
syscalls. It retains one candidate and a longest common prefix;
ambiguous matches are streamed directly to the terminal. It does
not enter the executor during editing. No new heap allocation or
module BSS. All descriptors are closed on success or error. Missing
or invalid input produces no completion rather than blocking normal
command execution. Existing simple command/path selection policy is
unchanged; no semantic option-completion feature added.

The entire implementation, declaration, object selection, source
dependency and generated command-index installation are conditional
on DSH_ENABLE_COMPLETION. The editor calls it only under that gate.
The shared V43 input/RUN union is now safe in both profiles. Explicit
disabled host object has no symbols. Fresh minimal D6FS system has
neither completion object nor DSHCOMP nor COMMANDS.s6rec. Matched
GCC v260 minimal chained DXR and DSHOVL02 are byte-identical to V43.

| Profile | Before | V44 initial words |
|---|---:|---:|
| Chained minimal (V43) | 12586 | 12586 |
| Monolithic minimal | 12569 | 12569 |
| Monolithic standard-111 (V42) | 13998 | 14180 |

Standard adds 182 initial words net (including -31 BSS from shared
scratch); the completion object has 362 TEXT, 5 DATA and 0 BSS words.
The temporary 4096-word helper process is eliminated. Standard PS
logical VM remains 15360; minimal remains 14336 in matched tests.
PS is not a high-water measurement. Standard completion still resides
in the monolithic image; moving it into a pinned optional interactive
overlay and measuring the full stack/pressure envelope are open.

## Acceptance

Host production completion and actual packed text reader: 21 cases,
including malformed/truncated index, prefix and listing, missing
directory, I/O refusal, unchanged input and exact descriptor close.
No process syscall stubs are linked; disabled object has no symbols.
Existing RUN, editor input, group publication/BG recency pass. Native
manual coverage: 77 public, 1 private, 26 optional manuals PASS.

Fresh 96K GCC v260 standard-111 with matched V40 private SIMH:
139/139 probes PASS (115 language, existing 12 input/shutdown,
12 new completion probes). Tests include real TABs, shared prefix,
double-TAB listing, unique/relative/root path, missing match and
absence of DSHCOMP. 28212 TX bytes, zero stalls/drops, orderly HALT,
D6FS CLEAN. The first run's prompt oracle confused completion redraw
with command completion; the second test-driver attempt stopped after
the redraw probe. Both runner defects corrected by an explicit
dsh-redraw terminal mode that waits for the second prompt and
continues the session. No shell workaround or relaxed text oracle.

A separate private SIMH instruction observer identifies the linked
completion entry by its map and instruction signature, tracks the
caller return PC and stack, and records the actual user UUOs until
return. All 24 focused guest probes pass. Ten completion calls issue
149 UUOs in total, all filesystem or terminal operations; zero RUN,
PIPE, WAIT, process-control or BRK calls. Maximum extra stack depth
within completion is 61 words. Orderly HALT, zero DCS stalls/drops,
D6FS CLEAN. This is measured focused-case stack use, not a worst-case
bound. Testkit: tests/validation/daimos-dsh-completion-observer-20261207-v44.py.
Evidence: HOME/tmp/edcore-dsh-live-v4-gcc-on.TRvrOZ and observer-v44
under the V44 evidence root.

Evidence roots HOME/tmp/dsh-scratch-v43.wAMZCE and
HOME/tmp/dsh-completion-v44.mlA9q6. V44 final standard live run:
HOME/tmp/edcore-dsh-live-v4-gcc-on.Qg4WWc. Builds system-standard-v2
and system-minimal-v44, chained minimal/minimal/userland/dsh-overlay-v32
(relative to V44 evidence root: minimal/userland/dsh-overlay-v32).

    minimal DXR 5b9fbd5871d9a4d9036603909296662d336523ff7491387b54cd5ba310d4af4a
    DSHOVL02    9880a33a08d116f07a176e9bc8bc2b0785a30ad0ae27eb1f32004fd7e39eb604
    standard    ca4fdf184df5dbd61737e62e532006d8cf4d857e7d24e33752757cf7e2a9a8d3

Testkit new host daimos-dsh-completion.{c,sh} and
probes/daimos-dsh-completion.txt. Historical native KCC
resume test accepts either old helper-bearing or new helper-free
candidate; multitty/DPY smoke checks now reject stale DSHCOMP.
Those larger smoke tests not rerun. No install or commit.

2026-12-14: Canonical host runner requalified with the existing shared
SIXBIT reference helpers: 21 cases, two close refusals and disabled
completion symbol gate PASS. Native guest qualification not repeated.

## Current semantic policy and retained probe (2026-12-14)

The historical direct path completion probe predates the semantic
completion policy. ECHO now has an explicit STRING operand descriptor
and must not complete path-like strings. The canonical probe retains
all six original path output checks using an unannotated shell
function that echoes its first argument; the ordinary path fallback
applies because the function has no descriptor. An explicit ECHO
STRING negative control verifies the documented refusal. The existing
dsh-redraw terminal mode is accepted by the probe format checker.
No shell implementation or descriptor policy changes.
