# DSH executor state and cleanup

Current alias slots hold packed counted name/value pairs. Job publication uses two resident numbered slots and does not allocate heap; exact scoped cancellation and WAIT retain child ownership. The historical records below include prior layouts, job limits and cleanup experiments; current production source and DSH_DESIGN.MD define the active contract.

Current source-linked host qualification (2026-12-14): `make test-daimos-dsh-executor` in daimos-testkit runs Expand, Sparse-State and Cleanup in standard and minimal profiles (6/6 PASS). Current implementation overview: [DSH.MD](DSH.MD). Historical records preserve their measured candidate identities and evidence, not current release qualification.

## Sparse state

Historical record: DSH: sparse alias/job records and direct alias expansion (v12).

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

The fixed-capacity tables now contain pointers to live records.
Unused slots are null. Alias allocation occurs at definition,
replacement reuses the record, and UNALIAS releases it. The job
table preserves four numbered slots, process-group association,
serial ordering, status, command label and saved TTY mode.
An existing job is updated in place; a completed job releases
its record after JOBS or WAIT consumes it. Allocation failure
returns the existing store-failure result. No language or
resource limits are lowered.

The alias name lookup is shared by definition, deletion and
expansion. Expansion counts replacement words before moving
the original argument tail backwards (including quote masks).
It then fills the replacement slots directly from the owned
alias text. Empty and oversized expansions fail before modifying
the original argv. No second 24-record expansion array is used
for aliases; wildcard expansion retains its existing scratch.

### Native word costs

| Structure | v11 | v12 empty |
|---|---:|---:|
| Alias slots | 200 | 8 |
| Job slots | 68 | 4 |
| Additional alias expansion argv | 288 | 0 |

Each active alias allocates 24 payload words and each active job
16, plus two allocator header words. At full occupancy the
two tables therefore use 24 more words than the former embedded
records, before fragmentation, but avoid the old unconditional
reservation. The alias expansion scratch saving remains. The
existing heap allocator's mandatory BRK failure behavior is
unchanged; sparse records do not guarantee success under global
physical-memory exhaustion. The shell's stable slot numbers and
table-full behavior remain intact.

### Matched GCC v236 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v11 minimal monolithic | 027705 | 001454 | 14081 |
| v12 minimal monolithic | 027404 | 001054 | 13632 |
| v11 minimal overlay | 023503 | 006215 | 14304 |
| v12 minimal overlay | 023202 | 005615 | 13855 |
| v12 standard, all interactive features | 032144 | 001075 | 15025 |

Both minimal profiles save 193 image and 256 BSS words, 449
total. Standard saves 449 compared to v11. The fixed 2400-word
overlay window, startup/parser payload lengths and 2775-word
bundle size are unchanged. The packer verifies the new pair.
Initial rounded overlay extent remains 14336 words. The 12K
target is still 1567 initial logical words away, excluding heap.

### Verification

Use the same private GCC v236 compiler as v11 for matched size
comparison. No new compiler defect identified; newer private
compiler candidates and the installed compiler were not
requalified here.

Host sparse-state test covers all alias lookups, direct expansion,
quoted tail masks, empty/overflow rejection, full 24 arguments,
job allocation failure, four slots, table exhaustion, in-place
stopped-state update retaining serial/label, release and slot reuse.
PASS. Existing compact AST, startup, positional, EDCORE, history
and resource checks PASS; standard profile linked successfully.

Two real-DCS diagnostic runs using the accepted 96K KCC kernel,
GCC-v236 overlay DSH and accepted DAS V14 artifacts pass 19/19
and 39/39 probes respectively. The extended run covers all eight
alias slots, ninth-entry rejection, replacement at full capacity,
deletion and reuse, complete release, background job completion,
JOBS consumption, WAIT and reuse. D6FS CLEAN both runs. PS samples
15360 logical words, not a VM high-water measurement. No complete
FG/BG or pipeline qualification, full 115-case conformance or
physical tape-I/O trace. The prior independent pipeline root-I/O
failure is still open. No additional overlay reads are introduced
by the new state/expansion algorithms.

Tests in daimos-testkit:

    tests/host/daimos-dsh-executor.sh
    tests/validation/daimos-dsh-sparse-state-live-20261206-v12.sh

Retained evidence under HOME/tmp:

    dsh-sparse-state-v12.JKDTDg
    edcore-dsh-live-v4-kcc-off.O6lFbI
    edcore-dsh-live-v4-kcc-off.I35klC

No production install,
kernel change or commit.

## Resident cleanup

Historical record: DSH: shared cleanup and matched VM high-water observation (v23).

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

### Resident implementation

Builtin descriptor setup uses the same restore helper for both
normal completion and partial setup failure. Background group and
pipeline publication share job allocation, slot notification, full-table
diagnostic and cancellation/reaping. The cancellation helper is also
used by partial pipeline launch and source-emission failure paths.
An empty expanded argument vector must not return success to a
launch-only caller without publishing a child PID. It now returns 126
in that case; ordinary empty execution retains its previous status.
The host compiler still warns about a possible uninitialized pipeline
PID; no compiler defect is established, and the warning is not
suppressed. Full pipeline/root-I/O qualification remains open.

Private experiments with packed builtin classification and wordwise
name comparison did not deliver a net size improvement; both changes
were reverted. Their intermediate candidate and original source are
retained in the evidence directory. No new parser representation,
bytecode interpreter, limit change, allocation or overlay transition.

### Matched GCC v248 build measurements

| Profile | DXR image octal | BSS octal | Initial logical words |
|---|---:|---:|---:|
| v22 minimal monolithic | 025216 | 001002 | 12448 |
| v23 minimal monolithic | 025207 | 001002 | 12441 |
| v22 minimal overlay | 021422 | 005113 | 12653 |
| v23 minimal overlay | 021413 | 005113 | 12646 |
| v22 standard, all features | 027757 | 001023 | 13842 |
| v23 standard, all features | 027750 | 001023 | 13835 |

Seven image words saved in each profile. BSS unchanged. Parser 2120,
startup 380, window 2120 and bundle 2512 unchanged. No parser window
headroom. The shared packer verifies the final pair. Initial overlay
extent remains 13312 words. Initial deficit to 12K: 358 words.

### Matched high-water experiment

The new test-only observer extends the v11 observer to recognize
multiple matched resident manifest addresses and identities in one
private SIMH executable. The production simulator source and binaries
are unchanged. Addresses are read from the exact resident and kernel
maps; the observer reads emulated memory/registers at user instruction
boundaries. It logs every new logical VM and stack maximum, and worker
exit summaries. It does not impose a new memory limit. Both runs use
identical 33-probe expansion workloads, the accepted prebuilt 96K KCC
kernel and DAS V14 artifacts, private GCC v248 DSH and the same observer
binary. Only the DSH/bundle pair and isolated media/ports differ.

| Observed quantity | v22 | v23 |
|---|---:|---:|
| Parent initial VM | 13312 | 13312 |
| Parent PS VM sample | 14336 | 14336 |
| Parent maximum observed VM | 15360 | 15360 |
| Parent initial SP | 12319 | 12319 |
| Parent maximum observed SP | 12767 | 12767 |
| Worker maximum observed VM | 14336 | 14336 |
| Largest observed worker SP | 12790 | 12790 |
| Stack range violations | 0 | 0 |

The initial stack area begins at 12288 (initial extent minus the fixed
1024-word reserve). The parent high SP is 479 words above this boundary;
the largest observed worker SP is 502 words above it. These are sampled
SP positions, not a proof of maximum stack use for every valid script.
No stack reservation change. Four child DSH lifetimes are recorded per
run. The parent stops with the orderly system HALT, not a process-exit
summary; all rising maximum records are retained through HALT. The
observer also logs an experimental owner-extent sum for exiting workers.
It is not a validated physical residency metric (e.g. transient kernel
allocations and mapping changes); no physical-residency claim is made.

The 14K PS reading understates the observed peak by one APR page.
Both versions reach 15K, so the 12K runtime target remains at least
three 1024-word pages away for this workload. No whole-language worst
case, tape timing or performance claim. The 8K target remains open.

### Verification

Host group publication/rollback fixture checks all four job slots,
full table and failed job allocation (TERM and all expected WAITs),
normal two-descriptor setup/restore and each of its four failure points.
PASS. Existing expansion, grammar, builtin, sparse-state, compact AST,
RUN and fixed-limit host tests PASS; standard GCC link PASS.
Both matched instrumented DCS runs pass 33/33 expansion and nested
SOURCE probes; v23 also passes 10/10 uninstrumented background-group
probes. All orderly HALT, D6FS CLEAN. No new compiler or assembler fault
identified. Empty launch argv guard verified by code review; no direct
malformed-node guest probe in this stage. Full pipeline, job control,
full-GCC boot, frozen conformance, peak RAM and DTFS/TSFS acceptance
remain open. No installation, kernel change or commit.

Tests in daimos-testkit:

    tests/host/daimos-dsh-executor.sh
    tests/validation/daimos-dsh-vm-observer-20261207-v23.py
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh
    tests/validation/daimos-dsh-grammar-live-20261206-v15.sh background

Evidence under HOME/tmp:

    dsh-resident-v23.wDVTzo (candidate, private observer, pair table)
    edcore-dsh-live-v4-kcc-off.00PI34 (v22 instrumented)
    edcore-dsh-live-v4-kcc-off.2NR1CP (v23 instrumented)
    edcore-dsh-live-v4-kcc-off.xyeYcl (v23 background)

## Conformance job control

Historical record: DSH frozen-language and terminal job-control qualification (v41/v42).

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

### V41 baseline after V40 DCS correction

All 115 historical language probes were executed in order, without
fail-fast, on separate private 96K D6FS guests with matched V40 SIMH.
The chained V37 GCC shell is identical in the KCC and GCC v260 system
builds. All 120 total probes (115 language, two minimal input and
TRUE/PS/HALT) pass in each. DCS 27397 TX bytes each, no stalls/drops,
both disks CLEAN. Fresh GCC standard-111 (editor, history, completion)
monolithic shell is 13998 initial words, identical to the V37 reference.
All 127 probes pass, 27746 TX bytes, zero stalls/drops, CLEAN.

The standard-101 default-history-off control passes all 115 language
probes and HALT but fails the inapplicable history recall assertion
(126/127). Manual postflight CLEAN. Two preliminary standard setup
attempts failed before boot (wrong d6block executable name and missing
DSHCOMP in the minimal fixture). Use a full standard build and
explicitly request DSH_ENABLE_HISTORY=1 for the history test.

Both V41 minimal systems pass 18/18 FG helper probes, including 13
additional probes for single and two-stage stopped jobs, raw and cooked
mode restoration, repeated stops, reclamation and shell recovery.
The test uses the existing daimos-dsh-foreground-v1.c KCC-built helper.
Both disks CLEAN, zero DCS stalls/drops.

### V42 defects and correction

Independent real-terminal tests send literal Ctrl-C/Ctrl-Z bytes,
not synthetic process events. V41 passes raw input cancellation and
foreground CAT Ctrl-Z stop on both systems, but subsequent FG consumes
the first character and returns to the shell before completing a line.
A separate control creates stopped CAT and HEAD jobs, then default FG
returns immediately instead of letting HEAD read a line. Both defects
reproduce on both system compilers. The self-stopping helper alone
does not detect them.

The kernel TTY mode change retires the canonical line extent on
switching to RAW. A stopped bulk reader resumes inside its hardware
loop. Previously tty_s6_read_check treated an absent base as ordinary
not-ready state and read the next character without allocating the
required buffer. V42 branches to existing foreground/mode validation
and line allocation if the base is absent, then rejoins the ready
check. Initial successful allocation also goes directly to that check
instead of rereading the base. The canonical input helper re-ensures
a missing line base in the authorized sleepable reader, so a mode
reset during a device-blocked read is also handled. No new line cache,
pin or retained extent. Allocation refusal and noncanonical input
remain errors. Mode changes still discard partial cooked input.

FG now selects COOKED if the job record has no saved foreground mode.
Saved RAW or COOKED modes remain authoritative. Mode is set while DSH
still owns the TTY, before foreground pgrp handoff and CONT. The old
HEAD control inherited shell RAW and its S6REC read was rejected.

### V42 acceptance and RAM

Rebuild 96K system profiles and the chained minimal shell with matched
GCC v260. Verify both overlay windows. All 115 probes pass again:

| System | Shell | Total probes | PS logical VM |
|---|---|---:|---:|
| KCC | chained minimal GCC | 120/120 | 14336 |
| GCC v260 | chained minimal GCC | 120/120 | 14336 |
| GCC v260 | monolithic standard-111 GCC | 127/127 | 15360 |

All three orderly HALTs, D6FS CLEAN, zero DCS stalls/drops; TX counts
identical to V41. Both minimal systems pass all 18 helper probes again.
The real-terminal test on fresh copies of each V42 minimal guest and
the standard-111 guest passes raw Ctrl-C cancel, CAT Ctrl-Z stop,
FG resumed input, foreground Ctrl-C nonzero exit/reclamation, most-
recent default FG with the older CAT retained, and clean HALT. The
strengthened exact recency/cancellation oracle also passes replay
of the two minimal transcripts and fresh standard execution.

KCORE image 025267 -> 025272 (KCC), 024776 -> 025001 (GCC), +3 words
each. TTY object TEXT 167 -> 168, no BSS change. DSH minimal image
022011/BSS 004460 unchanged (12617 initial logical words including
origin and stack); standard initial 13998 unchanged. Chained bundle
byte-identical to V37. No extra permanent allocation or new compiler
defect. PS is not a high-water measurement. The V37 matched 14K peak
remains historical; the 12K and 8K goals are open. Physical Type 630,
multiline contention, separately induced external stop inside blocked
driver, all pressure/DTFS/TSFS cases and broad compiler deployment
remain unqualified. Four job slots and single default BG are covered
by the 115 suite; separate multi-job default BG remains open.

### Testkit and evidence

New testkit files:

    probes/daimos-dsh-fg-tty-20261207-v41.txt
    tests/validation/daimos-dsh-terminal-jobs-20261207-v41.py

The latter consumes a clean EDCORE run's boot.ini, clones its writable
media, uses the supplied private SIMH, captures actual TCP input/output,
and checks guest HALT and disk consistency. Its signal/recency modes
isolate independent failures. No guest register or kernel injection.

Evidence root HOME/tmp/dsh-conformance-v41.QDJhAs. V42 shell hashes:

    DXR      a9628e541f765dc996af9149ae1d06acaec175b59037b1a7257b7f5f7d56755a
    block    49e13060c00b75f99b367025b1c37ca68573504930e1699a2c6cb2964c34ef41
    DSHOVL02 52564c27d05d702e6d06289ebf39c66b1bb6620424bace28f5071d69d59f39ba
    standard cd439379667f8aef4b34d3451e704621d057fa1507ae9fed737dce7725b0bc79

Retained HOME/tmp guest directories:

    edcore-dsh-live-v4-kcc-off.hkYLbW (V41 language)
    edcore-dsh-live-v4-gcc-off.urLbon (V41 language)
    edcore-dsh-live-v4-gcc-on.gmBm0q (V41 standard-101 mismatch)
    edcore-dsh-live-v4-gcc-on.6Uucwa (V41 standard-111)
    edcore-dsh-live-v4-kcc-off.Umylss (V41 FG helper)
    edcore-dsh-live-v4-gcc-off.Of7FTI (V41 FG helper)
    edcore-dsh-live-v4-kcc-off.6Q7qMs (V42 FG helper)
    edcore-dsh-live-v4-gcc-off.bySZVn (V42 FG helper)
    edcore-dsh-live-v4-kcc-off.dZCHUx (V42 language)
    edcore-dsh-live-v4-gcc-off.otenc4 (V42 language)
    edcore-dsh-live-v4-gcc-on.EIsDnl (V42 standard-111)

Independent terminal-kcc-v41/terminal-gcc-v41 and recency-kcc-v41/
recency-gcc-v41 failed copies and successful terminal-kcc-v42,
terminal-gcc-v42 and terminal-standard-v42 reside under the evidence
root. Fixed simulator is the V40 private build. No install or commit.

## Alias pair compaction

Historical record: DSH packed alias pairs and shared assignments (V98).

Private V97-derived minimal candidate. Exact V94 executor control
object reproduced before replacement. C-only changes reuse existing
qualified native SIXBIT and record routines; no new handwritten ASM,
resource limits, kernel ABI, stack reserve or production integration.

### Representation

The existing eight stable alias pointer slots retain their layout.
Each occupied slot now reserves a fixed 14-word pair of consecutive
plain counted name/value records. NAME=VALUE admits at most 64 chars,
so nonempty name plus value is at most 63 chars. The sum of the two
rounded payload word counts is at most 12; the two headers make 14.
Allocation does not depend on the current split. Replacement writes
the pair in place without allocating, including when all slots are
occupied or the allocator refuses a new request. Preserve listing
order, absent-name UNALIAS success and full-table failure. Native
record equality reads only significant words of bounded plain input;
no full fixed structure member is accessed through a short record.
ALIAS listing uses the existing counted output primitive. Expansion
uses the stored value record directly and preserves the ALIAS command
exception, nonrecursive behavior, whitespace splitting, quote mask
movement and subsequent globbing. Bare assignment and SET/EXPORT
share the split-and-store path, preserving status and pipeline rules.

| Private minimal | V97 | V98 |
|---|---:|---:|
| Executor TEXT | 4972 | 4969 |
| Executor DATA/BSS | 7/7 | 7/7 |
| Resident image octal | 016755 | 016752 |
| Resident BSS octal | 003403 | 003403 |
| Parser window | 1578 | 1578 |
| Initial VM words | 10496 | 10493 |
| Alias reserved payload words | 24 | 14 |
| Eight alias extents incl. V97 live headers | 200 | 120 |

Initial -3, remaining253 to10240. Dynamic request -10 per alias;
-80 for eight exact extents, before any absorbed free-list residuals.
This is a reserved extent calculation and verified allocation request,
not a measured reduction in whole-shell peak or rounded VM pages.
Single assignment record, prefix comparison, split helper, shared slot
search and other pair trials were larger. Fixed combined capacity
avoids replacement failures introduced by exact-size reallocating pairs.

### Qualification

Actual old/new ALIAS/UNALIAS cases extracted into guarded allocation
fixture. GCC/KCC SIMH exhaustive 2016 name/value length partitions per
version, same-slot replacement with all new allocations denied, exact
listed text/length/CRLF, guard words, all eight slots, ninth rejection,
failed new allocation, reuse and complete release. First exhaustive
AAP reference attempt timed out (WALL_TIMEOUT); no semantic failure
established. Versioned v98b harness runs the same full matrix on SIMH
and 85 selected length partitions on AAP plus full-table/refusal cases.
All eight old/new GCC/KCC SIMH/AAP runs PASS. AAP whole-fixture counts
GCC679640->685654 (+0.885%), KCC962474->970718 (+0.857%). Includes
fixture guard traversal (more guard words for the smaller extent),
not pure alias execution or whole-shell speed. Accepted small measured
fixture cost for dynamic reduction; matched full-shell timing open.

Full170/170 each on V91 GCC/KCC kernels, 340/340 total including
10 new alias probes, 11 retained V69 probes and 149 V93 suite probes.
CLEAN and orderly HALT, observed PS12288 words (not a high-water bound).
Both complete overlay pairs validated; all four hashes reproduced.
No production install/commit. Compact integration, standard/tape,
pressure/high-water and native KCC compact shell remain open.

Normal DXR 07711d9c567071cef4dbb1d6369cd11f7f6b7535f05b1288e5aa7017ae630091
Normal bundle c1771d29f654a3d776d2a784948f9e64c4c892085e72203e3bead0b2968af718
STRIP DXR 8b3f2079fae4129d0a708632789f1c762b496042515a1d9cc91a2b73cda851b3
STRIP bundle d93eafceff9968e60e4e96b638e3d463fbba021fae041257b4ceff050962be74

Testkit probes/daimos-dsh-alias-20261208-v98.txt,
tests/experiments/daimos-dsh-executor-20261208-v98.c,
daimos-dsh-alias-link-20261208-v98.py,
daimos-dsh-alias-bound-20261208-v98.c/.sh and v98b.c/.sh,
dsh-v98-replay-20261208. Evidence HOME/tmp/dsh-alias-v98.hWq1D2,
dsh-alias-link-v98.z_sd81ua,dlink-strip-dsh-v76.07cyuk0l,
dsh-alias-bound-v98.atCyDd (initial timeout),
dsh-alias-bound-v98b.i3bASG,dsh-v98-replay._gwkw1_s,
dlink-strip-dsh-v76._81f1vyt,edcore-dsh-live-v4-gcc-off.9lfTHT,
kcc-off.wxIb1k. Regular DSH struct and source unchanged; integrate
opaque pair representation with proper types in production.

### V200 production integration (2026-12-09)

Packed alias pairs are integrated into the regular DSH source. See
DSH.MD V200 for actual production sizes and native qualification.
The earlier private-candidate sizes remain historical.

## Bounded compares job dpb

Historical record: DSH bounded comparisons and native job fields V336/V337.

Private V334 continuation, target 10240 image words. V336 uses signed
comparisons only on established nonnegative small domains: expanded
argv count <=24, proposed alias count <=56, arena top <=360 and
allocation <=24, admitted alias and wildcard lengths <=64, and
GETOPTS index initially 1..25 with bounded positional count.
Untrusted worker admission comparisons are unchanged.

| Variant | Image words |
| --- | ---: |
| V334 | 10540 |
| V336 argv | 10525 |
| V336 alias | 10523 |
| V336 getopts | 10536 |
| V336 glob | 10531 |
| V336 combined | 10495 |
| V337 combined | 10485 |

V336 changes only C. V337 deposits the status (8 bits), state (2)
and tty mode (4) fields of job->meta with GCC native extended asm.
The exact read/write memory operand and cc clobber are declared;
POINT addresses are compiler-generated, not hardcoded struct offsets.
KCC and portable builds retain the original mask/shift C operations.
Each setter becomes DPB/POPJ, with literal cost included in linked
size. No general bitfield lowering or new Policy verifier.

Exact setter extraction fixture: five old-word patterns, 512 new
values (including high-bit values), three updates each =7680
per native run. GCC Os/O2 and KCC on SIMH/AAP, six runs PASS.
Whole executor KCC TEXT V3348542 -> V3368508 -> V3378508,
DATA5 BSS18 unchanged; compile and assemble only. The minimal
profile remains GCC-only.

V336 combined12 probes PASS, BRK/VM12288/live0/SP12245.
Profile34 PASS then bg-source-wait-01 timeout, complete command
echoed, attribution unresolved; BRK/VM12288/live0/SP12005.
V337 combined12 and profile56 PASS, BRK/VM12288/live0,
SP12245/12005 respectively. No invalid
heap or stack-range diagnostics in these measured runs.
V337 image10485/TEXT9406/BSS763/reserve547/reclaimed1073/
initial12288. Exact DXR replay SHA256
a30fa67b8d23fe0eb2229e268fdfa49440ae22c7db81c9862cdd1220e4edc280.
Remaining245 words to10KW. Stack margin43 observed only.
No new limits, kernel, compiler, installation or merge.

Full stack depth, swap, post-init DATA reachability, allocation
refusal, intermittent WAIT/DCS stalls, full KCC and standard-111
remain unqualified. Research daimos-tools/research/p10super-v336-v337/.
Testkit tests/experiments/daimos-dsh-job-fields-20261211-v337.sh.
