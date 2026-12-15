# DSH / ITS and TENEX command interpreter study V223

Completed source study 2026-12-09, user-requested follow-up to FUZIX
V215 and relocation census V222. Sources read from supplied archives:
ITS-138.tar.gz: apps/tsddt.1 (early DDT, debugger/monitor; not a
modern shell). its.tar.gz: src/sysen1/ddt.1549, src/cprog/shell.c,
doc/DDT.md. tenex.tar.gz: tenex-20260812-v1/154-exec/XDEF.MAC,
XMAIN.MAC, XSUBRS.MAC, X1CMD.MAC, XPRIV.MAC. 151-exec is also
present, but detailed TENEX findings below refer to 154-exec.
No historical binary-size comparison; source lines are not TEXT
words. No historical source copied into DAIMOS.

Reference private V221 GCC minimal TEXT12132/DATA8/BSS221,
initial13357; V214 production unchanged. Selected current source
and V222 byte-identical DAS label spans reviewed. All spans are
affected code, not estimates of savings.

## A. Command descriptor and packed name lookup

ITS DDT ddt.1549 NCTAB/NCTABE (line1324 ff), NCOM1, NCLOOK,
NCL2: read six-bit command token, compare one packed name per
two-word table entry, then dispatch by routine address. Unknown
name goes to program lookup; explicit qualifiers and NEW bypass
builtins. Many names fit one word, unlike all DSH builtin names.
Do not add ITS truncation or command abbreviations to DSH.

TENEX XDEF.MAC T/TABLE/TEND macros (247 ff), flags (351 ff);
XMAIN.MAC CIN2B, CTBL1 (1297 ff); XSUBRS.MAC %KEYW and FSYM.
A command table entry refers to its ASCIZ name and a value word
with LH flags and RH routine address. Shared keyword recognition,
defaults, delimiter checks, confirmation and dispatch. FSYM uses
sorted ASCII strings, exact/unique/ambiguous outcomes. DSH needs
exact SIXBIT matching, not TENEX recognition or confirmation.

DSH V221 dsh_builtin_id scans names[24] via dsh_s6_eq_text,
dsh_operations_v212 native switch, and dsh_snapshot_sections_v195
another switch for the worker subset. Measured spans19,150,36
TEXT words respectively, excluding name literals and other helper
costs. Experiment: one packed command descriptor per ID, with
name comparison (one/two SIXBIT payload words, explicit length),
snapshot mask and optional common arity/default flags. 24 four-bit
masks fit3 words. Compare a compact parallel mask table against a
combined descriptor; account for full name table, access, padding,
literal pool and dispatch cost. Do not assume a function pointer
table wins. Reuse shared lookup where grammar/context permits,
without conflating language keywords with builtins. Preserve
COMMAND/alias/function precedence, operand-dependent return codes,
standard full snapshot behavior and exact name lengths including
CONTINUE/GETOPTS. No return to rejected V212 bytecode interpreter.
A is a bounded low-risk initial experiment, not a 1000-word claim.

### V224 measured descriptor comparison

Private V221 GCC-minimal reference. Retain the native V212 dispatch,
builtin IDs, exact SIXBIT matching and V195 worker section policy.

| Variant | TEXT | Initial |
|---|---:|---:|
| V221 | 12132 | 13357 |
| Paired name/property descriptor | 12117 | 13342 |
| Counted name record plus mask table | 12136 | 13361 |
| Original names plus mask table | 12122 | 13347 |

DATA8/BSS221 unchanged. Paired descriptor uses two words per builtin:
first six SIXBIT chars, then remaining significant characters with
length in low4 bits and snapshot mask in bits4..7 (LSB numbering).
Mask insignificant padding at lookup; exact length distinguishes
trailing spaces and long names. Keep original status/arity checks,
no new generic arity table or bytecode interpreter. Full snapshot
fallback for invalid/unknown IDs, no wire change.

Adapted V206 host fixture extracts actual candidate and frozen V221
lookup. All three pass12522 exact/dirty-padding/mutated name tests
and26 mask tests. Paired native prior V156 GCC96K profile/pipeline
35/35 and builtin36/36 CLEAN. PS15360 sample not high-water evidence.
No speed claim. Accept paired private baseline V224, net15 TEXT and
initial words saved, plateau counter0/2. Standard/overlay/current-root,
KCC, actual32K and native peak/timing remain open. No production port
or install/commit. Generator and adapted fixture in testkit; evidence
in PROJECT-STATE.MD V224. Next B/D1 and remaining ideas sequentially.

## B. Early command classification and argument representation

ITS C shell src/cprog/shell.c main (226 ff), built_in (388 ff),
parse (951 ff), run_job (1321 ff): split command name from JCL,
only builtin parse mutates the argument buffer into NUL-terminated
fields and fills argv; external jobs receive original JCL through
j_sjcl. findprog/tryprog (1354 ff) update a fixed filespec and
search the current/search directories before setting arguments.
DDT NCOM/NCLOOK/FNDCMD and JCL0/KRUN implement a related split.
ITS JCL delegates argument interpretation; DSH cannot do this
with current RUN counted SIXBIT ABI, expansion and wildcards.

V221 dsh_expand_node_argv89, alias_expand166, glob_walk178,
glob_argv85 and native argv128 form a large affected bin;
build_run101, launch_path99, launch_external104, candidate17
are related (overlap prior V215 attribution). Investigate a final
argument stream with class-dependent materialization: builtins
and functions retain counted pointer views; simple external RUN
can consume final counted records directly into its packet or
use the same backing payload with a prefix/suffix view. Resolve
alias/COMMAND/function selection in correct order; do not classify
raw command name before required expansion. Preserve expansion
order, glob sorting, quoted wildcard behavior, diagnostics and
redirection side effects, resource refusal and fallback. Existing
whole-unit admission remains. Reuse final argv data and environment
across PATH candidate attempts if valid. No unparsed raw JCL ABI,
no repeated expansion or changed command name semantics. Treat
as extension of V215-D1/A, not independent additive budget.

V225 tested the shared two-ended index and append-only staging
part of this idea. Both offset-search and header-tag variants
passed native glob/alias/quote and limit tests but cost additional
initial19/22 words. Reject both; see V215 study. Next investigate
direct final RUN materialization independently, preserving the
existing evaluation order and failure semantics.

### V226 direct RUN packet reuse comparison (rejected)

Private GCC-minimal V224. Preserve V87 arena and all existing
expansion semantics. Borrow an entire contiguous heap argv only
for a wide ordinary RUN. Grow in place, shift packed records to
make room for header/path, append remaining packet, then restore
and trim after synchronous RUN (success or failure). Fallback
for noncontiguous/subset/worker arguments, EXEC and refused growth;
48-word local scratch unchanged. A duplicates restore paths,
B combines cleanup after count/emit failure or RUN.

| GCC minimal | V224 | V226-A | V226-B |
|---|---:|---:|---:|
| TEXT | 12117 | 12280 | 12261 |
| DATA | 8 | 8 | 8 |
| BSS | 221 | 221 | 221 |
| Initial logical words | 13342 | 13505 | 13486 |
| Reserved launch_path frame | 17 | 22 | 22 |

Both pass adapted V202 host matrix4225 env length pairs
(3847 accepted), existing exact192 request boundary and416 direct
packet/restoration/grow/fallback/status comparisons. Largest
successful direct test modeled live heap185 vs354 with refused
growth, includes headers. Saving169 temporary words only if
growth succeeds, B adds144 resident words plus deeper frames.
Worst-case fallback still duplicates the extent, hence worse
total footprint. No native peak or timing claim. Both rejected.
Initial native fixture invalid64-character assignment values
(name and '=' exceed token limit); baseline/A same4 failures.
Corrected60-character values, V224/A/B14/14 CLEAN each with
absolute and PATH retry, wide args, COMMAND, missing and pipeline.
No native branch census or full pressure/32K qualification.
Existing signedness warning in function store remains.
Counter2/2 after V225 and V226; switch research direction to
temporary lifetime/mark-rewind. No repeated argv/RUN borrow
tuning; independent PATH suffix reuse remains on list.
V224 private baseline and V214 production unchanged. Testkit
generators and adapted V202 fixture/probes; evidence in
PROJECT-STATE.MD V226. No new verification framework, install
or commit.

## C. Temporary EXEC extensions and launch lifecycle

TENEX XMAIN.MAC CIN3/CIN4..CIN45: FDBEPH selects an ephemeral
subsystem; CFORK/GET, pass EXEC TTY conventions, release JFNs,
start and wait, KFORK on normal exit; normal program fork context
separate. X1CMD.MAC START1/START2/$WAIT joins START/REENTER/
CONTINUE/GOTO with redirect/detach variants; common terminal
mode save/restore and status processing. ITS shell run_job,
wait_job similarly centralize launch and TTY ownership.

DSH already has scoped workers and common V210 wait engine.
Use these models to review -S/-P140/-IR-V62 for shared logical
request and short-lived exact-child lifecycle; descriptor A may
identify required state. Do not move mutating builtins out of
parent, add general fork, discard STOP ownership or count
pipeline children as independent persistent jobs. Existing
two-slot admission in V220 is conservative; review foreground
ownership and UX, not a blind extra slot or capacity reduction.
No new kernel calls or policy changes. State-independent external
utilities are already external; do not move a builtin merely to
reduce TEXT without accounting for total system RAM in 32K.

### V228 common worker launch / count-emit builder (accepted privately)

V224 private GCC-minimal reference. -S/-IR-V62 already use the
normal RUN builder; -P140 duplicates allocation, replay and
release. A unifies launch handling, using null path internally
for snapshot requests with explicit section mask. B additionally
joins count/emit and common finish in one builder. Preserve
ordinary counted argv/exported env and separate snapshot wire,
189-word snapshot bound plus maps,24-argument and192-word RUN
limits,48-word scratch, exact heap allocation, FD probes once,
PID publication after RUN, error2 for worker failure, ordinary
126/127 and EXEC semantics. No changes to -S or -IR-V62
transport, state isolation, wait or cancellation. Minimal-only
private prototype; standard subtree worker support still needs
the shared production port.

| GCC minimal | V224 | V228-A | V228-B |
|---|---:|---:|---:|
| TEXT | 12117 | 12088 | 12059 |
| DATA | 8 | 8 | 8 |
| BSS | 221 | 221 | 221 |
| Initial logical words | 13342 | 13313 | 13284 |

Reserved frame sums before snapshot: old worker24, A57, B48;
ordinary old32, B38. Snapshot frame15 unchanged. These are
frame sums, not stack/VM high-water measurements; B reduces
A nesting but increases frames vs old specialization. Fixed
1024-word stack reserve unchanged. B saves58 initial/TEXT words.
Adapted V214 snapshot fixture with complete header/prefix/maps,
FD masks, allocation/RUN refusal and PID nonpublication, old
chunk/vector/unpack bounds PASS both A/B. Existing V202 RUN/EXEC
matrix4225 lengths (3847 accepted), path, exact limit, capture/
group launch and FD tests PASS both. Initial historical native
suite contained unsupported HERE and extra HALT, not clean
acceptance. Corrected V224/A group23/23, substitution10/10 CLEAN;
A profile35/35 and LOCAL35/35 CLEAN. B profile35/35, LOCAL35/35,
group23/23, substitution10/10 CLEAN, prior V156 GCC96K root.
B PS14336 vs15360 baseline/A, sample only, not a peak saving
claim. Full pressure, current root/tape, native32K/peak/timing,
standard/overlay/KCC remain open. Existing signedness warning
in function store unchanged. Accept B as private V228 baseline,
counter0/2. V214 production unchanged; no install or commit.
Testkit generators and adapted existing fixtures; evidence
PROJECT-STATE.MD V228. Next D (FD/resource ownership) separately;
no new verification framework.

## D. Common resource scopes and diagnostics

TENEX XSUBRS.MAC CFN4Z records acquired JFNs promptly in JBUF;
.JBUFP saves the resource stack level (807 ff); RLJFNS (3286 ff)
closes/releases current-command JFNs down to that boundary.
Compare DSH dsh_owned_fds, dsh_fd_status and explicit restore
paths with a bounded command resource mark/ownership mask.
Reuse existing compact bitmasks; no duplicate owner list. Keep
original redirection order, saved descriptor restoration,
fd close refusal and exact child/group cancellation. Nested
SOURCE/functions need marks and persistent resources excluded.
This is compatible with FUZIX temporary-memory arena, but
resources are not memory and must be released explicitly.

TENEX XDEF.MAC UUO/ERROR/TYPE macros (163 ff), XMAIN.MAC CUUO
dispatcher (385 ff), XSUBRS.MAC %TYPE (1395 ff), %ERR (3108 ff):
short common operation entry for output, keyword and errors,
with central reset/cleanup. Do not introduce local UUO traps
or kernel extensions; PDP-6 DAIMOS ABI differs. Try ordinary
native tail-call helpers for repeated diagnostics (prefix,
message, newline, status) and shared cleanup paths only where
observable semantics agree. Count literals and call overhead.
No global error jump or new formatting language.

### V229 common FD cleanup comparison (rejected)

Private GCC-minimal V228. A shares pipe-connected capture and
background-group launch, chooses retained and released endpoints,
and shares failure cleanup. B adds a common optional close helper
to pipeline success/failure; C uses one launch site with conditional
endpoint selection. Preserve original close order, retained
ownership on refusal, saved descriptor restoration, PID/status
and exact scoped cancellation. No general ownership-mask sweep:
nested or intentionally retained failed-close resources would
require additional lifetime semantics. No new resource manager.

| GCC minimal | TEXT | Initial |
|---|---:|---:|
| V228 | 12059 | 13284 |
| V229-A | 12075 | 13300 |
| V229-B | 12070 | 13295 |
| V229-C | 12068 | 13293 |

DATA8/BSS221 unchanged. Existing FD bitmask is already compact;
new helpers and conditional endpoint handling outweigh local
cleanup savings. All three rejected for footprint. Only best C
runtime-qualified: adapted V122 FD fixture8 standard stream
patterns and48 worker success/RUN-refusal/CLOSE-refusal cases,
full table PASS. Initial FD-map fixture reversed source and
destination fields; corrected without candidate changes.
Existing V210 scoped cleanup8/8 and WAIT8/8 PASS. Prior V156
GCC96K guest profile/pipeline38/38 (includes old failed-launch
probes), background SOURCE23/23, substitution10/10 CLEAN.
PS14336 same sample as V228; no native peak/timing proof.
No standard/overlay, current root/tape, KCC or actual32K
qualification. No install or commit. V228 remains private
baseline; counter1/2. Shared diagnostics remain a separate
experiment. Next V215-C1 tagged expansion/matcher, retaining
mixed quoting. Evidence and testkit fixture in PROJECT-STATE.MD.

### V235 common diagnostic output (accepted privately)

Private V234 GCC minimal. A shares ordinary best-effort stderr
text plus CRLF, preserving separate calls so CRLF is attempted
even after text failure. B shares optional SIXBIT suffix too,
including existing TTY diagnostics and login-profile output.
Keep redirected GETOPTS/NOT FOUND S6REC writer separate, preserve
FD/status/text, no new interpreter or diagnostic ABI. Native GCC
emits tail call to existing u_crlf in A, no new ASM.

| GCC minimal | TEXT | Initial |
|---|---:|---:|
| V234 | 11993 | 13215 |
| V235-A | 11983 | 13205 |
| V235-B | 11986 | 13208 |

DATA8/BSS221 unchanged. A saves10, B saves7; choose A.
Adapted V19 host output2145 cases both, exact attempted
character/FD/write-failure comparisons550 A/1650 B PASS.
V234/A/B targeted guest diagnostics14/14 each CLEAN, syntax
status, job-full/release, redirected GETOPTS/NOT FOUND. A also
profile35, builtin36, reader21 CLEAN. Prior V156 GCC96K root;
PS14336 samples, no native peak/timing claim. History-enabled,
standard/overlay, current root/tape, KCC, actual32K and full
pressure remain open. No new verifier or install/commit.
Accept A private V235, counter0/2. V214 production unchanged.
Final independent historical idea complete: six of12 accepted,
152 initial/149 TEXT words saved since V221. Remaining1743
TEXT to10240, initial917 above12288 peak target. Review gap
and production integration, not repeated rejected ideas.
Evidence and testkit in PROJECT-STATE.MD V235.

## E. Limits and selection

Early ITS-138 tsddt.1 is a historical debugger/monitor with
word assembler, register state, command dispatch and breakpoint
storage. Its smaller scope is not a DSH size target. Later ITS
DDT includes much more debugger/job/file functionality. TENEX
uses a paging/fork/JSYS environment not equivalent to DAIMOS
PDP-6 32K. Do not compare source line counts with linked words,
introduce raw JCL, new interpreter, kernel verification,
unapproved language restrictions or frequent overlays.

First test A as a compact shared table experiment; then combine
B with V215-D1/A (append-only argv, temporary lifetimes). C/D
are larger structural follow-ups. No measured new savings,
no implementation, no native test; study only. V221 remains
private candidate, V214 production, plateau counter0/2.
