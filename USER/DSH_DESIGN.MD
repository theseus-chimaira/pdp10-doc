# DAIMOS DSH AND COMMAND-INTERFACE DESIGN

Status: frozen language and ABI contract, reconciled with V54 (2026-12-07).
Scope: native DSH, command interface and SIXMD contracts.
Current implementation and measured acceptance: USER/DSH.MD.
All planned DSH work: DAIMOS TODO_USERSPACE.MD.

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
USER/DSH.MD describes the tested current state; TODO_USERSPACE.MD owns unresolved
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

V116 adds `COMMAND NAME [ARG ...]`: the prefix operates on the already
expanded counted argument vector, bypassing aliases and functions of NAME
while retaining builtin-first resolution. `COMMAND -- NAME` ends option
processing; prefixes can be nested. Assignment syntax is not interpreted
as a command target. External COMMAND targets may be pipeline stages. Builtin targets use
the V140 isolated worker and its existing RUN-size bound.

`WHENCE NAME` and `COMMAND -V NAME` inspect normal resolution without
starting a process. Output is `ALIAS VALUE`, `BUILTIN NAME`, `FUNCTION NAME`
or the first existing explicit/PATH candidate. ALIAS itself is exempt
from alias preprocessing, as in ordinary execution. A path result is
namespace presence, not a DXR format/access/admission guarantee. The first
existing candidate is the same stopping rule as RUN after a failed launch.
Invalid usage returns 2, missing names 127. No independent command cache.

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
    $[NAME:-WORD]
    $[NAME:=WORD]
    $[NAME:+WORD]
    $[NAME:?WORD]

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

V128 extends named-variable expansion within the same SIXBIT brackets.
Since V206 these operators are standard-only; minimal rejects active
extended operators with status 2, without assignment side effects.
`:-` supplies a value when the variable is unset or empty; `:=` also
assigns it, preserving export status and resetting the GETOPTS cursor
when assigning OPTIND. `:+` expands its operand only when the variable
is nonempty; `:?` reports the operand (or `UNSET OR EMPTY`) on stderr
and fails that command with status 2. A nonempty variable is returned
unchanged for `:-`, `:=`, and `:?`. These are lazy single-word operands,
not field splitting or embedded command substitution. Quote spaces and
metacharacters through the ordinary lexer; escaped/literal `]` is data.
At most four bracket levels and the existing 64-character limit.
The selected operand uses the existing range evaluator and original
quote/literal masks; no temporary token or secondary parser. Assignment
is published after successful operand expansion, without rollback of
prior successful assignments on subsequent failure. Prompt templates
retain their read-only V115 syntax. Repeated-token sharing must exclude
bracket expressions to preserve side effects. Positional/special
parameters do not acquire the new operators. Full native pressure and
stack-depth acceptance are separate from the focused semantic tests.

Current DAIMOS implements the bounded startup contract as RUN V2 and EXEC V2 only.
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
environment records, and descriptor mappings.  EXEC places the counted path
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

EXEC V2 (V117) retains the three-word header and record layout. The LH of
argc is a close-on-success bit mask for FDs 0..15; the top two LH bits must
be zero. The former V1 layout is rejected; a zero mask inherits descriptors unchanged.
The kernel closes selected live entries after image commit; an absent FD
is harmless. Postcommit provider refusal enters the existing fatal-close
path, never resumes the destroyed image. No persistent kernel field is
added. V118 DSH implements `EXEC [--] PROGRAM [ARG ...]` with external PATH
resolution and native image replacement, not RUN/WAIT. It tracks executor
owned descriptors, retains ordinary standard redirections, and shares the
bounded 192-word RUN path/argv/environment builder. Success never returns;
ordinary failure restores TTY mode and uses the existing descriptor unwind.
No bare EXEC; in a pipeline EXEC replaces only the isolated worker. V120 retains the kernel transaction
hold across VM_NONE and protects the startup vector against provider sleep.
V122 reserves executor-private FILEs above stderr even with inherited closed
streams. A saved stream is unchanged, originally absent, or a retained
private duplicate. A successful restore closes the duplicate; a failed
restore retains it for exit cleanup and stops evaluation. EXEC's close mask
never includes inherited nonstandard descriptors. The eight stdio patterns
and inherited FD7 have been verified on the actual PDP-6 replacement path.
V125 extends ownership to history and completion, retaining refused private
closes in the same mask until later cleanup or EXEC/EXIT. RUN maps only
present standard streams, using one presence snapshot for both count and
fill; unrelated inherited and private FDs never propagate. Sixteen native
RUN variants confirm the exact child FD set and new PID. Full physical
provider-failure and release qualification remain outstanding; see project
state and release gate.

The previous kernel limit of 16 rejected otherwise valid shell commands
for native DLINK with 16 archives. The full 256K PDP-6 disk/drum boundary
historical replay (daimos-testkit `19381c43`,
`tests/validation/daimos-native-kcc-resume-dlink-v5.py`,
now retired) accepted 16 archives and rejected 17, and accepted 512
global definitions and rejected 513. The historical test exercised the
22/23-argument RUN path and native linker admission. At that time the
kernel image and BSS sizes were unchanged; DSH's argument-vector
capacity grew by four entries. The final replay remains pending fresh
qualification against current sources. Existing applications
may still impose a smaller program-specific argument limit.


Assignment syntax is:

    NAME=VALUE

Assignment creates/changes a shell variable but does not export it by default. Since V206 SET is no longer a builtin;
use NAME=VALUE for assignment. Bare SET listing is removed. For
independent long names and values that cannot fit a single assignment
word, use READ NAME with input redirection.
Environment entries inherited at startup begin marked exported.

Shell-state commands include:

    UNSET NAME
    EXPORT NAME
    EXPORT NAME=VALUE

`EXPORT NAME` marks the existing value exported, creating an empty value if the
name did not exist.  `EXPORT NAME=VALUE` sets and exports it.  `UNSET` removes
the variable.  Expanding an undefined variable contributes an empty fragment.
There is no IFS-style implicit field splitting.

V134 supports bounded `LOCAL NAME [VALUE]` (no general TYPESET).
At most four declarations per function call; default empty, unexported.
Duplicate declaration in the same frame and declarations outside a function
return 2. Nested functions see the active binding and can shadow it again;
SOURCE shares the active function frame. Ordinary assignments without LOCAL
remain global or update the visible caller binding. UNSET hides a local
without releasing its name/slot; assignment/EXPORT can revive it. The original
one-word descriptor (including export and payload ownership) is saved in
the frame; two spare bits identify reserved/hidden locals. Unwind frees
only the local payload and restores the original descriptor without
allocation. Local OPTIND saves/restores the scanner cursor. V135 preserves
the last file/SOURCE command status at EOF. Function calls also save/replace/restore
the positional-parameter frame. `$0` retains shell or
script identity across function calls and SOURCE. `$#` and `$1`... refer
to the current positional frame. V93 enforces this contract; see
DSH-BUILTIN-POSITIONAL-CONTRACT.MD.

### READ (V136)

`READ NAME [NAME ...]` accepts up to 23 destination names, all validated
before input. One name preserves the full line. Multiple names split on
SIXBIT spaces: skip leading/interfield spaces, trim trailing spaces, and
preserve interior spaces in the last name's remaining text. Missing fields
are empty; no IFS setting or implicit shell tokenization. Limit64 chars.
Use exactly one S6REC record on shared stdin, without read-ahead; TTY
uses native READCHAR. Empty line succeeds, empty EOF or I/O/record error
fails with status1 and no assignment. Nonempty partial terminal Ctrl-D
assigns fields and returns1; oversized terminal lines are drained.
Caught events return2 before assignment. Allocation failure returns1,
leaving earlier successful left-to-right stores intact. The original
READ export behavior is retained. The kernel preserves the one-shot
partial-line EOF boundary in its existing canonical buffer.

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
-   `BREAK [N]` and `CONTINUE [N]` control active FOR/WHILE/UNTIL loops;
    N defaults to 1, must be positive and within current loop depth.
    Function and SOURCE frames isolate caller loops. Pending control
    propagates through LIST/IF/AND/OR/NOT via ordinary evaluator returns,
    never skipping resource cleanup. Each crossed loop consumes one level.
    Return/exit requests also take effect after evaluating loop conditions.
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
ends immediately. V137/V138 add 2> FILE, 2>> FILE, 2>&1 and 1>&2 to
< FILE, > FILE and >> FILE, with at most three ordered operations per
simple command. Save each changed destination once, restore in reverse.
V145 integrates the V144 explicit shared-cursor native extension.
Promote each opened regular-file redirection before DUP/RUN and the
source of each explicit duplication; positionless streams need no
cursor. The shared position is retained across child RUN mappings and
successive commands in functions. Ordinary unmarked native DUP/DUP2/RUN
keep independent offsets. A failed promotion fails redirection (status1)
and restores saved descriptors; no forced append. Native GCC/KCC FILE
suite and integrated GCC96K DSH31/31 plus MM/D6FS7/7 pass. Full release
qualification remains separate.

V139 literal here-documents use << DELIMITER as the final tokens on a
physical line. One document per physical command line, at most eight
native S6REC words including headers (one line up to42 characters).
The body is opaque, literal and stored in the token arena, then prefills
one existing native pipe and closes its writer. No temporary file or
extra process. Reject overflow after consuming through the delimiter;
unterminated documents fail. V147/V148 regular background groups use the same validated postfix
body wire as compact and preserve opaque here-document records.

### 8.1 Builtins/functions in pipelines

V140 admits builtin and function stages through isolated DSH workers.
The parent packs a versioned, pointer-free snapshot into the existing
atomic native RUN argument packet (maximum192 total words). Visible
variable values/export flags, aliases, function postfix bodies, positional
arguments, status and option cursor are copied, not shared. The command
vector is already expanded by the parent; it is not expanded again.
Worker validates the entire packet before evaluating. Ordinary child
commands inherit its group. Jobs, traps and local restoration frames
are not inherited. V146 nested foreground pipelines inherit the worker
group, wait by exact direct PID, and cancel only started direct children
on partial launch failure. V167 integrated scoped RUN lifetimes.
Since 2027-01-02 both profiles refuse background jobs inside pipeline
workers and streamed background group workers with status 126, before
launching any child. The former local background supervisor and
zero-command-count subtree snapshot form are retired. Pipeline snapshots
carry a nonempty counted command vector. Top-level background jobs and
background groups remain supported, as do nested foreground pipelines.
FG/BG still return 126 inside pipeline workers. Jobs, traps and restore
frames are not inherited.
All pipeline stage RUNs and explicit background group workers opt into
SYS_RUN_SCOPED; descendants inherit irreversibly across EXEC and domain
or credential changes. Unmarked ordinary foreground RUN remains as
before. Failed launch/transfer/table admission cancels exact direct
children with SCOPE_CANCEL; BUSY retries, accepted roots reaped before
unexpected refused roots, no enclosing-group TERM fallback. A refused
live child may require natural exit. Native V166 pressure on GCC/KCC96K
7/7 each CLEAN, actual SWAP state in both exit/cancel phases; slot and
FILE balance, no new static state. Full physical refusal and release
qualification remain open. Indirect descendant cancellation and full job-control testing
remain open. Oversized state fails2 before starting a stage.
No control pipe is used for the atomic RUN snapshot (V149 adds explicit nonfatal control writes for group transfers). Ordinary writing after worker death would be fatal
under the existing native PIPE semantics. Compact GCC96K native tests
pass, including V141 compact alias serialization and oversized snapshot
refusal with partial launch cleanup (39/39); regular GCC exceeds the current image gate, and regular runtime,
full pressure, STOP/CONT and malformed packet tests remain open. A separate
background compound group uses the prior noninteractive DSH worker with
exported environment, not a clone of private shell state. V147/V148
regular and compact both transfer validated 0137 postfix bodies; regular
lower/lift reuses the function wire routines, materializes only the
active sequential subtree, and preserves opaque here documents. Both
receivers consume the promised body on allocation refusal. V149 uses
explicit nonfatal WRITE_WORDS control transfers: a closed reader returns
-1 rather than killing the sender; ordinary data pipes retain fatal PIPE.
The parent cancels/reaps a failed start. Native V1497/7, compact32/32 and
V150 immediate receiver-death injection11/11 CLEAN, host10/10 each.
V149 regular diagnostic32/32 CLEAN using redirected SOURCE output
checked after WAIT; original concurrent TTY output fixture failed on
interleaving.
Regular release gate unchanged. Indirect descendant lifetime and local
background support integrated in V167 as described above.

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
DSH-BG-DEVICE-STOP.MD.

The job table has a fixed capacity and stable numbered slots.
In v12 only occupied slots allocate job records; consumed completed jobs
release their records. Exhaustion must produce a clear shell error rather
than corrupting state. See DSH-EXECUTOR-STATE.MD#sparse-state.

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
    [ABC]
    [A-Z]
    [!ABC]

Classes match one character; ranges use native SIXBIT ordering. Leading
unquoted ! negates a class; ] is literal as its first member. An
unterminated class is literal. Quotation suppresses special meanings.
Glob matching is independent of the regular expression compiler.

Globbing is performed after variable expansion and after quote processing has
identified literal wildcard characters.  If a pattern has no matches, the
original pattern is left unchanged as one literal argument.

CASE and pathname components share the same bounded matcher. Its most
recent unquoted star and retry position occupy the two halves of one
native word; neither recursion nor a dynamic-programming table is needed
for matching. A terminal unquoted star accepts the remaining value
without retrying each character. Pathname enumeration retains one directory descriptor per
active wildcard component. The component start and prefix rewind length
occupy a single native word, and the existing transient directory record
is reused after each entry is copied into the prefix. Each original
argument consumes one quote mask regardless of its expansion count.
Completed wildcard paths are checked for existence, including literal
suffixes; an unmatched pattern retains its original literal argument.

### Regular expressions

Standard DSH provides `REGEX [-E] [-C | -S] [--] PATTERN SUBJECT
[REPLACEMENT]`. BRE is the default; -E selects ERE. Without -C/-S,
matching is silent. -C reports numbered capture ranges with exclusive
end offsets and text; -S replaces the first match, printing the result
within the 180-character shell limit. Replacement uses & for group zero
and backslash digits 1-9 for capture groups; unmatched groups insert
nothing. Invalid capture references are errors. Status is 0 for a match,
1 for no match, or 2 for invalid input/resource failure. Substitution
prints the unchanged subject on no match. The minimal profile excludes
this builtin. Pattern backreferences are not supported.

Programs and workspace are transient heap allocations, not resident
arenas. REGSiX replacement expansion is shared with SED. Native
packed SIXBIT editing and descriptor decoding are shared library
routines; globbing remains allocation-free. VI history / and ? use BRE
with the literal substring fast path; n repeats without wraparound.
Command designators retain literal matching.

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

V169 extends the existing EDCORE library, not the shell: e,r,cw,dw,C/D
share one line implementation for SIXBIT/ASCII7 and the existing
three-word state, with r/c/d pending encoded in the mode word. Packed
range erase and replace are independent of terminal, history or shell;
legacy single-character erase calls the range primitive. Shift whole
words plus residual fields in one pass, no scratch storage. The future
ED/EX/VI editor should reuse the library and extract common motion/action
logic from transcript rendering where needed, not clone either layer.
Use the appropriate existing library API and optimize it before adding
private primitives. See EDCORE-20261208-V169.MD; standard full guest
qualification, history navigation/search/undo and size optimization open.

V170 extends the shared line API with positive, nonmutating navigation
requests for j/k, /, ?, n. EDCORE does not know history or file names;
DSH resolves those actions against its last16 history records. Literal
substring search, direction repeat without wrap, restored draft, separate
query edited by EDCORE, no permanent allocation. A cache miss scans the
valid S6REC prefix once and tests only the retained offset ring; !PREFIX
and indexed recall share the lookup. Two31-word caller-local lines and
three scalars hold draft/query state. Native diagnostic20/20 CLEAN;
standard GCC initial19372 rejected by unchanged gate, sampled20480.
See EDCORE-20261208-V169.MD V170 follow-up.
V171 adds one-change u via pure EDCORE packed checkpoint/restore and
optional shared key_undo entry. Caller-owned30-word snapshot +4-word
descriptor on getline stack; no permanent/heap state. Insert/cw/C
and TAB share grouped undo; history replacement resets it. One-shot,
no redo. Native diagnostic25/25 CLEAN; standard initial19607 rejected,
sampled21504. Bounded VI implementation complete; full release gates
remain. See EDCORE-20261208-V169.MD V171 follow-up.

The shared key dispatcher now validates the 18-bit capacity bound once,
classifies packed characters directly, and retains the old length only
within mutation and repaint paths. Insertion checks room before saving
undo; a deletion cannot grow the buffer. Both SIXBIT and ASCII7 GCC
PDP-6 dispatchers have zero register spills, with no change to the API,
caller-owned buffers or transcript semantics. Measured PDP-6/KA10
TEXT in words: SIXBIT 626/918 to 607/914; ASCII7 613/903 to 600/903.
The canonical line-editor native regression has 220990 to 220734
instructions on PDP-6 AAP with the same original fixture; the expanded
fixtures cover full capacity, empty motion and blank-word transitions.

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

### 12.1 Dynamic prompts (V115)

PS1 selects the primary prompt and PS2 the continuation prompt. If unset,
use `# ` and `> ` respectively; an explicitly empty value prints nothing.
Stored templates are expanded once at display time using the existing
parameter syntax. For example:

    PS1='$USER:$PWD:$?> '
    PS2='MORE> '

Single quotes preserve the template when assigning it. `$PWD` and `$[PWD]`
are virtual only during prompt expansion: query the actual current directory,
without reserving a variable slot or changing ordinary PWD semantics. Other
parameters, including `$USER`, `$$` and `$?`, use normal expansion. A stored
backslash escapes a following dollar or backslash. Expanded values are not
rescanned. No command substitution, globbing, heap allocation, state change,
or overlay reload is needed. Invalid or overflowing expansions use the default
prompt without printing a partial expansion. The existing 64-character bound
applies to the template and result. Standard completion redraw retains the
current prompt kind (PS1/PS2). Noninteractive workers print no prompts.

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
DSH work is tracked in TODO_USERSPACE.MD.

## 14. Overlay architecture

One source tree provides standard and minimal profiles. The V195
profile contract supersedes the earlier identical-language rule:
minimal omits editor, history, completion, dynamic prompts and here
documents. Both profiles now reject nested background jobs within group
or pipeline workers (status 126). Minimal retains functions, LOCAL,
TRAP, aliases, GETOPTS, simple parameter
expansion, substitution, ordinary job control, top-level background
groups, and builtin/function pipelines. Since V206, extended
parameter operators are standard-only and SET is removed in both
profiles. Fixed resource and stack limits are unchanged.
Since V196, minimal is a GCC-only build profile. The shared make
policy rejects KCC/minimal at both userspace and boot entry points.
KCC remains available for non-size-critical configurations; a native
KCC minimal image is not an acceptance requirement.
The experimental chained overlay build uses the common DAS DOVL02
loader and packer:

- DSHCORE: resident state, executor, expansion and job control.
- DSHINIT: one-shot startup; no retained pointers or return addresses
  into the overwritten initializer.
- DSHPARSE: pinned lexer/parser after startup, sharing the initial
  1626-word window (V198, 1623 TEXT), with three spare words.
- Optional pinned interactive window: 429 words reserved, loaded once by
  interactive/login paths, omitted for script workers.

The combined DSHOVL02 file is read-only. V54 measurements confirm
startup-only loads and no repeated loads during loops, SOURCE or
functions. Actual DTFS/TSFS integration and RAM gates are tracked
in TODO_USERSPACE.MD. See DSH-CHAINED-OVERLAYS-20261207-V32.MD and
DSH-FUNCTION-STORE-20261207-V46.MD. No writable scratch/backing
store is required for this design.

### 14.1 Structural design constraints (V195 analysis)

Since V197 the regular build uses one length-coded postfix body for
parsed commands, stored functions, groups and workers. The parser emits
own counted operands, children in grammar order and a trailing header
(type, span, node count, argc, flags). The evaluator consumes that body
directly; no AST clone/lower/lift is linked. A stored function owns its
body followed by its counted name, with one descriptor word pointing
to the name. Traps refer to stable slots. The worker boundary retains
its checked V140/V62 framing and resource budgets. Since V198 the
lexer and source collector use a consecutive counted-record stream,
without a token pointer index. The reserve helper grows in place or
copies the live prefix without publishing a failed append. At parse
time the stream moves right once to reserve the maximum header count;
if growth is refused, a separate exact output extent is used. Standard
here-document collection locates the last delimiter by record count;
its raw pending body is not scanned as tokens. The older indexed lexer
and AST parser remain unlinked test oracles.
Full native release and pressure acceptance remain open.

Since V199 the common heap uses one live extent-size word immediately
before the payload. On release the first payload word becomes the
free-list link. Free spans of two words are sufficient; one-word
remainders stay with the live extent. All clients use the public heap
interface. Optional allocations still cannot cross an APR page; history
reclamation and conservative history accounting remain unchanged.

Since V200 each occupied alias slot owns a 14-word pair of plain
counted name and value records. NAME=VALUE admits at most 64 chars;
nonempty name plus value is at most 63, requiring at most 12 rounded
payload words and two headers. Fixed capacity makes replacement
allocation-free even at full table or under allocator refusal. Alias
listing, WHENCE, expansion and worker snapshots consume the records
directly. Stable slot order, alias/glob semantics and V140 framing
remain unchanged. Use the existing raw SIXBIT slice and counted output
library for shared operations; do not dereference a packed pair as a
fixed SIXBIT structure.

Since V201, CD, numeric builtins and job selectors borrow the
validated plain counted argv records directly. CD passes the counted
path to the syscall; decimal and octal parsing share u_s6_uint with
the existing admission bounds. JOBS does not receive unused argv.
Variable and alias operations materialize only necessary operands in
a separate fixed-object helper; no command-name copy is required.
WHENCE, TRAP and initial alias lookup also borrow admitted plain
counted argv records. The wildcard scan borrows each argument; only an
active wildcard needs a private pattern copy before its vector owner
is removed. These views never outlive their owners and never interpret
a typed lexer header as a plain count. PATH lookup uses the used words
of an immutable counted literal, not a padded fixed-size object.
No stack reserve or worker ABI change.

Since V202 ordinary RUN and opaque pipeline-worker RUN share one
standard-descriptor presence probe and packet footer (header and
fd mappings). EXEC shares the counted path/argument/environment
encoding but retains its distinct header and close-on-success mask.
GCC uses the qualified V65 native leaves; the portable C encoder
remains for hosted tests and KCC. Count/fill, exact wide allocation,
192-word admission and the V140 wire remain unchanged. Since V203,
worker snapshots read visible variable payloads directly, serializing
their existing name/value lengths and export kind without fixed-string
copies. The writer tracks chunk positions incrementally and fills the
48-word RUN scratch while counting; only wide requests replay into an
exact allocation. Reserve three map words in snapshot admission as
before. No partial packet is submitted and no borrowed variable
pointer survives RUN. Argument arena ownership remains open; the
launch footer is not a new process ABI.

Since V204 the completed postfix arena is returned to the source
workspace for reuse by the next command. During evaluation the active
body remains detached; nested SOURCE owns its temporary workspace
contents and releases them at the file boundary. Function definitions
own their copies. Parse failure releases the body; ordinary script
cleanup releases the cached extent. This avoids repeated arena creation
but retains unused capacity until reuse or cleanup. GCC uses the V87
native packed argv store, insert and erase leaves with the existing
52-word arena layout; the portable implementation remains for KCC and
host tests. Logical argv order and physical record order remain
independent. No V114 pre-expansion reuse until extended parameter
side effects are accounted for.

Use counted SIXBIT views as the common data plane. Borrow immutable
operand records while their owner remains live; copy on mutation or
ownership transfer, not by default. Preserve one-time lazy expansion,
quote masks, alias/glob ordering and variable scratch lifetimes. Avoid
simultaneous parser input/output, argv, launch and decoded snapshot
copies where safe. Share bounded allocation and packed-record helpers
rather than creating shell-specific copies of general library logic.

V195 selective snapshots retain the existing V140 wire: irrelevant
position/variable/alias/function sections have ordinary empty-list
encodings. Unknown/dynamic commands and functions keep full snapshots.
The standard profile retains its original snapshot selection. Neither
RUN atomic admission nor scoped lifetime semantics changes. Keep
complex execution isolated rather than running arbitrary builtins or
functions in the parent and attempting partial state rollback.

Overlay retention is the default: reuse the loaded image, protect live
return addresses, and replace only on demand. A single fixed window
has no eviction-priority choice. Multi-region priority policies must
justify their metadata, lifetime and backing I/O costs. Prefer pinned
hot parser/evaluator paths and startup-only worker decoding; a simple
worker need not load the parser unless it evaluates source text. The
current chained shell still pins the parser for its lifetime; dynamic
worker/parser and GETOPTS overlays are design candidates, not current
implementation. Account for the entire reserved window, not just DXR
TEXT. Avoid repeated media repositioning, especially on tape.

### V208 common state operations

Production positional arguments use only borrowed plain counted
records. Startup, function and SOURCE owners preserve their existing
lifetimes; SHIFT advances the view. Snapshots copy the counted
records directly without changing their wire format. The native
variable library provides shared matching/first-free slot search
and allocation/copy/publish. LOCAL borrows the search and store
primitives but saves the original descriptor before publication;
restoration frees the shadow and restores the original without
allocation. Hidden-local visibility, export kind and OPTIND cursor
remain unchanged. READ, GETOPTS and LOCAL share name validation;
bare assignment/export retain their existing contract.

### V209 borrowed variable views

The variable read API exposes a const raw packed value pointer and
explicit length. The owner is the existing variable binding; any
mutation of that binding invalidates the view. Hidden/missing values
return NULL, empty defined values return a nonnull pointer with zero
length. Expansion appends directly through the shared bounded SIXBIT
primitive, and GETOPTS reads directly. Parameter branch decisions
consume the view before recursion. PATH, EXPORT and prompt use owned
local snapshots; history/login append into their owned destinations.
No global variable scratch and no extra heap header or payload word.
Production iteration uses descriptors directly, not the removed
fixed-object dsh_var_at API.

### V210 common wait events

A four-word job progress record holds group, last PID, remaining
count and packed metadata. It is embedded in the existing heap job
or lives temporarily on the stack for a fresh foreground command.
A common wait-event engine handles blocking and nohang waits while
retaining exact-child vs group selection and separate worker stop
semantics. Blocking callers preserve the full native status separately
from the existing packed job status. Publication copies progress and
assigns/preserves serial order. No allocation on normal foreground
completion. Nested exact-child scoped cancellation remains separate.
The common engine does not execute traps or transfer TTY ownership.

### V211 common launch paths

Ordinary command resolution uses a single candidate operation for
lookup and launch. Standard descriptors are installed before RUN;
streamed worker transports still pass explicit mappings. Path
construction shares packed append. A nonnull PID result selects
launch-only simple-command execution. Pipeline creation uses its
PID vector for cleanup and last-stage identity, recording children
before checking post-RUN restoration failure. No worker wire,
scope or resource-limit change.

### V212 common builtin dispatch

One native dispatcher selects builtins and shares numeric admission
and defaulting for EXIT, RETURN, SHIFT, BREAK and CONTINUE.
Existing native complex operation leaves and error contracts remain.
The isolated V212 nine-bit operation stream and fused descriptor
variants were larger than the native path and remain experiments
in testkit, not production execution formats.

### V213 common worker storage

After bounded counted-record admission, worker import borrows name
and value payloads directly into the native variable store and
shared alias copy routine. Borrowed data stays within the owned
receive extent until copied or execution completes. Both source
function definition and validated snapshot function import share
allocation, copy, publication and node accounting; admission and
slot selection remain separate. Positional and command vectors
share a bounded record reader. V140 atomic RUN and V62 streamed
postfix validation, resource limits and isolation remain unchanged.

### V214 in-place worker receive

V140 consumes its native startup chunk records in place. The
kernel's vm_space_startup establishes contiguous writable records
below the initial stack pointer; first validate all lengths and
adjacency, then remove headers with a forward overlapping copy.
The resulting packed stream belongs to startup storage for the
worker's lifetime. Positional and command records borrow it until
execution completes. No heap ownership of the stream, no free,
no reuse of the original chunk headers. The reserved startup stack
extent is unchanged. Record admission, packet bounds and V62
streamed transport remain unchanged.

### V205 structural size research

The measured V204 breakdown and architectural alternatives are recorded
in [DSH structural size analysis V205](DSH-STRUCTURAL-ARCHITECTURE.MD).
Investigate common state operations, common process/job execution,
a common logical worker request and a compact resident internal
operations interpreter. Seek at least3000 structural TEXT words as a
first milestone without relying on compiler optimization or code
folding, reducing resource limits, or frequent overlay replacement.
Operator decision 2026-12-11 retires the 10 KW TEXT/image-size
target. Optimize actual RAM and execution cost without a fixed TEXT
target. The separate peak logical VM limit of 12 KW remains unchanged.
These are research candidates, not an implemented design. The
implementation queue is in DAIMOS TODO_USERSPACE.MD.

DSH remains C-first. V205 permits exceptional handwritten ASM for
measured hot paths when absolute net RAM/code benefit and native
performance justify the maintenance. The general utility-private
50 percent size threshold is not mandatory for DSH; there is no
replacement fixed percentage. Reuse shared library primitives first.
No blanket ASM rewrite or toolchain correctness workaround.

## 15. Builtin policy

A command should be builtin when it must modify current shell state or
is tightly coupled to shell execution.  `.` is an exact synonym for `SOURCE`
with the same positional-argument save/restore semantics.

Implemented builtins:

    EXIT
    CD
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
    COMMAND
    WHENCE
    EXEC
    GETOPTS
    BREAK
    CONTINUE
    TRAP
    LOCAL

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
or corrupt. Completion is an advisory input aid: per-command basename
lookup is sufficient (user decision 2026-12-09). A structurally valid but
stale descriptor may supply an inaccurate hint; command execution and
validation remain the application's responsibility. Do not bind hints to
executable checksums, timestamps, generations, or change VFS/D6FS for
freshness. Installation maintains metadata. V192 provides one compact
name-indexed metadata bundle and a bounded on-demand binary-search reader;
see SIXMD.MD. V193 links the reader into standard interactive DSH and
adds explicit SIXMD option placement policy (leading, ONCE, ANYWHERE).
It uses a bounded segment/argument scan, no execution or expansion,
and reuses streaming candidate matching and directory search. Unknown
or malformed metadata falls back to path completion. The generated
COMPLETE.V193 is included by the standard disk packaging rule. Host
context/FD tests, native descriptor/bundle/HELP tests, and 27 DCS probes
per compiler pass on the private 96K diagnostic system. GCC initial
VM21138; sampled logical VM22528/27648 for GCC/KCC, not high water.
No regular release, tape/worker/pressure acceptance or ABI freeze yet.
The next phase is RAM-first optimization, not further language features.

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

### 19.4 Library boundary (V127)

Keep the library mechanical. A conceptual interface should provide
operations equivalent to:

-   initialize parser with argc/argv and generated descriptor;
-   fetch next option;
-   obtain option value when required;
-   identify end of options;
-   emit generated short help;
-   return the first operand index.

Do not make the library parse full SIXMD at runtime.

V127 implements the mechanical scanner in `libc/s6_getopt-v1.c` and
`s6_getopt-v1.h`, independently of DSH. It accepts a descriptor payload,
current and next argument views, and caller-owned result/cursor. The
caller adds `advance` to its argument index. Arguments are borrowed slices,
including empty required values; no allocation, global state, I/O or
copying. The descriptor uses uppercase SIXBIT letters/digits, optional
following colon for required argument, leading colon for silent errors.
Groups, attached values, `--`, and first-operand termination are supported.
A future generated per-utility descriptor can feed this same interface;
HELP rendering and semantic validation remain separate. This is a static
libc archive member and currently directly linked by the DSH build, not a
runtime-shared library or a new resident overlay.

The DSH adapter implements `GETOPTS OPTSTRING NAME [ARG ...]`. Without
explicit arguments, it borrows the active positional view. `OPTIND` is
one-based, unset means 1, bounded 1..25. User assignment or unset of OPTIND
resets the single cursor word even midway through a group or after `--`.
The caller resets it before scanning a new list. `OPTARG` is unset when no
value is present. NAME must be a valid variable other than OPTIND/OPTARG.
Unknown option returns `?`; missing required value returns `?`, or `:`
in leading-colon mode. Silent mode sets OPTARG to the offending character;
normal mode writes a diagnostic. Status 0 means an option or reported
option error, 1 end, 2 bad usage/resource failure. At end NAME becomes `?`.
The positional view is never shifted. Variable publication is not an
atomic three-variable transaction on allocation failure, but the cursor
is committed only after all stores succeed. Native tests cover actual
function arguments, reset, empty and missing values and index 10/11.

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
candidates and deferred features are tracked only in TODO_USERSPACE.MD.
Completed DSH implementations and source-matched test results are
described in USER/DSH.MD and the dated DSH reports.

### Bounded interactive history substitution (V138)

When history is enabled, whole primary-prompt lines !!, !1 through !16
(by recency), or !PREFIX recall the newest matching record. Perform one
replacement, display the recalled line and save it in existing history.
Do not expand PS2, scripts, or embedded designators. No additional history
storage; ordinary infix ! remains a pipeline. The history-only diagnostic
profile passes focused native tests; full profile acceptance is separate.

## 22. Explicit non-goals

The current frozen language does not require:

-   POSIX shell compatibility;
-   complete ksh syntax;
-   long options;
-   arrays;
-   associative arrays;
-   arithmetic language beyond demonstrated need;
-   advanced ksh pattern operators;
-   process substitution;
-   unbounded or expanded here-documents;
-   full Bourne descriptor syntax;
-   exported functions;
-   unbounded history;
-   full-screen line editing;
-   terminal-control databases;
-   general Markdown compatibility.
