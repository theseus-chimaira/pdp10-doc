# DSH structural size analysis V205 (2026-12-09)

Status: completed architecture analysis; research hypotheses, not
implemented designs or measured savings. V204 remains the source
baseline. DAIMOS TODO_USERSPACE.MD owns implementation work.

## Objective and constraints

Minimal/tape is GCC-only. Preserve the V196/V206 language/profile contract,
all resource limits, the 1024-word stack reserve, syscall ABI and
scoped process ownership. Do not trade away features or weaken error
handling to meet a size gate. Standard keeps its language features except the explicitly removed SET.
The primary goal is resident RAM, then execution speed; disk size is
secondary. Compiler improvements and code folding are supplementary
(up to roughly one quarter of the required saving as a planning
allowance, not a measured result). The architectural experiments must
demonstrate savings with unchanged compiler/linker settings. Compiler
or assembler correctness defects still have priority.

Overlays cannot substitute for structural compaction. Retain the
loaded overlay until necessary eviction; never evict active return
addresses. Keep hot paths resident or pinned. Avoid switching in
loops, especially on tape. Count complete windows, loader, metadata,
I/O and process-local state in the memory comparison.

## Measured V204 reference

Source-matched GCC minimal build:
HOME/tmp/dsh-arena-build-v204.Jr01mE/minimal/userland.
DXR image 032525 octal = 13653 words; BSS 000342 = 226 words.
DOBJ TEXT 13681, DATA 8, BSS 226. Initial logical extent 14919
(image + BSS + origin16 + stack1024). Standard-000 initial15445.
Ordinary PS sample16384; repeated/distinct wide pressure PS17408.
These PS observations are not high-water measurements.

20 percent TEXT reduction requires at least 2737 words; 20 percent
initial reduction requires at least 2984 words. The existing 10 KW
TEXT target (10240) requires 3441 DOBJ TEXT words removed. The 12 KW
peak logical VM gate (12288) is separate and must include runtime
allocations. A 3000-word architectural saving would yield estimated
TEXT10681 and initial11919, only 369 words below the runtime gate
before additional allocations and rounding. Thus 3000 is a first
structural milestone, not proof of release acceptance. Further
compaction and lower dynamic peaks may be needed. No compiler/folding
gain is credited in these estimates.

### Code attribution

Reassemble the current executor with the same DAS options; the V205
DOBJ is byte-identical to V204. Evidence:
HOME/tmp/dsh-architecture-v205.OOdXat/exec.labels and exec.dobj.
Executor TEXT8294. Selected disjoint intervals or named objects:

| Area | Words | Attribution |
|---|---:|---|
| Worker transport and structural validation | 1624 | executor [0,285) and [6955,8294) |
| Lexer/parser | 1582 | lexer421 + postfix parser1161 |
| Job control and pipelines | 1168 | executor [5028,6196) |
| Variable expansion/storage | 989 | env720 + native variable269 |
| RUN/EXEC/path resolution | 859 | executor [2659,3518), including TTY helpers |
| Alias expansion and globbing | 610 | executor [3614,4128) plus wildcard matcher88 and argv init8 |
| Simple command expansion/dispatch | 473 | executor [4555,5028) |
| Script collection/lifetime | 404 | executor [6551,6955) |
| Control-flow evaluator | 355 | executor [6196,6551) |
| Redirection | 266 | executor [4128,4394) |

These are code attribution bins, not removable-code estimates. Other
native leaves, builtins, library and startup code are additional.
The control-flow evaluator is already compact. Replacing the whole
parser/evaluator again is not the first experiment.

## Approved language simplifications (V206)

User decisions: keep NAME=VALUE; remove redundant SET in both
profiles. Keep EXPORT NAME=VALUE and ALIAS NAME=VALUE. No CAPTURE
builtin: retain command substitution. Extended parameter operators
(:-, :=, :+, :?) are standard-only; minimal retains simple named,
bracketed and special parameters. No other syntax removal approved.
Bare SET variable listing is no longer available. Independent long
variable name/value assignment remains possible through READ with
input redirection. Retain the 64-character name/value and 24-argument
capacities, not a smaller pressure witness.

Implemented V206 GCC minimal initial14520, DOBJ TEXT13282, saving399
words vs V204 (325 expansion,74 executor). Standard-000 initial15372,
saving73. See DSH.MD V206 for evidence. Credit this saving once toward
the structural budget; keep the larger research goals.

## A. Common state operations

One counted SIXBIT argument view throughout production; remove the
unused fixed positional-argument alternative (st->args) only after
auditing all callers and updating hosted tests. Consolidate named
lookup, insertion, replacement, iteration and scope save/restore.
Use shared operations FIND, GET, PUT, REPLACE, SAVE, RESTORE, ITERATE
as conceptual interfaces, not a requirement for seven new functions.
Use the existing compact native variable descriptor and heap; avoid
unifying physical representations merely for symmetry. LOCAL currently
costs226 TEXT for dsh_local_set alone, including duplicated search,
allocation, payload copy and validation. Share the variable primitive
with SET, EXPORT, READ, GETOPTS, expansion, startup and snapshot
restoration. Share name validation where the existing name contracts
actually match. Preserve hidden local slots, allocation-free restoration,
OPTIND cursor semantics, export rules and alias replacement under
allocation refusal. Borrow views only within owner lifetime; copy on
mutation or ownership transfer.

V208 implements the first stage: one counted positional view,
shared native variable lookup and assignment/LOCAL storage, and
common name validation. Net200 DOBJ TEXT and one BSS word saved
vs V206; initial14319. Further direct packed variable access and
mutation consolidation remain open. See DSH.MD V208 for evidence.

V209 removes the fixed global variable-value scratch and unused
production iteration entry. Expansion and GETOPTS borrow raw payloads;
owned PATH/EXPORT/prompt snapshots remain where required. Additional
74 TEXT and 12 BSS words saved, initial14230. Further state-path
simplification remains possible; no proof of the complete area
target yet.

## B. Common process execution state machine

Represent external commands as one-stage launch requests where their
semantics agree with pipelines. Share FD ownership, launch, wait
event processing, TTY handoff, status propagation, and cleanup among
ordinary RUN, pipelines, background jobs, FG/WAIT and capture.
Existing six-function subset: dsh_run_external102, dsh_wait_pgrp70,
dsh_job_poll_one53, dsh_wait_job_slot106, dsh_wait_inner_pipeline91,
dsh_exec_pipeline226 (648 words). This is only a subset of the full
process-related code and is not a savings estimate.

One common job-state transition primitive is preferable to multiple
WAIT loops with overlapping logic. Distinguish exact direct-child
wait from process-group wait, blocking from polling, and scoped
cancellation from group events. Preserve the last stage's status,
stop/continue accounting, TTY ownership and mode, interrupted WAIT,
post-RUN restoration failure, partial pipeline failure and refused
cancellation ownership. No fork, additional resident supervisor or
kernel ABI expansion assumed. Do not serialize concurrent pipelines.

V210 implements common wait-event handling and progress publication,
saving44 DOBJ TEXT and49 initial words vs V209. Existing cancellation,
TTY and exact-child contracts preserved, including full blocking WAIT
status. Launch/FD ownership and larger process execution consolidation
remain open; the small first saving does not establish the area target.

V211 consolidates ordinary command resolution and launch, removes
redundant simple-command launch flag and pipeline PID state, and
reuses packed PATH append. Additional85 TEXT/initial words saved.
Worker and interpreter architecture remain open; the full V205-B
target has not been reached.

## C. Common logical worker request

Existing -S source capture, -IR-V62 streamed postfix background group,
and V140 RUN-argument snapshot workers overlap in decoding, startup,
argument reconstruction and execution. Investigate one logical
request containing execution mode, optional state, counted arguments
and/or validated postfix body, with bounded RUN and streamed transport
adapters. Do not force a full background subtree into the 192-word
RUN packet; preserve current larger streamed span and atomic admission
contracts. Keep selective snapshots and fallback for dynamic commands.
No change to the trusted/untrusted boundary, no weaker validation,
no execution of partially received frames. Reuse the current postfix
validator and established wire formats where possible; any changed
private format must be versioned. Avoid launching a full DSH for
external-only command substitution only when expansion, PATH, status,
capture, export and side-effect semantics are equivalent. Keep
isolated execution of arbitrary builtins/functions, not rollback of
mutations in the parent. Measure parent and concurrent worker RAM,
not just a smaller parent DXR.

V213 shares function storage, direct admitted counted variable and
alias import, and bounded vector decoding. Save32 TEXT and27 initial
words vs V212; receiver frame91->67. Both original transport formats,
limits and admission checks remain. No unified logical request or
concurrent worker footprint evidence yet. See DSH.MD V213.

V214 removes the V140 receive heap copy using the existing native
contiguous writable startup-record layout. Validate all chunks
before in-place compaction. Save15 initial/TEXT words and the
received heap payload, frame67->64; no kernel, wire or admission
change. Peak and concurrent worker RAM remain unmeasured.
See DSH.MD V214.

## D. Compact resident operations interpreter

Research a small shell-internal domain-specific instruction stream
for repetitive builtin administration, not the user-visible shell
language or a new general VM. Candidate instructions include argument
count checks, borrowing operands, validation, lookup, assignment,
conditional status/branch and return. A possible 9-bit encoding
packs four operations in a 36-bit word: ARGC 2, ARG 1, UNSET, RETURN.
This is illustrative; operand encodings, exceptions and dispatch
cost are not yet established. Keep arithmetic, SIXBIT copying, heap,
inner search loops and latency-sensitive primitives native. Candidate
clients: builtin dispatch, GETOPTS adapter, variable operations,
diagnostics and initialization. Prefer a tiny resident interpreter
with fixed bounded workspace, no per-call bytecode allocation or
overlay switch. Preserve exact ordering and unwind/cleanup semantics.
Count all tables, literals, dispatch, helpers and remaining native
leaves; compare against the state-consolidated native version as well
as V204. Do not assume the interpreter pays for itself.

V212 tested nine-bit operation stream and fused descriptor variants
against V211. Initial size14129 (+33) and14108 (+12), respectively;
both pass native builtin36/36. Native shared admission/dispatch
initial14049 (-47), wins and integrated. No resident bytecode.
The 40-percent target is not met; generic interpreter overhead
exceeds savings for these shallow builtin recipes. Do not extrapolate
to all possible dense domain-specific representations. Testkit retains
the isolated generator and baseline reverse patch. See DSH.MD V212.

## E. Secondary simplifications

Examine parser/lexer/source lifetime sharing and alias/glob traversal
only after the larger experiments establish their costs. Keep one
postfix representation. Reuse native library primitives. Reclaim
expanded argv or launch storage only after all borrowed references
are dead and without re-evaluating expansion: V114 pre-expansion
reuse remains unsafe without a side-effect-aware contract for
extended parameter operators. Avoid retaining unused capacity merely
to reduce allocation count. No new resource limit or language feature.

## F. Selective native assembly for DSH hot paths

DSH remains C-first. By explicit user decision, the general
utility-private 50 percent size reduction criterion is not mandatory
for DSH. Do not substitute another fixed percentage. A modest relative
saving in a large, frequently executed routine may be more worthwhile
than a large relative saving in a tiny leaf.

First simplify the architecture and reuse existing native library
primitives. Consider handwritten assembly only for a demonstrated
expensive or disproportionately large path with a stable, documented
interface. Potential candidates include packed record traversal,
variable lookup/update, argument movement and the inner dispatch
loop of a successful operations interpreter. These are candidates,
not instructions to rewrite those routines automatically.

Measure the equivalent optimized C and ASM with identical inputs,
semantics and build settings. Count absolute net linked TEXT/DATA/BSS,
all helpers and tables, call overhead, stack/heap and actual runtime
memory. Check native instruction counts on representative workloads
and preserve speed at least comparable for size-driven substitutions.
Use existing differential and native tests; retain a readable C
reference for tests where practical, not two linked production paths.
Prefer reusable library leaves over shell-private assembly when the
operation has other consumers. Document registers, clobbers, calling
convention, ownership, failure paths and invariants.

Integrate only when the measured net benefit justifies the added
maintenance. No blanket ASM rewrite; fix compiler and assembler
correctness defects instead of working around them. Do not credit
hypothetical ASM savings in the structural budget. General utility
policy outside DSH is unchanged.

## G. Isolated quoting research

User requested an isolated experiment, not a production language
change. Compare whole-word quoting and fragment-based representations.
Preserve simple variable expansion, single/double quotes, escaped
characters, empty arguments, mixed literal and active wildcards,
CASE matching, quoted assignment values and substitution ordering.
Do not assume removing a mask is safe simply because most words are
fully quoted or unquoted. A candidate that changes mixed pattern
semantics needs explicit review. Production V206 remains the control.
V207 whole-word wildcard quoting saved104 initial/TEXT words and
reduced the expansion frame67->20 words, but failed three mixed
pattern tests (control17/17, candidate14/17). Rejected. Consider
compact full-word states with sparse mixed-fragment metadata only
if existing semantics remain intact. Common state operations have
priority. See V207 experiment results in DSH.MD.

## H. FUZIX shell comparative study

User-defined plateau criterion: after two consecutive completed
optimization iterations each saving fewer than 10 net initial
logical words in GCC minimal, stop the current DSH optimization
sequence and inspect the supplied FUZIX shell source. Compare against
the preceding accepted build using identical build settings.
Rejected/no-gain attempts count as zero; regressions count below
the threshold. A saving of 10 or more resets the counter. Intermediate
builds and test reruns do not count as separate optimization attempts.
Record TEXT/DATA/BSS independently; the runtime peak RAM gate remains
unchanged. V214 saved15 initial words; plateau counter0/2.

Study parser/token representation, temporary storage, execution and
builtin dispatch, lifetime/ownership and compact representations.
Extract transferable algorithms, not a POSIX/fork port. Evaluate
all candidates against DAIMOS native semantics and existing testkit
fixtures. The plateau criterion switches research direction, not
the overall size objective.

V215: user explicitly advanced the FUZIX study before the plateau
trigger. Completed source comparison in
[DSH-FUZIX-COMPARISON-20261209-V215.MD](DSH-FUZIX-COMPARISON-20261209-V215.MD).
Prioritize pull lexer/direct postfix generation, tagged quoting
without semantic loss, append-only final argv and mark/rewind
temporary lifetimes. Shared environment split and reusable RUN
suffix are secondary candidates. No fork/tree port or weaker
ownership. No new measured savings; V214 remains baseline and
plateau counter0/2.

V216 private first pull-parser experiment saves71/62 initial words
in two variants, but both retain raw replay for multiline input.
The reference31-token case has384 simultaneous live heap words
vs211 for successful V214 in-place grow. Reject both for lifetime
overlap; not measured peak. Continue with a true reader-driven
pull and incremental postfix allocation rather than discard the
underlying FUZIX idea. Accepted saving0, plateau counter1/2.
See V215 comparison for measured sizes and validation limitations.

V217 true reader-driven pull removes V216's raw replay extent.
A saves185 initial/TEXT words, B177 with line-bounded reservation
reducing modeled grow calls35->7. B's simulated live heap208/389
vs V214 calculated211/406 in-place/forced replacement. Both parser
differentials and B's native multiline/TTY differential pass.
Viable private result; common profile integration and peak gate
open. Plateau counter0/2; production V214 unchanged. See V215 study.

V218 moves line preflight into single-pass pull admission, retaining
depth, token limits, failure drain and PF62. A initial13784, B13773
(-46/-57 vs V217-B). B reserves in eight-word quanta, modeled
31-token heap201/386 vs V217-B208/389, grow calls18 vs7. Native
91-probe suites pass both, B pressure18/18 and TRAP20/20 CLEAN.
B preferred private candidate for RAM/TEXT, not measured speed.
Production V214 unchanged, integration and native peak gates open.
Counter0/2. See V215 study.

## V219 minimal scope and job-control study

User requested audit of standard-only code and a simpler job model
for a 32K environment. Completed V214 GCC comparison (pre-fold
DOBJ TEXT / initial logical words):

| Profile | TEXT | Initial |
|---|---:|---:|
| Minimal-000 | 12785 | 14007 |
| Standard-000 | 13643 | 14864 |
| Standard-101 | 16605 | 17845 |
| Standard-111 | 17841 | 19095 |

Actual full interactive builds link but exceed the current image
and initial VM gate. Standard-000 is a language-profile comparison,
not full editor/history/completion. Those large objects are already
excluded from minimal. Source and assembly reference screen identifies
uncalled minimal dsys_getcwd, dsys_seek, dsh_tok_kw, dsh_heap_try,
u_text_close. This is a targeted pruning queue, not a complete
relocation reachability analysis; shared library and overlay consumers
must be preserved. No measured pruning saving yet.

Private V214 variants, all GCC minimal:

| Variant | TEXT | DATA | BSS | Initial |
|---|---:|---:|---:|---:|
| Full TRAP, four jobs | 12785 | 8 | 213 | 14007 |
| EXIT-only, four jobs | 12547 | 8 | 211 | 13767 |
| No programmable TRAP, four jobs | 12464 | 8 | 210 | 13683 |
| No TRAP, two jobs | 12431 | 8 | 208 | 13648 |
| No TRAP, one job | 12365 | 8 | 206 | 13580 |

EXIT-only uses one stable function slot, one-shot normal shell exit,
and no async event registration or collection. It costs84 initial
words vs no TRAP. It is not guaranteed cleanup on process termination
or successful EXEC. Both alternatives retain native default events,
local raw Ctrl-C, cooked foreground mode, WAIT and scope cancellation.
No-TRAP native prior V156 GCC96K guest profile/pipeline35/35, existing
V92 BG recency/device STOP/CONT pass CLEAN. EXIT-only14/14 CLEAN
including exit status preservation, override and EOF. PS15360 sample,
not peak or 32K qualification. Standard full TRAP untouched.

Two slots use the recent slot index instead of serial numbers.
One slot removes ordering completely but blocks ordinary stopped job
management while a background job occupies the only slot. Prefer
investigating two slots rather than silently dropping functionality.
Both reduced-capacity candidates are size-only. Current foreground
wait returns DSH_ERROR if stopped-job publication fails due to full
table or allocation failure; ownership is not retained in the table.
Resolve this before reducing capacity, e.g. admission/reservation of
foreground job storage. Do not use group cancellation in place of
exact scoped ownership. Investigate command label size and packed
progress as separate candidates. Job slots are groups, not process
count; preserve concurrent pipeline stages. Native 32K acceptance
remains independent. No new verification scheme introduced.

No scope selection or production changes yet. Testkit V219 generators
and EXIT probe retain reproducibility. V214 remains production,
V218-B remains private; no additive claim for integrating both
studies. Plateau counter0/2. Evidence in PROJECT-STATE.MD V219.
No installation or commit.

## V220 combined minimal-profile candidate

User selected EXIT-only programmable TRAP, two managed jobs,
compact labels, unused-entry pruning and V218-B single-pass parsing.
Implemented together in a private minimal build. Native default
events, scoped children, STOP/CONT, status and TTY ownership remain.
The standard production profile is unchanged.

Two fixed six-word job records contain four-word progress and
a counted label of at most six SIXBIT characters. A recent-slot
index replaces serial numbers. No job descriptor heap allocation
or free. Refuse a fresh independent external RUN, pipeline or
background group before launch if both slots are occupied, so STOP
publication does not require allocation or eviction. A completed
job remains until JOBS/WAIT/FG consumes it. This conservative policy
also refuses short foreground external commands at capacity; it
does not impose a two-process limit on pipeline children. Truncated
absolute path prefixes can be ambiguous. Review admission UX and
label quality before production integration.

| GCC minimal | TEXT | DATA | BSS | Initial |
|---|---:|---:|---:|---:|
| V214 production | 12785 | 8 | 213 | 14007 |
| V218-B private | 12554 | 8 | 213 | 13773 |
| V220 before pruning | 12256 | 8 | 221 | 13483 |
| V220 final | 12228 | 8 | 221 | 13455 |

Save557 TEXT and552 initial words vs V214,318 initial vs V218-B.
Fixed job storage increases net BSS8 but removes heap job extents.
Final pruning removes dsys_getcwd, dsys_seek, dsh_tok_kw,
dsh_heap_try and u_text_close in private sources, saves28 initial
words. Preserve shared library and overlay consumers when porting.
No complete reachability analysis or native peak claim.

Final candidate native prior V156 GCC96K pipeline/profile35/35,
EXIT14/14, reader/TTY21/21 CLEAN. Existing V92 BG recency fixture
adapted to short labels and full-table admission. First attempt
failed at external ECHO status probe while full; corrected fixture
checks JOBS and status after reclamation. Retest passes third RUN
refusal, recency, reused slot, reclamation and clean HALT; device
STOP/CONT passes; both CLEAN. PS15360 sample unchanged. Combined
pressure/LOCAL, standard/overlay integration, KCC/current-root,
actual 32K, timing and native peak gates remain open.
Measured private result only; V214 production unchanged.
Plateau counter0/2. Testkit generator and versioned existing job
fixtures; evidence in PROJECT-STATE.MD V220. No install or commit.

## V221 resident library cleanup

V220 public symbol reference screen and source review show the
remaining library entries are generally used. Entry roots and
zero-cost aliases are not dead code; the empty history pressure
hook is still called by alloc/grow. No complete relocation-based
reachability proof. The packed text sink is required for capture
and builtin pipes and remains. Private no-history heap removes
reclaim/retry branches and the empty hook, preserving mandatory
allocation and coalescing. A bounded signed sink arithmetic
variant costs3 extra TEXT, rejected. Instead link existing shared
native puts-v1, put-uint-v1, put-octal-v1, uint-s6-v1 through the
unchanged u_putc sink; no new assembler.

| GCC minimal | V220 | V221 |
|---|---:|---:|
| Heap TEXT | 262 | 239 |
| Interactive TEXT | 355 | 354 |
| Output library TEXT incl native leaves | 364 | 292 |
| Total DOBJ TEXT | 12228 | 12132 |
| Initial logical words | 13455 | 13357 |

DATA8/BSS221 unchanged. Intermediate signed-sink variant TEXT12207
initial13434. Final net96 TEXT/98 initial saved vs V220; no assumed
compiler or folding gains. Reuse existing V97 heap model with
mandatory allocations only: SIMH/AAP2/2 PASS, initial missing
__test_exit fixture symbol corrected. Prior V156 GCC96K guest
profile/pipeline35/35, EXIT14/14, builtin36/36 CLEAN. PS15360
sample, not peak. No new verification framework. Private V221
candidate, plateau counter0/2; V214 production unchanged.
Shared parser/profile/overlay port, combined pressure/LOCAL/jobs,
actual32K/peak/timing, current root/tape and standard/KCC remain
open. History-enabled profiles must retain cache reclaim and
optional allocation; shared libc consumers remain supported.
Testkit generators and adapted fixture; evidence PROJECT-STATE.MD.
No install or commit.

## V222 actual relocation reachability census

Scope: exact linked V221 GCC-minimal monolith, not the production
V214 or standard/overlay variants. Reuse DOBJ objdump and DAS
label maps. All27 original objects reassemble byte-identically;
an unexported end-of-explicit-TEXT marker separates literal pools.
Use actual dlink order, symbol and local section relocations with
addends, and named TEXT ranges, including static C and ASM labels.
Retain potential implicit fall-through and PDP-6 skip edges.
Group literal pools, DATA and BSS conservatively. No code change.

| Census | V221 |
|---|---:|
| Explicit link objects | 27 |
| DOBJ definitions | 109 |
| Distinct public TEXT addresses | 104 |
| Local RH18 relocations | 3075 |
| Symbol RH18 relocations | 467 |
| LH18 relocations in this input | 0 |
| Unresolved or out-of-section targets | 0 |
| Object closure from _start | 27/27 |
| Final grouped range closure from _start | 388/388 |

Initially with handwritten ASM grouped by object, all251 ranges
reachable. Refinement at native labels revealed18 false candidates
in SIXBIT equality when a skip-over-JRST path was omitted. Source
review and explicit conservative skip edges correct the graph;
all388 ranges reached even without artificial data/literal roots.
Every non-root public TEXT address (103) has an exact incoming
relocation from a reached range. Names without symbolic references
may be reached via local relocations; dsh_s6_equal shares its entry
with dsh_s6_equal_record. Four alias pairs share addresses:
dsh_append_record_v65/dsh_append_path_v65,
dsh_s6_append_s6/dsh_s6_append_record,
dsh_s6_equal/dsh_s6_equal_record,
dsh_var_set/dsh_var_set_counted_v213.

Remove libgcc.a from the exact link invocation (same fold plan and
all other inputs/options): DXR and map byte-identical, zero words
contributed by the archive. No independently removable object or
function identified. Grouped literal/data regions and conservative
computed-address/control-flow treatment can overapproximate;
not a path-sensitive proof of each instruction or BSS word.
No new verifier or GC linker implementation. Diagnostic script
and runner in testkit tests/experiments/
daimos-dsh-reachability-20261209-v222.{py,sh}.
Evidence HOME/tmp/dsh-reachability-v222.6dczMz.
V221 TEXT12132 DATA8 BSS221 initial13357 unchanged, no new native
runtime tests (identical image). Counter0/2 unchanged; diagnostic
only. Proceed to FUZIX-inspired append-only argv and temporary
lifetime analysis rather than further generic dead-entry searches.
No install or commit.

V223 completed historical ITS and TENEX review:
[DSH-ITS-TENEX-COMPARISON-20261209-V223.MD](DSH-ITS-TENEX-COMPARISON-20261209-V223.MD).
New bounded experiment: shared packed builtin name/property
descriptor (snapshot masks, arity where equivalent), not a
bytecode interpreter. Extend FUZIX append-only argv with
class-dependent final RUN emission; review short-lived worker
lifecycle and marked resource cleanup from TENEX. No raw JCL,
fork, UUO or kernel change. No savings measured; counter0/2.

V224 completes V223-A: combined two-word builtin name/length/
snapshot metadata saves15 TEXT/initial words (12117/13342) vs
V221, better than separate packed mask (-10) or counted names (+4).
Existing dispatcher and arity/status contracts unchanged. All
three host differential tests pass; paired native profile35/35
and builtin36/36 CLEAN. Accept private V224 baseline; counter0/2.
Continue individual remaining ideas, starting V223-B/D1 append-only
argv. Integration and peak gates still open. See V223 study.

V225 completes append-only argv comparison V215-D1. Two-ended
final/pending index with deferred compaction by offset search
or private slot header tags. A TEXT12134/initial13361, B12137/
13364 vs V224 12117/13342. Both native glob/alias/quote31/31
and bounds13/13 CLEAN. Reject both for net footprint and no
demonstrated peak benefit; retain native V87 and private V224.
One failed comparative attempt, counter1/2. Next direct RUN
argument materialization (V223-B), not a repeat of V225.
See V215 study; native timing/peak and production port open.

V226 tests V223-B direct RUN reuse independently of V225.
A TEXT12280/initial13505, B12261/13486 vs V224 12117/13342.
Both host direct416 and V202 matrix PASS, corrected native14/14
each CLEAN. In-place growth modeled heap185 vs354 fallback;
B adds144 resident words, deeper frames and no guaranteed peak
improvement. Reject both. Plateau counter2/2 (V225/V226),
switch from argument materialization to V215-A temporary lifetimes,
then remaining independent candidates. V224 remains private
baseline. See V223 study; production and native peak gates open.

V227 completes V215-A scoped temporary arena comparison. A
full argv/packet arena TEXT12233/initial13459, B packet-only
12203/13429 vs V224 12117/13342; DATA8, BSS222 vs221. Two-word
chunk metadata costs more than existing one-word heap headers:
80+192 payload model275 vs274, old argv extents may linger.
Native heap model SIMH/AAP2/2, both pipeline35/35, LOCAL35/35,
glob31/31; V224/A repeated/distinct pressure9/9 each CLEAN.
No native peak or timing gain demonstrated. Reject both, new
direction counter1/2. Next V223-C worker lifecycle/resource
ownership. See V215 study. V224 private baseline unchanged.

V228 V223-C common launch/build consolidation: A TEXT12088/
initial13313, B12059/13284 vs V224 12117/13342. Ordinary RUN
and snapshot -P140 share count/emit, exact allocation, replay,
RUN and release; B also common finish. Wire/limits unchanged,
-S/-IR-V62 use existing normal transport. B adds reserved frame
depth vs old specialized path; no peak/timing claim. Both
host snapshot and V202 matrix PASS; final B native profile35,
LOCAL35, group23, substitution10 CLEAN. B accepted private,
saving58, counter0/2. Next V223-D resource/FD cleanup, distinct
from launch work. Production and standard subtree port open.
See V223 study and PROJECT-STATE.MD V228.

V229 V223-D common FD cleanup: A shared capture/group pipe
launch, B optional pipeline close helper, C one launch site.
TEXT/initial12075/13300,12070/13295,12068/13293 vs V228
12059/13284; reject all. Best C host FD8 patterns/48 worker
cases/full table, scoped cleanup/WAIT16/16, native profile38,
group23, substitution10 CLEAN. No global ownership sweep,
unchanged failure/ownership semantics. PS14336 sample only.
V228 private baseline, counter1/2. Next V215-C1 tagged
expansion/matcher; diagnostics separate. See V223 study.

V230 V215-C1 post-expansion tagged matcher: packed7-bit
TEXT12187/initial13412, on-demand12069/13294, tag-bit12066/
13291 vs V228 12059/13284. All larger; A glob frame93->107.
Lexical masks/wire unchanged. Each host12192/SIMH612 and
guest glob/alias/quote31/31 CLEAN. No peak/timing improvement
demonstrated. Reject all, counter2/2 after V229/V230. Switch
direction to E2 PATH suffix reuse and shared environment;
remaining D2/C2/diagnostics separate. V228 private baseline,
production and actual peak open. See V215 study.

V231 V215-E2 PATH packet reuse: A short-only TEXT12198/
initial13423, B short+wide12195/13420 vs V228 12059/13284.
Both larger, launch and search frames each+9. Host1404
path/FD/ABI checks each and V202/V228 matrices PASS; native
EXEC/PATH23 and wide argv14 each CLEAN with correct fixtures.
No native peak/timing improvement demonstrated; retained
heap can change refusal timing. Reject both, new-direction
counter1/2. V228 retained; next E shared environment/assignment
processing, no repeated PATH cache variants. See V215 study.

V232 V215-E shared environment/assignment split: A TEXT12052/
initial13277, B12046/13271, C12039/13264 vs V228 12059/13284.
Share raw bounded ranges, first equals and native u_s6_find,
keep independent startup/ownership/ABI. All three native SIMH
4356 length pairs,104 missing separators and descriptor/startup
checks PASS. C guest profile35, builtin36, LOCAL35, EXEC/PATH23
CLEAN. Accept C private, net20 words saved, counter0/2.
Startup frame unchanged, assignment/builtin frames+1; no native
peak/timing claim. Next D2 glob ranges/prefix, C2 and diagnostics.
Production and native peak gates open. See V215 study.

V233 V215-D2 borrowed glob ranges/shared prefix: A TEXT12025/
initial13250, B12021/13243, C12025/13247 vs V232 12039/13264.
C shares caller-local scratch and restores canonical prefix
tail after each descent; glob_walk frame93->14, glob_argv38->76.
Prefer C for RAM-first recursion despite4 extra resident words
vs B. All glob31/31, adapted SIMH V99 fixture PASS; baseline/B/C
bounds13/13 CLEAN. Fixed stack reserve unchanged; no peak/timing
claim. Accept C private, net17 initial/14 TEXT, counter0/2.
Next C2 character classification and diagnostics. See V215 study;
production integration and native peak gates remain open.

V234 V215-C2 packed character classes: shared counted SIXBIT
table for lexer operators/name-start/digits TEXT11993/initial13215,
bitmap12044/13266 vs V233 12025/13247. A saves32, DATA8/BSS221
unchanged, reuses native record accessor, no new ASM. Both
host lexer266146/expansion63008 and SIMH class129 PASS. A
guest profile35, builtin36, LOCAL35, glob31 CLEAN. Accept A
private, counter0/2. Reserved frames unchanged; native peak
and timing open. Next common diagnostics V223-D, final open
historical idea. Production integration remains separate.

V235 V223-D common diagnostic output: shared plain line
TEXT11983/initial13205, optional suffix11986/13208 vs V234
11993/13215. Preserve distinct redirected S6REC writer and
best-effort output failure order. Both host2145 packed and
550/1650 diagnostic comparisons PASS; targeted guest14 each
CLEAN, A profile35/builtin36/reader21 CLEAN. Accept A, net10,
counter0/2. All12 historical ideas complete, six accepted
and six rejected. V221->V235 saves149 TEXT/152 initial;
remaining1743 TEXT, initial917 above12KW peak target.
V233 reduces recursive frames but stack reserve remains1024.
No native peak/timing or production qualification. Review
remaining structural budget and shared production port,
no unapproved feature removal. See V223/V215 studies.

## V236 renewed structural census after historical experiments

V235 GCC-minimal monolithic private build is the new measured
reference: raw TEXT11983, DATA8, BSS221; initial13205. Historical
V224..V235 list complete (six accepted, six rejected).
No speculative additive estimate from the old V205 targets.
Reused V222 marker assembly and relocation analysis on exact
V235 link inputs:28 objects reassemble byte-identically,
3423 resolved relocations (2960 local RH18,463 symbolic RH18),
115 definitions,110 distinct public TEXT addresses. All396
conservative grouped regions reachable from _start alone.
All109 other distinct public TEXT addresses have exact
incoming relocations. No out-of-range targets. Removing
libgcc.a produces identical DXR and map under same fold plan.
No confirmed deletable code; conservative reachability is
not proof of instruction-level necessity.

### Exclusive accounting

| Subsystem | Raw TEXT words | Attribution |
|---|---:|---|
| Parser, IR and control flow | 2460 | lexer305 + parser1266 + validator/access285 + source103 + evaluator353 + reader148 |
| Variables and builtins | 2448 | scope480 + GETOPTS/diagnostic396 + builtin/alias773 + env385 + var219 + getopt195 |
| Process lifecycle and I/O | 2275 | FD109 + RUN/EXEC/PATH/TTY820 + redirects263 + jobs/wait/pipeline1083 |
| Command preparation | 1290 | glob/alias597 + capture/expand/dispatch565 + native argv128 |
| Worker transport | 1010 | snapshot787 + streamed group223 |
| Startup and interaction | 955 | main199 + init402 + interactive354 |
| SIXBIT and heap helpers | 820 | s6 C203 + s6 ASM270 + heap239 + append23 + env encode85 |
| Other libraries | 628 | remaining crt, syscall, output, text and raw SIXBIT libraries |
| Executor literal pool | 97 | automatic literal pool |
| Total | 11983 | disjoint raw DOBJ TEXT |

Executor7082 words;6985 explicit words (includes inline tables)
and97 automatic pool. All objects' automatic literal pools
total168 words; no claim that these are all literal data.

The first three groups sum7183;1743-word gap to10240 means
24.3 percent of those groups if all reduction came from them.
This is scale of required work, not forecast or removable code.
Control evaluator353, validator/access285, parser1266 already
share postfix contracts; do not assume replacement interpreter
savings, disable receiver validation, or reintroduce raw staging.

### Separate memory budgets

DXRCHECK image027250=11944, BSS0335=221; build-gate reserve
02020=1040 (1024 stack plus octal020 base). Initial13205.
Raw TEXT+DATA11991 differs from linked image by47; do not
credit this as new structural savings. Initial917 above12288
peak target before runtime growth. At identical non-TEXT costs
and one-for-one linked saving1743, initial11462; only826 further
words to12KW. Conditional arithmetic, not native peak prediction.
Existing PS14336 is sampled rounded logical VM, not high water.
V233 frame reduction does not authorize reducing stack reserve.
Existing V105 observer uses overlay manifest and cannot match
monolithic V235 as-is. Ask whether Policy provides missing
native peak evidence before implementing a new scheme.

### Remaining experiments, not guaranteed savings

1. V237: consolidate fresh/resumed job progress lifecycle
   rather than another FD-close wrapper. dsh_wait_fresh_v210
   79 words, dsh_wait_job_slot121, dsh_wait_events_v21071,
   dsh_run_external46 and dsh_exec_pipeline190 are measured
   regions, not removable totals. Compare private bounded
   shared progress model, existing descriptor/event engine,
   unpublished ownership until existing publication point.
   Preserve group vs exact PID selector, ordinary vs scoped
   launch, terminal mode and ownership order, full blocking
   status, STOP publication, CONT and refused cancellation.
   No extra process, premature slot visibility or resource
   reservation that changes admission semantics.
2. Counted operands/state mutation: READ183, LOCAL set96,
   GETOPTS216, builtin variables179 and native var219.
   Examine common bounded operand views, existing native
   state primitives and mutation/restore contracts. Avoid
   another generic bytecode or shared representation for
   incompatible alias/function/variable ownership.
3. Worker transport/IR: snapshot writer211, receiver210,
   unpack88, function import57, IR worker67 and startup
  402. Explore common bounded record/vector walking and
   startup/admission paths, not new wire format. Keep validated
   PF62 spans/node/operand budgets and separate atomic192-word
   and streamed528-word contracts. No partial execution or
   trust of manually supplied worker arguments.
4. Only then consider selective ASM on stable, measured hot
   paths under agreed V205-F exception, C-first. Compare net
   code including ABI/helpers and native timing/stack; no
   workaround for compiler or assembler bugs.

Not an additive size target. Rebase on actual comparisons,
RAM first, same plateau rule. Historical rejected experiments
remain rejected. No new profile removal, frequent overlays,
kernel ABI, or new supervisor assumed. Shared production
integration and standard/overlay, current root/tape, KCC,
actual32K and native peak gates remain open.

V236 analysis only, no candidate build or runtime acceptance.
V235 private baseline, V214 production unchanged, plateau0/2.
Evidence HOME/tmp/dsh-size-census-v236.Bm6hiN and
dsh-reachability-v236.cuKsER. Reproduction in daimos-testkit:
daimos-dsh-reachability-20261209-v236.sh reuses V222 analyzer;
daimos-dsh-size-budget-20261209-v236.py accounts exact regions.
No new verifier, install or commit.

## V237 fresh/resumed job progress comparison (rejected)

Private GCC-minimal V235. A shares blocking WAIT lifecycle,
with explicit unpublished vs published progress and existing
job admission. B shares pause metadata transition only.
C uses existing fixed six-word slots directly, removing the
parallel pointer array; pgrp zero denotes free, positive PID
publication, DONE retention and recency unchanged. Preserve
exact/group wait, full status, STOP/CONT, TTY transfer order
and scoped cancellation. No extra process or kernel ABI change.

| GCC minimal | TEXT | BSS | Initial |
|---|---:|---:|---:|
| V235 | 11983 | 221 | 13205 |
| V237-A | 12008 | 221 | 13230 |
| V237-B | 11988 | 221 | 13210 |
| V237-C | 12017 | 219 | 13237 |

DATA8 unchanged. C corrected a missed free-slot poll guard
before final qualification; original C12014/13234. Common
mode distinctions and direct slot indexing cost more code
than removed duplication. Reject all three. Existing V210
scoped cleanup/WAIT16/16 each PASS. Adapted V210 extraction
fixture compares actual lifecycle callers with V235 in1153
cases per candidate, syscall trace and normalized published
progress identical. Mock enables interrupted WAIT paths
despite minimal constant-zero trap collection; not standard
qualification. Initial fixture macro/definition corrected.
First B guest group WAIT/CAT timeout unresolved; final
V235/A/B/corrected C prior V156 GCC96K profile38/38 each
CLEAN, existing V220 BG recency5 and V92 device STOP2
reported PASS each, clean HALT and zero DCS stalls/drops.
PS14336 samples only; no native peak/timing improvement.
Full pressure/current root/tape/standard/overlay/KCC/32K
remain open. V235 private retained, V214 production unchanged,
counter1/2. Next V238 counted operands/state operations.
No install or commit. Versioned testkit and evidence in
PROJECT-STATE.MD V237.

## V238 counted builtin operand comparison (accepted privately)

V235 rebuilt with installed current GCC, byte-identical.
A borrows admitted counted names for READ/LOCAL/GETOPTS and
LOCAL values, shares V234 name classification. B adds common
bounded SIXBIT field slice for READ. C uses two-word GETOPTS
special-name scratch instead of full fixed string. D adds
packed six-character special-name comparisons. C only, no new
ASM; existing native variable and SIXBIT ABI reused. Preserve
input admission, empty records, assignment order, ownership,
LOCAL restore, OPTIND cursor, diagnostics and limits.

| GCC minimal | TEXT | BSS | Initial |
|---|---:|---:|---:|
| V235 | 11983 | 221 | 13205 |
| V238-A | 11960 | 222 | 13183 |
| V238-B | 11961 | 222 | 13184 |
| V238-C | 11961 | 222 | 13184 |
| V238-D | 11964 | 222 | 13187 |

DATA8 unchanged. C reserved LOCAL30->6, READ46->35,
GETOPTS64->42. A READ33 and GETOPTS52. Choose C for less
GETOPTS scratch despite one extra initial word vs A.
Fixed stack1024 unchanged. Native length+payload layout and
canonical admission required; counted-to-fixed casts need
portable aliasing/layout and full-record-read review before
production. No standard/KCC/hosted qualification.
All four adapted native V209 fixtures PASS194 name checks,
LOCAL nested ownership/refusal/cursor and descriptor tests.
Initial READ fixture CR conversion corrected byte-preservingly;
final baseline/C READ37/37 CLEAN. Baseline/C/D GETOPTS24 and
LOCAL35 each CLEAN. C profile35/builtin36 CLEAN. Existing
V206 baseline/C repeated/distinct pressure9/9 each CLEAN.
Normal PS14336, pressure15360 unchanged, no peak proof.
Accept C private, net21 initial/22 TEXT, counter0/2.
Remaining1721 to TEXT guide; initial896 above12288 boundary.
Primary user target strict peak below12KW. C-to-ASM deferred
until explicit approval; tape and timing after peak target.
Next V239 common bounded record walking/worker admission and
startup. No new verification scheme; ask whether Policy can
supply native peak evidence. Production and native32K gates
open. Versioned testkit and evidence in PROJECT-STATE.MD.

## V244 monolithic dynamic-memory observation

Use the V105 read-only SIMH observation logic with V1426-style TEXT
identity for monolithic DXRs: five independent eight-word signature
windows, linked map/DXR hashes, and a unique native allocator instruction
pair resolving the free-list BSS address. The adapter lives in
`daimos-testkit/tests/validation/daimos-dsh-monolithic-observer-20261210-v244.py`.
No guest instrumentation or additional resident memory. PROCINFO and
MEMINFO alone report current sizes, not historical heap/BRK maxima.

V242/V243, historical V156 GCC96K kernel, repeated and distinct V206
argv pressure: 36/36 guest checks, four CLEAN images, 500 stable heap
returns per image, no invalid BRK/heap/stack diagnostics. Wrong-image
control: V243 observer with V242 DXR, zero matches, guest9/9 PASS.

| Observed quantity (words) | V242 | V243 |
|---|---:|---:|
| Initial rounded VM / BRK floor | 13312 | 13312 |
| Raw BRK maximum | 15122 | 15122 |
| Dynamic extent at maximum | 1810 | 1810 |
| Live including headers at maximum | 1800 | 1800 |
| Free at maximum | 10 | 10 |
| Rounded VM maximum | 15360 | 15360 |
| Stack growth from first SP | 747 | 747 |

V243 decreases maximum free spans from three to two but does not
reduce observed BRK/VM high water. At the maximum the argv store grows
to288 payload words. Retained 55 long variable extents (22+1 each),
eight aliases (14+1 each) and argv (288+1) account for1674 requested
words including minimum headers. The remaining free span is small;
prioritize actual live ownership and resident executor reductions.
The V206 distinct mode varies argv, not the55 persistent values.
Independent persistent names/values remain necessary for general
compression/sharing acceptance. Existing limits and fixed stack stay.
These observations cover fetched user instructions/stable heap returns
in specified runs, not all kernel transients, physical RAM, all shell
workloads or release acceptance. HALT does not produce a DSHEND summary.
No physical peak claimed. V243 remains private; V214 production unchanged.

## V245 independent persistent pressure and V246 census

The V245 fixture fills55 independently generated63-char variable names
and64-char values, verifies every value, retains eight aliases and
calls a function with23 repeated or distinct64-char operands through
nested SOURCE. Compare identical fixtures within each mode. V243
baseline raw BRK15122 and dynamic1810 both modes; sharing adjacent
equal already-expanded non-glob operands saves289 dynamic words in
repeated mode, none in distinct mode. Initial linked size grows31
(13103->13134); max SP grows4; VM peak15360 both. All108 native
pressure and regression checks CLEAN, matched historical GCC96K
fixture. Preserve expansion effects, command identity and both quote
masks; no representation or limit reduction. Reject as general
RAM baseline, retain experiment in testkit. V243 remains private.

V246 exact reassembly/no-archive relink and conservative reachability
find28 objects/396 regions all reachable,3405 relocations resolved.
No confirmed dead code. Raw TEXT11880/DATA8/BSS222. Disjoint budget:

| Subsystem | TEXT words |
|---|---:|
| Parser, IR and control | 2449 |
| Variables and builtins | 2424 |
| Process and I/O | 2275 |
| Command preparation | 1290 |
| Worker transport | 983 |
| Startup and interaction | 917 |
| SIXBIT and heap | 815 |
| Other libraries | 628 |
| Executor literal pool | 99 |
| Total | 11880 |

Gap1640 to10240 TEXT guide, not the peak gate. First three groups
sum7148, choose larger shared operations over further free-list or
equal-data trials. Keep independent persistent pressure and V244
observations as native regressions. Plateau2/2 requires change of
research direction. Physical/worker and full production acceptance
remain open; no stack or resource reduction.

## V247 common executor operations

Combine job selection for WAIT/FG/BG and successful CONT publication.
Retain distinct eligibility, worker refusal, WAIT-all and foreground
TTY recovery. Borrow validated counted operands for variable/alias
builtins; share EXPORT/ALIAS splitting and keep allocation/refusal and
OPTIND semantics. Separate variants save24 and30 linked initial words;
combined saves54 (13103->13049), TEXT11880->11822, DATA8/BSS222 unchanged.
Variable builtin frame43->32. V247 native builtin/LOCAL66, profile/
pipeline33, job controls12 and independent pressure20 PASS/CLEAN.
V244 pressure BRK15122, heap1810, live1800/free10, VM15360 and SP13066
unchanged. Current GCC rebind byte-identical after concurrent update.
Select private V247, counter0/2. No production integration, new assembly,
resource limit or stack reserve change. Continue common resident launch
and executor state operations; dynamic pressure remains an open gate.

## V248-V250 counted launch and shared parameter view

V248 shares the immutable counted worker prefix and uses counted
pathname admission and synchronous STAT. Do not treat a short record
as a complete fixed S6 object. Existing native fixed/count layout
adapters still require common-source port review. Initial13035 vs13049.
FD map loops and snapshot vector/payload helper variants were larger;
retain the existing bounded map and snapshot emission. V250 reuses a
single synchronous request view during short and exact heap encoding.
Initial13021, TEXT11796/DATA6/BSS222; combined28 words saved vs V247.
Reserved launcher/builder frames18+20->17+19. Both candidates pass V228
and V202 host matrix4225, and81 native startup/profile/independent
pressure checks each. Initial parallel startup timeout in each candidate;
unchanged-timeout fresh-image repeats PASS; cause not established.
V244 observed raw BRK15122, dynamic1810, live1800/free10, VM15360,
SP13066 unchanged. V250 private baseline, no production or resource
change. Dynamic optimization and full production acceptance remain open.

## V251 common loop control

FOR/WHILE/UNTIL share an iteration driver; FOR expansion/assignment
scratch expires before recursive body execution. Body frame30->9 for
FOR,5->9 for WHILE/UNTIL; FOR preparation9+29 vs30. Preserve
condition status and multi-level loop flow, SOURCE/function isolation.
Share successful OPTIND publication and remove redundant script
counter reset after parsed body detach. Separate scope helper grew
code and was rejected. Initial13001 vs13021, TEXT11776/DATA6/BSS222.
Matched observed control/GETOPTS45 checks each, maxSP12817->12796,
raw BRK13475/heap163/VM14336 unchanged. Independent pressure20 PASS,
BRK15122/heap1810/VM15360/SP13066 unchanged. LOCAL/minimal52 and
unobserved control45 PASS; candidate162 successful checks incl
observed repeats. Original state suite had16 standard-only parameter
failures on both; correct minimal suite passed. Current GCC rebind
exact. Private V251, no production or resource change. Dynamic gate
remains open; continue shared executor and worker state reductions.

## V252 counted job labels

Borrow the active admitted pipeline record through synchronous launch
and job publication; retain only the existing six-character label in
the job descriptor. Group workers use immutable short records, not
full S6 scratch. Preserve invalid/empty labels and existing native
fixed/count adapters; review adapters in common-source port. Pipeline
frame46->34, background group22->9. Alias slot publication helper grew
code and was rejected. Initial13001->12985; current GCC rebind
12990->12974 (source16, compiler11); TEXT11749/DATA6/BSS222.
Each compiler candidate93 native checks PASS/CLEAN including job
controls and independent pressure. Reference startup timeouts on both
compilers, rebound candidate timeout followed by unchanged-limit PASS;
terminal cause open. BRK15122/dynamic1810/VM15360/SP13066 unchanged.
Remaining686 initial words to14KW intermediate with same heap.
Private V252, no production or resource change; strict <12KW gate open.

## V253/V254 identity and parser owner

Remove the redundant identity pointer (V100b idea revisited) and
read $0 from the existing identity. Direct job occupancy and shared
startup exit variants grew code and were rejected. Remove unread
script.words and keep token/depth counters in the parser, not the
retained arena owner. Initial12974->12970->12956, TEXT11732/DATA6/
BSS221. Script owner four words->one pointer; main frame26->22,
outer SOURCE4->1, parser30->32. Internal layout changes require
common-source review. No wire, resource limit or reserve change.
Adapt existing V218/V242 fixture for separate historical and current
owner types; independent168550 cases/365693 negatives PASS. Candidate
97 native checks PASS/CLEAN, including positional, EXIT, reader and
independent pressure. Original obsolete SET probe fails both; corrected
reference run login timeout, candidate PASS. Pressure BRK15122,
dynamic1810, VM15360 unchanged, SP13066->13062. GCC stable. Private
V254 selected,668 initial words to14KW intermediate, strict <12KW
ultimate gate open. Production unchanged.

## V255 counted lookup and compact startup plan

Use counted constants for fixed comparisons, retain the already
computed assignment split index, and reuse file identity as startup
path rather than retaining a second fixed buffer. Initial12943 vs12956,
TEXT11719/DATA6/BSS221; main frame22->9, classifier5->17. GCC rebind
exact. Candidate194 native checks PASS/CLEAN including fresh repeats
after startup and login timeouts. Both independent pressure modes
BRK15122/dynamic1810/VM15360/SP13052. Internal startup plan ABI
review open. Private V255; no production or resource change.
Remaining655 initial words to14KW intermediate, strict <12KW open.

## V256 borrowed PATH and native search

Use typed constant PATH name and borrow packed variable value while
resolving executable candidates synchronously. Existing u_s6_find
handles slash/colon, including empty components and terminal miss.
No evaluation or mutation of borrowed owner across RUN/STAT. Preserve
empty vs absent PATH, all separators, overflow and 126/127 behavior.
Initial12943->12866 (-77); TEXT11642/DATA6/BSS221; launch frame34->24.
Matched profile33, EXEC/PATH23, boundary14 PASS/CLEAN; candidate
pressure20 PASS/CLEAN. Initial missing witness and overlong probe
inputs corrected. BRK15122/dynamic1810/VM15360/SP13052 unchanged.
GCC stable. Exact V236 census406/408 reachable, two SIXBIT regions
(dsh_s6_eq_text44, dsh_s6_copy6) outside closure; omission still
needs qualification, maintain common-source APIs. Updated exclusive
TEXT budget: parser/IR/control2424, variables/builtins2370, process/I/O
2154, command prep1270, worker975, startup907, SIXBIT/heap815,
other libraries624, executor constants/pool103; total11642.
Private V256, no production or resource change. Remaining578 initial
words to14KW intermediate; ultimate strict <12KW gate open.

## V257 optional SIXBIT link objects

Move text equality and native/portable fixed copy to separate link
units; retain APIs. Existing V76 DLINK --strip-unused for monolithic
minimal only discards exactly two objects (55 raw TEXT). Net50 saved
vs V256: retained TEXT11592/DATA6/BSS221, initial12816. No new
C-to-ASM conversion; native copy retains its instructions with local
return tails. Standard000 GCC links both helpers, initial13517->13518.
Full completion build already fails missing dsys_seek on V256 and
V257; KCC optional C modules compile, full other profiles unqualified.
V44 host completion21 cases/2 close refusals PASS on both. Native
minimal104 checks PASS/CLEAN. Pressure BRK15122/dynamic1810/VM15360/
SP13052 unchanged; GCC stable. Private V257, no production or resource
change. Remaining528 initial words to14KW intermediate; ultimate
strict <12KW gate open. Continue larger shared command/executor paths.

## V258/V259 alias and plain path records

Reject shared alias scanner and borrowed lookup (insufficient size
benefit). Reuse native record-copy routine for redirection and normalize
header in existing 48-word scratch, which fits complete admitted token
including masks. Borrow fixed native SOURCE path through synchronous
OPEN; preserve previous native66-character storage bound, portable
packing unchanged. Native layout/const adapter review remains open.
Initial12816->12795 (-21); retained TEXT11570/DATA6/BSS221. Native
141 checks PASS/CLEAN including matched25 redirection tests; historical
three shared-cursor refusal expectations updated for supported kernel
operation, checking both success and actual file contents. Independent
pressure BRK15122/dynamic1810/VM15360/SP13052 unchanged. GCC stable.
Private V259, no production or resource change. Remaining507 initial
words to14KW intermediate, strict <12KW ultimate gate open.

## V260-V262 prefix, startup and RUN scratch

Reject shared COMMAND/EXEC prefix, combined worker vector and startup
classifier variants; plateau2/2, change direction. V262 compares
31/36/40 against48-word short RUN buffer; maximum192 unchanged. First
two save17/12 initial but raise dynamic peak1810->1838, reject.
40 saves8 initial (12787), TEXT11570/DATA6/BSS213; independent
pressure BRK15122/VM15360/live1800/SP13052 unchanged,55 additional
allocations per run. Private provisional40 chosen for resident gain,
not universal pressure or speed improvement. Reconsider additional
allocation refusal before production acceptance and at page boundary.
182 native candidate checks PASS/CLEAN, adapted existing V228/V202
host fixtures base/31/40 pass all4225 pairs. GCC stable. Plateau1/2
in changed direction. 499 initial words to14KW intermediate; ultimate
strict <12KW open. Focus next on lifetime reuse without extra heap.

## V263 glob scratch lifetime

Overlay the non-evaluating glob scratch (37 native words) with the
existing 40-word typed RUN/input union. All expansion/substitution
is complete; directory/stat/heap operations are synchronous and
no nested evaluation occurs. Recursive prefix, FD and range remain
private to each frame. Initial12787 and TEXT11570/DATA6/BSS213
unchanged; reserved glob frame76->39. Pattern reuse combined frame27
costs one extra initial word, not selected. V233 finite VFS fixture
rebound, PASS both; 119 native candidate checks PASS/CLEAN. Matched
glob SP12650->12613 with equal initial SP12320, BRK13545/VM14336
unchanged. Independent pressure SP13052->13028, BRK15122/dynamic1810/
VM15360 unchanged; allocation counts unchanged. GCC stable. Private
V263 selected for stack improvement, not resident gain. Resident
plateau2/2, change direction. Remaining499 initial words to14KW
intermediate; ultimate strict <12KW gate open. Stack reserve retained.

## V264 packed variable expansion

Reuse existing packed slice for variable name, linked u_uint_s6 for
native decimal expansion, and one bracketed/plain name scanner.
Individual initial savings20/48/11, combined79: initial12708,
retained TEXT11491/DATA6/BSS213. Portable numeric fallback retained;
no new assembly, descriptor, wire or resource change. Existing V209
host parameter/positional fixture rebound to historical lexer and
current identity/split-module APIs; standard25/minimal12 parameter
cases and positional both profiles PASS. Native137 checks CLEAN.
Independent pressure BRK15122/dynamic1810/VM15360 unchanged,
SP13028->13026 with equal first SP12320; allocations unchanged.
GCC stable. Private V264, plateau0/2,420 initial words to14KW
intermediate; ultimate strict <12KW gate open. Variable payload
lifetime and full profile qualification remain open.

## V265 packed GETOPTS and READ

Reuse linked u_uint_s6 and counted variable publication for OPTIND,
share option value construction, and use existing u_s6_find for READ
field separators. Initial12708->12673 (-35), retained TEXT11456/
DATA6/BSS213; GETOPTS frame42->41. Portable decimal fallback retained,
no new assembly or resource change. Preserve publication order,
cursor and READ partial-store/EOF behavior. Matched65 native checks
on each version, candidate profile33 and pressure20 PASS/CLEAN.
Independent pressure BRK15122/dynamic1810/VM15360/SP13026 unchanged;
allocation counts unchanged. GCC stable. Private V265, plateau0/2,
385 initial words to14KW intermediate; ultimate strict <12KW open.
Payload lifetime and full profile qualification remain open.

## V266/V267 packed paths and diagnostics

V266 borrowed WHENCE and packed glob literal variants rejected for
resident objective. V267 counted diagnostic prefix, existing canonical
slice and join replace per-character composition. Use canonical suffix
input, not merely normalized output, to satisfy join contract.
Initial12673->12645 (-28), retained TEXT11428/DATA6/BSS213. Diagnostic
frame29->37, but matched observed diagnostic SP12565 and independent
pressure SP13026 unchanged. Existing V67 join fixture PASS; native135
candidate checks PASS/CLEAN, including matched terminal/file diagnostics
with suffix lengths59..64. Pressure BRK15122/dynamic1810/VM15360,
allocation counts unchanged. GCC stable. Private V267, plateau0/2;
357 initial words to14KW intermediate; strict <12KW ultimate gate
open. No resource/ABI/assembly change. Full profile and peak open.

## V268/V269 LOCAL slots and name predicate

Retain the stable variable slot pointer rather than its index in the
LOCAL saved descriptor; share the existing expansion name predicate
with READ/LOCAL/GETOPTS. No allocation, lifetime, wire or resource
change. Other restore/function and first-character variants rejected.
Initial12645->12635 (-10), retained TEXT11418/DATA6/BSS213. Matched
native state86 each, candidate profile/quote45 and pressure20 CLEAN
(151), existing V264 host parameter/positional both profiles PASS.
Independent pressure BRK15122/dynamic1810/VM15360/SP13026 unchanged.
GCC stable. Private V269, plateau0/2. Remaining347 initial words to
14KW intermediate; strict <12KW ultimate gate open. Full profile
and peak qualification remain open.

## V270/V271 worker stream and call arguments

Share snapshot writer bound check before publishing any writer state.
Remove unused body/length parameters from private minimal snapshot
and launch calls, retaining standard signatures and wire representation.
Combined initial12635->12621 (-14), retained TEXT11404/DATA6/BSS213.
Alternative chunk walks rejected. Existing V228/V202 host admission
and packet tests PASS both; standard000 GCC builds13328->13325.
Native81 candidate checks PASS/CLEAN. Independent pressure BRK15122/
dynamic1810/VM15360 unchanged, SP13026->13020. Initial login retries
in both pressure runs; completed without timeout, cause remains open.
GCC stable. Private V271, plateau0/2,333 initial words to14KW
intermediate; ultimate strict <12KW open. No resource/ABI/assembly
change. Full profile, peak and production qualification open.

## V272 startup line slice

Reuse existing u_s6_slice for admitted aligned startup command lines
up to180 characters, after clearing the destination; canonicalize
unused tail bits. Initial12621->12602 (-19), retained TEXT11385/
DATA6/BSS213. Common assignment publication rejected. Standard000 GCC
builds13325->13306. Existing V71 GCC/KCC SIMH/AAP and extended180-char
native range fixture PASS; native81 candidate checks PASS/CLEAN.
Independent pressure BRK15122/dynamic1810/VM15360/SP13020 unchanged.
Login retries without timeout, cause remains open. Private V272,
plateau0/2;314 initial words to14KW intermediate, strict <12KW open.
No new assembly, resource or ABI change. Full profile/overlay, worker
and physical peak qualification remain open.

## V273/V274 glob scan and native path

Borrow canonical native glob prefix across synchronous OPEN/STAT,
retain portable packed path fallback and simplify root separator.
Initial12602->12587 (-15), retained TEXT11369/DATA6/BSS213. Common
wildcard range scan not selected; variable memset lacks a minimal
link dependency. Existing V263 recursive VFS fixture PASS both
versions and both path branches; native86 candidate checks CLEAN.
Independent pressure BRK15122/dynamic1810/VM15360/SP13020 unchanged.
LOGIN retries without timeout, cause open. GCC stable. Private V274,
plateau0/2;299 initial words to14KW intermediate; strict <12KW open.
No assembly, allocation or resource change. Review native counted
layout and full profile/worker/physical acceptance before integration.

## V275 capture separator and directory record

Use one pending separator flag in capture, retain full EOF drain on
overflow. Borrow admitted native directory-entry record for matching
and append before recursion, preserve portable materialization. Initial
12587->12580 (-7), retained TEXT11362/DATA6/BSS213. Matched multiline/
empty-record capture probes and recursive native VFS fixture PASS both;
90 native candidate checks CLEAN. Independent pressure BRK15122/
dynamic1810/VM15360/SP13020 and allocation counts unchanged. GCC
stable. Login retries without timeout, cause open. Private V275,
plateau1/2,292 initial words to14KW intermediate; strict <12KW open.
No resource/assembly/wire change. Native layout and full profile,
worker/physical acceptance remain open.

## V276 mapped heap reserve

User prioritizes peak over resident size. New GCC6e1326a9 builds
V275 byte-identical DXR/map. Reserve existing page slack as BSS with
separate free list and shared upper-first-fit scan; BRK fallback and
in-place grow/trim/free retain disjoint ownership. Initial12580->
13125/13253/13293 for512/640/680 words, floor13312 unchanged.680
TEXT11394/DATA6/BSS894;19 initial words remain before page boundary.
V243 two-range occupancy adaptation PASS512/680, V244 observer
rebound to exact BRK-list operand. Independent repeated/distinct
pressure BRK15122->14614/14445, dynamic1810->1302/1133, rounded VM
15360 unchanged, SP13020 unchanged. Observer live/free is external
BRK only. No claim of less total live data. Selected680 native167
PASS/CLEAN after WAIT failure reproduced on unchanged V275; cause
open. Provisional private reference, retain V275 unreserved.109 more
raw words to14KW with current floor; strict <12KW still open. Fixed
reserve needs page/profile-aware sizing before integration. No change
to stack reserve, resource limits or assembly. Full worker/concurrent,
physical and standard/KCC/overlay qualification remain open.

## V277 unified heap free list

Reserve below fixed stack and BRK floor permits one address-ordered
list: reserve-first placement preserved, coalescing/growth requires
physical adjacency. Same680 reserve saves28 initial words;720 reserve
initial13305, retained TEXT11367/DATA6/BSS933, floor13312. Existing
V276 occupancy model PASS680/720 and V244/V105 observer adapted to
skip validated reserve free nodes. Independent pressure BRK14445
unchanged at680,14407 at720, external dynamic1095, VM15360/SP13020
unchanged. Native187 checks CLEAN; LOGIN retries, no timeout. GCC
stable. Private V277,71 more raw peak words to14KW; no page gain yet.
Seven initial words spare, fixed reserve must be retuned for other
images. No resource/stack reserve/assembly change. Peak argv288,
external free0; investigate live data/metadata rather than further
fragmentation tweaks. Full native peak/profile/worker acceptance open.

## V278/V279 compiler options and split argv

V277 exact GCC6e1326a9 rebuild. Whole-image option matrix gives best
initial13301 (-4, no-strength-reduce) vs13305 -Os, -O1/+307, -O2/+362.
Independent object minima sum17 theoretical, no mixed link or runtime
qualification. Keep -Os. Existing inline24 argv payload can logically
remain live after spill, but the C-only control costs62 resident words
and split C implementation122, exceeding possible inline reuse at fixed
floor. No runtime qualification or measured peak improvement, reject
implementation, not lifetime idea. V277 retained (BRK14407/VM15360,
71 raw words to14KW). Preserve native argv, bounds and stack reserve.
Next investigate live allocation overhead and compact payload ownership.

## V280/V281 headerless class and heap flow

V280 fixed22-word size class within mapped reserve adds68 initial
words for at most32 headers saved; build-only, reject. V281 previous-
then-next coalescing saves4 TEXT, enlarge reserve720->730. Initial
13311, TEXT11363/DATA6/BSS943, floor13312 unchanged. V276 model and
native167 checks CLEAN, serial startup V277/V281 PASS after two
parallel candidate WAIT timeouts; cause open. Pressure BRK14399/
dynamic1087 (-8), VM15360/SP13020 unchanged. GCC stable. Private
V281,63 more raw words to14KW; no actual page gain yet. One initial
word spare. Preserve V98 fixed alias replacement guarantee; exact
short alias capacity would lose it under allocation refusal. Next
investigate compact representation and live storage lifetimes. No
new assembly, bounds or stack change. Full profile/peak/worker open.

## V282 parser allocation quantum

Reduce parser growth quantum8->4, no resource or grammar change.
V242 differential oracle PASS base/q4/exact732, relocation heap peak
386/382/393; in-place201/197/197. Native pressure BRK14399->14395
(q4) or14392 (exact732), VM15360/SP13020 unchanged. q4 initial13311,
TEXT11363/DATA6/BSS943 unchanged; exact saves2 TEXT used for reserve.
Select q4 due lower relocation peak, fewer operations than exact.
Native97 q4 and41 exact CLEAN. GCC stable, login retries remain.
59 raw words to14KW; no page gain yet. Preserve V98 alias replacement
capacity. Larger resident or live payload changes needed; full peak,
worker and profile acceptance open.

## V283 micro reductions

User prioritizes microoptimizations until14KW, then structural research.
Remove duplicate keyword bounds and use first packed dash check in
EXEC/COMMAND: -10 TEXT, reserve730->740, initial13311, floor13312.
Retained TEXT11353/DATA6/BSS953. Existing V242 oracle and V276 model
PASS; native99 CLEAN. Independent pressure BRK14395->14380, dynamic
1068, VM15360/SP13020 unchanged. Ten reserve words plus five from
changed placement. GCC stable, login retries without timeout.
Private V283,44 raw peak words to14KW. No actual page gain yet;
resource/stack/alias contract retained. Full peak/profile/worker open.

## V284 startup and alias micro reductions

Pointer walk in startup argument validation and existing u_s6_find
for alias word boundaries save5 TEXT; reserve740->745, initial13311,
TEXT11348/DATA6/BSS958, floor13312. V276 model and native109 CLEAN.
Both pressure modes BRK14380/dynamic1068/VM15360/SP13020 unchanged;
extra reserve does not improve the measured peak. GCC stable, login
retries without timeout. Private V284;44 raw peak words remain. Keep
micro reductions until14KW, preserve resources and alias guarantee.
Full peak/profile/worker acceptance open.

## V285 startup and builtin micro reductions

Cache startup capture comparison, combine builtin length branch and
walk environment pointers: -5 TEXT, reserve745->750, initial13311,
TEXT11343/DATA6/BSS963, floor13312. V276 model and native109 CLEAN.
Both pressure modes BRK14380->14372, dynamic1060, VM15360/SP13020
unchanged. GCC stable, login retries without timeout. Private V285;
36 raw peak words remain. No actual page gain yet. Keep micro
reductions until14KW, preserve resources and alias guarantee. Full
peak/profile/worker acceptance open.

## V286 lexer and expansion micro reductions

Share double-quote escape append, reuse closing character and derive
empty-fragment admission from quoted flag; simplify $@ error path and
parser header index. Combined -21 TEXT, reserve750->771, initial13311,
TEXT11322/DATA6/BSS984, floor13312. V242 oracle and V276 model PASS,
native121 CLEAN. Both independent pressure modes BRK14372->14349,
dynamic1037, VM15360/SP13020 unchanged. GCC stable, login retries
without timeout. Private V286;13 raw peak words to14KW, no page gain
yet. Keep micro reductions until gate, preserve resource and alias
contracts. Fixed reserve image dependent. Full peak/profile/worker
acceptance open.

## V287 intermediate 14KW pressure milestone

Share lexer append and quote-mask publication: -14 TEXT, reserve
771->785, initial13311, TEXT11308/DATA6/BSS998, floor13312. V242
oracle and V276 model PASS, native121 CLEAN. Both independent pressure
workloads BRK14349->14334, dynamic1022, VM15360->14336, SP13020
unchanged. One full logical page saved; only two raw BRK words spare.
GCC stable, login retries without timeout. Private V287 demonstrates
14KW for the measured workloads, not a universal or physical peak
bound. User-requested microoptimization gate reached; structural
research next toward strict <12KW. Preserve limits/stack/alias contract;
no new assembly. Fixed reserve image dependent, full profile/worker/
concurrent/physical acceptance open.

## V288 renewed structural census and revised 12KW gate

User revises the final logical VM limit to <=12288 (12KW), two pages
below V287 measured14336. Historic strict-below references describe
previous requirements, not the current gate. Raw BRK14334 needs2046
words reduction. Stack1024 and all resource bounds unchanged.
V287 linked image11273, BSS998, origin16, initial13311. Removing the
785-word reserve arithmetically gives initial12526; this is not a
new build. Existing reserve plus external1022 gives conservative
heap extent1807; actual reserve live occupancy not measured. Under
unchanged extent and effective mapped-slack reuse, an unreserved
initial near10481 is needed (2045 less); alignment/placement and new
code must be measured. Example combined savings:1800 resident plus
246 dynamic, or1900 resident plus146 dynamic. These are arithmetic
budgets, not estimates of achievable savings. Aim for extra margin.

Reused V256 exclusive TEXT accounting on exact V287 object files;
executor reassembly with terminal marker byte-identical. Raw11363,
stripped55, retained11308. Disjoint groups:

| Group | TEXT words |
|---|---:|
| Parser/IR/control | 2384 |
| Variables/builtins | 2162 |
| Process/I/O | 2136 |
| Command preparation | 1237 |
| Worker transport | 966 |
| Startup/interaction | 882 |
| SIXBIT/heap | 817 |
| Other libraries | 624 |
| Executor pool/constants | 100 |

First three groups6682 (59.1 percent); 2046 all from these would
require30.6 percent reduction, not a savings forecast. V287 parser
1252 and lexer273. Worker receive intervals dsh_pipe_count_v239 to
send_functions344, load_functions to group_transfer52, group_run_records
to text end100:496 total, excluding shared validation and startup.
Investigate role-specific linking using one source/executor, not new
resident supervisor. Normal shell could omit receiver-only routines;
worker cannot simply omit parser (SOURCE, functions, substitution).
Both roles and concurrent footprint must improve; account for private
mode compatibility, tape packaging and any adapters. No role split
implementation authorized by census. Other priorities: common
parser/IR shape operations without weaker independent admission;
process event/FD ownership sharing without repeating V237 wait-wrapper
regressions; borrowed argument fragments and source lifetimes, with
all expansion failures and evaluation order preserved. Persistent
independent names/values cannot generally be compressed by sharing.
Keep V98 allocation-free alias replacement; no lower stack limit.
No generic arena or interpreter rerun without distinct hypothesis.
Overlays remain secondary, count loader/window and recursion costs.
Analysis only, no candidate build or new verification scheme. Existing
V244/V105 observation and differential fixtures remain the evidence
contract. Evidence HOME/tmp/dsh-structural-census-20261210-v288.RRQuWN.

## V289 overlay, library and compiler directions

User expands the research portfolio at V287, <=12KW gate unchanged.

### Overlay lifecycle

V8/V32 used a startup image replaced by a pinned parser. Under V287
old V8 build fails at resident link undefined dsh_parse_reader_v217;
old flat parser wrapper also warns about implicit declaration. This is
stale API integration, not evidence of a compiler correctness bug.
Actual unlinked objects: loader370 TEXT; dispatch176 TEXT,4 DATA,
1627 BSS (1626 window); init333 TEXT; parse1564 TEXT; placeholder12
DATA. Compared with monolithic init336 and lexer/parser1525, the old
fixed window plus overhead would cost roughly328 extra initial words
before link optimization; not a linked size or peak result. Shared
syscall source provides dsys_seek, current DSH syscall selection omits
it. Repair API and dependency rather than bypass existing validation.

Candidates: startup336; receiver intervals496 (split admission from
execution, retain resident callbacks); GETOPTS180 plus library195;
interactive354 (role-dependent); launch/PATH within772-word interval
(associated with unavoidable program I/O). Size attribution is not
net savings. Prefer one shared cold window, or reclaim startup storage
only after all return addresses and borrowed pointers have died. ENV
import currently allocates in startup, so overlay/heap ownership and
peak at transition need explicit comparison. Do not overwrite live
heap reserve or charge its capacity twice. Existing DOVL02 loader
supports one-level restoration and rejects other active-frame loads;
reuse existing shared loader/packer and preserve failure contracts.
Count manifest, dispatch, window, FD budget and actual disk reads.
Parser remains resident unless safe nonoverlapping call boundaries
and reduced total peak are established. No assumption of free I/O.

Historical comparison: [2.11BSD tcsh Makefile](https://www.retro11.de/ouxr/211bsd/usr/src/bin/tcsh/Makefile), revision4.3.2 1997-12-27,
retrieved SHA256 24d2a7e01a7624e67c2d3f1c2a7d2bfb38ae1fe64665b1b30dc8979597525aa7.
BASE retains sh.init, sh.hist and generic glob.o among others; OV1
editor/refresh/error/dollar expansion; OV2 screen/dir/exec/parse;
OV3 builtin and completion parser; OV4 lex/main; OV5 proc/sem/set/
prompt; OV6 shell glob/key bindings/tc functions; OV7 empty. Six
nonempty groups, not a measured frequency distribution. [2.11BSD ld(1)](https://www.retro11.de/ouxr/211bsd/usr/man/cat1/ld.0.html)
uses thunks and PDP-11 text mapping; [2.9BSD overlay tutorial](https://www.tuhs.org/cgi-bin/utree.pl?file=2.9BSD%2Fusr%2Fdoc%2Fovtutorial)
explains remapping, unlike DAIMOS disk-loaded replacement. Do not
copy placement mechanically. Classify frequency and disk association
from representative real workloads; consult existing Policy/observer
before proposing new instrumentation.

### Reusable libraries

Candidate APIs: bounded SIXBIT matching with quote mask as data,
counted-record/vector append, generic word-heap allocation/resize,
RUN/EXEC packet encoding with explicit limits, common DOVL02 loader.
Reuse current libc helpers and DAS loader rather than duplicating
DSH-private state or private worker formats. Static library extraction
alone cannot save linked RAM; compare net code, scratch and call costs.
User allows less strict C-to-ASM conversion rules for genuine reusable
libraries with stable ABI, documented C reference and target regressions.
This does not authorize merely renaming DSH code or converting private
executor routines to ASM. C remains primary for application logic.

### Compiler-generated ASM

Existing GCC6e1326a9 exact V287 generated output census across12 C
modules (including optional stripped text helper):798 PUSHJ,151 BLT,
75 adjacent register MOVE then ADDI constant pairs, raw DOBJ opcode
pairs also75 (exec45, lex15, heap6, remaining9). E.g. dsh_lex.s has
MOVE 1,012 / ADDI 1,015 for address of literal-mask field. Indexed
MOVEI 1,015(012) could replace this pair only with proven 18-bit address
range, valid index register and no observable arithmetic flag changes;
not equivalent for arbitrary36-bit integers. Inspect backend address
formation, redundant copies, calls, frame save/restore and target
register allocation. Existing codegen/assembler no-fold work and
p10testkit oracles precede patches; compiler/assembler correctness
highest priority. Inventory is not legality proof or size forecast.
No handwritten DSH assembly, new verifier, compiler patch, production
change or new peak result. Testkit13f690c, evidence HOME/tmp/
dsh-overlay-library-compiler-20261210-v289.Mab06d.

## V290 optimizer pipeline

User explicitly permits extension of p10super/p10fold between compiler
and assembler, as alternative or complement to backend improvement.
Current p10super in daimos-tools reads DOBJ and reports candidate
normalization/shortening; does not emit rewritten objects. Existing
p10fold emits a DOBJ relocation-aware fold plan consumed by DLINK.
Preserve the latter for cross-object and layout-dependent work.
Proposed symbolic pre-DAS ASM rewrite stage (optional, versioned,
ordinary C input), possibly guided by preliminary DOBJ analysis.
Share existing decoder/semantic knowledge; inspect reuse before
adding a parser or validator. Prioritize local shortening and
normalization enabling tail folds; no new application-specific ASM.
V287 installed p10super lexer/env/heap sample completes with one
ADDI1/JRST shortening report. Full object set bounded12s times out,
three preliminary peephole reports only. No global optimum, realized
saving or new compiler/optimizer implementation. Address formation
75 MOVE/ADDI pairs from V289 are a separate candidate inventory.
Guard word width, flags, skip entry, local branch/label and relocation
identity, ABI and memory effects. Ask whether Policy covers these
proofs before designing new verification. Reuse existing regression
oracles; measure baseline, compiler-only, optimizer-only and combined
linked sizes and native peaks. Evidence HOME/tmp/
dsh-super-research-20261210-v290.UqXxdK.

## V292 DSH-only p10super ordering census

User excludes KCORE, requires preimplementation verification and
canonical ordering of independent instructions. Exact31 input objects,
13 C sources. Narrow source-bound register-only154 regions/151
independent;217 zero forms. Three orders and zero/combinations all
retain p10fold21 rows/45 planned words; reproduced, no new linked or
peak savings. V291 ADDI/JRST candidates blocked pending flag proof;
76 MOVE/ADDI pairs require address/flag proof. Prefer canonical order
at actual fold-eligible tails, not blind whole-image sorting; reuse
Policy, preserve skip/entry/EA/flags/memory/ABI, no tool implementation
or KCORE work. Details TOOLCHAIN/P10SUPER-DSH-ORDER-CENSUS-20261210-V292.MD.

## V293 guarded sum and cold tail analysis

Two V287 heap MOVE/ADDI sites locally range-qualified via direct
CAIL guards; final existing-policy regression78 sequence pairs per
AAP/SIMH, result/input/intermediate AC and arithmetic flags matched.
P10super report-only38b10d8d,2 positives/6 negatives, testkit0e54c74.
No emitter/global entry proof or linked saving. Existing p10fold
cross-domain cold startup analysis projects5 words with extra JRSTs,
unchanged across all V292 ordering projections. No plan. KCORE out.
See TOOLCHAIN/P10SUPER-GUARDED-SUM-20261210-V293.MD.

## V294 first automatic source transformation

Closed31-object V287 domain,23 direct external heap calls. Existing
V293 proof domain plus exact V292 source/marker binding enables two
experimental automatic pre-DAS guarded-sum rewrites. Tools2d79377a,
testkit7c6dbe2. Image -2, initial13309, reserve785, BRK14334/VM14336
unchanged; native121 CLEAN after serial repeat. WAIT timeout also on
serial unchanged reference, unresolved. No normal build integration,
new C/ASM application edits or kernel optimization. Source contract
and limitations in TOOLCHAIN/P10SUPER-CLOSED-SOURCE-20261210-V294.MD.

## V295 wider ordering census and reserve retune

All18 register/stack/direct-read schedule projections retain21/45
p10fold plan, despite widened terminator-entry domain. Synthetic
independent MOVE order positive control gains3 planned words; no DSH
fold gain. Excluding stripped donors changes plan19/41, exact DXR.
V294 emitter plus reserve787 initial13311, V276 model and native20
CLEAN; BRK14334/VM14336 unchanged. No standalone reserve-only source
commit (would cross page without optimizer). Testkit032490f. KCORE
out, no new emitter. See TOOLCHAIN/P10SUPER-EXPANDED-ORDER-20261210-V295.MD.

## Research budget and experiment selection

Non-additive provisional targets, subject to measured dependencies:

| Area | Structural TEXT saving target |
|---|---:|
| State operations and builtins (including interpreter if successful) | 900 |
| Launch and job execution | 900 |
| Worker architecture | 600 |
| Lexer/parser/source lifetime | 350 |
| Alias expansion/globbing | 250 |
| Total initial research milestone | 3000 |

The 900 process target spans more than the six-function subset above.
These are ambitious targets, not claims of attainable savings. Do
not double-count shared state/worker or interpreter/builtin savings.
Rebase the estimate after each isolated experiment. First examine A,
then B and D independently against the appropriate frozen reference,
then C with the common primitives. A should reduce the affected code
by at least30 percent; D should save at least40 percent net on its
selected region including its interpreter and tables; B must show a
substantial measured net reduction with no lifecycle regression.
Treat failure to reach a target as a reason to inspect the design
and implementation, not to discard the idea without analysis.
Do not integrate a larger candidate just because a hypothetical
later change might make it smaller.

## Evidence contract

Reuse existing daimos-testkit native differential, SIMH/AAP, packet,
profile, lifecycle and pressure fixtures. Freeze source/toolchain
and compare actual DOBJ TEXT, DATA, BSS, linked image, stack and heap
high water, rounded VM, concurrent worker footprint and instruction
counts on matching scenarios. Include ordinary interactive use,
scripts, nested SOURCE/functions, loops, LOCAL/TRAP, GETOPTS,
aliases, globbing, parameter side effects, job control, cancellation,
worker admission/refusal, capture and repeated/distinct wide args.
Use existing V103/V111 pressure and V105 heap/stack/VM observers
where compatible; PS samples are not peak evidence. Full current
root/tape, standard and native release qualification remain open.
Do not select a new verification framework; if further verification
is necessary, first ask whether existing Policy can provide it.
Tests belong to daimos-testkit. No prototype is production until
measured, reviewed, and qualified against its preserved semantics.

V205 is analysis only; no implementation, test run of a new candidate,
installation or commit.
