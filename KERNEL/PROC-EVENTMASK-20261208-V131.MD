## V20261210.20 - Shared event admission and reporting

PID and group delivery share target/UID admission, retaining distinct
session/domain checks and deferred self order. A zero stable u-area
refuses. Event failure returns, WAIT STOP/CONT status encoding and
GETTEARDOWN retry-delay formatting share smaller leaves; report and
teardown ownership remain unchanged. Native admission/WAIT passes
on PDP-6 and KA10. Fixed KCORE 10006/10022, 16 words saved, no MRES or
KINIT change. Minimal 32K guest passes. Historical group/fatal-event
fixtures remain blocked by stale dependencies; live group pressure
and timing/watermark not requalified.

# Native process event dispositions V130/V131

## ABI

`dsys_procctl(SYS_PROCCTL_EVENTMASK, arg)` (UUO077 operation055 octal)
replaces the calling process's catch mask for INT/TERM/HUP, returning the
previous mask. Argument010 octal queries, 0..7 are replacements; all other
arguments fail. Bits1/2/4 denote INT/TERM/HUP respectively. No asynchronous
user callback, signal trampoline, new process table entry or allocation.
The handler belongs to userspace at safe execution boundaries.

`SYS_PROCCTL_GETEVENTS` returns and clears caught INT/TERM/HUP and existing
nonfatal TSTP/CONT/ALRM/CHLD bits; it cannot consume uncaught fatal events
or PIPE. Duplicate events coalesce. A pending default fatal cannot be
converted to caught; removing a pending catch restores default fatal.
On committed EXEC the mask is cleared and pending uncaught events are
processed before the replacement enters. Failed EXEC preserves the mask.
RUN creates default dispositions; no catch inheritance. UID/GID/UMASK
and PURE identity retain their existing fields. The catch mask uses CRED
word066 bits32..34 (LSB numbering), above executable identity bits27..31.
No additional u-area or descriptor word.

## Delivery and safety

Ordinary validated PID/PGRP and native TTY delivery respects the mask.
Session teardown, swap restore failure and PIPE remain mandatory fatal;
accepted deferred fatal revokes the relevant catch bit. Preserve the
existing uncaught HUP > INT > TERM > PIPE order and private-stack FILE
close/finalization. No foreign user handler and no cancellation of an
already dispatched filesystem/provider or executable transaction.
Caught/default events wake CHILD/INTR and tagged user sleep waits, and
undispatched serialized provider waits. An immediately free FS lease can
be used with caught pending events; contended/previously interrupted
undispatched requests return the existing BUSY result. User SLEEP tests
pending bits before/after; kernel cleanup retry sleep is unchanged.
A stopped caught target remains stopped until CONT; CONT clears a
pending interruptible wait. Deferred fatal releases JOB stop only,
leaves MM stop and noninterruptible I/O ownership untouched. TTY with
SIGNALS enabled consumes ^C and returns interruption instead of retrying
READCHAR. DSH raw mode integration remains a userspace task.

## Evidence and bounds

Exact source-object TEXT delta +122 words, DATA/BSS unchanged; no final
folded-image delta claimed. No additional per-process RAM. GCC and KCC
96K kernels pass the same seven actual DCS probes, including grouped,
self/foreign, mixed default/caught, RUN, EXEC, WAIT, PIPE, SLEEP,
STOP/CONT and native ^C; both filesystems CLEAN. Separate real CTY
session test passes mandatory HUP of a stopped sleeping registered
member and a running member, reaping both and reattaching the TTY.
Native v1261 wait check and four old mutants pass. A regular KCC boot
build remains blocked by oversized monolithic DSH; kernel test used
explicit V129 compact shell fixture, unchanged image-size limit.
Seven historical extracted leaf scripts have stale dependency/constant
links (not behavior results). Full swap, physical provider-contention and
low-memory acceptance still open. No deployment. See PROJECT-STATE.MD
for exact evidence directories and TODO_USERSPACE.MD for shell integration.

## V167: opt-in structured process lifetime (2026-12-08)

RUN flag04 SYS_RUN_SCOPED is orthogonal to the existing group mode.
CRED bit35 marks an irreversible inherited lifetime, preserved on EXEC.
An exiting scoped owner retains its slot and u-area until all direct
children fully retire; each child inherits the same invariant. After
FILE/VM teardown the finalizer reaps completed children, queues mandatory
TERM on stable live children, and retries transient owners on the
existing post-VM clock. Scoped-parent zombies are not adopted by INIT
during a parent transition; ordinary unmarked adoption is unchanged.
PROCCTL056 SCOPE_CANCEL requires the exact parent relation and a live
scoped child; a direct terminal zombie is already complete. It bypasses
TERM catch and retains explicit lifetime authority across domain/UID
changes, not generic event authority. Transient nonterminal transition
returns -2, invalid/unowned/unmarked live child -1. No foreign recursive
FILE close or new permanent word. RUN rechecks uncaught fatal events
before publication and FILE ref acquisition. Native V166 GCC/KCC96K
pressure7/7 CLEAN each, actual SWAP state in both normal/forced phases,
slot/FILE balance and no surviving descendant. V152 exact publication
tail SIMH/AAP5/5 plus detected guard-removal mutants. V167 exact V156
patch integrated; kernel +134 TEXT vs V149. Real suspended RUN, physical
MM/provider refusal and exact backing allocation audit remain open.
