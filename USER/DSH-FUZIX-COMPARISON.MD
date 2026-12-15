# DSH / FUZIX V7 shell architecture comparison V215

Completed source study, 2026-12-09. No production implementation
or new candidate measurements. User explicitly advanced the study
before the V205-H plateau trigger; V214 remains accepted baseline
and the plateau counter remains 0/2.

## Sources and reference

Supplied FUZIX.tar.gz (SHA256
5a5c265af301babc79151015266545490ab0e5b5ba22a2ecfd977c20da1e6069),
Applications/V7/cmd/sh. Read actual source, not a modern POSIX shell.
The sources identify the UNIX V7 Bourne shell and subsequent changes.
Makefile.common, build.mk and fuzix-sh.pkg distinguish sh and fsh
(BUILD_FSH adds readline); mode.h uses input buffer sizes 64 and
256 bytes respectively. These are byte-oriented targets and not
comparable native PDP-6 executable measurements. No FUZIX binary
built or size claim made. No source copied into DAIMOS.

DSH V214 GCC minimal DOBJ TEXT12785 DATA8 BSS213, initial14007,
PS15360 sample only. Reassembled executor, lexer, parser, init and
SIXBIT C link units byte-identically with original DAS settings.
Evidence HOME/tmp/dsh-fuzix-analysis-v215.7HrUCd on devspace.
The measured attribution below is not a prediction of savings.

## A. Temporary lifetime and arena

FUZIX stak.h, stak.c, blok.c: a separate dynamic working stack,
not the machine stack. savstak/getstak/locstak/endstak/tdystak
support bulk lifetime release. execute in xec.c saves a mark and
rewinds on return; main.c exfile tidies and checks storage before
the next command. word.c, cmd.c, macro.c and expand.c build
temporary objects there. blkfit/addblok handle the collision
between the persistent allocator and working stack: preserve old
busy stack extents and relocate the unfinished item. Relative
offsets are used while an unfinished item can move.

DSH already has a shared heap and a reusable script arena, but
argv, expansion, temporary paths, RUN buffers and source/postfix
objects still have individual ownership and cleanup protocols.
Investigate a bounded, mark/rewind temporary arena with stable
published records, preferably reuse existing heap for backing
extents. First prototype command-frame allocations, not the
whole shell. Persistent variables, LOCAL saved descriptors,
functions, aliases, jobs, trap actions and any data used after
the mark cannot be reclaimed. Nested SOURCE/function execution
and traps must have correct ownership and failure unwind.
A relocatable unfinished object can use an offset; do not move
published pointers. Do not copy the V7 allocator or longjmp
cleanup. Account for arena backing, tail slack, extent headers,
frame marks, heap high water and code. RAM gains are not implied
by fewer alloc/free calls.

### V227 mark/rewind temporary arena comparison (rejected)

Private GCC-minimal V224. Use stable heap-backed chunks with
two payload metadata words (previous chunk and used words).
Mark contains chunk and saved extent. Grow in place or start
another chunk, rewind frees newer chunks and trims retained
extent. No global BRK rewind: persistent objects may be created
during nested function/SOURCE execution. A/full uses arena for
native V87 argv backing and wide ordinary/worker RUN packets;
B/packet restricts it to those packets. Rewind packet scopes
before retry/WAIT, argv scope after dispatch. A retains old
argv extent after replacement until scope rewind. Preserve
native V87 layout/insert/erase/rebase, normal heap for variables,
aliases, function bodies, LOCAL saves, parser caches and received
IR bodies. No changed wire/grammar. B exposes scope overhead
without sharing simultaneously live argv storage.

| GCC minimal | V224 | V227-A | V227-B |
|---|---:|---:|---:|
| TEXT | 12117 | 12233 | 12203 |
| DATA | 8 | 8 | 8 |
| BSS | 221 | 222 | 222 |
| Initial logical words | 13342 | 13459 | 13429 |
| Heap TEXT | 239 | 358 | 321 |
| Native argv TEXT | 128 | 124 | 128 |

Existing one-word live heap header is already small. Native
adapted V221 heap model SIMH/AAP2/2 PASS, including original640
mixed operations and64 minimum extents, nested marks, refusal,
stable pointers and persistent interleaving. Simulated BRK extent
for80 argv words and192 packet words: ordinary274, shared275
including headers. Retaining replaced argv can increase temporary
pressure. No measured native peak/timing advantage; both variants
lose on footprint. Prior V156 GCC96K native pipeline/profile35/35,
LOCAL/SOURCE35/35, glob/alias/quote31/31 each A/B, CLEAN.
V206 pressure repeated/distinct V224/A9/9 each CLEAN, PS16384
both; normal PS15360, samples only. Not a native high-water or
32K qualification. No new verification framework, production
changes, install or commit. V224 private baseline stays, V214
production unchanged. New-direction counter1/2 after one rejected
comparison, prior argv direction stopped2/2. Next common worker
lifecycle/resource ownership (V223-C); do not broaden arena
to persistent allocations or parser cache. D2 remains separate.
Testkit generator and adapted native heap fixture; evidence
PROJECT-STATE.MD V227.

## B. Pull lexer and direct postfix construction (first experiment)

FUZIX word.c word/nextc/readc, cmd.c cmd/list/term/item and
main.c exfile/chkpr: parser requests one token, reading more
characters/lines when required; no separate complete token stream.
io.c initf/estabf/push/pop give file and string input a shared
reader. macro.c uses the same stacked input for substitution.
DSH V214 instead lexes a line twice (count/fill), collects flat
tokens, scans depth, reserves/moves input and parses to postfix.
The selected V214 attribution is lexer421 + postfix parser1161
+ script lifecycle368 = 1950 words (not all removable).
The lifecycle bin consists of dsh_script_depth38/init11/
reserve34/append96/execute113/feed63/finish13.

Experiment B1: pull one bounded token from the existing line
reader and produce the same postfix IR immediately. Consider a
small owned lookahead record and offsets, not a second resident
parser. The parser, not a separate keyword-depth approximation,
determines continuation. Preserve the current entire-command
admission boundary: no execution of an earlier command if a later
part of the same accepted input unit fails. Preserve actual
V214 language behavior, token/node/line/word limits, quotation,
ordered redirections, error/status contracts, SOURCE ownership,
interrupt and TRAP behavior. Check interactive continuation and
EOF carefully; the current line-feed interface is not a blocking
reader. Start with a private minimal-only prototype, compare
blocking pull vs bounded resumable input if necessary. Standard
HERE and interactive history/editor require separate review.
Keep PF62 canonical output and existing wire validator; no
FUZIX pointer tree. Reuse existing parser oracle and guest
fixtures rather than creating a new verification framework.

B2 fallback: if pull parser is too expensive or changes the
input contract, combine lexing/classification/depth accounting
and output preparation without a full parser replacement.
Measure token caching and one-pass bounded builder against the
existing exact-size two-pass lexer; do not assume worst-case
reservation is cheaper in RAM. Keyword ID cache must remain
private to token staging or be normalized before wire publication.

### V216 first pull-parser comparison (private, rejected)

The first minimal-only implementation keeps V214 line admission and
depth accounting, then replays raw counted lines into a one-lookahead
parser. It borrows the current physical line for single-line input.
A uses a disjoint 48-word redirect scratch; B writes redirect records
into the postfix tail and inserts following argument records ahead
of the tail. The first intermediate A build incorrectly overlapped
input and redirect scratch in dsh_transient_v43; corrected before
final qualification. No production code or language change.

| GCC minimal | V214 | V216-A | V216-B |
|---|---:|---:|---:|
| Lexer TEXT | 421 | 353 | 353 |
| Parser TEXT | 1161 | 1183 | 1192 |
| Executor TEXT | 7794 | 7771 | 7771 |
| Total DOBJ TEXT | 12785 | 12716 | 12725 |
| Initial logical words | 14007 | 13936 | 13945 |
| Execute + parser reserved frames | 37 | 105 | 56 |

DATA8/BSS213 unchanged. Both candidates pass the existing V198
parser differential matrix extended with pull comparisons (168550
cases,33131 successful parsings with identical PF62,60056 relocated
subtrees,365693 negative reference checks). Corrected A and B each
pass35/35 native profile/pipeline probes using the previous V156
GCC96K guest fixture, CLEAN. PS15360 unchanged. B and V214 each
pass22/25 of the same historical redirection suite including new
redirect-before-operand and substitution probes. The same three
obsolete regular-file DUP2 refusal expectations fail on both
(R:0); no clean redirection acceptance claim. An initial B native
test timed out due to incorrect port selection; corrected rerun
passed. Full standard, KCC, current root/tape, pressure and peak
qualification not performed.

The raw replay variant has a structural lifetime disadvantage:
the existing multiline31-token fixture has194 token payload words
and210-word parser reserve. In V214 with successful in-place grow,
211 live heap words including header. In V216-A/B, raw lines172
plus reserve210 plus two headers=384 live words during parsing
(+173), before fragmentation/page rounding. This is a calculation,
not an observed peak. It can outweigh the62/71 initial-word gain;
neither candidate is integrated. Count one rejected comparison,
accepted saving0, plateau counter1/2. The underlying idea is not
disproved: next experiment should pull directly from the reader
into incrementally reserved postfix output without a complete
raw staging area or duplicate lex pass. Preserve the existing
continuation/admission contract, drain a rejected input unit
correctly, and handle EOF/traps without executing partial input.
Keep the in-place redirect tail as an independent candidate.

Generators daimos-dsh-pull-parser-20261209-v216.py and -v216b.py,
host fixture and historical/native differential probes in testkit.
Evidence HOME/tmp/dsh-pull-final-v216.U2cCfX,
dsh-pull-final-guest-v216.55EYjc,
dsh-pull-b-guest-v216.eOsHGP,
dsh-pull-redir-v216.mSsRCu,dsh-pull-redir-control-v216.snE9Sq.
V214 remains accepted baseline; no install or commit.

### V217 direct reader-driven pull (viable private candidate)

V217 removes V216's raw-source arena. Keep one physical input line,
one lookahead and an incrementally grown pointer-free PF62 body.
Line preflight retains exact token/depth accounting and the existing
continuation/error boundary; each line is still lexed twice. Reader
mode selects stdin/file, TTY or one-line -C/-S. A parser error drains
remaining admitted input until the old boundary, unless lexical or
read failure intervenes. No execution before full admission. Reuse
V216-B's in-output redirect tail. All published body references
are offsets while the extent may relocate.

| GCC minimal | V214 | V217-A exact | V217-B line reserve |
|---|---:|---:|---:|
| Lexer TEXT | 421 | 353 | 353 |
| Parser TEXT | 1161 | 1199 | 1207 |
| Executor TEXT | 7794 | 7653 | 7653 |
| Main TEXT | 232 | 218 | 218 |
| Total DOBJ TEXT | 12785 | 12600 | 12608 |
| Initial logical words | 14007 | 13822 | 13830 |

DATA8/BSS213 unchanged. A grows on exact demand; B reserves at most
the admitted token payload plus the existing header allowance when
new output requires room. For the existing31-token fixture:

| Simulated logical live heap words incl headers | In-place | Forced replacement |
|---|---:|---:|
| V214 calculated | 211 | 406 |
| V216 simultaneous raw/output (excluding raw growth overlap) | 384 | 384 |
| V217-A modeled | 197 | 393 |
| V217-B modeled | 208 | 389 |

Existing parser fixture uses a mock reader and heap API to force
both growth outcomes, counts logical extent occupancy, not host
malloc or native VM peak. A35 grow calls, B7; in-place each one
allocation, forced replacement A35/B7. A execute/parser reserved
frames15+30 vs V214 20+17; not total stack high water. B favored
for lower growth overhead with8 words static cost. No native timing
claim. Initial177-word net saving is due to removing input staging
and associated code, not any SIXBIT compression change.

Both A/B pass existing 168550-case parser matrix,33131 successful
parses identical PF62,60056 subtree relocations and365693 negative
reference checks. Actual candidate parser compiled, mocked input
and heap; native reader/lexical admission tested separately.
A prior V156 GCC96K native pipeline/profile35/35 and LOCAL/SOURCE
35/35 CLEAN. B and V214 comparison21/21 CLEAN: 31-token independent
DSH file, SOURCE blank/comment/lexical/syntax/EOF/limit and recovery,
TTY continuation, invalid body drained with no execution. First
long SOURCE probe hit the existing active node limit in both
versions; use an independent DSH process instead. PS15360 unchanged.
Full pressure/trap, standard, KCC, current root/tape, overlay and
peak acceptance not performed for B. No production implementation
yet; avoid divergent grammar copies when integrating both profiles.
Generators and versioned host/native fixtures in testkit, against
V214 source. B is a viable experimental result, net177 initial words,
plateau counter0/2; production V214 unchanged. No install or commit.
Evidence HOME/tmp/dsh-reader-pull-final-v217.ocM9bO,
dsh-reader-pull-line-v217.z8vsAY,dsh-reader-guest-v217.ZxHLoU,
dsh-reader-lines-final-v217.4PdvUo.

### V218 single-pass admission and pull (viable private candidates)

Move the old line preflight into the pull token acquisition. Count
tokens and synthetic separators, classify depth, detect lexical
failure and read continuation within the same stream. Save the first
record's header to emit a separator without a second lookahead
payload. On early parser failure drain the rest of the original
input unit, stopping at lexical/read failure or the old admission
boundary. Empty units do not allocate a PF62 body. No execution
before full admission. SIXBIT, masks, canonical PF62, resource
limits and wire unchanged. No raw staging or second lexer pass.

| GCC minimal | V217-B | V218-A | V218-B |
|---|---:|---:|---:|
| Lexer TEXT | 353 | 353 | 353 |
| Parser TEXT | 1207 | 1277 | 1266 |
| Executor TEXT | 7653 | 7540 | 7540 |
| Main TEXT | 218 | 218 | 218 |
| Total DOBJ TEXT | 12608 | 12565 | 12554 |
| Initial logical words | 13830 | 13784 | 13773 |

DATA8/BSS213 unchanged. V218-B saves57 initial/54 TEXT vs V217-B,
234 initial/231 TEXT vs production V214. Execute/parser reserved
frames14+33 vs V217-B15+30, not total stack high water.

A retains cumulative admitted-prefix reserve, B uses eight-word
output quanta (at most seven words rounding slack) and removes the
payload sum. Existing31-token fixture, actual parser with mocked
reader/allocator:

| Modeled live heap words incl headers | V217-B | V218-A | V218-B |
|---|---:|---:|---:|
| Permitted in-place growth | 208 | 211 | 201 |
| Forced relocation | 389 | 407 | 386 |
| Grow calls | 7 | 11 | 18 |

One allocation with in-place growth, otherwise one per grow call.
B preferred provisionally for lower static and modeled heap size;
additional allocator calls and rounding slack on short commands
may affect actual speed/peak. No native timing or peak proof.

Both candidates pass the existing host differential matrix adapted
for single-pass acquisition and empty input:168550 cases,33131
successful reference parses,60056 relocated subtrees,365693 negative
reference checks. Actual candidate parser with mocked reader/heap.
Prior V156 GCC96K native profile/pipeline35/35, LOCAL/SOURCE35/35,
multiline/TTY21/21 for both; B additional repeated/distinct pressure
9/9 each and TRAP20/20. All9 guest runs CLEAN. PS15360 ordinary,
16384 pressure samples, not high water. Existing fixtures reused.
No new independent verification framework. One comparative attempt,
net57 initial words vs V217-B; plateau counter0/2. V218-B preferred
private candidate, V214 remains production. Shared standard grammar
and lexer, HERE, interactive features, overlays, current root/tape,
KCC, timing and native peak gates remain open for integration.
No kernel/toolchain changes, install or commit.

Testkit generators daimos-dsh-single-pass-20261209-v218.py and
-v218b.py extend V217-B/V216-B against V214; versioned host fixture.
Evidence HOME/tmp/dsh-single-pass-v218.ntrHuS,
dsh-single-pass-quantum-v218.kycdhR,
dsh-single-pass-guest-v218.9CYUgH,
dsh-single-pass-b-guest-v218.p6VTMu,
dsh-single-pass-pressure-v218.QlXEhA.

## C. Tagged character stream, not whole-word quoting

FUZIX mac.h QUOTE0200 and STRIP0177, word.c nextc/word,
macro.c getch/macro, service.c trim/split and expand.c gmatch:
the high bit protects individual characters, while explicit
double-quote delimiters retain expansion state. A quoted empty
word has an explicit marker. After expansion the wildcard
matcher consumes tagged characters, trim strips the protection.
Thus mixed literal and active wildcard patterns are possible.
DSH has SIXBIT data with no spare bit, two sparse mask families
in lexical records, and two native words per argument for the
expanded wildcard mask (48 words for24 arguments). V207 rejected
whole-word quoting for loss of mixed wildcard semantics.

C1: isolate a tagged expansion/matcher representation, using
7-bit character cells (five per36-bit word) or an equivalent
stream. This can merge expansion and wildcard protection state
after expansion, while retaining canonical plain counted SIXBIT
at syscall/variable boundaries. Lexical stage still needs
separate literal-dollar vs quoted-wildcard semantics or an
explicit quote-state stream. A fully tagged 64-char expanded
word costs13 data words vs11 SIXBIT+2 mask words; short or
unquoted words can cost more. Eight-bit lexical cells cost16
words vs at most11+4 mask words; not a universal compression.
Evaluate sparse tagged fragments / inline markers rather than
blindly widen all storage. Preserve quoted-empty markers,
mixed patterns, escape ordering, alias/keyword precedence,
CASE, literal dollars and exact expansion side effects. Keep
V140/V62 representation unchanged unless a versioned new
private format is separately approved and measured.

C2: FUZIX ctype.h/ctype.c classify syntax using two byte lookup
tables. DSH could use a packed SIXBIT character-class table
or bitsets for repeated tests in lexer, expansion and validation.
For example 64 nine-bit entries occupy16 native words; include
extraction and all helper costs. DSH already has packed grammar
keyword lookup (dsh_s6.c dsh_keyword) and native packed string
routines, so measure before replacing those. FUZIX name.c
syslook shares lookup for reserved and builtin tables.
DSH can compare a native packed builtin table and shared
lookup against its existing names[]/dsh_s6_eq_text; retain
context-sensitive keyword and alias/COMMAND precedence.

### V230 tagged matcher comparison (rejected)

Private GCC-minimal V228. Isolate post-expansion pattern
matching without changing lexical masks, expanded quote masks,
counted argv or worker format. A converts each glob component
or CASE pattern into five 7-bit cells per native word, literal
SIXBIT0..63, active star/any64/65. B produces active tags128/129
on demand from borrowed SIXBIT+mask, sharing tag lookup with
has_wild. C uses the ASCII wildcard with bit128 set instead
of remapping. Literal wildcards retain original characters.
Full lexical quoting, literal dollars and expansion order
unchanged. A retains plain component scratch and adds packed
scratch. This tests matching-boundary tags, not every possible
sparse or fully integrated expansion representation.

| GCC minimal | V228 | V230-A | V230-B | V230-C |
|---|---:|---:|---:|---:|
| TEXT | 12059 | 12187 | 12069 | 12066 |
| Initial logical words | 13284 | 13412 | 13294 | 13291 |
| Reserved glob_walk frame | 93 | 107 | 93 | 93 |

DATA8/BSS221 unchanged. 64-character SIXBIT payload11 plus2
mask words equals13 tagged words (length separate in both).
Conversion, character indexing and tag helpers cost more than
the matcher saves. No speed or peak improvement demonstrated.
All three rejected for net footprint. Existing V78 independent
DP oracle and original matcher reused, including full-length
all64 character codes: each host12192 and GCC SIMH612 checks
PASS. Initial extraction missing dsh_parse.h corrected, not a
candidate defect. Prior V156 GCC96K native glob/alias/quote
31/31 each CLEAN, including former V207 failures. PS15360 A,
14336 B/C, not native high water. No full pressure, standard/
overlay, current root/tape, KCC, 32K or timing qualification.
No new verifier, production change, install or commit. V228
private baseline retained. V229/V230 two failed comparisons,
counter2/2; change direction to E2 PATH suffix reuse and
environment processing. D2 range/prefix and C2 character
classification remain independent. Evidence and versioned
testkit generator/fixture in PROJECT-STATE.MD V230.

### V234 packed character classification (accepted privately)

Private GCC-minimal V233. A combines operator ID (low4 bits),
name-start (bit4: uppercase letters/underscore) and digit
(bit5) in one counted SIXBIT record of64 class values:
11 packed payload words plus length. Use existing native
dsh_record_get and remove ASCII offset; guard input outside
SIXBIT. No new ASM. Lexer still handles multi-character
operators, quoting, escaping and word boundaries in their
original contexts. Expansion keeps first/subsequent name
rules and positional parameters. B keeps old lexer dispatch
and uses four32-position bitmap lanes for name/digit flags.

| GCC minimal | V233 | V234-A | V234-B |
|---|---:|---:|---:|
| TEXT | 12025 | 11993 | 12044 |
| Initial logical words | 13247 | 13215 | 13266 |
| Lexer TEXT | 353 | 305 | 353 |
| Expansion TEXT | 391 | 385 | 385 |
| SIXBIT C TEXT | 176 | 198 | 201 |

DATA8/BSS221 unchanged. A eliminates GCC's operator switch
jump table; net32 words saved. B costs19 extra, rejected.
Reserved lexer/expansion frames unchanged; extra accessor
call depth and execution cost not measured. Reuse V53 host
fixture with frozen actual V233 lexer/expansion, current
counted arguments and borrowed var view: both lexer266146
streams (all64^3 triples plus redirects and longer cases),
expansion63008 PASS. Both native SIMH direct129 character
values (-1..127) PASS. A prior V156 GCC96K profile/pipeline35/35,
builtin36/36, LOCAL/SOURCE35/35, glob/alias/quote31/31 CLEAN.
B not guest-qualified. PS14336 sample same as V233, not peak.
Full pressure, current root/tape, standard/overlay, KCC,
actual32K and native timing/high water open. Accept A private
V234 baseline; counter0/2. V214 production unchanged, no
install or commit. Next V223-D shared diagnostics (last open
historical idea). Testkit and evidence in PROJECT-STATE.MD.

## D. Build final argument vectors once

FUZIX service.c getarg/split/scan and expand.c makearg/addg:
generate final argument records into working storage, link
results, then build the pointer vector once. scan fills backwards
and sorts each expansion group. This avoids repeatedly moving a
published argv vector; FUZIX itself still copies some strings,
so it is not a zero-copy implementation.

DSH dsh_expand_node_argv currently expands all arguments into
a packed arena, retains per-argument quote masks, expands alias,
then dsh_glob_argv erases/inserts packed records and shifts the
index. Selected V214 spans expand_node89, alias_expand166,
glob_walk178, glob_argv85 =518 words, plus helpers/native argv
128 words. D1: append-only final argv builder; resolve the
already-expanded command/alias without shifting all payloads,
collect final glob matches and publish a single pointer vector.
Preserve existing evaluation order: do not expand original
arguments twice or move expansion after filesystem/alias
operations without equivalence proof; preserve exact current
glob ordering, unmatched patterns, expansion errors and
COMMAND/alias precedence. Investigate a compact temporary index
with offsets, reclaim once per frame. No FUZIX field splitting
or character-class wildcard feature creep.

### V225 append-only final argv comparison (rejected)

Private GCC-minimal V224 baseline. Preserve all original word
expansions before alias processing and globbing. Final and pending
arguments share one index array, growing from opposite ends; use
offsets until pointer publication. Keep the existing 24-argument
limit including pending arguments. A marks dead slots and finds
live records during deferred compaction by offset search. B uses
private high-half slot tags in counted records, clears tags on dead
records, updates tags when logical slots change and removes all
tags before publication. Both compact before growth if garbage
would cause a larger extent, and compact before dispatch. Same
plain counted records, mixed quote masks and RUN ABI at publication.

| GCC minimal | V224 | V225-A | V225-B |
|---|---:|---:|---:|
| Executor C TEXT | 7243 | 7388 | 7391 |
| Native argv TEXT | 128 | 0 | 0 |
| Total TEXT | 12117 | 12134 | 12137 |
| Initial logical words | 13342 | 13361 | 13364 |
| Reserved simple-node frame | 65 | 67 | 67 |

DATA8/BSS221 unchanged. A compaction65/store75 words, B52/81.
Header tagging removes the slot search but adds tag handling.
No guaranteed heap reserve reduction: both preserve the same
live record extents and16-word growth quantum, compacting dead
records before an otherwise necessary allocation. No measured
native timing or high water. Both candidates lose on initial
and TEXT footprint; retain V224 and native V87 argv.
The idea works functionally but does not reduce required code in
these implementations. Do not equate fewer shifts with faster
execution without measurement. Direct class-dependent final RUN
materialization (V223-B) and mark/rewind (A) remain separate ideas.

V224/A/B prior V156 GCC96K native glob/alias/quote31/31 each,
adapted boundary probes13/13 each (24 arguments accepted,25
refused after glob/alias, no partial command execution, unmatched
and mixed patterns). All6 guest runs CLEAN, PS15360 samples only.
Existing probes reused/extended, no separate verification scheme.
Full pressure, standard/overlay, actual32K, current-root/tape and
KCC not qualified. One completed comparative attempt, accepted
saving0, counter1/2. Private V224 remains baseline. Generators
daimos-dsh-append-argv-20261209-v225.py and -v225b.py, adapted
probes in testkit. Evidence in PROJECT-STATE.MD V225.
No production, installation or commit changes.

D2: FUZIX expand.c temporarily separates directory/pattern
components and uses low-level _getdirent to avoid linking
opendir/calloc/malloc. DSH already uses dsys_dirread, so this
is not a new saving. Investigate borrowing component ranges
and one shared prefix builder instead of multiple fixed
SIXBIT objects and component mask copies in recursive
dsh_glob_walk. Preserve existing matcher (do not replace
iterative matcher with recursive FUZIX gmatch) and FD cleanup.

### V233 borrowed glob ranges and shared prefix (accepted privately)

Private GCC-minimal V232. A reapplies V78 borrowed pattern
ranges and original quotation mask, eliminating copied component
and mask. B shares one mutable prefix across recursive descent;
save length at the branch, append literal ranges or matched
names, rewind and clear trailing SIXBIT bits/words before next
sibling. Native append requires canonical zero tail. C shares
one caller-local scratch object for counted path/name and
mutually exclusive dirent/stat. None of these scratch values
survives recursion; each frame keeps its FD, range and saved
prefix length. No global scratch or new heap/ABI. Preserve
matching, directory traversal order, quoting and ownership.
A includes historical V78 explicit directory-name bound;
B/C use original dirent converter.

| GCC minimal | V232 | V233-A | V233-B | V233-C |
|---|---:|---:|---:|---:|
| TEXT | 12039 | 12025 | 12021 | 12025 |
| Initial logical words | 13264 | 13250 | 13243 | 13247 |
| Reserved glob_walk frame | 93 | 79 | 55 | 14 |
| Reserved glob_argv frame | 38 | 38 | 38 | 76 |

DATA8/BSS221 unchanged. B/C gain three further linked words
beyond raw TEXT delta. For recursion depth d, the two frame
contributions are 38+93*d before and 76+14*d in C. Save41 at
depth1,120 at2,278 at4,594 at8. These are frame calculations
only, not observed peak or demonstrated maximum depth. Fixed
1024-word stack reservation unchanged. Choose C over B for
RAM-first recursive stack use, despite4 more resident words.
All A/B/C native prior V156 GCC96K glob/alias/quote31/31
CLEAN. Adapted V99 finite-directory fixture SIMH all3 PASS,
actual matcher/argv/FD and alias helpers, recursive order,
missing leaf, quoting and cleanup. Adapted fixture excludes
historical malformed dirent case; valid directory records only.
Initial fixture link missing dsh_s6_eq_text corrected. V225
limit suite V232/B/C13/13 each CLEAN. PS14336 same for all
samples; no native peak/timing claim. No new verification
framework. Full pressure, current root/tape, standard/overlay,
KCC and actual32K remain open. Accept C private V233 baseline,
net17 initial/14 TEXT words saved, counter0/2. V214 production
unchanged; no install or commit. Next C2 character classes and
shared diagnostics. Testkit and evidence in PROJECT-STATE.MD.

## E. Environment and PATH lifetimes

FUZIX name.c setname uses one assignment decoder for ordinary
assignments and imported environment. N_ENVNAM borrows the
value pointer from startup strings; name lookup is a tree.
service.c execa prepares environment once before PATH attempts,
catpath uses the working stack for each candidate.

DSH dsh_split_env (61 TEXT) builds two fixed objects and
dsh_state_init (100 TEXT including other initialization)
stores copies; ordinary assignment uses separate split logic.
Explore shared bounded raw SIXBIT split/store using u_s6_find/
u_s6_slice and existing counted store. Startup records are
writable and retained (V214). Borrowing imported variables
would need explicit owner semantics (LOCAL/UNSET/replacement/
export) and alignment conversion; all descriptor metadata
bits are already used, so do not simply mark ownership with
another flag or free borrowed data. Treat as separate experiment
only if net footprint benefits. Do not adopt FUZIX replace
(free-before-copy) or allocating binary tree lookup.

E2: DSH dsh_launch_path rebuilds RUN argv/environment/maps
on each candidate. Explore one immutable suffix and replace
path prefix in a bounded packet, including exact capacity,
different path lengths, EXEC failure and fallback, and snapshot
validity. V214 selected dsh_build_run101 + launch_path99 +
launch_external104 + make_path28 + path_value33 + candidate17
=382 TEXT words (overlaps prior V205-B attribution).
Avoid a resident environment cache that costs more RAM.
FUZIX execa can mutate its forked environment; DSH must not.

### V231 PATH packet reuse comparison (rejected)

Private GCC-minimal V228. A caches short packets only, B also
keeps wide heap packets for the duration of a synchronous PATH
search. Preserve counted path/argv/env/maps ABI. Replace path
and total length, shift suffix for changed prefix extent; rebuild
if retained capacity insufficient, reject above192 words.
STAT uses packed path so it cannot overwrite shared RUN scratch.
Release before WAIT, input or nested evaluation. Query, absolute
path and worker callers remain uncached. No permanent cache.
Retained allocation may change refusal timing under pressure;
not a general equivalence proof.

| GCC minimal | V228 | V231-A | V231-B |
|---|---:|---:|---:|
| TEXT | 12059 | 12198 | 12195 |
| Initial logical words | 13284 | 13423 | 13420 |
| Reserved launch frame | 18 | 27 | 27 |
| Reserved search frame | 34 | 43 | 43 |

DATA8/BSS221 unchanged. More resident code and deeper frames,
no measured native timing or peak benefit. Reject both.
Adapted V202/V228 host fixtures pass4225 length pairs (3847
accepted), snapshot checks and1404 path/FD/ABI comparisons
each, including terminal64-character path, RUN success and
initial allocation refusal. Host observed80/272 RUN cache
hits (A/B), not execution speed measurement. Original native
fixture omitted EXEC witness/source files,5 failures each;
retest with existing V211 setup23/23 EXEC/PATH CLEAN each.
Wide argv V226 probes14/14 CLEAN each. Prior V156 GCC96K
guest PS15360 sample both, not high water. Candidate adds two
signedness warnings; existing function-store warning remains.
Full pressure, standard/overlay, current root/tape, KCC and
32K still open. No new verifier, install or commit. Private
V228 retained, V214 production unchanged. One failed comparison,
new-direction counter1/2. Next E shared raw environment and
assignment processing. Evidence and testkit in PROJECT-STATE.MD.

### V232 shared raw environment and assignment split (accepted privately)

Private GCC-minimal V228. Startup had a separate character-wise
environment decoder. Move bounded raw range copy to dsh_s6.c and
share first-equals lookup and split with assignment/EXPORT/ALIAS.
The source end can exceed64 for startup records; destination
length <=64 and source extent bounded by caller. Environment
total <=102 including separator. A uses common C raw search,
B reuses existing22-word native u_s6_find library, C avoids
duplicate side-length checks and retains eq<len before calling
bounded range copy. Keep canonical zero padding, first separator,
empty-name store refusal, value with further equals, startup
export, OPTIND reset in normal assignment, LOCAL and allocate-
before-release ownership. No persistent borrowed startup storage,
new ASM or ABI change. Startup still independent of executor.

| GCC minimal | V228 | V232-A | V232-B | V232-C |
|---|---:|---:|---:|---:|
| TEXT | 12059 | 12052 | 12046 | 12039 |
| Initial logical words | 13284 | 13277 | 13271 | 13264 |

DATA8/BSS221 unchanged. Final executor7108 vs7185, init402
vs435, dsh_s6 176 vs108, added library22. Startup reserved frame
29 unchanged; assignment27->28, variable builtin42->43.
All three adapted V209 native SIMH descriptor/split fixtures
4356 length pairs,104 missing separators, dirty padding, multiple
equals, 102-char import, replacement/refusal and original64-slot
ownership PASS. Final C prior V156 GCC96K profile/pipeline35/35,
builtin36/36, LOCAL/SOURCE35/35, EXEC/PATH23/23 CLEAN. PS14336
same as V228 sample, no native peak/timing proof. No new verifier,
full pressure, KCC, standard/overlay, current root/tape or actual32K
qualification. Accept C private V232 baseline, net20 words saved,
counter0/2. V214 production unchanged; no install or commit.
Next D2 borrowed glob ranges/shared prefix, then independent C2
and diagnostics. Evidence and versioned testkit in PROJECT-STATE.MD.

## F. Source vs process semantics: deliberately not transferred

FUZIX xec.c execute uses fork wrappers and execflg to reuse
an already forked process; service.c await has a simple fixed
PID list; FUZIX macro.c comsubst parses in parent then executes
with pipe and fork. No equivalent native DSH fork, modern
process-group/TTY/job state, DSH LOCAL or DSH function store in
this shell. Do not drop DSH isolation, scoped cancellation,
complete status, or job control to imitate it. Direct external
capture remains a hypothesis only if current -S exported-only
environment, expansion, status and builtin semantics match.
FUZIX error.c uses longjmp after clearup and rmtemp; DSH
must retain explicit cleanup of owned FDs/processes/local frames.
FUZIX io.c copies HERE to temporary files; DSH minimal omits HERE,
standard larger HERE research already exists. No new feature.

## Selection

Prioritize B1 pull lexer/direct postfix, then C1 tagged quoting
and D1 append-only final argv; investigate A command-scoped arena
as shared infrastructure when the experiment requires it.
E raw environment split and C2 packed tables are smaller,
low-risk alternatives, not the expected breakthrough.
These are independent private experiments; compare against V214
or a later accepted baseline and do not double count overlapping
code. Keep native features, no frequent overlays, no assumed
compiler or folding gains. Reuse existing parser, profile, native
worker, argv and pressure tests. Ask whether Policy can cover
any required new verification scheme before implementing it.
The 10 KW TEXT and 12 KW peak gates remain independent.
No measured new savings, no native tests of a new candidate;
no production, toolchain, kernel, installation or commit changes.
