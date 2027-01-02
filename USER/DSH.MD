# DAIMOS DSH current summary

Source-linked status: 2026-12-07, V54 accepted shell; V47 literal-pooling
experiment only. This summary describes the implementation and measured
results. All DSH development tasks are in DAIMOS TODO_USERSPACE.MD.
USER/DSH_DESIGN.MD defines the language and ABI contract;
DAIMOS PROJECT-STATE.MD and the versioned DSH reports retain test history.

## Common background worker contract (2027-01-02)

Standard and minimal DSH now reject background jobs within pipeline
and streamed group workers with status 126 before launch. The obsolete
local background supervisor, zero-command-count subtree sender and
worker-only background publication sink handling are removed. Admitted
nonempty RUN snapshots and streamed top-level group framing are unchanged.
Normal background jobs, top-level background groups and nested foreground
pipelines remain supported. Exact scoped child cleanup and ordinary job
control retain their prior semantics.

Matched initial VM words (including the EXEC stack): GCC PDP-6/KA10
minimal 11666/11753 (-45 each versus the pre-worker baseline),
standard-111 18173/18299 (-114 each); KCC KA10 standard 24635 (-131).
After worker removal alone, the additional counted-record reductions
are 18 words minimal, 15 standard and 22 KCC standard. All five DXRs
link and validate; the toolchain, stack reserve and resource limits
are unchanged. The counted-record pass does not grow BSS.

PATH uses a compact immutable counted name. WHENCE and TRAP borrow
admitted argument records instead of copying fixed-size strings; on
GCC PDP-6 their frames fall from 18 to 7 and 13 to 2 words respectively.
ALIAS lookup and ordinary non-wildcard arguments also avoid copying.
Active glob patterns retain their private copy while the original is
freed. The ALIAS and GLOB fast-path changes are together TEXT-neutral
on GCC PDP-6. No timing or peak memory measurement is claimed.

Seven host test groups pass, including the snapshot differential fixture,
executor, scope cleanup, job progress, RUN/EXEC, FD ownership and grammar.
Native PDP-6 SIMH 96KW, reused GCC kernel with private media, passes
64/64 minimal and 98/98 standard probes (18/18 common background-worker
probes per profile), including PATH, EXIT trap, alias, glob and argument
boundaries. Both orderly HALT/D6FS checks are CLEAN. PS logical VM is
12288/18432 words. Standard's history-specific probes and KA10/KCC
runtime remain unqualified in this pass. Evidence:
`$TMPDIR/dsh-record-views.v4B148`; worker-only baseline:
`$TMPDIR/dsh-no-nested-bg.eQjWdQ`.

## Contextual compound depth

Compound nesting is tracked by grammatical command entry and accepted
closing keywords, not by every unquoted keyword token. Ordinary
arguments such as `DD IF /CONFIG/A OF /TEMP/B` do not start multiline
input. Unmatched compound terminators in command position are syntax
errors. Existing contextual stop masks remain in force. The grammar
and independent parser oracle pass in both profiles (2026-12-30),
with native DD command execution confirmed on PDP-6 and KA10.

## Lexer, parser and option-scanner register pressure

The quoted escape reader advances its existing source cursor before
fetching the next character, rather than retaining both old and next
indices across the call. The simple-command parser keeps the bounded
start index in the unpublished header's span field and returns the
finished header index from its private finish helper. The span is
replaced with the actual extent before publication; argument and
redirection layout are unchanged. The joined substitution length
also serves as the nonempty-part test. GETOPTS initializes its partial
option offset immediately after the OPTIND lookup so the borrowed
view need not remain live through scanner setup.

These four GCC -Os PDP-6 spills are eliminated. Lexer, parser and
executor TEXT respectively change from 273 to 269, 1203 to 1201 and
6612 to 6611 words; KCC KA10 TEXT changes from 328 to 325, 1666 to
1642 and 9104 to 9104. Public ABI and language contracts are unchanged.
Host grammar and parser oracle pass in both profiles. Timing and the
full release sweep remain separate qualification tasks.

## Simple-command cleanup register pressure

The simple-command executor snapshots the three saved pipe bits at the
redirection boundary. A private fourth bit records ownership of the
attached text sink; only the three pipe bits are restored. Attach failure,
non-owning attach and external dispatch preserve the existing cleanup
paths. This removes two verified GCC -Os PDP-6 spill slots; executor TEXT
remains 6611 words (KCC KA10 9104 to 9105). Both host executor profiles
and the semantic fixture pass. The latter was previously blocked by a
shared host SIXMD word-type mismatch, now corrected. The refreshed
2026-12-31 census is 23 DSH spills and 70 in all userland.

## Current focused host regressions

2026-12-14: The canonical builtin-dispatch, diagnostics, packed-text,
parameter, positional-expansion and completion fixtures reside under
`daimos-testkit/tests/host/daimos-dsh-*.{c,sh}`. Current-source host
regression results: 42 builtin classifications; 2145 packed output
cases and 550 diagnostic comparisons; 2896 reader cases in each of two
profiles; 25 standard and 12 minimal parameter cases; counted positional
views in both profiles; 21 completion cases, two close refusals and the
disabled completion symbol gate. The host fixtures reuse the existing
native C reference helpers where native assembly is not host executable.
Earlier packed-output and parameter fixtures are superseded; the old SET
builtin and expanded argument view have been retired in production.
No native guest execution or release qualification is implied.

Further host qualification on 2026-12-14: `daimos-dsh-minimal-start.sh`
passes all 25 cases using the current identity and shared FD reader;
`daimos-dsh-semantic.sh` passes the complete semantic fixture and exact
FD ownership with the current MKFS.DTFS -S SITE DEVICE manual contract.
The shared test library `tests/lib/host-s6.c` contains the existing
find, slice and unsigned conversion reference leaves, also used by
`tests/validation/daimos-init-supervisor.sh` (full/minimal PASS).
The existing scope and WAIT cases, FD ownership and 1153 job lifecycle
cases per profile also pass. The three remaining legacy fixtures have
now been ported: Expand uses the current postfix and per-record argv
ownership, Sparse-State uses packed aliases and resident job slots, and
Cleanup uses exact scoped PID cancellation, current FD restoration,
two-slot selection/recency, and the bounded postfix pipeline collector.
`make test-daimos-dsh-executor` runs all three in both profiles (6/6 PASS).
See [argument ownership](DSH-ARGUMENT-OWNERSHIP.MD) and
[executor state](DSH-EXECUTOR-STATE.MD) for the historical engineering
records. No native guest qualification is implied.

The host GCC 15.2 standalone executor translation unit, compiled with
-O2 -Wall -Wextra -Wmaybe-uninitialized and the same feature flags,
is warning-free in both profiles. The cleanup fixture's included
translation unit still reports pid and inner_pids warnings. The sole
foreground launch caller admits nonzero argc; successful RUN publishes
the PID before its use, and pipeline rollback reads only the written
prefix of length started (zero means no access). Source inspection has
not established an uninitialized read. No artificial initialization or
diagnostic suppression was added. Current portable test oracles reside
in tests/fixtures/native-c-reference; the historical AST parser resides
in tests/fixtures/retired-daimos.

## Implementation and language

DSH is a bounded native SIXBIT shell inspired by ksh, not a POSIX sh
port. It uses counted RUN V2 arguments/environment, WAIT, descriptor
mapping, process groups and controlling-terminal operations. It does
not need fork or a shell-local session abstraction.

The modular implementation under userland/dsh includes the lexer,
parser, evaluator, packed expansion, heap, native variable and SIXBIT
primitives, startup and interactive code. It supports assignments,
variables and exported environment, functions, SOURCE, IF/FOR/WHILE/
UNTIL/CASE, BEGIN and parenthesized groups, AND/OR/NOT, external commands,
redirection, concurrent pipelines and background jobs.

Command and argument expansion is bounded. Alias expansion precedes
ordinary resolution. Builtins precede functions, then external paths.
Within a function, $0 retains shell or script identity; other positional
operands belong to the function frame and are restored on return. V93
corrects the earlier divergence from the frozen contract. External
lookup uses explicit paths and PATH
(default /SYSTEM/EXEC:/OPTION/BASE/EXEC). Public commands are ordinary
executables; private helpers live in /SYSTEM/LIBEXEC.

One standalone unquoted $(...) argument per simple command is supported
through a noninteractive -S DSH worker and native S6REC pipe capture.
The worker command is a bounded sequence of unquoted words, not a
compound list. Captured output is limited to 64 SIXBIT characters; record boundaries
become spaces and trailing record boundaries are removed. A failed
worker, capture overflow or malformed substitution fails the enclosing
command. Embedded and nested substitution are not implemented.
Variable expansion includes $NAME, $[NAME], $?, $$, $#, $0, positional
parameters and $@ (a bounded space-joined word, not POSIX field splitting).
Unquoted * and ? use the same matcher as CASE; no-match preserves the
original pattern. Quotes preserve literal wildcard characters.

DSH -L reads /CONFIG/DSH.PROFILE followed by HOME/.DSH.PROFILE. Missing
profiles are ignored; errors leave nonzero status without ending a login
shell. DSH -C, DSH SCRIPT and nonterminal standard input use the bounded
script engine; no implicit profile loading. SOURCE temporarily installs
a positional frame and restores it afterwards. BEGIN ... END & launches
one noninteractive worker, inheriting exported environment, not private
variables/functions/aliases.

READ NAME consumes one native S6REC record from the current nonterminal
stdin (regular file or pipe), or one character-oriented terminal line.
An empty record sets an empty value; EOF, malformed/oversized record or
I/O failure returns1 without changing the variable. The nonterminal
stdin command reader consumes exactly one record, allowing READ and
children to consume subsequent data. SOURCE retains private buffered
input. V90 repair is in the regular source; native GCC/KCC builds and
focused live tests pass. See DSH-SHARED-STDIN-READ-20261208-V90.MD.

## Fixed limits and memory representation

| Resource | Current limit |
|---|---:|
| SIXBIT word, variable name or value | 64 characters |
| Logical line | 180 characters |
| Argument vector, including command | 24 |
| RUN record | 192 words |
| Exported RUN environment records | 16 |
| Lexer tokens | 32 |
| Active AST nodes | 16 |
| Variables | 64 |
| Aliases | 8 |
| Jobs | 4 |
| Stored functions | 4 |
| Stored function nodes | 8 |
| Function call depth | 3 |
| Pipeline stages | 8 |
| User stack reservation | 1024 words |

RUN path/argument records and combined environment records have an
independent 102-character ABI bound; filesystem components have their
own 24-character bound. Packed tokens contain only used payload and
mask words. AST nodes have an eight-word stride; counted argv and glob
results use actual-length records. Variable descriptors are one word:
18-bit metadata (occupancy, export and two seven-bit lengths) and
18-bit payload pointer. Function descriptors are three words, with
the counted name in the body allocation. The 48-word short RUN block
shares the input-line scratch; wider requests allocate the exact size
and release it after RUN. V49 ordinary and private-worker arguments
share one counted RUN builder; argv indices are initialized only when
live. Heap allocations are bounded by the language
and kernel limits, not by an unbounded shell data structure.

## Terminal and profiles

Interactive DSH owns the TTY in RAW/no-echo mode while reading/editing.
Ctrl-C cancels partial shell input. Foreground children use native
kernel job control; a stopped job retains its saved TTY mode.
FG restores the mode before transferring foreground ownership; a job
without a saved mode receives COOKED. Script/group workers do not seize
the parent's foreground TTY. Pipeline launch failure closes the pipes,
terminates the group and reaps previously started children. V50 also
restores shell RAW mode after failed pipeline launch or refused FG CONT.

DSH_PROFILE=standard defaults to editor=1, history=0, completion=1.
History can be enabled separately; the qualified standard-111 build
has all three enabled. EDCORE supplies bounded SIXBIT editing.
History has a discardable cache of at most 16 entries/512 heap words,
with optional persistent S6REC records (HISTFILE or HOME/.DSH_HISTORY).

Completion is direct, in-process since V44. It scans the generated
/SYSTEM/MANUAL/COMMANDS index for command prefixes and directory
entries for path prefixes. It retains one packed candidate and common
prefix; double TAB streams ambiguous matches and redraws input.
No helper executable, RUN, PIPE, WAIT or BRK is used by completion.
Missing or invalid metadata is nonfatal. The whole code, data and
index installation are gated by DSH_ENABLE_COMPLETION.

DSH_PROFILE=minimal disables editor, history, completion, dynamic
prompts and here documents (V195). Nested background jobs within group
or pipeline workers are now rejected in both profiles. Basic raw line
input and fixed default prompts remain; TAB is
a separator. Normal job control and builtin/function pipelines remain. The chained experimental
overlay build uses one DSHOVL02 file: one-shot DSHINIT, pinned DSHPARSE
and a 426-word optional pinned interactive window. Script workers do
not load the interactive window. No writable scratch/backing store
is required for the shell overlay design. The standard build measured
below is monolithic.

### V115 dynamic prompts

Standard regular source supports dynamic PS1/PS2 as specified in
DSH_DESIGN.MD; minimal uses fixed default prompts since V195.
Private minimal V114-derived V115: resident TEXT +98, pinned interactive
TEXT +3 (429 total), unchanged BSS, initial10278 words versus10180.
Both normal and STRIP pairs verify. Regular GCC monolithic minimal/standard
links pass at12156/13173 initial words respectively. Standard completion
retains PS2 on redraw (one standard-only state word). Prompt host18/18,
ordinary expansion differential126016 cases, real 96K GCC minimal disk
16/16 CLEAN, PS12288 sampled. Full native KCC, standard guest, tape and
pressure/no-reload acceptance remain open. Further size optimization follows
the pending feature phase; the 12/16 KW runtime gates remain unchanged.

### V116 command resolution

Regular and private compact sources implement COMMAND, COMMAND -V and
WHENCE as specified in DSH_DESIGN.MD. The same counted argument vector
and PATH search are used, with no RUN/WAIT for lookup. Private V115-derived
executor TEXT5086 (+209), initial10487 (+209), rounded floor11264 unchanged.
Normal and STRIP bundle verification and four exact replay hashes PASS.
Real GCC compact and regular KCC monolithic96K disk21/21 each CLEAN;
host name classification30 and packed RUN tests pass. Regular minimal
GCC/KCC links: initial12351/15757. KCC PS17408 sampled, not compact or
high-water qualification. Full release qualification remains open,
including native compact KCC and tape.

### V117/V118 native EXEC (partial qualification)

Native V2 adds 38 kernel object TEXT words, zero BSS, and retains V1.
V118 compact initial10666 (+179), executor TEXT5256, extra BSS1; shared
RUN/EXEC packing, exact V116 source controls, both overlay pairs verified.
Real native V2 mask6/6 and DSH18/18 GCC96K disk CLEAN. Same PID/argv/env,
private FD cleanup, nested SOURCE, redirections, functions, substitution,
and normal failure recovery tested. Host RUN/EXEC packing and builtin32
pass; regular GCC/KCC builds link.

### V119-V122 EXEC/FD correctness

V120 fixes the VM_NONE executive-continuation deadlock and protects the
replacement startup vector across postcommit provider close. All four
forced 256K V1/V2 plain and canonical compressed cases pass. Native selector
18 cases and two mutants; dispatcher/close controlled provider test PASS.
V122 executor TEXT5378, initial10788 (+122 from V118), no added BSS.
Private FDs remain >=3, originally absent stdio restored, inherited FDs
preserved, refused restore stops evaluation. Host ownership tests and
native V120 kernel96K V122 EXEC18/18 and FD7/7 CLEAN, including all eight
stdio combinations and inherited FD7 across nested SOURCE/EXEC. Full physical provider refusal and final release/profile qualification
remain open.

### V125 RUN and interactive descriptor ownership

RUN omits mappings for absent standard streams; one presence snapshot
serves both short and wide request construction. Nonstandard inherited and
private shell descriptors are not mapped by RUN. V125 executor TEXT5428,
compact initial10838 (+50), no added BSS. Native 16 child cases (8 stdio
patterns, with/without stdout redirection), FD7/7 and EXEC18/18 CLEAN.
History/completion share private FD acquisition/close; host read/write and
close refusal tests pass. Regular standard GCC/KCC links pass; GCC initial
13720 history off, 14330 history on. Full release/profile qualification
remains separate.

### V127 common GETOPTS scanner

`libc/s6_getopt-v1.c/.h` is a zero-heap, zero-global-state reusable
SIXBIT scanner. DSH retains only variable publication, cursor and adapter.
Compact scanner198 TEXT, executor5762 (+334), BSS+1, initial11412 (+574).
Normal/STRIP validated, real GCC96K guest24/24 CLEAN, sampled PS13312
(not high-water; misses 12K target). Standalone scanner23 host and23
native each GCC/KCC SIMH/AAP; builtin34. Regular GCC/KCC links and libc
archive build PASS, initial13302/16954 respectively (KCC exceeds16K).
Full release qualification remains open; no installed DSH or libc change.

### V128 extended parameter expansion

Existing SIXBIT brackets support :-, :=, :+, :? with lazy alternatives,
shared range/quote evaluation and four bracket levels. No new BSS.
Executor TEXT5795 (+33), expansion TEXT716 (+380), compact initial11825
(+413), both overlay pairs verified. GCC96K guest24/24 CLEAN, host25/25,
six legacy suites (126016 ordinary expansion comparisons,18 prompts,
7 editor cases) PASS. Regular GCC/KCC links PASS, initial13648/17326.
Sampled PS13312; 12K runtime and KCC16K remain unmet. Full pressure,
stack-depth and profile/tape acceptance pending. No install.

### V129 loop control

BREAK/CONTINUE [N] implemented through ordinary evaluator unwinding;
positive count bounded by active loop depth, function/SOURCE isolation,
invalid usage status2. Corrected RETURN/EXIT handling in loop conditions.
Executor TEXT5892 (+97), BSS+2, compact initial11924 (+99), no kernel
increase. Both overlay pairs verified. Compact and regular GCC/KCC
shells each26/26 DCS live probes CLEAN on GCC96K kernel, builtin38/38.
Regular initial13734/17428, sampled PS15360/19456; compact PS13312.
Full tape/profile/pressure qualification remains open; no install.

### V132/V133 native trap adapter

TRAP EVENT FUNCTION / TRAP EVENT -, four events through existing function
slots, native EVENTMASK/GETEVENTS, three additional BSS words. Interruptible
WAIT retains child/group; READ preserves target; EXIT runs once on normal
finalization. Initial12317 (+393 from V129), sampled PS14336. GCC96K
focused guest24/24 CLEAN. Capture interruption/recursive dispatch and full
release qualification remain open.

### V134/V135 bounded locals and file status

LOCAL NAME [VALUE], four per function call, default empty/unexported,
dynamic scope including SOURCE. Reserved/hidden descriptor flags; original
payload ownership on stack and allocation-free unwind, OPTIND cursor saved.
One BSS word, 13-word frame plus saved pointer. V135 fixes last-command
status loss at file EOF. Compact executor6544 TEXT (+290), variable274
(+13), initial12621 (+304). Eight native full-table/allocator-failure
configurations PASS; V135 GCC96K guest37/37 CLEAN. Regular GCC/KCC links
PASS initial14437/18249. Sampled PS14336; full stack high-water and tape/
pressure/profile qualification pending. No install.

### V136 multiple READ and partial terminal EOF

Counted READ destinations, existing 64-char limit, up to23 names; single
name retains full line, multiple split SIXBIT space and final remainder.
Empty EOF no store; partial terminal Ctrl-D assigns and returns1. Native
caught interruption no store/status2; overlong terminal input drained.
Kernel retains one-shot EOF after partial cooked line. No new BSS.
Executor TEXT6714 (+170), compact initial12791 (+170), PS14336 sampled.
GCC96K READ37/37 and trap24/24 CLEAN, host22/22, packed-reader2896 each
full/packed-only PASS. Regular GCC/KCC links PASS initial14609/18433.
Full pressure/tape/standard/compact KCC qualification open; no install.

### V137-V141 remaining language features

V137/V138 ordered STDERR redirection and TTY/known-pipe duplication,
max3 operations, native S6REC diagnostics and rollback. Regular-file
merge refuses status1: existing native DUP/RUN copy file offsets by design.
No kernel semantic change or append workaround. V138 compact initial13108,
redirect guest22/22 CLEAN. Whole-line history substitution !!, !1..16,
!PREFIX in history-enabled primary prompt, history-only native12/12 CLEAN.
V139 bounded literal here-doc, one per line, last << DELIM, eight S6REC
words total, prefill one pipe, no extra process; native17/17 CLEAN.
Regular source-serialized background group does not support opaque body.
V140 isolated builtin/function pipeline stages use native atomic RUN
snapshot <=192 total words: private visible variable/export/alias/function
and argument state. No inherited jobs/traps or nested pipeline/background
in worker. Compact initial14519, executor8355 TEXT,7 DATA,17 BSS; sampled
PS16384. Native GCC96K pipeline16/16 and V138+V139 regression34/34 CLEAN.
V141 corrects compact alias representation, initial14530, TEXT8366;
native bounds39/39 CLEAN including alias/function state and oversized
RUN snapshot refusal/partial launch cleanup. Sampled PS16384.
V140 regular GCC size gate refuses17016, KCC links above budget. Full release,
regular worker runtime, stack/pressure/job-control qualification pending.
Shared-offset file duplication and worker restrictions remain explicit
limits, not full language closure. No optimization or installation.

### V145 integrated shared-file redirection

V144 candidate integrated in regular FILE/RUN/syscall and DSH sources.
Explicit cursor promotion, shared position across DUP/RUN, ordinary
unmarked offsets remain independent. Three dynamic words per cursor,
one MM extent slot, zero new permanent DATA/BSS; FILE +142 TEXT.
Compact initial14531, sampled PS16384. Integrated FILE baseline +29
cases in each GCC/KCC x SIMH/AAP configuration PASS; K02 actual
commit/drop extraction and two mutants PASS. Fresh integrated GCC96K
kernel, compact DSH31/31 and real MM/D6FS7/7 CLEAN, including 160
allocation/release cycles. Regular DSH runtime, full KCC kernel and
pressure/held-cursor lifecycle acceptance open. No installation.

### V146-V148 nested foreground and background here documents

V146 nested pipeline foreground stages inherit the worker group and
wait/reap exact direct children. Partial launch failure sends TERM
only to those children. Native18/18 plus group/cancellation12/12 CLEAN,
4 host cases; compact initial14629. Indirect descendant cleanup, actual
STOP/CONT/forced termination and nested background jobs remain open.
V147/V148 regular group uses the compact validated 0137 postfix wire
instead of source serialization. Here documents work in background
groups; materialize only active sequential subtree for SOURCE budget.
Both receivers drain promised body on heap refusal; host8/8 each.
Existing control-pipe death risk remains. Final native GCC96K regular
and compact32/32 each CLEAN, including repeated long-list SOURCE.
Compact initial14637, TEXT8473 DATA7 BSS17, sampled PS16384.
Regular diagnostic16712 initial, PS18432; unchanged release gate rejects.
Full KCC/pressure/tape/standard acceptance open, no installation.

### V149/V150 control-channel broken-reader recovery

Explicit SYS_WRITE_PIPE_NOEVENT modifier for group control writes;
closed reader returns -1 instead of fatal PIPE. Ordinary data writes
unchanged. Kernel +12 TEXT, compact +1 TEXT, no permanent state growth.
Native GCC96K7/7, compact here/SOURCE32/32, injected early receiver death
11/11 CLEAN; exact host transport10/10 each. Compact initial14638,
TEXT8474 DATA7 BSS17, sampled16384. Four regular sources integrated.
Regular diagnostic16713 initial, sampled18432; unchanged size gate
refuses. Native32/32 CLEAN with SOURCE output redirected (first run
failed due to TTY interleaving). KCC/pressure/descendant cleanup open.

### V167 scoped worker and local background integration

Exact V156 patch integrated after V166 GCC/KCC96K native pressure7/7
CLEAN each. Real MonitorFS SWAP observation before normal scoped EXIT
and mandatory cancellation; process/FILE slot balance, descendant
retirement, EOF and independent sibling preserved. Normal BRK growth
6144; forced16384 GCC/18432 KCC, three SWAP observations per run.
Local jobs use one inherited-group supervisor, atomic bounded snapshot,
WAIT/JOBS/%slot; FG/BG refused126 and unwaited jobs cancelled at EXIT.
Kernel +134 TEXT vs V149, zero permanent state; compact initial14752,
executor8584 TEXT/7 DATA/17 BSS, sampled PS16384. Regular diagnostic
V155 initial16854 (V156 regular size not measured here), release gate
unchanged. Actual late RUN, physical provider/MM refusal, exact backing
extent balance, full KCC DSH and broad release testing remain open.

### V214 in-place worker receive

Native startup packs counted argument records contiguously in
writable process-owned storage below the initial stack pointer
(vm_space_startup). Validate all V140 chunk lengths, contiguity
and total bound, then compact the chunks forward into argv[2].
No extra heap extent and no free; original startup reserve remains.
The chunk arguments are consumed, not reused in their old form.
Record/message admission and transport formats remain unchanged.

| GCC minimal | V213 | V214 |
|---|---:|---:|
| Executor TEXT | 7809 | 7794 |
| Total DOBJ TEXT | 12800 | 12785 |
| Initial logical words | 14022 | 14007 |
| Receiver reserved frame | 67 | 64 |

DATA8/BSS213 unchanged. Standard-000 initial14864 vs14878.
Receive heap payload of exactly the received word count eliminated;
decoder bound192, real RUN packet overhead still applies. Existing
host snapshot fixture covers all192 lengths, malformed chunks,
contiguity, aggregate bound and guard preservation; both profiles
PASS. Prior V156 GCC96K guest minimal profile/pipeline35/35,
standard background worker20/20 CLEAN. PS15360/16384 unchanged,
not peak. Full pressure, current root/tape, all-feature standard,
KCC and concurrent worker peak acceptance open. No install or
commit. Plateau counter0/2. Further worker consolidation remains
open, not a unified wire.

### V213 common worker record storage

Worker import consumes admitted plain counted variable and alias
records directly. The native variable counted entry shares its
existing store code. Both function definitions and admitted worker
functions use the same allocate/copy/publish and node-accounting
primitive; admission and slot selection retain their own contracts.
Positionals and command arguments use a common bounded vector reader.
No change to V140, V62, capture, or the execution admission boundary.

| GCC minimal | V212 | V213 |
|---|---:|---:|
| Executor TEXT | 7841 | 7809 |
| Total DOBJ TEXT | 12832 | 12800 |
| Initial logical words | 14049 | 14022 |
| Receiver reserved frame words | 91 | 67 |

DATA8/BSS213 unchanged. Standard-000 initial14878 vs14905, TEXT13657
vs13689. Host profile snapshot differentials both PASS including
all counted-vector truncation boundaries for lengths0..64 and
oversized length rejection. Prior V156 GCC96K guest minimal
profile/pipeline35/35 and standard background worker20/20 CLEAN.
PS15360/16384 unchanged; no high-water, timing or concurrent worker
RAM claim. Full pressure, current root/tape, all-feature standard
and KCC acceptance open. No install or commit. V205-C first stage,
not a unified worker request. Plateau counter0/2.

### V212 operations interpreter experiment

Compare a resident nine-bit operation stream, a fused nine-bit
descriptor interpreter (six table words for 24 builtins), and native
shared numeric admission and dispatch. Both interpreters increase
size despite correct native builtin behavior. The factored native
variant wins and is integrated; no bytecode in production.

| GCC minimal | V211 | Stream | Fused | Native V212 |
|---|---:|---:|---:|---:|
| Executor TEXT | 7888 | 7921 | 7900 | 7841 |
| Total DOBJ TEXT | 12879 | 12912 | 12891 | 12832 |
| Initial logical words | 14096 | 14129 | 14108 | 14049 |

DATA8/BSS213 unchanged. Standard-000 native initial14905 vs14952.
All three candidate native builtin suites36/36; factored loop26/26,
pipeline/profile35/35, standard parameter24/24, prior V156 GCC96K
guest, all six runs CLEAN. Both regular production DXRs byte-identical
to tested factored builds. Candidate object size attribution verified
by byte-identical reassembly. Testkit generator and V211 baseline
reverse patch allow replay; interpreter source replay verified.
No timing or high-water proof; PS15360/16384 unchanged. Full pressure,
current root/tape, all-feature standard and KCC qualification open.
No install or commit. V205-D interpreter target not achieved;
the integrated native result saves47 initial words. One comparative
optimization iteration, plateau counter0/2. Worker architecture next.

### V211 common launch paths

Ordinary command lookup and RUN/EXEC share one candidate operation.
Redirection already installs standard descriptors; only streamed
worker launch retains explicit input/output maps. PATH assembly
uses existing packed SIXBIT append. A nonnull PID output selects
launch-only execution, replacing the redundant boolean parameter.
Pipeline creation tracks launched children in its existing PID
vector without a second last-PID variable or duplicate group
updates. Record the PID before checking restoration failure.

| GCC minimal | V210 | V211 |
|---|---:|---:|
| Executor TEXT | 7973 | 7888 |
| Total DOBJ TEXT | 12964 | 12879 |
| Initial logical words | 14181 | 14096 |

DATA8/BSS213 unchanged; standard-000 initial14952 vs15036.
Host packed RUN/EXEC 4225 length pairs (3847 accepted), common
WAIT/scoped cleanup16/16 PASS. Prior V156 GCC96K guest
pipeline/profile35/35 and EXEC/PATH23/23 CLEAN. Versioned EXEC
runner supports monolithic DSH. PS15360 unchanged, not peak.
Standard-000 built only; full pressure, current root/tape, all-feature
standard and KCC qualification open. No install or commit.
Plateau counter0/2. Further worker architecture and compact
operations interpreter remain priorities.

### V210 common wait events

Fresh external commands, foreground pipelines, JOBS polling and
WAIT/FG share a bounded event engine. A four-word progress record
is embedded in the unchanged persistent job layout, or held on the
stack for a fresh foreground operation. Only interrupted/stopped
foreground jobs require publication. Existing exact-child and
group selectors, TTY restore, deferred traps, and scoped cancellation
contracts remain distinct where needed. Blocking callers retain
the complete native 18-bit status; persistent jobs retain the
existing eight-bit status field. An intermediate candidate lost
the native event flag; corrected before final qualification.

| GCC minimal | V209 | V210 |
|---|---:|---:|
| Executor TEXT | 8017 | 7973 |
| Total DOBJ TEXT | 13008 | 12964 |
| Initial logical words | 14230 | 14181 |

DATA8/BSS213 unchanged. Standard-000 initial15036 vs15087.
Host V156 cleanup and common WAIT event tests16/16 PASS, including
last-stage early exit, full status, stop/continue, nohang and
trap interruption. Prior V156 GCC96K guest pipeline/profile35/35,
TRAP20/20, V92 BG recency and DCS STOP/CONT PASS, CLEAN.
PS15360 sample, not peak. Standard-000 built only; full pressure,
current root/tape, all-feature standard and KCC qualification open.
No install or commit. V205-B launch/FD ownership remains open.
User plateau criterion: two consecutive completed optimization
iterations saving fewer than10 net initial words trigger FUZIX
comparison. V210 saves49; counter0/2.

### V209 borrowed packed variable values

The variable read API returns a borrowed raw SIXBIT pointer and
length, not a fixed global scratch object. Empty and missing/hidden
values remain distinct. Heap layout unchanged. Expansion and GETOPTS
consume the view directly; PATH, EXPORT and prompt keep owned local
snapshots for their existing consumers. History/login append into
owned buffers. Raw packed append shares the existing native routine;
portable C entry matches it. Unused production iteration and
copy-out removed. Borrowed values must not survive mutation.

| GCC minimal | V208 | V209 |
|---|---:|---:|
| Native variable TEXT | 293 | 219 |
| Total DOBJ TEXT | 13082 | 13008 |
| BSS | 225 | 213 |
| Initial logical words | 14319 | 14230 |

Standard-000 initial15087 vs15171. Host parameter12/25, positional,
prompt18 plus ordinary PWD PASS. Native LOCAL/descriptor oracle
SIMH/AAP2/2 PASS including exact pointer/length. V52 append fixture
now tests three entries, 4355 length pairs each on host and GCC SIMH
PASS. Prior V156 GCC96K guest LOCAL/SOURCE35/35 and standard
parameter24/24 CLEAN. PS15360/16384 unchanged; no peak or timing
claim. Full standard interactive/history native acceptance, pressure,
current root/tape and KCC qualification open. Historical unlinked
worker headers and tests need migration. No install or commit.

### V208 common positional and variable state

One production positional representation: borrowed counted records
for startup, functions, SOURCE, SHIFT, expansion and GETOPTS. Worker
serialization consumes those records directly. Shared native variable
slot search for GET/SET/UNSET/LOCAL and common allocation/copy/publish
path for assignment and LOCAL shadowing. LOCAL retains ownership of
the original descriptor until allocation-free restore. READ, GETOPTS
and LOCAL share named-variable validation; existing other contracts
unchanged.

| GCC minimal | V206 | V208 |
|---|---:|---:|
| Executor TEXT | 8220 | 8007 |
| Native variable TEXT | 269 | 293 |
| Expansion TEXT | 395 | 385 |
| Initialization TEXT | 440 | 439 |
| Total DOBJ TEXT | 13282 | 13082 |
| BSS | 226 | 225 |
| Initial logical words | 14520 | 14319 |

Positional-only initial14445. Standard-000 initial15171 vs15372.
Native LOCAL/descriptor fixture SIMH/AAP2/2 PASS; host counted
positional and both snapshot differentials PASS. Prior V156 GCC96K
guest LOCAL/SOURCE35/35, profile/pipeline35/35, standard parameter24/24
CLEAN. First migrated LOCAL probe exceeded the existing function
node budget; corrected SOURCE fixture also checks DEF status.
PS15360/16384 samples, not peak. Full pressure, current root/tape,
all-feature standard and KCC qualification open. Historical unlinked
worker headers and fixed-view tests need migration for replay.
V205-A first stage, not yet proof of30 percent target. No install
or commit.

### V207 isolated whole-word quoting (rejected)

Private GCC minimal variant uses one argument bitset instead of
48 quote-mask words. Literal expansion mask remains. A quoted
fragment makes the entire word literal for wildcard matching.

| GCC minimal | V206 | V207 candidate |
|---|---:|---:|
| Lexer TEXT | 421 | 403 |
| Expansion TEXT | 395 | 359 |
| Executor TEXT | 8220 | 8170 |
| Total DOBJ TEXT | 13282 | 13178 |
| Initial logical words | 14520 | 14416 |
| Expansion frame words | 67 | 20 |

Native prior V156 GCC96K differential: control17/17 CLEAN, candidate
14/17. Mixed CASE, escaped literal star plus active star, and mixed
pathname glob fail as expected. First fixture used ambiguous $X
followed by POST; corrected to $[X] in both runs. No high-water or
candidate postflight qualification. Not integrated: semantic loss
does not justify104 TEXT words. Generator and probes in testkit.
Production V206 unchanged. Sparse/fragment quoting remains research,
with common state operations the main priority.

### V206 language simplification

Keep NAME=VALUE, EXPORT NAME=VALUE and ALIAS NAME=VALUE. SET removed
in both profiles, including bare listing and separate assignment
operands. READ NAME with redirection retains independent 64-character
name/value capability. No CAPTURE builtin; existing substitution
retained. Extended parameter operators standard-only; minimal
rejects them with status 2 and no mutation. Quoted literal text and
ordinary expansion unchanged.

| GCC minimal | V204 | V206 |
|---|---:|---:|
| Executor TEXT | 8294 | 8220 |
| Expansion TEXT | 720 | 395 |
| Total DOBJ TEXT | 13681 | 13282 |
| Initial logical words | 14919 | 14520 |

BSS226 unchanged; standard-000 initial15372 vs15445. Host parameter
minimal12/standard25, builtin classification42 and profile snapshots
both PASS. Prior V156 GCC96K guest minimal profile/pipeline35/35,
standard parameter24/24, repeated/distinct pressure9/9 each, all64
assignment status checks via READ and D6FS CLEAN in four runs.
PS samples16384/17408, pressure17408, not high water. Historical SET
tests need migration; versioned V206 fixtures in testkit. Full current
root/tape, all-feature standard and KCC acceptance open. No install or
commit.

### V204 arena reuse and native argv

Integrate V108 reuse of completed source/postfix extents and the
qualified V87 native argv leaves for GCC. Active bodies are detached
during nested SOURCE; functions own independent copies. Existing
resource limits, V140 wire and stack reserve unchanged.

| Regular GCC minimal | V203 | V204 |
|---|---:|---:|
| Executor TEXT | 8485 | 8294 |
| Native argv TEXT | 0 | 128 |
| Total DOBJ TEXT | 13744 | 13681 |
| Initial logical words | 14982 | 14919 |

BSS226 unchanged; standard-000 initial15445 vs15508. Arena-only
initial14981. Existing native argv oracle using current portable C
and production ASM: SIMH/AAP4/4 PASS. AAP whole-fixture instructions
3593170->3478310 (-3.2%), not whole-shell timing. Prior V156 GCC96K
guest LOCAL/SOURCE34/34, standard-000 here docs17/17 CLEAN.
V103 repeated and V111 distinct wide argument pressure witnesses
each9/9 on both V203 and V204, all64 assignment status checks,
CLEAN and PS17408 words in all four runs. Ordinary minimal PS16384.
No new BRK high-water or fragmentation evidence; spare source
capacity is retained while executing. V114 pre-expansion reuse
deferred pending side-effect-safe handling of extended parameter
operators. Shared argv/launch storage, full pressure qualification,
full standard, current root/tape and KCC standard acceptance open.
No install or commit. V204 native argv runner in daimos-testkit.

### V203 direct snapshot encoding

Worker serialization borrows the canonical packed variable payloads,
without temporary fixed name/value objects. Visibility, slot order,
export kind and V140 framing unchanged. Incremental chunk positions
avoid division per word. Fill and count in the resident 48-word RUN
scratch; repeat only for exact wide allocation. Existing 192-word
bound (including three reserved map words) and atomic submission
remain unchanged.

| Regular GCC minimal | V202 | V203 |
|---|---:|---:|
| Executor TEXT | 8460 | 8485 |
| Total DOBJ TEXT | 13719 | 13744 |
| Initial logical words | 14957 | 14982 |
| Snapshot reserved stack words | 37 | 18 |
| Worker launcher reserved stack words | 23 | 24 |

BSS226 unchanged; standard-000 initial15508 vs15483. Per-word writer
saves one instead of three accumulators. Accept25 extra initial words
for shorter transient stack and fewer passes; elapsed time and
full-shell high-water improvement not measured. Both host profile
differentials PASS against frozen V202: short output capacities,
hard bounds14..192, eight fd masks, variable visibility/lengths,
exact allocation/refusal and oversized packet refusal. Hosted native
record casts require zeroed fixed-string padding in the test fixture.
Prior V156 GCC96K guest minimal profile/pipeline31/31, standard-000
pipe-bound39/39 CLEAN. PS samples16384/17408, not peak. Full standard,
KCC standard, pressure and current root/tape qualification remain
open. No install or commit. Next consolidate owned argv/launch
lifetimes.

### V202 shared launch encoding

Integrate the V65 native environment and counted-record/path encoders
for GCC. Ordinary RUN and pipeline-worker RUN share fd-presence
probing and header/map completion. EXEC retains its separate header
and close mask. No change to 192-word limit, worker framing, scoped
lifetime or syscall ABI. Portable C encoder retained for KCC/host.

| Regular GCC minimal | V201 | V202 |
|---|---:|---:|
| Executor TEXT | 8733 | 8460 |
| Additional native encoder TEXT | 0 | 108 |
| Total DOBJ TEXT | 13884 | 13719 |
| Initial logical words | 15126 | 14957 |

BSS226 unchanged; standard-000 initial15483 vs15652. Chained parser
window1626 unchanged; rounded resident15360, interactive16384.
Native SIMH differential against frozen V201 C encoder PASS (seven
scenarios, eight fd masks, RUN NEW/JOIN and EXEC, every capacity
through the complete request, exact contents and guard words).
Versioned hosted RUN fixture both settings PASS:4225 length pairs,
3847 accepted; request limit, allocation refusal, fd presence,
worker launch and EXEC. Old V14 fixture lacked the native slice mock
and expected pre-V62 group startup. Host profile snapshots both PASS.
Prior V156 GCC96K guest monolithic profile/pipeline31/31 and chained
EXEC18/18 CLEAN. Initial V118 EXEC probe17/18 expected obsolete
pipeline rejection; V202 tests the documented isolated worker
replacement. PS16384 sample, not high water. Full current root/tape,
standard guest and KCC standard qualification remain open. No install
or commit. Next consolidate launch allocation/counting and argument
ownership/lifetime, including snapshot copying.

### V201 direct builtin operands

Regular executor integrates V83-style direct counted operands. CD,
EXIT, RETURN, SHIFT, UMASK, BREAK, CONTINUE and job selectors avoid
fixed-string decoding; JOBS drops unused argv. SET/EXPORT/UNSET and
ALIAS/UNALIAS retain a separate fixed-object helper, decoding only
needed operands. Existing u_s6_uint and numeric bounds, resource
limits, worker framing and stack reserve unchanged.

| Regular GCC minimal | V200 | V201 |
|---|---:|---:|
| Executor TEXT | 8806 | 8733 |
| Total DOBJ TEXT | 13957 | 13884 |
| Initial logical words | 15199 | 15126 |

BSS226 unchanged; standard-000 initial15652 vs15725. Actual GCC
prologue reservations: V200 dispatcher43+builtin32=75 words; V201
direct7, variable path7+41=48, excluding return addresses and
additional callees. Prior V156 GCC96K guest builtin/loop fixture64/64
CLEAN; decimal/octals, invalid selectors, direct CD and corrected
current builtin precedence covered. Production alias extraction
V201 SIMH/AAP2/2 PASS; host classification42 and profile snapshot
both PASS. PS16384 sample, not high water. Standard-000 built only;
full pressure, standard, current root/tape acceptance open. No
install or commit. Next shared native launch builder and argument
ownership/lifetime consolidation.

### V200 packed alias pairs

Regular source integrates V98 fixed-capacity packed alias pairs.
Eight stable pointer slots, 14 payload words instead of24 per alias;
with V199 header, eight exact extents120 vs200 words. Replacement
remains allocation-free. Alias listing, WHENCE, expansion and worker
encode/decode consume plain counted records. Existing u_s6_slice and
put-s6-v1 library shared; V140 wire and resource limits unchanged.

| Regular GCC minimal | V199 | V200 |
|---|---:|---:|
| Executor TEXT | 8779 | 8806 |
| Total DOBJ TEXT | 13935 | 13957 |
| Initial logical words | 15179 | 15199 |

BSS226 unchanged; standard-000 initial15725 vs15705. Full alias table
saves80 heap words, net60 including image growth before fragmentation
and rounding. Zero aliases cost20 initial words. First link required
the existing counted output library; successful first variant15211,
shared slice saves12. Production V98b native GCC SIMH/AAP fixture2/2
PASS (2016 full/85 curated length partitions, guarded extents and
allocation refusal). Both host snapshot profiles PASS (13/30 minimal,
30/30 standard). Prior V156 GCC96K guest minimal alias/profile/pipeline
39/39 and standard-000 alias/here docs27/27 CLEAN. PS samples16384/17408,
not high water. Full standard, pressure, tape/current root and KCC
standard qualification open. Testkit native and host V200 runners.
No install or commit. Next consolidate direct counted builtin operands
and native launch paths.

### V199 one-word heap header

The regular allocator now uses the exact V97 implementation. Live
blocks have one size word; the free link overlays the first payload
word only after release. Minimum reusable free extent is two words.
Public heap interface, admission limits and cache policy unchanged.

| Regular GCC minimal | V198 | V199 |
|---|---:|---:|
| Allocator TEXT | 292 | 264 |
| Total DOBJ TEXT | 13963 | 13935 |
| Initial logical words | 15207 | 15179 |

Standard-000 initial15705 vs15733. Existing V97 layout and boundary
fixtures run against production source and V198 control: GCC SIMH/AAP
8/8 PASS. 64 simultaneous one-word allocations occupy128 vs192 BRK
words; complete reclaim. The layout model checks 640 mixed operations
per run. AAP fixture instruction counts: layout1590587->1497545,
boundary2576->2440. Counts include reference model and test harness.
Boundary checks optional cache release, overlapping free-header split,
minimum extent and mocked BRK refusal. Native prior V156 GCC96K guest
LOCAL/SOURCE34/34 and standard-000 here docs17/17 CLEAN. PS samples
16384/17408, not high water. History-enabled production shell, full
pressure and current root/tape acceptance open. GCC-only minimal;
no install or commit. V199 production runner in daimos-testkit.

### V198 flat source arena

Production lexer and source collector emit consecutive counted records,
without a pointer index. Append shares one reserve helper with standard
here-document collection. Parse consumes the same packed stream with
bounded header reserve, in-place growth or separate output on refusal.
No stack, node, token, wire or language limit change.

| Regular GCC minimal | V197 | V198 |
|---|---:|---:|
| Executor TEXT | 8831 | 8779 |
| Lexer TEXT | 443 | 421 |
| Parser TEXT | 1161 | 1161 |
| Total DOBJ TEXT | 14037 | 13963 |
| Initial logical words | 15281 | 15207 |

Standard-000 initial15733 vs15844. V198 owner test (both profiles):
8-token IF/THEN/ECHO/FI collection payload14 words, in-place peak14,
replacement peak25; prior indexed layout/fixture22/22/39. These are
payload counts, not full-shell high water. Per-profile differential
against independent old lexer and AST:168550 cases,33131 parsed,
60056 relocated subtrees,365693 negative checks PASS; count/fill,
payload and lexer error offsets checked. Native GCC96K prior V156
kernel diagnostics LOCAL/SOURCE34/34, standard-000 here docs17/17,
chained minimal profile/pipeline31/31 CLEAN. PS samples16384 minimal,
17408 standard-000. Packer verified parser1623 TEXT / window1626,
rounded resident15360, interactive16384. Prior root fixture excludes
unrelated newer utilities. Full pressure, standard all features, tape
and current root qualification open. No install or commit. V198 tests
in daimos-testkit; next V97 heap and V98 alias integration.

### V197 common postfix representation

Regular source emits direct packed postfix and uses a single evaluator
for source, stored functions and worker bodies. The old AST parser is
unlinked, retained as the independent oracle; clone, lower and lift
paths are absent from the regular executor. Function descriptors shrink
from three to one word; V140 wire and V195 profile gates unchanged.
The indexed lexer/source collector is not yet flattened; the parser
reuses its dead index prefix and compacts its output before execution.

| Regular GCC minimal | V195 | V197 |
|---|---:|---:|
| Executor TEXT | 9489 | 8831 |
| Parser TEXT | 1488 | 1161 |
| BSS | 234 | 226 |
| Initial VM extent (incl. origin and stack) | 16272 | 15281 |

Standard-000 initial15844. Both host profile snapshot tests PASS.
Per-profile direct parser/AST oracle:168550 cases,33131 parsed,
60056 relocated subtrees,365693 negative checks PASS. Focused native
GCC96K diagnostics on prior V156 kernel: minimal LOCAL/SOURCE34/34,
minimal profile/pipelines31/31, standard-000 here docs17/17 CLEAN.
PS samples16384 minimal,17408 standard-000, not high water. An initial
concatenated suite exhausted shared function-node slots; its stale
V116 COMMAND pipeline expectation also predates V140 support. Isolated
suites passed. Repack excluded unrelated newer tools absent in the old
fixture; not full current root qualification. The chained bundle's
parser1647 TEXT fits measured1650 window; packer verifies rounded
resident15360 and interactive16384 extents. Native chained overlay
profile/pipeline31/31 CLEAN, PS16384. Full native pressure,
standard editor/completion and production tape/root integration open.
Testkit V197 parser, oracle, snapshot and focused probe files. No install
or commit. See TODO_USERSPACE.MD for remaining structural work.

### V196 compiler policy

Minimal DSH requires GCC; KCC builds are excluded from size-critical
configurations. The shared profile makefile rejects KCC/minimal at
both userspace and boot entry points. GCC minimal/standard and KCC
standard remain admitted by this policy (not necessarily within their
size or runtime budgets). All eight make dry-run cases passed.
Earlier KCC minimal measurements are historical, not an open size gate.
No shell code or resource-limit changes in V196.

### V195 minimal profile and worker snapshot selection

Regular source profile gates integrated, without reduced stack or
ordinary resource limits. Minimal rejects here-document lexer and
worker-wire forms; nested background jobs return126 in group/pipeline
workers. Normal top-level background groups and internal pipeline
stages remain supported. Selected builtins omit irrelevant snapshot
sections in the existing V140 RUN format. The controlled host fixture
encodes 13 versus30 snapshot payload words; source/function/dynamic
commands keep full state. Standard profile keeps full snapshots.

| Current regular GCC minimal | Control | V194 | V195 |
|---|---:|---:|---:|
| Sum DOBJ TEXT before folding | 15596 | 15002 | 15022 |
| Initial logical words incl. stack and origin | 16845 | 16252 | 16272 |

V195 native GCC96K diagnostic17/17 CLEAN on the prior V156 kernel
fixture, PS17408 words (sample, not high water). Both host profiles
PASS, plus existing prompt18, parameter25, builtin42. A legacy V16
source-emitter test no longer builds against the removed emitter.
The diagnostic repack excluded newly listed unrelated tools absent
from the prior fixture, not a full release root build. GCC standard
history-off19912 exceeds the gate; KCC minimal20528 links because its
Makefile path lacks that gate. Full native/pressure/KCC/tape acceptance
and compact production integration remain open. No install or commit.
Testkit: daimos-dsh-profile-20261209-v195.c/.sh and probe file.

V195 assembler label audit reassembled the GCC executor byte-identically.
The 9489 TEXT words include these contiguous pre-fold spans, not
independently removable code sizes:

| Executor group | Words |
|---|---:|
| FD helpers | 109 |
| Function lookup/storage/AST clone | 339 |
| Flow, LOCAL, function frame | 338 |
| TRAP | 250 |
| Common assignment/GETOPTS support | 540 |
| Builtin dispatch and SOURCE | 1028 |
| Native RUN/EXEC/path/TTY launch | 1087 |
| Packed argv, alias and glob | 798 |
| Redirection | 267 |
| Command substitution and helper launch | 161 |
| Expansion and simple dispatch | 487 |
| Jobs and pipelines | 1183 |
| Control flow evaluator | 350 |
| Script arena and parse lifecycle | 512 |
| Snapshot, postfix validation, AST conversion and group workers | 2040 |

AST nodes are nine native words plus separate operand indices/records.
The length-coded postfix IR requires one header per node and inlines
counted operands. Direct parser/executor integration eliminates the
regular lower/lift, clone and dead index paths rather than adding
another evaluator. V97 one-word heap headers, V98 packed alias pairs,
V83 direct operands and V114 expansion reuse are independently measured
private candidates, not cumulative current savings. V114's repeated
argument pressure peaked12288 rounded, whereas distinct wide arguments
peaked13312; initial size alone does not establish the 12 KW gate.
The active consolidation work and acceptance order remain in
DAIMOS TODO_USERSPACE.MD.

## Qualified measurements

Matched private GCC v260, V54:

| Profile | Initial words including stack/origin | Observed VM |
|---|---:|---:|
| Chained minimal | 12025 | 13312 peak in measured workloads |
| Standard-111 monolithic | 13619 | 15360 at PS |

V54 passes 120/120 minimal probes on each KCC and GCC system, 139/139
standard probes, 10/10 wide RUN and 25/25 nested SOURCE/function
probes: 414/414. V53 separately passed focused substitution 17/17;
V50 separately qualified TTY/FG (493/493 total). V54 exact V50 parser
differential covers 156186 inputs/limit combinations, 83860 parsed;
V52 expansion differential 126016 cases. Native in-place AST
qualification passes SIMH/AAP. All six guest disks CLEAN, matching
TX totals and empty queues; independent stall/drop counters are
not exposed by these logs. The shells use GCC.
Observed wide BRK peak 13064; nested BRK 13016, SP 12088 (200 stack
words remaining). The 1875-word parser window contains 1872 words
of TEXT, rounded initial extent 12288. Exact startup-only I/O:
interactive 2723 words/28 READ, workers 2289 words/22 READ.
13K is a measured peak, not a full-pressure bound. For example,
64 maximum-length variable payloads alone require 1536 words
including allocator headers before fragmentation.

V47 independently demonstrated 26 additional scalar literal folds
(12428 initial words, 275/275 candidate probes), without a VM page
reduction. This experiment is not the accepted production build.
No installation or commit was performed in V46/V47/V49/V50/V51/V52/V53/V54. The figures
above describe matched test fixtures, not a release or worst-case
physical-memory certification.

See archived historical report (V54),
archived historical report (V53),
DSH-PACKED-APPEND-20261207-V52.MD,
archived historical report (V51),
archived historical report (V50),
archived historical report (V49),
DSH-FUNCTION-STORE-20261207-V46.MD,
DSH-LITERAL-AUDIT-20261207-V47.MD,
DSH-DIRECT-COMPLETION-20261207-V44.MD and
DSH-EXECUTOR-STATE.MD#conformance-job-control.

## Current test entry points

The full-profile FIFO regressions select their compilers explicitly:
make test-daimos-pipe-fifo uses KCC and
make test-daimos-pipe-wordfifo uses GCC. The DSH release size gate applies only to the minimal GCC profile:
12288 initial VM words (030000 octal). Standard has no size gate. The native packed clear routines
now share the BLT implementation in dsh_s6_pdp6.s.
The three October 26 fixture and clear-loop reports in DAIMOS
design/ are historical, recoverable from Git `92d8daac835652e0d6499d8580fe59ab66b488f9`;
their old image measurements are not current admission results.

The canonical host prompt, parameter and positional expansion
fixtures are tests/host/daimos-dsh-prompt.sh,
daimos-dsh-parameter.sh and daimos-dsh-positional-expansion.sh in
daimos-testkit. They use current DSH source and the shared hosted
raw-SIXBIT reference in tests/lib/host-s6.c. Parameter and positional
expansion run in standard and minimal profiles.
The current lexer is used directly, not the historical indexed
lexer oracle. The previous generations remain in Git history.

The existing guest conformance, pipeline, failed-launch reap,
nested SOURCE, argument frame and variable heap probes use
unversioned paths. Their format checks are not a guest qualification.
The focused grammar fixture now uses the current pull parser and
postfix validator; run make test-daimos-dsh-grammar in daimos-testkit.
The exhaustive parser oracle also runs against the current pull
lexer and parser, via make test-daimos-dsh-parser-oracle. The
independent indexed lexer and AST lowering are retained under
daimos-dsh-lexer-reference.c and daimos-dsh-postfix-reference.c.
Each profile passes 168550 input cases, including 25013 nonempty
word-identical trees, 9262 empty inputs, 51938 relocated subtrees
and 333221 postfix rejection checks. Former empty AST nodes are
not allocated in the current parser. Legacy artificial token
capacity/error precedence differences are reported separately;
the retired flat-parser buffer and lexer diagnostic offset APIs
are not tested. Host heap relocation and in-place growth are
both exercised, not physical target RAM measurements.
Current snapshot/profile, editor input and history cache/VI/record
host fixtures also pass. The independent snapshot serializer uses
explicit length fields instead of hosted structure type punning.
The editor input fixture models completion responses; it does not
qualify semantic completion. The canonical EDCORE line and packed
suites pass on the host and with KCC/GCC on PDP-6 SIMH; line tests
also pass with both compilers on AAP. Earlier EDCORE generations
are retired. Canonical scripts are daimos-edcore-line.sh and
daimos-edcore-packed.sh in daimos-testkit/tests/validation.
Current RUN/EXEC and descriptor ownership host fixtures also pass:
make test-daimos-dsh-run-packed, make test-daimos-dsh-fds and
make test-daimos-dsh-profile in daimos-testkit. RUN/EXEC checks
4225 length pairs, 1404 path/FD/ABI comparisons and 208
caller-owned argument cases per configuration, using the current
synchronous request builder. FD ownership checks all eight standard
stream configurations in both profiles. Worker snapshot tests
include the complete packet header and footer and failed RUN
without PID publication or retained allocation. The current
profile and RUN fixtures supersede the earlier profile generations
and the completed V262 scratch campaign's host adapter. Its selected
40-word scratch limit is unchanged. Historical measurements and
the obsolete early replay chains were deleted; committed historical
sources are available in Git history. The FD suite also
exercises the production capture and background-group paths:
72 launch/refusal/close/transfer cases per profile plus full FD
tables. It checks retained ownership on refused CLOSE and exact
cancellation/WAIT on group transfer failure. Its synchronous host
I/O model cannot establish blocking EOF behavior; retained writer
ownership is represented by an injected read error. The old V229
worker-pipe fixtures are retired. These host checks do not qualify
live pipeline launch/reap or scheduler behavior.
The original four-job resource check is not currently satisfied
by the two-entry implementation. V220's documented two-entry
selection applied to the minimal candidate; standard production
policy was to remain unchanged. Resolve this scope before changing
the test. The active conformance and heap probes now use NAME=VALUE.
Canonical guest collections in daimos-testkit/probes are
daimos-dsh-builtin.txt, daimos-dsh-minimal-profile.txt,
daimos-dsh-pipe-isolation.txt and daimos-dsh-parameter.txt
(extended parameters are standard-only). Five obsolete SET-dependent
collections are retired. On an isolated copy of the previous
96K PDP-6 minimal release image, heap7/7, failed-launch/reap3/3,
minimal-profile17/17, pipe-isolation11/11 and orderly HALT passed;
D6FS remained CLEAN. No fresh current-image or full standard
guest qualification is implied.

The canonical GETOPTS, READ, background-worker, COMMAND and EXEC
collections are daimos-dsh-{getopts,read,bgworker,command,exec}.txt
in daimos-testkit/probes. Earlier duplicate collections were retired;
the current EXEC runner is tests/validation/daimos-dsh-exec.sh.
All 95 probe formats pass, including the two corrected duplicate
READ identifiers. All original current guest commands, control
characters and matching criteria remain byte-identical.
GETOPTS 19/19 and orderly HALT pass on an isolated previous 96K
PDP-6 minimal release; D6FS CLEAN seq3, original media CLEAN seq1.
READ, background-worker, COMMAND and EXEC were format-checked only
in that round.

The canonical LOCAL, redirection and cursor collections are
daimos-dsh-{local,redir,cursor}.txt in daimos-testkit/probes.
LOCAL includes the three restored SOURCE and script status cases;
33/33 and orderly HALT passed on the isolated previous 96K PDP-6
minimal release, with D6FS CLEAN. The native LOCAL descriptor test
tests/validation/daimos-dsh-local.sh uses current production frame
helpers and native variable/SIXBIT routines, GCC/SIMH and GCC/AAP
PASS. Old native compact-layout and KCC comparisons were not rerun.
The redirect and cursor runners now share a witness builder, while
their separate 20 and 26 probe collections pass format checks.
Historical shared-offset refusal tests are obsolete after explicit
cursor integration. Cursor's removed SET builtin witness now uses
GETOPTS. The two guest redirect/cursor collections were not executed
in this round. No fresh current-image boot is implied.

The current scoped cleanup and WAIT lifecycle fixtures are available
through make test-daimos-dsh-scope-cleanup and
make test-daimos-dsh-job-progress in daimos-testkit. Exact PID cleanup
8/8, common WAIT events 8/8 and 1153 lifecycle trace comparisons
pass in each host profile. The independent reference is the archived
V237 baseline syscall/progress trace, not regenerated from current
source. Only trailing spaces and the historical footer label are
normalized. TRAP interruption is injected by the inherited host
fixture; this is not configured TRAP or live scheduler qualification.
The superseded host test generations and rejected V237 optimization
generators are retired. Standard nested background-job and live
terminal STOP/CONT probes remain separate; the profile job-capacity
contract is not changed.

The independent wildcard oracle is now available through
`make test-daimos-dsh-wildcard` in daimos-testkit. It reuses the
existing range and quotation-mask cases and exercises the current
production matcher rather than discarded tagged matcher variants.
Host 12192/12192 and GCC/KCC on PDP-6 SIMH/AAP 612/612
per native combination PASS. KCC AAP completes after 45407331
steps. SIMH stepping at 15M and 30M produced the same stop PCs
and initialized exit word as AAP with the byte-identical DXR.
The 50M-step/360s budget is therefore specific to the expensive
KCC AAP test, not a relaxation of result assertions. No compiler
or emulator defect is established by the original step-limit stops.

The canonical shared-reader component suite is available through
make test-daimos-text-shared-read. It combines the former shared,
buffered and counted-record fixtures, using the current text.c
and text_direct.c implementations. GCC/KCC on SIMH/AAP pass all
eight combinations. Direct-only tests cover the exported shared
descriptor interface; full-reader tests also retain buffered and
counted wrappers. The obsolete composite runners, earlier matcher
comparison fixtures and retired assembly copy are deleted. The
assembly copy was byte-identical to its historical Git source.
No new source archive or whole-system guest qualification.
Rejected candidate generators for append-only argument vectors,
direct RUN reuse, temporary arenas, common FD cleanup, tagged
patterns, PATH packet caching and the single-job experiment are
retired. Historical measurement records and dependent frozen
replays remain available; the removed generator versions are in
Git history.

The completed early and later DSH private campaigns were retired
in two groups: 326 early paths including 22 frozen replay
directories, and 71 later optimization and superseded parser
comparison files. 73 early and 33 later test/diagnostic/model
inputs remain for their independent coverage or dependencies.
Operator decision 2026-12-14: delete obsolete campaign files;
no separate source archives. Previously created campaign archives
were deleted, and committed historical sources remain in Git.
Historical measurement documents remain. All nine canonical
DSH component Make tests, make check and dispatcher validation
passed after both removals. No historical replay or fresh guest
release qualification is implied.

The native SIXBIT and packed-append component fixtures now use
canonical targets in daimos-testkit:
make test-daimos-dsh-native-s6 and make test-daimos-dsh-packed-append.
Portable reference and native assembly each pass on PDP-6 SIMH/AAP
with GCC/KCC. All 4355 length pairs per append entry (three entries)
pass the host reference and both native compilers on SIMH; guard,
padding, metadata, truncation and invalid-input checks retained.
The older two-entry append fixture was deleted after restoring KCC
coverage to the superset. No new archive or whole-system guest
qualification.

The canonical native record and alias checks are now available
through make test-daimos-dsh-records and make test-daimos-dsh-alias.
The record fixture retains all 1040 length/mask combinations,
copy and guard checks and the pipe keyword case. Host portable
reference and GCC/KCC SIMH/AAP pass. The retired AST parser is
not required by the record primitives. Alias fixture exercises
the exact current builtin-variable and alias helpers with actual
native record/slice primitives and guarded mock heap extents.
The unrelated variable branches are guarded mocks. GCC and KCC
each pass 2016 SIMH length partitions and 85 curated AAP partitions,
plus the prior table-full, replacement, refusal and reuse checks.
Obsolete candidate comparison runners and the older alias fixture
are deleted; no new archive. This is native component coverage,
not a new whole-system guest qualification.

The independent two-pool allocator occupancy model now runs
through make test-daimos-dsh-heap-model in daimos-testkit.
It includes the current allocator, uses standard reserve geometry
or a synthetic minimal BSS/stack/BRK arena, and checks exact
lower-first placement, payload retention, free/grow, refusal and
reserve reuse. The inherited 640-operation sequence replaces
retired trim operations with growth; history-enabled tests retain
optional page admission. GCC standard/history/minimal and KCC
standard/history each pass on SIMH/AAP, ten cells, with the
private corrected GCC. The installed compiler has an address
subtraction constant-folding bug; the source fix is not yet
installed. The obsolete trim-specific test pair was removed;
its 32 non-trim growth checks remain in the older growth fixture.
Independent pressure, boundary and growth fixture migration and
whole-system guest qualification remain open.

## Default GCC standard-profile admission (2026-12-14)

The default standard-101 build now satisfies its unchanged 16K initial
VM and 036000 image gates. Existing native71 frame share/extend passes
are reused on the explicit standard C modules, excluding the executor
with inline DPB assembly. Ordinary non-PURE link order, two-word fold
floor, libgcc, full packed reader, 904-word initial heap reserve and
1024-word stack reserve remain. Strip only unreferenced objects.

| Build | Initial VM words |
| --- | ---: |
| Previous standard | 16744 |
| Strip-only experiment | 16573 |
| Current standard | 16304 |
| Current minimal | 11596 |
| Optional history standard-111 | 17506 (not admitted) |

BSS unchanged at octal 02136 in standard-101. The minimal DXR is
byte-identical to the previous image. Corrected accidental generated
helper symbol spellings (register counts are not versions). Current
source-built host tools reproduce both images byte-for-byte. Existing
20 frame ABI cells on SIMH/AAP pass, host parser/executor/profile,
grammar, packed RUN/EXEC, completion/editor and manual checks pass.
Fresh PDP-6 96K GCC standard guest passes DCS0 ROOT login, ECHO,
external TRUE, orderly HALT and pre/post CLEAN D6FS checks. Full
interactive, pressure, timing and optional history acceptance remain
open; the 80-word margin is before page rounding, not runtime free
heap. The WCNSLS guest now builds and boots but fails its independent
OPEN assertion; do not attribute that to DSH admission.
