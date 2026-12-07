# DSH: storage techniques from small historical shells

Research baseline: DSH v24, private GCC v248. Initial minimal overlay
12531 words, rounded 13312; PS sample 14336. The last matched high-water
measurement (v23) was 15360 logical words, not 14336. This is a source
study, not a new implemented or qualified DSH version. The 12K runtime
and subsequent 8K goals, complete language limits, pinned parser and
no repeated media reads in loops/functions remain binding.

## Primary source observations

### 2.11BSD patch 431 tcsh 6.00

Source tree: https://www.retro11.de/ouxr/211bsd/usr/src/bin/tcsh/
Makefile 4.3.2 (1997-12-27), BASE plus six nonempty overlays, OV7 empty.
The link uses separate I/D (-i), -Z groups and -Y libraries. BASE includes
allocator, strings, editor initialization, glob, history, expression,
printing and several utility modules. OV1 editor actions/refresh/error/
dollar expansion; OV2 screen/directory/exec/parser; OV3 shell functions/
completion parser; OV4 lexer/main; OV5 process/evaluator/set/prompt;
OV6 shell glob/key bindings/extra functions. The grouping is not a DSH
policy. Kernel vm_text.c xalloc sets x_size to the final overlay offset,
allocates the entire text extent and reads every nonempty overlay during
initial load. Normal mapping switches do not require shell reads of an
overlay file. Shared text and separate I/D differ fundamentally from
a single-address-space PDP-6 application. Overlay address-space economy
must not be confused with physical RAM reduction.

    https://www.retro11.de/ouxr/211bsd/usr/src/sys/sys/vm_text.c
    https://www.retro11.de/ouxr/211bsd/usr/src/sys/sys/kern_exec.c
    https://www.retro11.de/ouxr/211bsd/usr/man/cat1/ld.0.html

sh.h struct command shares left/right subtree and redirection-pointer
storage through two unions. Each node type determines interpretation.
This suggests typed storage rather than C bitfields with repeated shifts.
sh.h struct whyle records loop input positions; sh.func.c repeats using
bseek; sh.lex.c bgetc on seekable input can lseek/read again, while
nonseekable input retains blocks while loops are active. Do not copy
seek/reparse loops onto tape. Translate once and retain the compact body.

Makefile uses xstr to pool literals across objects and its local mkprstr
(mkstr derivative) to externalize selected xprintf literals. mkprstr.c
keeps strings shorter than six chars; jpnerror.c mkprintf opens the
/etc/tcsh6.00strgs file, seeks, reads a 256-byte buffer, closes and formats.
Not a suitable general tape-shell diagnostic strategy. Keep critical
errors resident; first measure cross-object constant pooling and common
message fragments, then consider optional noncritical cold diagnostics.
No external catalog required for I/O, allocation or syntax failure.

The pdp11 globextend in glob.c grows the pointer vector by 100 initial
slots and 50 increments, allocating actual filename length separately.
These values optimize quadratic copying, not our 24-argument limit.
Adapt the representation, not the sizes. sh.sem.c PDP-11 paths also
free glob/argument vectors after vfork completion. DAIMOS RUN is not
vfork: borrow only data whose lifetime the RUN/worker contract proves.
ed.h halves INBUFSIZ on pdp11; config_f.h disables SHORT_STRINGS.
DSH's packed line editor/minimal feature profile already addresses these.

### FUZIX V7 Bourne shell (provided FUZIX.tar.gz)

Path FUZIX/Applications/V7/cmd/sh. mode.h defines distinct forknod,
comnod, ifnod, whnod, fornod, parnod, lstnod, swnod, regnod and ionod
structures. cmd.c allocates actual type size with getstak. stak.c
uses savstak/tdystak to mark and release temporary storage, reusing
stack-like workspace; xec.c execute brackets evaluation with marks.
The variable-size argnod carries a link and actual string tail. The
ordinary file buffer is 64 bytes, the BUILD_FSH version 256 bytes.
Makefile.common builds sh without readline and fsh with readline.
DSH already has optional editor/history/completion and packed reads;
the unexploited part is variable-length nodes/arguments and lifetime
allocation. Do not reproduce historical pointer-punning or allocator
undefined behavior. Preserve native 36-bit words and GCC ABI.

### Almquist shell (dash)

    https://github.com/herbertx/dash/tree/master/src

Read nodetypes, mknodes.c, parser.c, memalloc.c/.h, expand.c, eval.c,
main.c, mkbuiltins. nodetypes describes distinct node layouts; parser
uses stalloc(sizeof(actual structure)), not maximum union size.
memalloc.c uses linked stack blocks and marks; popstackmark frees
later blocks and restores the current block position. main and eval
use these marks at command/evaluation boundaries. Parser embeds
CTLESC, CTLVAR, CTLENDVAR, CTLQUOTEMARK and CTLBACKQ controls into
argument text; mknodes generates node-copy support. DSH can use the
same principle with sparse SIXBIT metadata, but all 64 SIXBIT codes
are meaningful: no reserved code can silently steal a literal. Do not
adopt dash syntax or its POSIX expansion behavior as new features.

### MINIX msh, BusyBox 1.13.2 port

    https://raw.githubusercontent.com/mirror/busybox/1_13_2/shell/msh.c

getcell, freearea, setarea and garbage use numbered allocation areas;
setarea promotes retained objects; freearea marks allocations in the
selected and deeper areas free; garbage coalesces. wdblock maintains
pointer capacity and actual word count. In this port SHRINKBY is
undefined, so bulk freeing is not proof of shrinking BRK. DSH should
retain its verified tail-shrink path. The historical allocator is not
proposed as a replacement; mark lifetimes and explicit promotion can
reduce ownership bookkeeping and fragmentation.

## Ranked DSH experiments (not measured savings)

1. Compact arguments and paths, first expanded argv and glob output,
   then lexer/AST storage. Keep one counted SIXBIT record of actual
   length and a compact view/index per argument; optional quote/literal
   masks only where required. Current expanded argv uses 12 words per
   argument, including eleven packed payload words. At 24 arguments
   of 1..6 chars, a one-word index plus length/payload costs 72 words
   instead of 288 (216 less before headers/masks). A 64-char argument
   needs all 12 counted words plus index; long-input costs must be
   measured, not hidden. Current 17-word token includes type/length,
   11 payload and four mask words. A short unquoted token with packed
   type/length header, one payload and one offset can cost 3 words;
   32 such records 96 instead of 544 (448 theoretical saving). Real
   input includes operators, quoted/substituted args, and alignment.
   No two-pass directory traversal; grow packed results in one pass,
   preserving order, no-match, overflow and atomic failure semantics.
   A single shared accessor/materialization boundary should avoid a
   code-size explosion. Borrow immutable source slices if safe; do not
   modify stored function bodies or ancestor argv while evaluating.

2. Type-dependent nodes, not C bitfields. Fixed seven-word node using
   union of child and redirection fields is a small control experiment;
   simple nodes have no children in current grammar, but generic walker,
   clear and emitter need type-aware behavior. Maximum immediate saving
   32 words for 16 nodes, plus 16 for 8 stored nodes, before code cost.
   Better: variable records with word-sized type/operands; e.g. unary
   two, binary three, IF four words, SIMPLE 4..6 depending on redirects.
   Use direct word offsets or a small index; include mapping overhead
   and parser access code in both overlay and resident measurements.
   For 16 nodes at average 3..4 words, 80..96 fewer payload words before
   offset table. Stored functions use exact copies. V24 bitfield trials
   show that reduced node size alone is insufficient; measure all code
   and data. A compact threaded/native bytecode is a further experiment,
   not a decision to implement a second shell language.

3. Scoped temporary arena on top of existing heap. Separate persistent
   variable/function/job/history lifetimes from command parse/expansion
   and nested execution marks. One contiguous or chunked temporary
   arena with reusable suffix and explicit promotion/copy of retained
   records. Preserve failure atomicity, SOURCE/RETURN/EXIT, nested calls,
   redirection pointers and actual BRK release. No global moving arena
   if live pointers escape. Compare allocator headers/fragmentation,
   instructions and maximum VM to v24; no speculative fixed giant arena.

4. Resident literal pool and code sharing. Audit actual p10fold/dlink
   coverage and GCC literal pools first. Group equal or suffix-compatible
   immutable literals with correct PDP-6 byte pointer relocations;
   respect mutable data, alignment and address identity. Test in toolchain
   if implemented generally; do not paper over a toolchain defect.
   Measure remaining duplicated diagnostic/keyword text before choosing
   packed SIXBIT diagnostics. No compulsory catalog reads on tape.

5. RUN staging lifetime. Current 192-word static block already shares
   path scratch and directly packs environment from compact variables.
   Investigate exact-size request or reuse of dead expansion storage,
   preferably together with experiment 1. Moving it to heap alone may
   only move the peak, or increase it; never lower 192-word RUN contract.
   Verify request ownership until syscall return and nested paths.

Acceptance: same GCC, same frozen 24 args/64 chars/32 tokens/16 nodes/
8 function nodes and other limits, all host and real-DCS regression
cases including quoted words, empty fragments, wildcards, substitutions,
function redefinition and SOURCE. Use v23 multi-manifest VM observer
for matched v24/new candidate workloads; additionally measure raw BRK
and allocation classes, worst-case SP, logical APR rounding and
kernel-side memory. No extra reads in executed loops/functions; no
assumption of physical RAM proof from a PS sample. Preserve the 1024-word
stack until a bounded worst-case result. Existing pipeline/root-I/O and
full-GCC boot blockers remain independent correctness priorities.

## Evidence and limits

The FUZIX archive was inspected directly (local extracted V7 sh tree).
Historical tcsh and dash source files and msh.c were downloaded read-only
into HOME/tmp/shell-research-v25.ZBCFK8 on the development host; the
SOURCE-SHA256-V1.txt file records the exact downloaded content. dash
master HEAD observed at 0a896bfccbefdd5e79ae8ef6061f7e17e20c03f4;
content hashes, not that moving branch name, identify the inspected
files. Some web-rendered pages were unavailable, but raw source URLs
were accessible. No comparative binary size or runtime benchmark of
reference shells was performed, no upstream code copied into DSH,
no compiler or production change. This completed source study supplies
candidate designs, not claimed accepted savings.
