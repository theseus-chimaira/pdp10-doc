# DAIMOS DSH current summary

Source-linked status: 2026-12-07, V54 accepted shell; V47 literal-pooling
experiment only. This summary describes the implementation and measured
results. All DSH development tasks are in DAIMOS TODO_USERSPACE.MD.
USER/DSH_DESIGN.MD defines the language and ABI contract;
DAIMOS PROJECT-STATE.MD and the versioned DSH reports retain test history.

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

DSH_PROFILE=minimal disables editor, history and completion. Basic
raw line input remains; TAB is a separator. The chained experimental
overlay build uses one DSHOVL02 file: one-shot DSHINIT, pinned DSHPARSE
and a 426-word optional pinned interactive window. Script workers do
not load the interactive window. No writable scratch/backing store
is required for the shell overlay design. The standard build measured
below is monolithic.

### V115 dynamic prompts

Regular source supports dynamic PS1/PS2 as specified in DSH_DESIGN.MD.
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

See DSH-AST-OPERANDS-20261207-V54.MD,
DSH-RECORD-EXPANSION-20261207-V53.MD,
DSH-PACKED-APPEND-20261207-V52.MD,
DSH-PARSER-WINDOW-20261207-V51.MD,
DSH-JOB-TTY-PATHS-20261207-V50.MD,
DSH-COUNTED-WORKER-RUN-20261207-V49.MD,
DSH-FUNCTION-STORE-20261207-V46.MD,
DSH-LITERAL-AUDIT-20261207-V47.MD,
DSH-DIRECT-COMPLETION-20261207-V44.MD and
DSH-CONFORMANCE-JOB-CONTROL-20261207-V42.MD.
