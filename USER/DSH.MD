# DAIMOS DSH current summary

Source-linked status: 2026-12-07, V54 accepted shell; V47 literal-pooling
experiment only. This summary describes the implementation and measured
results. All DSH development tasks are in DAIMOS DSHTODO.MD.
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
