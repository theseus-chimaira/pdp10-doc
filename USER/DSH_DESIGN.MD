# DAIMOS DSH AND COMMAND-INTERFACE DESIGN

Status: frozen language and ABI contract, reconciled with V54 (2026-12-07).
Scope: native DSH, command interface and SIXMD contracts.
Current implementation and measured acceptance: USER/DSH.MD.
All planned DSH work: DAIMOS DSHTODO.MD.

## 1. Purpose

DSH is a native DAIMOS shell inspired by ksh, not a POSIX sh port.
Its implementation adapts DAIMOSV1's bounded SIXBIT lexer/parser,
environment, evaluator and input concepts to concurrent RUN/WAIT
pipelines and native process-group job control.

## 2. Sources and authority

The current DAIMOS kernel, libc and userland/dsh sources are authoritative
for implemented behavior. This document retains frozen language decisions,
including any explicitly noted discrepancy with the implementation.
USER/SIXMD.MD specifies the command-manual metadata format.
USER/DSH.MD describes the tested current state; DSHTODO.MD owns unresolved
implementation and acceptance work. Compiler or assembler defects are
fixed at their source. No obsolete DAIMOSV1 SYSCTL/DEVIO compatibility
ABI is required.

## 3. Fundamental DSH rules

The following are frozen unless measurements or a demonstrated kernel
limitation require a change.

-   DSH is native DAIMOS software.
-   DSH is ksh-inspired, not POSIX-compatible.
-   Native shell-language values are SIXBIT.
-   Persistent shell strings use bounded/countable SIXBIT
    representations.
-   The resident shell must not depend on NUL-terminated byte strings as
    its native language representation.
-   DSH uses RUN/WAIT, not fork/exec.
-   Memory use is bounded.
-   Variable-sized packed payloads and temporary arenas use the reclaimable heap.
-   Ordinary utilities are external programs.
-   Builtins exist primarily when the operation must alter the current
    shell state.
-   Pipelines and job control are baseline features because the current
    kernel supports them.
-   Completion is advisory and may never prevent command execution.
-   Manual/help/completion metadata must never be trusted without bounds
    validation.
-   Feature creep is avoided; ksh is a behavioral source, not a
    checklist that must be cloned.

## 4. Native namespace and command lookup

Initial native command trees remain:

    /SYSTEM/EXEC
    /OPTION/BASE/EXEC
    /OPTION/<NAME>/EXEC

Manual trees remain associated with the system/package trees, for
example:

    /SYSTEM/MANUAL
    /OPTION/BASE/MANUAL
    /OPTION/<NAME>/MANUAL

The initial PATH should remain:

    /SYSTEM/EXEC:/OPTION/BASE/EXEC

Public commands are ordinary executable files under `/SYSTEM/EXEC`; command
lookup has no private command-map or multicall fallback.  Common implementation
code is factored into static libraries at link time, with one command backend
per archive member so each executable pulls only the code it needs.  Private
helpers remain under `/SYSTEM/LIBEXEC`.  Completion runs directly in DSH;
the former DSHCOMP helper is no longer installed. `WHICH` is a normal
external utility and reports the public executable path.  A later shared-library
ABI can replace the static libraries without changing the command namespace or
DSH lookup rules.

Frozen command lookup order is:

1.  builtin
2.  shell function
3.  explicit path when the command contains `/`
4.  PATH search

V93 enforces this frozen order in the regular and compact evaluators.
Functions may shadow external commands but never builtins.

Aliases are an interactive/source-language preprocessing facility and
therefore occur before ordinary command resolution.

Every installed normal command should have a matching validated command
manual once installation tooling enforces the policy.

## 5. Shell language

### 5.1 Operators and keywords

DSH deliberately uses SIXBIT-friendly word operators.

Logical operators:

    AND
    OR
    NOT

Pipeline operator:

    !

Grouping:

    BEGIN ... END

Functions:

    DEF NAME DO
        LIST
    DONE

Control structures:

    IF ... THEN ... [ ELSE ... ] FI
    FOR ... IN ... DO ... DONE
    WHILE ... DO ... DONE
    UNTIL ... DO ... DONE
    CASE ... IN ... ESAC

Background execution:

    COMMAND &
    A ! B &

`&` applies to the completed pipeline/job and terminates that asynchronous job.
An AND/OR chain is not backgrounded implicitly; use `BEGIN ... END &` to run
the grouped compound command as one asynchronous job.

Bounded command substitution uses:

    $( SIMPLE )

Variable disambiguation uses:

    $[NAME]

The shell must not attempt to force unavailable Unix punctuation into
the language merely to resemble Bourne shell syntax.

### 5.2 Grammar target

The parser should support a grammar equivalent to:

    SCRIPT   := LIST
    LIST     := ANDOR ( SEP ANDOR )* [ SEP ]
    SEP      := ; | RECORD-END
    ANDOR    := NOTCMD ( AND NOTCMD | OR NOTCMD )*
    NOTCMD   := [ NOT ] PIPELINE
    PIPELINE := COMMAND ( ! COMMAND )* [ & ]
    COMMAND  := SIMPLE | IF | FOR | WHILE | UNTIL | GROUP | DEF | CASE
    SIMPLE   := WORD ( WORD | REDIR )*
    REDIR    := < WORD | > WORD | >> WORD
    IF       := IF LIST THEN LIST [ ELSE LIST ] FI
    FOR      := FOR NAME IN WORDS DO LIST DONE
    WHILE    := WHILE LIST DO LIST DONE
    UNTIL    := UNTIL LIST DO LIST DONE
    GROUP    := BEGIN LIST END | ( LIST )
    DEF      := DEF NAME DO LIST DONE

CASE is frozen as:

    CASE WORD IN
        WHEN PATTERN [ PATTERN ... ] DO
            LIST
        WHEN PATTERN DO
            LIST
    ESAC

The first matching arm wins and there is no fall-through.  `WHEN * DO` is the
normal default arm.  `*` and `?` use the same bounded matcher as pathname
globbing.  Quoting makes wildcard characters literal.

### 5.3 Quoting and escaping

The first working DSH uses these fixed SIXBIT rules:

-   an unquoted physical record end is a list separator equivalent to `;`;
-   unquoted `#` begins a comment through the physical record end only when it
    appears where a new token could begin; inside a word it is an ordinary
    character unless quoted/escaped for some other reason;
-   unquoted whitespace separates words; keywords/operators are recognized only
    when the complete token is unquoted;
-   single quotes `'...'` are fully literal; no variable expansion, command
    substitution, wildcard interpretation, or backslash processing occurs;
-   double quotes `"..."` preserve whitespace and make wildcard characters
    literal while allowing variable expansion;
-   inside double quotes, backslash only quotes `"`, `\`, `$`, or a physical
    record newline;
-   outside quotes, backslash quotes the next SIXBIT character; backslash before
    a physical record newline removes that record boundary and continues the
    logical command;
-   `''` and `""` create a real empty argument;
-   adjacent quoted and unquoted fragments concatenate into one argument;
-   quoted reserved words and operator characters are ordinary data.

Variable expansion never performs POSIX/IFS-style implicit word splitting.  A
variable containing spaces remains one shell argument unless an explicit DSH
construct says otherwise.

### 5.4 Invocation and script modes

The first DSH command interface is frozen as:

    DSH
    DSH -L
    DSH -C COMMAND [ ARG ... ]
    DSH SCRIPT [ ARG ... ]

With no script or `-C`, DSH is interactive only when a kernel/libc TTY query confirms that standard input is its controlling terminal.  `-L` selects login-shell startup policy.  `-C` executes
one command-list string noninteractively and is required by later MAKE use.
`DSH SCRIPT` reads the native SIXBIT script file noninteractively.

For a script, `$0` is the script path and `$1`... are its arguments.  For
`-C`, `$0` remains DSH and following arguments become `$1`....

    SOURCE FILE [ ARG ... ]

executes FILE in the current shell and temporarily replaces the positional
parameter frame for the duration of the sourced file, then restores it.
Noninteractive shells do not implicitly source profiles.

## 6. Variables and environment

The implementation distinguishes:

-   ordinary shell variables;
-   exported environment variables;
-   positional parameters;
-   special shell parameters.

Required special parameters include:

    $?
    $$
    $0
    $#
    $1 ... $9
    $NAME
    $[NAME]
    $@

$@ is a bounded space-joined word, not implicit field splitting.

Current DAIMOS implements the bounded startup contract as RUN V2 and EXEC V1.
Both caller-side launch descriptions are self-contained and bounded, use
counted SIXBIT argument/environment records, and contain no graph of raw user
pointers.  RUN retains its process-group and descriptor-map fields.  RUN and
EXEC share the PDP-6 child-image vector/record builder.  The child/replacement
image receives:

    AC1 = argc
    AC2 = argv vector
    AC3 = envp vector or zero

Each argv/environment string is a counted SIXBIT record in child memory.
Environment records use `NAME=VALUE`.  RUN V2 places the counted executable path first, followed by argv records,
environment records, and descriptor mappings.  EXEC V1 places the counted path
first, followed by argv and environment records.  INIT passes the configured
TTY id to LOGIN as argv[1]; the old private AC1=TTY convention is gone.

The current bounded DSH word/expanded argument capacity is 64 SIXBIT
characters (eleven payload words). Both literal and quote masks cover
all 64 positions. Shell variable names and values independently fit
64 characters, while exported combined records and filesystem components
remain subject to their own ABI limits. The logical line remains 180
characters and the aggregate launch record remains 192 words.

V45 stores each of the 64 native variable descriptors in one 36-bit
word: LH occupancy/export, two reserved bits and two seven-bit
lengths; RH 18-bit heap pointer. Zero denotes a free slot. Packed
name/value payloads remain actual-length allocations. Replacement
allocates before freeing the previous payload; RUN reads the same
descriptor directly. See DSH-VARIABLE-DESCRIPTORS-20261207-V45.MD.

The native RUN V2 argument count limit is 24 (including argv[0]),
matching DSH's parser and argument vectors. The environment limit remains
16 and individual RUN path/argument records remain limited to 102
characters. MAKE and XARGS use the same public RUN argument constant.
The existing startup area and on-disk executable format are unchanged.
The previous kernel limit of 16 rejected otherwise valid shell commands
for native DLINK with 16 archives. The full 256K PDP-6 disk/drum boundary
replay (`daimos-native-kcc-resume-dlink-v5.py`, daimos-testkit) accepts
16 archives and rejects 17, and accepts 512 global definitions and
rejects 513. This exercises the 22/23-argument RUN path as well as native
linker admission. The kernel image and BSS sizes are unchanged; DSH's
argument-vector capacity grows by four entries. Existing applications
may still impose a smaller program-specific argument limit.


Assignment syntax is:

    NAME=VALUE

Assignment creates/changes a shell variable but does not export it by default.
Environment entries inherited at startup begin marked exported.

Shell-state commands include:

    SET
    UNSET NAME
    EXPORT NAME
    EXPORT NAME=VALUE

`EXPORT NAME` marks the existing value exported, creating an empty value if the
name did not exist.  `EXPORT NAME=VALUE` sets and exports it.  `UNSET` removes
the variable.  Expanding an undefined variable contributes an empty fragment.
There is no IFS-style implicit field splitting.

DSH has no `LOCAL` or `TYPESET`.  Function calls save/replace/restore
the positional-parameter frame, but ordinary variable assignments inside a
function affect the shell's global variable table. `$0` retains shell or
script identity across function calls and SOURCE. `$#` and `$1`... refer
to the current positional frame. V93 enforces this contract; see
DSH-BUILTIN-POSITIONAL-CONTRACT-20261208-V93.MD.

## 7. Functions

Functions are a required DSH language feature.

    DEF NAME DO
        LIST
    DONE

Rules:

-   fixed-size function table;
-   fixed call-depth limit;
-   functions use normal command invocation syntax;
-   functions shadow external commands;
-   `RETURN [STATUS]` exits the current function;
-   `EXIT` exits the shell;
-   no closures;
-   no exported functions initially;
-   recursion is allowed only up to the fixed call-depth limit.

Stored function bodies are compact persistent AST copies. V46 stores the
counted function name in the same allocation; the three-word descriptor
contains name and body pointers and the node count. No pointer refers to
an unloadable parser overlay.

## 8. Pipelines and redirection

Pipelines are baseline functionality:

    A ! B
    A ! B ! C

The implementation must:

1.  allocate one pipe at a time as stages are launched;
2.  launch all stages before waiting;
3.  create one process group for the pipeline;
4.  join subsequent stages to that group;
5.  map the appropriate pipe ends onto child descriptors;
6.  close unused descriptors in the parent immediately;
7.  for foreground jobs, assign the pipeline process group to the
    controlling terminal;
8.  wait for the job/process group;
9.  restore shell foreground ownership after completion or stop.

Pipeline status is the status of the last stage.

Pipeline transport is the native 36-bit word FIFO ABI.  Normal text pipeline
stages exchange S6REC/SIXBIT words, the same representation used by native
text files.  A stage which requires complete output must tolerate short
WRITE_WORDS results and continue until its record/buffer has been transferred;
IPC itself does not decode text or make multiword records atomic.

The implemented limit is eight stages. The parent closes unused pipe
ends immediately. Redirections are < FILE, > FILE and >> FILE.

### 8.1 Builtins/functions in pipelines

Shell-state-changing builtins run in the current shell. Pipeline stages
are external commands; builtins and functions in a pipeline are rejected
with status 126. A background compound group uses a noninteractive DSH
worker with exported environment, not a clone of private shell state.

## 9. Job control

Job control is a required DSH capability because the current kernel
already provides the necessary process-group, session, terminal, event,
stop/continue, and group-wait facilities.

Required user-visible concepts:

    COMMAND &
    JOBS
    FG
    BG
    WAIT

Ctrl-C should affect the foreground job. Ctrl-Z should stop the
foreground job. `FG` and `BG` should continue stopped jobs in the
requested mode.

A pipeline is one shell job and one process group.

Job references use `%N`.  `FG` or `BG` without an argument selects the most
recent eligible job.  The first DSH does not implement `%+`/`%-` aliases.

`JOBS` uses a compact stable form equivalent to:

    %N STATE [STATUS] COMMAND

where STATE is RUNNING, STOPPED, or DONE and STATUS is shown for DONE jobs.
A pipeline is one job and one process group.

Background completion/stop notification occurs only at safe shell boundaries,
never in the middle of interactive line editing.  A completed job record is
reclaimable after its completion has been reported once either by such a
notification or by `JOBS`.

Background standard input remains inherited.  If a background process attempts
to read its controlling terminal, the existing kernel foreground-TTY rule stops
the process group; DSH does not silently redirect stdin to a null device.

On FG, restore the job's saved foreground terminal mode before transferring
foreground ownership and sending CONT. A background job that has no saved
mode receives COOKED, not the shell's RAW editor mode. V42 verifies actual
Ctrl-Z/FG/continued canonical input and Ctrl-C, plus default FG recency, on
both minimal system builds and the standard-111 profile.
V92 verifies default BG with distinct native stopped jobs and reused
slots, and external STOP/CONT of a sleeping canonical DCS reader
across V54, V90 and regular GCC/KCC minimal shells. See
DSH-BG-DEVICE-STOP-20261208-V92.MD.

The job table has a fixed capacity and stable numbered slots.
In v12 only occupied slots allocate job records; consumed completed jobs
release their records. Exhaustion must produce a clear shell error rather
than corrupting state. See DSH-SPARSE-STATE-20261206-V12.MD.

DSH uses the native DAIMOS kernel sessions and domains, without a
second shell-specific session/domain abstraction.
No SessionFS is required: sessions and process groups are native kernel state,
and DSH consumes the normal kernel interfaces directly.

## 10. Command substitution

The implemented form is one standalone unquoted $(SIMPLE) argument in a
simple command. The captured worker command consists of unquoted words;
compound commands, embedded, quoted, multiple and nested substitution
forms are not supported. A noninteractive DSH -S worker captures native
S6REC output through a pipe. The result is at most 64 SIXBIT characters;
record boundaries become spaces and trailing boundaries are removed.
There is no implicit field splitting. Capture overflow, malformed
input, read/launch failure or a nonzero worker exit fails the enclosing
command. The worker does not clone private interactive state.

## 11. Globbing

DAIMOSV1 already provides useful precedent for `*` and `?`.

The implemented wildcard operators are:

    *
    ?

Only * and ? pattern operators are implemented.

Globbing is performed after variable expansion and after quote processing has
identified literal wildcard characters.  If a pattern has no matches, the
original pattern is left unchanged as one literal argument.

The same bounded wildcard matcher should be reusable for CASE patterns.

## 12. Interactive input, history, and editing

Login startup policy is fixed before interactive editing details:

-   LOGIN starts DSH with `-L`;
-   a login DSH reads `/CONFIG/DSH.PROFILE` and then `$HOME/.DSH.PROFILE` if
    present;
-   nested interactive shells and noninteractive shells source no profile
    implicitly;
-   a missing profile is ignored; a profile read/syntax error is diagnosed but
    does not terminate an interactive login shell, and leaves a nonzero `$?`;
-   profile files use native SIXBIT text records.

The CTY baseline is transcript-oriented. DSH must not require cursor
addressing, curses, ANSI escape sequences, or a terminal database.

DAIMOSV1 provides precedent for:

-   line editing;
-   small history;
-   TAB completion;
-   history recall;
-   Ctrl-D handling.

The first implementation should keep editing deliberately small and
bounded.  The accepted kernel TTY design also provides a minimal cooked mode
for ordinary programs, but interactive DSH deliberately selects raw/no-echo
input while its own editor is active because history and TAB completion remain
shell policy.

EDCORE v4 shares transcript line input, packed SIXBIT/ASCII7 editing and
basic VI modes with the future native ED/EX editor. DSH selects only the
SIXBIT link units, retaining its original 180-character line, history and
completion policy. GCC is the selected compiler for this target. The
GCC link gate limits the initial VM request including BSS, stack and origin
to 16K words; dynamic heap/rounded VM still requires optimization.
See EDCORE-20261206-V4.MD for measured sizes and acceptance.

History v5 is a discardable, variable-sized SIXBIT cache. It retains
up to sixteen entries within a 512-word dynamic budget including
allocator overhead and never grows the APR allocation. Required
heap growth can evict the cache, and coalesced free heap tails are
returned via BRK. Persisted entries are retrieved on a cache miss
without a heap allocation. See EDCORE-HISTORY-20261206-V5.MD.

TTY mode is terminal state and must participate in job-control handoff.  DSH
keeps its own raw/no-echo mode, gives a newly started ordinary foreground job
canonical+echo mode, and restores the shell mode after the job exits or stops.
If a foreground job changes its mode and then stops, DSH records that compact
mode in the job entry and restores it before `FG` continues the job.  This is
required for full-screen programs such as Elvis; merely restoring the
foreground process group is insufficient. V50 shares the terminal
give/take/mode operations and restores RAW on failed pipeline launch
and refused CONT as well as normal return.

## 13. Completion

V44 implements command-prefix completion from the generated
/SYSTEM/MANUAL/COMMANDS index and path-prefix completion from directory
entries. A packed candidate and common prefix suffice; ambiguous
matches stream directly to the terminal. The descriptor is closed
before return. There is no separate completion process or pipe.

DSH_ENABLE_COMPLETION gates the module and its generated index.
Completion is advisory: missing, invalid or unsupported metadata
does not prevent ordinary command execution. Full SIXMD manuals
are not parsed on TAB. The current standard implementation is
resident. Semantic metadata format is defined in SIXMD.MD; future
DSH work is tracked in DSHTODO.MD.

## 14. Overlay architecture

One source tree provides standard and minimal profiles.
DSH_PROFILE=minimal disables editor, history and completion without
reducing the language or fixed limits. The experimental chained
overlay build uses the common DAS DOVL02 loader and packer:

- DSHCORE: resident state, executor, expansion and job control.
- DSHINIT: one-shot startup; no retained pointers or return addresses
  into the overwritten initializer.
- DSHPARSE: pinned lexer/parser after startup, sharing the initial
  1875-word window (V54), with three spare TEXT words.
- Optional pinned interactive window: 426 words, loaded once by
  interactive/login paths, omitted for script workers.

The combined DSHOVL02 file is read-only. V54 measurements confirm
startup-only loads and no repeated loads during loops, SOURCE or
functions. Actual DTFS/TSFS integration and RAM gates are tracked
in DSHTODO.MD. See DSH-CHAINED-OVERLAYS-20261207-V32.MD and
DSH-FUNCTION-STORE-20261207-V46.MD. No writable scratch/backing
store is required for this design.

## 15. Builtin policy

A command should be builtin when it must modify current shell state or
is tightly coupled to shell execution.  `.` is an exact synonym for `SOURCE`
with the same positional-argument save/restore semantics.

Implemented builtins:

    EXIT
    CD
    SET
    UNSET
    EXPORT
    UMASK
    READ
    SHIFT
    RETURN
    SOURCE
    .
    WAIT
    JOBS
    FG
    BG
    ALIAS
    UNALIAS

`UMASK` with no operand prints the current three-digit octal mask; `UMASK OCTAL`
sets the low nine permission-mask bits for the shell and future children.



Normal utilities should be external, including:

    ECHO
    TRUE
    FALSE
    TEST
    [
    MAN
    HELP
    PWD
    CAT
    LS
    STAT
    WC
    HEAD
    TAIL
    CMP
    STRINGS
    HEXDUMP
    PS
    FREE
    MODS
    MOUNTS

The old DAIMOSV1 resident `ECHO`, `HELP`, and status-display
conveniences should not automatically be retained.

## 16. Status and diagnostics

Initial command status convention:

    0       success
    1       ordinary false/failure
    2       shell syntax or usage error
    126     found but cannot execute
    127     command not found

`$?` stores the shell-visible status of the most recently completed
foreground command/list according to language rules.

DSH contains short diagnostics, not long help text. Long
explanations belong in manuals.

Diagnostics must distinguish at least:

-   syntax error;
-   command not found;
-   cannot execute;
-   redirection failure;
-   pipe/resource failure;
-   job-table exhaustion;
-   function/call-depth exhaustion;
-   parser/arena exhaustion;
-   substitution overflow.

## 17. Profiles and startup

The startup policy frozen in section 12 is implemented and target-validated:

-   `DSH -L` reads `/CONFIG/DSH.PROFILE` first and then
    `$HOME/.DSH.PROFILE`;
-   missing profiles are ignored;
-   a profile read/syntax error leaves nonzero `$?` without terminating the
    login shell;
-   ordinary interactive and noninteractive shells do not source either file
    implicitly;
-   profile files use native SIXBIT/S6REC text only.

Do not reintroduce a byte-text fallback merely to enable profiles.

## 18. SIXMD command-manual profile

The command manual is the authoritative declaration of command interface
metadata.

Current semantic structure:

    %SIXMD 1
    # @?COMMAND - ONE LINE SUMMARY

    ## @?OPTIONS
    ### @?-F - SHORT DESCRIPTION
    ### @?-O FILE - SHORT DESCRIPTION

    ## @?OPERANDS
    ### @?SOURCE FILE
    ### @?[DEST FILE]
    ### @?FILE...

    ## @?ENVIRONMENT
    ## @?FILES
    ## @?EXIT STATUS
    ## @?SEE ALSO

The exact SIXMD markup may be revisited later, but the semantic
principle should not change.

The build validator must reject malformed semantic metadata. Runtime
programs must safely degrade if installed generated metadata is absent
or corrupt.

## 19. Common getopt/help library

A small common getopt-like library is required for DAIMOS utilities.

### 19.1 Goals

The library should:

-   consume a compact generated per-command option descriptor;
-   recognize valid one-letter options;
-   know whether an option requires a value;
-   provide descriptors usable by the separate HELP command;
-   return option/value information to the application;
-   avoid embedding duplicate help tables in each utility;
-   use bounded storage;
-   remain small enough for ordinary PDP-10 commands.

The application remains responsible for semantic validation and
behavior.

### 19.2 Initial option model

V1 command-profile options are:

-   one dash;
-   one SIXBIT option letter;
-   optional required value metavariable.

Examples:

    -F
    -V
    -O FILE

Deferred until a real command requires them:

-   long options;
-   optional option values;
-   option aliases;
-   mutually exclusive option groups;
-   complex subcommand grammars.

### 19.3 HELP

DAIMOS DOES NOT RESERVE A PER-COMMAND `-H` HELP OPTION.  SHORT HELP IS
PROVIDED BY `HELP COMMAND` USING SIXMD OR ITS GENERATED COMPACT DESCRIPTOR.

Generated short help contains at least:

-   command name and one-line summary;
-   generated synopsis;
-   option spellings and required metavariables;
-   short option descriptions;
-   direction to `MAN` for full documentation.

Programs must not carry a second hand-maintained help text table.  Basic
command execution must not depend on help/manual metadata being available.

### 19.4 Proposed library boundary

Keep the library mechanical. A conceptual interface should provide
operations equivalent to:

-   initialize parser with argc/argv and generated descriptor;
-   fetch next option;
-   obtain option value when required;
-   identify end of options;
-   emit generated short help;
-   return the first operand index.

Do not make the library parse full SIXMD at runtime.

The exact C API should be designed when the first two or three utilities
are converted, so it reflects real call sites instead of speculation.

## 20. Manual-related utilities

### 20.1 MAN

`MAN` is the human renderer.

Responsibilities:

-   locate the requested manual;
-   parse/render SIXMD;
-   strip semantic `@?` anchors from display;
-   generate/display synopsis from semantic metadata;
-   format options and standard sections;
-   paginate appropriately for the terminal;
-   remain usable with a minimal CTY line pager.

`MAN` may parse full manuals because parsing manuals is its purpose.

### 20.2 HELP

`HELP` should be a small command-oriented entry point rather than a
second documentation database.

Required behavior:

-   `HELP COMMAND` displays the generated short command-line help: command
    summary, synopsis, options, and operands;
-   without a command, it explains how to use DSH/MAN or lists basic
    help entry points.

It should consume generated descriptors where possible.

### 20.3 APROPOS / WHATIS

`APROPOS WORD` searches the generated one-line command descriptions derived
from each SIXMD anchored level-one heading and prints matching
`COMMAND - SUMMARY` records.  It does not render the long manual or the HELP
option/operand view.

WHATIS, if retained as a separate command, uses the same one-line description
index for exact-name lookup rather than becoming another manual renderer.

These interfaces should use generated indexes rather than scanning every full
manual at runtime.

The index is derived data rebuilt from manuals.

### 20.4 Manual validator/compiler

A host/build tool, and eventually a native tool if useful, must:

-   validate SIXMD;
-   validate semantic heading placement;
-   verify command identity;
-   validate option spellings and uniqueness;
-   validate operand ordering;
-   validate known completion classes;
-   validate exit-status declarations;
-   generate getopt/help descriptors;
-   generate DSH completion indexes;
-   generate WHATIS/APROPOS indexes.

This tool belongs with userland/build tools, not inside DSH.

## 21. Implementation and acceptance authority

Public utility and common-library development is tracked in DAIMOS
TODO.MD. DSH-specific tasks, regression requirements, optimization
candidates and deferred features are tracked only in DSHTODO.MD.
Completed DSH implementations and source-matched test results are
described in USER/DSH.MD and the dated DSH reports.

## 22. Explicit non-goals

The current frozen language does not require:

-   POSIX shell compatibility;
-   complete ksh syntax;
-   long options;
-   arrays;
-   associative arrays;
-   arithmetic language beyond demonstrated need;
-   advanced ksh pattern operators;
-   bracket glob expressions;
-   process substitution;
-   here-documents;
-   full Bourne descriptor syntax;
-   exported functions;
-   unbounded history;
-   full-screen line editing;
-   terminal-control databases;
-   general Markdown compatibility.
