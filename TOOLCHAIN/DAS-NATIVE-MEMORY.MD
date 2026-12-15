# DAS native memory and implementation optimization

The objective is to minimize resident RAM, then execution cost, while preserving assembler semantics. The authoritative current implementation is in the DAS repository; see `das/DAS.SIXMD` for current limits and [DAS-OVERLAYS.MD](DAS-OVERLAYS.MD) for overlay design.

The following chronological records retain the measured sizes, rejected alternatives, correctness blockers and qualification of historical candidates. Old symbols, installation commands and format names refer to those candidates, not current interfaces.

## Phase live storage reuse

Historical record: DAS V6: phase-live storage reuse.

2026-12-06. First completed P2.1 experiment following the historical
MIDAS storage-lifetime findings. Scope: native PDP-6 SIMH/D6FS.
V5 remains the frozen semantic and memory reference.

### Design

The fixed window is 10400 words. Eight include paths require
206 words at four native characters per word; reserve 208 words
at the end of the window. The main input path is in the resident
job. Layout (payload 0) and its cold leaf (payload 4) are limited
to 10192 TEXT words, so reloading either cannot overwrite live
include paths. All stage compilations receive the same window and
tail constants. The packer applies explicit per-payload live-tail
limits in both build and final verification. The build directory
name encodes window and tail. The trusted resident manifest
continues to bind exact payload lengths and checksums; loader
behavior and DOVL01 format are unchanged. Later overlays may
overwrite the tail after layout returns.

The 400-word expansion-frame array is combined with the 64-word
output queue in a union; output begins only after layout returns
and all child calls unwind. Neither the repetition/IR packed
record buffer nor the phase-line/literal buffer aliases pending
output. No source-language limit is changed.

### Linked sizes (decimal words)

| Component | V5 | V6 |
| --- | ---: | ---: |
| Linked resident image | 2476 | 2476 |
| BSS incl. overlay window | 11775 | 11479 |
| Window | 10400 | 10400 |
| Reserved stack | 1024 | 1024 |
| Origin | 16 | 16 |
| Logical extent | 15291 | 14995 |
| Rounded user allocation | 15360 | 15360 |
| Directly owned peak | 15688 | 15688 |

BSS shrinks 296: old include paths 232, output queue 64.
Layout TEXT 10105 (-6); prepare 1905, emit 10379, finish 8562,
cold 10004, setup 1134. Layout has 87 words before its protected
tail, cold has 188. Window base 005564 octal; bundle 42117 words.
All six payloads remain TEXT-only. The first 1K allocation
reduction still needs 659 logical words. No measured physical
allocation reduction or speedup is claimed.

### Qualification

Plain SIMH stress 63/63 including combined eight INCLUDE,
eight REPT and eight macro levels, eight iterators, reader
resumption, concurrent jobs and controlled errors. Instrumented
SIMH installed command 28/28, 14 observed process exits:
15360 VM, 15688 direct owned peak, max stack 778/1024, bad=0.
Test-only poison variant overwrites both dead regions after
successful layout and before preparation. All 28 installed
command regression probes pass. Two packer verification
negatives reject a 500-word protected tail for payload 0 or 4.
The candidate and final regular native build are byte-identical.
Host executable is byte-identical to V5
(SHA256 5b374c140a4173684d798d829660fc451bc18625a33f6a6a26a15197b9e913ac).
No new full host, TSFS/DTFS, MEMFS, or other simulator qualification.

Kernel basis: clean DAIMOS 5ddb81d3 with the previously qualified
D6FS packaging changes; concurrent DAIMOS/DSH work is not included.
First experiment build failed because Makefile became the first
compiler input; corrected prerequisite order before successful
build. No compiler defect established. No installation in the
shared toolchain prefix and no git commit.

### Evidence

/home/theseus/tmp/das-lifetime-20261206-v1.t8mnKT
stress-v1/guest-v1/run/results.tsv
regression-v1/guest-v1/run/results.tsv
poison-regression-v1/guest-v1/run/results.tsv
tail-negative-0.log, tail-negative-4.log
final-build-v6.log
Testkit: tests/validation/das-lifetime-20261206-v1
Final SHA256:
- das.c: 796d1bae58a0583284db22545204e2a670e3ba21d882f47e46d7464c1ea822cf
- das_overlay_pack_v1.py: 0e14c19bc5a466c401ae1d793cee9a2dd9a97fa5ac0dfb588d3a43549d51c56a
- das.dxr: 0c632d5d2775a7b2e64e68df55901b0a26f4de67d19768b646a60d30fa542c32
- DOVL01: 09591934ad8560b4d89b6b8a057abcfc713949973a0c86d4a982f14a70461626

## Compact expansion frames and packed record reuse

Historical record: DAS V7: compact expansion frames and packed record reuse.

2026-12-06. P2.1, native PDP-6 SIMH/D6FS. V5 remains the frozen
semantic reference; V6 is the immediate size baseline.

### Design and bounds

Frame header kind (3 bits), four depth fields (4 bits each),
conditional depth (5 bits) and reset flag (1 bit) fit in one
36-bit word. Parser and push bounds are unchanged (8 include,
8 macro, 8 repetition, 18 condition levels). Full-width body
positions, reader state and spill offsets remain unchanged.
KCC generates LDB/DPB accesses; native frame array shrinks
from 400 to 250 words (25 x 10). The output queue continues
to reuse dead layout-frame storage only after layout returns.

The protected overlay tail grows from 208 to 272 words.
Eight paths have word-aligned 26-word rows (104 chars storage,
original 102-character path limit plus NUL unchanged);
64 more words hold the include work buffer. Explicit word-index
addressing reduces generated path code. All stages receive
common window/tail constants. Packer build and verify retain
the layout/cold live-tail bounds.

The 65-word repetition/IR packed buffer is shared with the
64-word phase-line/literal read buffer in staged native DAS.
These uses synchronously encode/write or read/unpack.
The decoded text and output queue remain separate.
Host and legacy reference implementations are not modified.

### Measured linked size (decimal words)

| Component | V5 | V6 | V7 |
| --- | ---: | ---: | ---: |
| Image | 2476 | 2476 | 2476 |
| BSS incl. window | 11775 | 11479 | 11201 |
| Window | 10400 | 10400 | 10400 |
| Stack | 1024 | 1024 | 1024 |
| Origin | 16 | 16 | 16 |
| Logical extent | 15291 | 14995 | 14717 |
| Rounded user allocation | 15360 | 15360 | 15360 |
| Direct owned peak | 15688 | 15688 | 15688 |

V7 BSS reduction: 150 frame words + 64 include-work words
+ 64 packed buffer words = 278. Total -574 vs V5. No rounded
physical allocation reduction yet; need another 381 words.
Layout TEXT 10120, prepare 1905, emit 10379, finish 8562,
cold 10004, setup 1134. Layout/cold bound 10128, margins 8/124.
All overlays TEXT-only. Window base 005336 octal, DOVL01
42132 words, identity 402555313622 octal.

The first candidate exceeded the new layout tail bound by
10 words (10138 > 10128); merely aligning array rows did not
change KCC's emitted code. Explicit word-index addressing
reduced layout to 10120. No gate was relaxed.

### SIMH/D6FS qualification

- Plain stress 63/63: combined maximum nesting, iterators,
  reader resumption, parallel jobs, depth failures and cleanup.
- Instrumented installed command regression 28/28.
- Additional instrumented packed-record mixed test 9/9:
  macro/REPT/IRP in include, long literal, 80 ordinary loads
  crossing the 64-word output queue, exact DXR and DOBJ.
- 18 observed process exits across final observed suites;
  VM 15360, directly owned peak 15688, max stack 778/1024,
  no bad observation. Final regular native pair exactly
  matches tested V7 bytes.

The initial mixed test failed both word comparisons against
the older installed host DAS/DAS2. Extracted output showed only
one different word in each file: SIXBIT /DAS/ was correctly
444163000000 in V7, incorrectly 444163000013 in the old oracle.
V6 native reproduced the exact V7 files. A rebuilt matched host
pair independently assembling manually expanded source matched
both V6 and V7 byte for byte. Historical c48ba8e sixbit_ascii
indexed all six characters beyond the first NUL; 8b6bd4c already
contains the corrected routine. The installed host tools were
not replaced because of concurrent toolchain work. Testkit
now requires a frozen matching host pair and checks SIXBIT
padding independently. This was an oracle failure, not a V7
regression. No new speedup is claimed.

Clean DAIMOS 5ddb81d3 with previous packaging changes; concurrent
DSH changes not qualified here. No KCORE changes, commit or
shared-prefix installation. No TSFS/DTFS tests.

### Evidence

/home/theseus/tmp/das-compact-20261206-v1.72WLvx
stress-v1/guest-v1/run/results.tsv
regression-v1/guest-v1/run/results.tsv
packed-v2/guest-v1/run/results.tsv
packed-v1 and packed-baseline-v1 retain the old-oracle failures.
actual-v6, actual-v7, fresh-host word files preserve the comparisons.
host-oracle-pair-v1 contains the matching host tools.
final-build-v7.log and final-native-v7 contain the published pair.
Testkit: tests/validation/das-compact-20261206-v1.
Named-region inventories: layout-regions-v1, emit-regions-v1,
cold-regions-v1 (static spans, not dynamic cost).
SHA256:
das.c: 0b662c79f05c12ee501b5b4c85ffd01424f0ec2e18dfcc9fc0cddaf0fe9be450
Makefile: 3dda3a8083d69675dc98f96f9ddee247bf83dbb797e244821d8ecd80a1ab60d0
das.dxr: 0fcdb5aee2217bf3b8afc91695e03b5ba9a8d4047f6a63bc4065cd248f2febe7
DOVL01: 4b8a56615ac023aec2dbd2f6a0e3efa7b11c98fdf1f0f8674b6804e089714b42

## Fused macro preparation

Historical record: DAS V9: fused macro preparation and materialization.

2026-12-06. Native PDP-6, SIMH/D6FS only. V8 DOVL02 baseline.
No change to the bundle format or loader.

The native layout previously called cold operation 7 to validate
and retain macro invocation arguments, then operation 8 to
materialize the body. Each call evicted and restored layout.
V9 combines them in operation 7; operation 8 is no longer
dispatched. Layout retains name lookup, depth and recursion
checking. Invalid depth/recursion now fails before preparation;
valid argument checking, source serial, label extraction,
materialization, label emission and frame push order retained.
Pointers passed across the child call refer only to resident data,
protected layout tail or parent stack. No additional cache.
Host and legacy reference paths retain their old implementation.

### Size

V8 image 2483, BSS 11201, stack 1024, origin 16:
14724 logical words. V9 same. Window 10400, tail 272.
V8 layout 10120, V9 10063 (-57); V8 cold 10004, V9
10020 (+16). Emit 10379 still limits window; other payloads
unchanged. Bundle 42132 -> 42091 words. No actual RAM
allocation reduction. VM 15360 + U-area 328 = 15688 direct
owned words. Need 388 more logical words for 14336 VM.

### Actual overlay I/O

Private SIMH observer extends the V8 instruction-boundary
observer with operation IDs at the resident cold-call entry.
Both installed images built from exact frozen sources, kernel
maps identical to clean 5ddb81d3 plus packaging changes.
No guest-side counters or added resident storage.

| Metric, six paired workloads | V8 | V9 |
| --- | ---: | ---: |
| Cold calls | 94 | 79 |
| Payload loads | 218 | 188 |
| Seek calls | 200 | 170 |
| Backward seeks | 100 | 85 |
| Backward logical word distance | 4021597 | 3403661 |
| Read calls | 16702 | 14209 |
| Words read | 2086965 | 1781803 |
| User instruction boundaries | 49003827 | 44960372 |

Six observed exits per version. V8 max stack 778, V9 777/1024.
No bad observation, direct peak 15688 in every observed exit.
Both trace suites 13/13, exact DXR/DOBJ outputs. MACROS loads
39 -> 33, words 374368 -> 313341. PACKMIX (each DXR/DOBJ)
loads 69 -> 57, words 676348 -> 554433. SETMIX loads unchanged
31, words 295653 -> 295462. SIMPLE/PUBLIC each five loads,
two initial seeks. All old operation 8 calls disappear, exactly
two fewer payload loads per removed call. Other operation
counts unchanged. This measures file-level I/O and user
instruction boundaries, not physical tape movement or elapsed
speedup.

### Remaining work

IRP next (op 1): 20 calls, iterator substitution (9): 15,
fused macro (7): 15, literal canonicalization (10): 7.
Preparse bounded IRP/IRPC value lists once into scratch records,
consume sequentially in layout, preserving empty values,
quotes, nested delimiters and iteration/source-order behavior.
Then examine substitution and SET/literal paths. First separate
literal fast path experiment conservatively checks for any
possible name-start byte. Idea avoids canonicalization only
when no SET replacement can exist; preserve short output cap
behavior for canonicalizable expressions. Packer rejects emit
10406 vs 10400 (six words over). No gate relaxation or production
merge of this experiment; revisit with compact implementation.
No extra RAM cache and no TSFS/DTFS test.

Initial plain stress parallel probe exceeded 120 s during
concurrent GCC/SIMH activity. Fresh repeat uses 300 s host
probe timeout, with unchanged guest checks. Do not equate
host timeout with a target correctness bug. Old failure retained.

Final plain stress 63/63 PASS, including concurrent jobs and exact
outputs, 8+8+8 combined nesting, reader resumption, iteration,
depth failures and cleanup. Final regular native pair byte-identical
to tested candidate. Host das binary identical to V8.
No new full host or other filesystem tests. No shared prefix
installation, KCORE changes or commits. Concurrent current DSH/GCC
work not included in the clean-kernel qualification.

### Evidence

/home/theseus/tmp/das-batch-20261206-v1.FepYhI
io-comparison-v1.tsv, trace-v8 and trace-v9 guest logs/results,
stress-v2/guest-v1/run/results.tsv, stress-v1 timeout evidence,
build-v2.log literal fast path rejection, final-build-v9.log.
Testkit: tests/validation/das-batch-20261206-v1 (observer and
measurement script); reuse das-stream-20261206-v1 guest runners.
SHA256:
das.c: 22419da9e954a7f056d188742a99500f66d7d439b0dc7a582957760d1fb1d7b2
Makefile: fdd8f1a5100a8785a4c17820d3ab7db108ae5bea24c324a96e4be07e1c93b3c8
das.dxr: d7732c6c5d274fcf2e9257125f1f55726edafd39e504ad9271d266577c44f035
DOVL02: 709c7a043e1498896fd91eeca4380872da5592cdd096a3ad547fa681b3172042

## Prepared iterator values

Historical record: DAS V10 prepared iterator values.

2026-12-06. Native PDP-6, SIMH/D6FS. Based on V9. The cold
iterator spec routine parses the bounded list directly in the
parent work buffer, emits contiguous existing repetition records,
and returns exclusive start/end offsets. Layout validates each
record header and advances by its encoded length. The existing
IRP/IRPC list parsers are retained; host behavior unchanged.
Remove per-value/end child transitions and three full-width
parser-state fields per frame. Offsets remain full width.
Invalid lists may be detected earlier; controlled cleanup
retained. No resident list cache. First experiment copied and
reread a raw list; final implementation parses directly.

Image 2483, BSS 11126 (75 fewer), stack 1024, origin 16:
14649 logical. Rounded VM 15360, U-area 328, direct peak 15688.
313 logical words to next allocation boundary. Layout 10015,
cold 10001, emit 10379, window 10400, protected tail 272.
DOVL02 42024 words. No rounded RAM reduction yet.
V10 high-water 775/1024 across six observed exits, bad=0.

Six paired workloads V9 -> V10: cold 79 -> 59, loads 188 -> 148,
seeks 170 -> 130, backward 85 -> 65, read calls 14209 -> 11009,
words 1781803 -> 1376078, instruction boundaries 44960372 ->
39560561. All other cold operation counts unchanged. Actual
SIMH file-level measurements, not elapsed time or tape motion.

V10 trace 13/13, maximum-depth/parallel stress 63/63,
new iterator edge tests 11/11; V9 edge also 11/11. Empty fields,
trailing commas, quotes, nested delimiters, bracket literals,
IRPC whitespace and nested same-name iterators compared to
manually expanded source assembled with fresh matched host tools.
Three invalid lists and cleanup checks pass. Final native pair
byte-identical to candidate. No TSFS/DTFS test, kernel changes,
shared-prefix install or commit. Stable clean DAIMOS plus prior
packaging; concurrent GCC/DSH work not qualified. Stack reduction
is separate from V10 qualification.

Evidence: /home/theseus/tmp/das-iter-batch-20261206-v1.dR4I04
io-comparison-v1.tsv, trace-v10, stress-v1, edge-v9, edge-v10,
final-build-v10.log, final-native-v10. Testkit:
tests/validation/das-iter-batch-20261206-v1.
SHA256:
das.c: ffc95552538cda4c6e1fbd4a3d81980a2b346b37a897db7e448f3fd0bd5e4a26
Makefile: 3a35ee8f07b33d2a272159f311aa0a6c7f14504495db2696f4dd55506a588bd7
das.dxr: b4200e9c630efe10f58bcc5bad7fa9bd481658fdfdb89bc77527deb8c2bac232
DOVL02: 0cc8a02304c7e0d6abfbaae0ed755f10cbb9c4df5c57c7a4b74ccbb4b5ffe386

## Stack lifetime reduction

Historical record: DAS V11 stack lifetime reduction.

2026-12-06. Native SIMH/D6FS, V10 reference. User requests
investigation of 768-word per-image stack, around 640 to 704
actual high-water acceptable with validated headroom.

### Implementation and measurements

add_lit_text shares the existing 65-word packed record buffer
only after canonicalization and the complete lookup scan.
Synchronous append finishes before literal_image_words or
another parser call. Output queue remains separate. Literal
canonicalization reuses a token name as replacement text after
lookup, and SET snapshot result overwrites the consumed input
symbol. set_snapshot_lookup's 18-bit bounded generation needs
at most six decimal digits plus seven-character prefix and NUL;
16-character native buffer. Host/legacy code paths retained.
KCC frame allocations (excluding caller/return bookkeeping)
add_lit_text 132 -> 68, literal_canonicalize 95 -> 57,
set_snapshot_lookup 17 -> 5 words. V11 overlay TEXT layout
9997, prepare 1905, emit 10359, finish 8542, cold 9981,
setup 1134. Window 10368 (-32), tail 272; bundle 41946.
Image 2483 + BSS 11094 + stack 1024 + origin 16 = 14617.
Rounded user VM 15360 + U-area 328 = direct peak 15688.
No physical allocation reduction yet; another 281 logical
words required with current stack. Hypothetical 768 reservation
would leave 14361, only 25 above 14336 VM boundary.

### Qualification

Observed SIMH/D6FS stress 63/63 (26 process exits, max stack
643), installed regression 21/21 (10 exits, max 772).
All 36 exits peak 15688, bad=0. SETMIX and SETTEXT each
673 words, but FORWARD DOBJ still 772. The preliminary
673 maximum covered only part of the regression, not the
complete workload set. Parallel output and combined maximum
expansion depth pass. Final native pair exactly matches tested
candidate; host DAS binary SHA256 unchanged
5b374c140a4173684d798d829660fc451bc18625a33f6a6a26a15197b9e913ac.
No claim of a proven 768 stack bound.

### New expression correctness blocker

Separate source fixture tests (all within existing line limit):
V11 4/18 probes pass (four parentheses and sixteen unary
minus signs); 14/18 fail for eight or more parentheses or
64/200 unary signs. V10 unmodified reference at eight
parentheses also fails: read-only SIMH observer reports SP
15380, outside VM 15360, bad=1. This is inherited recursion
overflow, not caused by V11's buffer reuse. Do not reduce
supported source limits or hide the failing evidence.
No global change to EXEC's 1024-word stack reservation.
Per-image sizing requires compatible admission, startup and
swap semantics; no ABI/KCORE change made.

V12 isolated expression prototype replaces recursion with
variable-size explicit pending frames: one word per group,
two words per binary op (full value plus packed provenance),
unary chains composed as affine transforms. First build
fails protected-tail gate: layout 10426 vs allowed 10096,
emit 10788. Experimental window 10800 fits same hard 15360
user extent (logical 15049), no physical increase. Prototype
not accepted as V11 production; correctness and size still
need qualification. KCC generated VLA assembly in standalone
probe; target parser tests needed before claiming support.

Stable clean DAIMOS plus prior packaging; current GCC/DSH
work not qualified. No TSFS/DTFS tests, shared prefix install
or commit.

### Evidence

/home/theseus/tmp/das-stack-20261206-v1.tuIWyp
stress-v1, regression-v1: guest-v1/run/results.tsv and simh.log
expression-v10, expression-v11: retained failure evidence
build-v3.log: V12 initial size gate rejection
build-v4: isolated V12 larger window
final-build-v11.log and final-native-v11: exact published pair
Testkit tests/validation/das-stack-20261206-v1.
SHA256:
das.c: 0b3ea6ee14a8680d46f99473a12cd4764e6fa272c0d69fc7aee655022aa68414
Makefile: 072d443afcb97126f9d7bb2062bd4513b1441b55aa97f150ee645d3901391560
das.dxr: 19974b509c6949109cac6ac587c6b29de2f73f9b9825a74710a42437e3d1dcd6
DOVL02: 31e75529a307ddc24e3447ce3b17bf193b9e4b9241665da15e7fc16001b456b8

## Nonrecursive expression parser

Historical record: DAS V12 nonrecursive native expression parser.

2026-12-06. Qualified isolated candidate, not standard build.
V10/V11 overflowed the user stack at eight nested parentheses;
V12 replaces recursive unary/group/binary descent with a bounded
expression-sized pending stack. One word per open group, two
words per pending binary operation. Binary descriptors retain
all existing relocation fields and precedence; unary chains
compose an affine transform on the 36-bit value and preserve
the relocation restrictions. Pending capacity is bounded by
input length and maximum open-group/precedence nesting.
The old host parser and source limits remain unchanged.

KCC dynamic-frame aggregate result ABI bug discovered during the
initial experiment; corrected compiler source adopted separately.
See KCC-VLA-AGGREGATE-RETURN-20261206-V1.MD. The exact private
corrected KCC is required. No source workaround or global KCC
prefix replacement.

Final isolated candidate-v5 splits variable allocation from a
fixed-frame evaluator. It compares native packed scratch names
before unpacking, avoids a second symbol temporary, uses native
9-bit byte lanes for ASCII7 scratch packing/unpacking (same
record format), and directly evaluates immutable expression
text. Optional outer bracket boundaries are validated without
a 256-character local copy.

Image 2483 + BSS 11254 (including 10528 overlay window) +
1024 stack + origin 16 = 14777 logical words. Rounded VM
15360, U-area 328, direct owned peak 15688. Layout 10151,
prepare 1799, emit 10512, finish 8693, cold 10133, setup 1134.
Protected layout tail 272; DOVL02 42450 words. Net logical
+160 vs V11; no rounded RAM increase.

SIMH/D6FS, clean DAIMOS with prior packaging. Kernel maps
byte-identical to reference. Final observed results:
18/18 deep expression, 2/2 mixed arithmetic (86 independent
reference values), 21/21 installed regression, 63/63 stress.
46 observed exits, all direct peak 15688 and bad=0.
Maximum stack: deep 568, mixed 573, regression FORWARD 718,
stress 570. Parallel jobs, combined nesting, cleanup pass.
Old recursive failure retained as evidence. No universal stack
bound or reduced EXEC stack reservation claimed. No TSFS/DTFS,
KCORE change, shared-prefix installation or Git commit.

The standard V11 build remains pending coordinated availability
of the corrected KCC. The V12 review patch is staged in the
evidence directory. This is a qualified candidate, not an
installed release.

Evidence: /home/theseus/tmp/das-stack-20261206-v1.tuIWyp
candidate-v5, build-v10, review-v12-v1/v12.patch,
direct-{expr,mixed,regression,stress}-v12/guest-v1/run/{results.tsv,simh.log},
kcc-aggregate-v1/new/kcc. Testkit:
tests/validation/das-stack-20261206-v1.

SHA256:
candidate-v5/das.c: 5e512bef922b2f6f4c16301d126a54068d8015ef04564af9347c6c9e3dbd6ee1
candidate-v5/Makefile: 8ea3fb6bc15fed2e53a37e23868289ae690e86ffafd0b71e1f2dc3ecee7138c7
build-v10/das.dxr: e79650a5d162a1bda6d1d1f72ae245dbb1fde53c2bbaa15cbc082d59e9c700a8
build-v10/DOVL02: f959157b71a44c7e45145fa1ee31f24591f9b8cbc084002b40b58e8ff2636af1
kcc-aggregate-v1/new/kcc: f0e9f205a6718cb41b9765d9d7f73bc3130d3d2407156078fffd7f785539c459

## Compact native state

Historical record: DAS V13 compact native state.

2026-12-06. Qualified isolated candidate based on V12.
Only staged native DAS changes. Host and legacy storage paths
retained. Corrected private KCC required as in V12.

### Storage

Each expansion frame is five instead of seven words: common
header, a four-word body/file union. File slot/end/comment state
fits one word; S6 remaining count and packed data remain full
width. Iterator name and next-value offset are in the active
iterator frame (eight additional automatic words maximum).
Parent/value semantics unchanged. 25 frames 175 -> 125 words.
Bucket links are already 18-bit in spill records; 64 heads
packed as 32 pairs of 18-bit fields. Explicitly refuse append
beyond the existing representable 18-bit record identity.
All seven symbol-cache slots retained; remove unused record
field (7 words). Native symbol copy uses fixed aggregate copy.
Remove five native-only diagnostic counters without removing
the existing work-budget validation. Host counters remain.
After layout returns, share the otherwise dead frame array
between the 64-word output queue and disjoint 32-word literal
stream input buffer; no extra buffer or changed I/O batch size.

BSS reduction 126 words; resident text reduction 17 words.
Image 2466 + BSS 11128 + stack 1024 + origin 16 = 14634.
Window 10528, tail 272, layout 10210, prepare 1813, emit 10523,
finish 8708, cold 10174, setup 1134; bundle 42590 words.
Rounded VM 15360, U-area 328, direct owned peak 15688.
143 logical words saved vs V12, no rounded reduction.
First packed-index experiments exceed window by 14 and 6
words. Aggregate copy closes the gap. A native short-array
alternative costs 15 additional emit words, rejected; no
gate relaxation.

### Qualification

SIMH/D6FS final candidate-v2/build-v3: deep expressions
18/18, mixed arithmetic 2/2 (86 independent values),
installed regression 21/21, stress 63/63. All 46 observed
exits direct peak 15688, bad=0. Stack maxima 566,573,727,568
respectively; max post-startup growth 675. V12 FORWARD 718
vs V13 727, a small stack regression noted for future work.
Both versions have the same language limits.

Matched user instruction-boundary counts V12 -> V13:
deep 6713541 -> 6684198; mixed 10408839 -> 10401194;
regression 46829434 -> 46882935; stress 64570906 -> 64527078.
Total essentially unchanged; not hardware cycles or elapsed
time. No additional cold dispatch or smaller cache.
No TSFS/DTFS test, kernel change, shared-prefix install or
Git commit. V11 remains standard pending fixed KCC deployment.

Evidence: /home/theseus/tmp/das-compact-frames-20261206-v1.OWrrDw
candidate-v2, build-v3, build-v1/v2/v4 logs (size experiments),
expr-v13, mixed-v13, regression-v13, stress-v13,
observer-v13. Reuse das-stack-20261206-v1 and
das-stream-20261206-v1 testkit suites.
Corrected compiler: /home/theseus/tmp/das-stack-20261206-v1.tuIWyp/kcc-aggregate-v1/new/kcc
SHA256:
candidate-v2/das.c: 13f71071289497fe3b9b68d23d1fa804306ab4120d19c397e6ecdd0a2e6cd647
candidate-v2/Makefile: 33dd8b4313bfa2daa4f5d484369a2c58cf72783f092c1c6db17beb3fe8ee7c60
build-v3/das.dxr: ab1b05ea35aa8b8b7e88e579aa5316edeb4facab25ce5557e426ce91c570b6ce
build-v3/DOVL02: f19f8053a40a57277c59e4968a1ef7004f94b4b00ce01bb98364eb1752120d73

## SIXBIT paths and phase buffers

Historical record: DAS V14 SIXBIT path and phase buffer lifetimes.

2026-12-06. Qualified isolated candidate based on V13.
Corrected private KCC required; no host/legacy changes.

Eight include paths use 18-word counted SIXBIT records rather
than 26-word ASCII9 arrays. Kernel path packing already folds
case and rejects unrepresentable bytes. Decode a parent path only
at a relative include site and open the packed path directly
with the same read-only flags and resident FILE-slot lifetime.
No extra scratch file access or overlay call. Preserve path
limits, include depth, reader suspension and nested expansion.
The main path is packed in the dead record buffer for first open.

Protected layout/cold tail: 144 path words, 65 packed record
words, 64 include-work words = 273. Layout/cold use this record
buffer; emit/finish use a separate 64-word record adjacent to
the output queue, in the dead frame array. The finish-stage
32-word literal input reuses the source/IR line storage, dead
after emit returns. The only finish cold operation is literal
canonicalization, which does not touch the line storage. Output
queue and packed record remain disjoint. Resident record BSS
removed; frame/output union grows by three words.

Initial 10528 window rejected (layout 10270 exceeds protected
limit 10255 by 15). Final 10544 window meets the unchanged
15360 user extent gate, with one word of protected layout
margin. Layout 10270, prepare 1813, emit 10525, finish 8707,
cold 10174, setup 1134. DOVL02 42651 words.
Image 2466 + BSS 11082 + stack 1024 + origin 16 = 14588.
Net -46 vs V13, -189 vs V12. VM 15360 + U-area 328 =
direct owned peak 15688. No actual rounded allocation
reduction. Hypothetical total reserve 768 gives 14332 logical,
four words below 14336. That fixed reserve is NOT safe.

### SIMH/D6FS qualification

Final candidate-v4/build-v6, exact rebuilt pair in all guest
images, kernel maps equal to reference. Deep expressions 18/18,
86 independent mixed arithmetic values 2/2, installed regression
21/21, depth/concurrency/failure/cleanup stress 63/63, startup
10/10. 114/114 probes; 51 observed exits, bad=0, peak 15688.
Ordinary max stack 726 (FORWARD, high PC in resident ADJBPH),
deep 566, mixed 573, stress 568. Largest additional runtime
growth from initial user SP: 674 words.

Matched instruction-boundary counts V13 -> V14:
deep 6684198 -> 6690649; mixed 10401194 -> 10401340;
regression 46882935 -> 46939913; stress 64527078 -> 64629372.
Comparable counts, not measured hardware cycles or tape motion.

### Startup capacity finding

New independent helper uses valid RUN V2 DAS arguments and
0/4/8/12/16 unrelated 102-character environment records.
All child outputs exactly match FORWARD DOBJ; stack observations
(includes startup):
env   startup_words   runtime_growth   total_high_water
0     31              674              705
4     108             674              782
8     184             674              858
12    260             674              934
16    336             674             1010

Current 1024 reserve leaves only 14 words in last case.
Do not globally reduce it or overwrite live startup metadata.
A general per-image runtime reserve plus actual startup words
is a candidate design, not an implemented ABI. With measured
growth 674, a provisional runtime reserve 704 would leave
30 words beyond observed growth; further maximum-input and
error-path qualification required. V14 image+BSS+origin 13564;
31+704 yields 14299 logical -> 14336 VM; 336+704 yields
14604 -> 15360 VM. Theoretical full RUN limits yield up to
762 startup words; 762+704+13564=15030, still 15360 VM.
Do not claim universal acceptance or stack bound from these
calculations. Existing fixed startup base is also used by
monitorfs/swap and VM floor; preserve those invariants in any
versioned executable/loader extension. No kernel changes.

V11 remains the normal build until corrected KCC deployment.
No TSFS/DTFS test, shared-prefix installation, Git commit or
KCORE change. Isolated candidate is fully qualified for the
stated SIMH suites, not a standard release.

Evidence: /home/theseus/tmp/das-compact-frames-20261206-v1.OWrrDw
candidate-v4, build-v6, build-v5.log (size rejection),
review-v14-v1/v14.patch, expr-v14, mixed-v14, regression-v14,
stress-v14, startup-v14 (guest-v1/run/{results.tsv,simh.log}),
observer-v14, startup-fixtures-v1.
Testkit tests/validation/das-compact-frames-20261206-v1.
Corrected compiler: /home/theseus/tmp/das-stack-20261206-v1.tuIWyp/kcc-aggregate-v1/new/kcc
SHA256:
candidate-v4/das.c: d28eddb68a98df5c0257e49734b46e79437b9c34b71a19b87208eac28b7cbe21
candidate-v4/Makefile: c9d7c80344c405ac8bcda55121092b426f3155e8fab82c7f29c948f5f076acaa
build-v6/das.dxr: 599a95b2052a98b133dc01b2cb28beb6122341de466b27599dd730e624836911
build-v6/DOVL02: 8448893d0889ea1af6e0b4b3bf9dde9011bfec63590033847f742e9fb3e41ef1

### Release selection (2026-12-06)

User approved V14 and corrected host KCC for commit, push and
installation. Main source rebuilds are byte-identical to the
qualified compiler and native pair. V14 is the standard native
build; the 1024-word reservation remains in force. Historical
candidate-only statements above describe the qualification date.
Native KCC bootstrap and shared runtime libraries are unchanged.

### Verified installation

Source release commits: DAS 5dc7929, KCC e10e46f,
testkit 04683e3, docs f5f1cd2, DAIMOS packaging 6949909d.
All pushed to origin/main. Host KCC and DAS tools/manual
installed in PDP10_PREFIX; exact rebuilt native DAS/DOVL02
match V14 qualified bytes. Fresh SIMH/D6FS image with installed
toolchain on 5ddb81d3 plus packaging: 21/21 PASS, including
public DAS and DXR/DOBJ word comparisons. The clean current
DAIMOS commit 6949909d full image is blocked independently
by DSH image 036533 > 036000 (octal); no gate relaxation.
No claim of a fully qualified current DAIMOS image. Native
KCC bootstrap/KGEN and shared runtime libraries unchanged.
Stack remains 1024 words. No TSFS/DTFS or KCORE changes.

Release evidence: /home/theseus/tmp/das-release-20261206-v14.S37xwS
installed-sha256-v1.txt, commits-v1.tsv, push-results-v1.tsv,
installed-guest-v1/guest-v1/run/results.tsv, committed-guest-v1.log.

## Native literal header

Historical record: DAS V15 native literal header.

2026-12-06. Native staged implementation, V14 reference.
The private per-process literal header now holds character
count in bits 0..7 (numeric low bits) and a two-word extent
flag in bit 8. Upper bits must be zero. No additional record
words, resident cache or file. Host/legacy format unchanged.
At insertion classify the exactly terminated canonical text,
or its original bounded slice on canonicalization failure.
During lookup read headers, validate extent, skip payload
unless lengths match. Compare every character exactly in
native 9-bit lanes; never accept length alone. Advance image
offset by stored extent. Finish decodes each record and
rechecks the stored extent against the existing separator
classifier. The leading-token classifier copies with sequential
byte pointers rather than repeatedly calculating distances.
No change to the public DXR/DOBJ formats or accepted syntax.

First 27-bit fingerprint prototype layout 10363 exceeded
10271 protected limit. Length-only initial candidate layout
10313 also rejected. Final compact variant fits unchanged
window; no gate relaxation. A separate numeric parser experiment
reduces layout/cold/emit by another 11 words each, finish by
10; build-v4 only, not qualified or merged.

| Payload | V14 | V15 |
| --- | ---: | ---: |
| Layout | 10270 | 10260 |
| Cold | 10174 | 10167 |
| Emit | 10525 | 10358 |
| Finish | 8707 | 8687 |
| Prepare | 1813 | 1813 |
| Setup | 1134 | 1134 |
| Bundle words | 42651 | 42447 |

Image 2466 + BSS 11082 (window 10544, protected tail 273) +
stack 1024 + origin 16 = 14588 logical. Rounded VM 15360,
U-area 328, observed direct peak 15688. No physical RAM
reduction. Another 252 logical words would reach 14336
without reducing the fixed stack reserve. Per-image stack
support remains a separate open design task: EXEC admission,
startup base and MonitorFS swapped startup metadata currently
depend on the fixed 1024 reservation.

### Qualification

Stable DAIMOS 5ddb81d3 plus prior packaging, exact kernel maps.
V15 installed regression 21/21, plain stress 63/63, targeted
literal tests 4/4; baseline V14 targeted also 4/4.
Targeted source: 28 distinct literal spellings, 66 references,
97 independent image words and three relocation bitmap words.
First independent oracle mistakenly used loaded origin and
three-word header; corrected to relocatable two-word DXR and
relative addresses, checked exact image and bitmap. Independent
DOBJ comparison uses matched frozen host. Final regular native
pair byte-identical to tested candidate; host binary unchanged.

| Mode | Version | Literal seeks | Reads | Returned words | User instructions |
| --- | --- | ---: | ---: | ---: | ---: |
| DXR | V14 | 3802 | 3774 | 3960 | 6951655 |
| DXR | V15 | 2344 | 2316 | 2416 | 3271415 |
| DOBJ | V14 | 3802 | 3774 | 3960 | 6960167 |
| DOBJ | V15 | 2344 | 2316 | 2416 | 3279943 |

Read-only SIMH observer matches private literal descriptor by
counted SIXBIT name and exact executable manifest. Actual
successful syscall read counts and returned words, not inferred
storage traffic or elapsed speed. Position after writes is
not tracked; no physical movement claim. V15 two observed
exits peak 15688, stack 565/568, bad=0. Stress not instrumented.
The search remains quadratic in record count; bounded indexing
and stored image offsets remain open. No new overlay loads.
No TSFS/DTFS tests, kernel changes, commit or shared install.

Evidence: /home/theseus/tmp/das-literal-index-20261206-v1.ZfU0A8
build-v1/v2.log (size refusals), candidate-v3/build-v3,
final-native-v15, final-build-v15.log, regression-v15, stress-v15,
lit-v14, lit-v15, fixtures-v2, io-comparison-v1.tsv.
Testkit tests/validation/das-literal-index-20261206-v1.

SHA256:
das.c: 00d84f2c97393672f04eba12081ad2cf5d00fd1a30cb060024bbd6ca4a3f372c
Makefile: 41d6e2f7793fdbe7fc6c922303f1406ba275d589bc33aa85bb47fe986ecb8912
/home/theseus/tmp/das-literal-index-20261206-v1.ZfU0A8/final-native-v15/das.dxr: 369cb0491e6a049718106357f77e41c101973f6ec271de8c3ce15d8c78cc0df8
/home/theseus/tmp/das-literal-index-20261206-v1.ZfU0A8/final-native-v15/DOVL02: 77b69bf40b6733ce8d546d3098b24f96f7e4c70d98547205d80d384c7c5fd102

## Symbol records and compact lexer

Historical record: DAS V16 symbol records and V17 compact lexer.

2026-12-06. Native staged DAS only. Host and legacy private
record formats and public DXR/DOBJ formats are unchanged.

V16 keeps the complete 36-bit value in word zero, the exact
name hash in word one, and valid bit, six-bit name length,
five-bit section and 18-bit chain link in word two. The
remaining 16 words hold the existing 9-bit character lanes.
Cache and disk records have the same 19-word representation.
Seven cache entries, 64 buckets and all name and value
limits remain unchanged. Compare full names before unpacking
an aliased query. Three prior five-character ASCII7 packing
experiments would reduce each record to 16 words and the
cache to 112 words, but grow the largest overlay; they are
not adopted. Native number parser reads each digit once.
V16 saves seven resident words and 40 window words.

V17 uses sequential byte pointers for keyword copying,
prefix/case comparisons and trailing whitespace trimming.
Count label bytes during the first scan. Fold ASCII case
only in keyword/letter classification. Use one shift to
pad the directive key, compact whitespace/alpha predicates
and remove duplicate REPT/IRP classification. Names and
quoted data retain exact spelling. No overlay addition,
new load transition, public language change or feature.

| Words | V15 | V16 | V17 |
| --- | ---: | ---: | ---: |
| Resident image | 2466 | 2466 | 2466 |
| BSS incl window | 11082 | 11035 | 10830 |
| Window | 10544 | 10504 | 10299 |
| Protected tail | 273 | 273 | 273 |
| Layout | 10260 | 10230 | 10019 |
| Cold | 10167 | 10138 | 9958 |
| Emit | 10358 | 10329 | 10149 |
| Bundle | 42447 | 42313 | 41672 |
| Stack reservation | 1024 | 1024 | 1024 |
| Logical extent incl origin 16 | 14588 | 14541 | 14336 |
| Allocated user extent | 15360 | 15360 | 14336 |
| Observed direct peak incl U-area 328 | 15688 | 15688 | 14664 |

V17 first reaches the next real allocation boundary.
Layout plus protected tail is 10292, leaving seven words
in the fixed window. The packer build and final verification
now enforce 14336 user words; the V16 pair is independently
rejected by that tighter bound. No changes to the kernel,
EXEC ABI, startup limits, stack reserve or overlay order.
This is not a comprehensive bound for all attributed kernel
buffers, load-time transient allocations or swap conditions.

### Qualification

Stable DAIMOS 5ddb81d3 plus prior packaging, exact kernel
maps and matched native executable/bundle verified in all
completed suites. Host executable byte-identical to installed
V14 host. V16 122/122, V17 126/126. V16 original observed
parallel stress hit the wall-clock timeout after one child
exit; a fresh-media plain SIMH retry passed all 63. Preserve
that failure evidence. V17 all probes pass on first run.

| Suite | V16 | V17 |
| --- | ---: | ---: |
| Expression | 18/18 | 18/18 |
| Mixed expression | 2/2 | 2/2 |
| Standard regression | 21/21 | 21/21 |
| Parallel/depth/cleanup stress | 63/63 | 63/63 |
| Symbol | 4/4 | 4/4 |
| Literal | 4/4 | 4/4 |
| Startup | 10/10 | 10/10 |
| Lexer | - | 4/4 |

Symbol fixture has 31 names including 63-character names,
case distinctions and 24 deliberate bucket/cache collisions;
independent 79 image words and relocation map. Lexer fixture
has mixed-case directives, whitespace before label colons,
explicit number bases and conditional/repetition/iterator
expansion; independent 15 image words and relocation map.
Both formats compare word-exactly with frozen host oracles.

V16 29 observed exits across completed suites, peak 15688,
max stack 1011 (long environment); V17 ten observed standard
regression exits, peak 14664, max stack 727, bad=0. V17
startup, depth, parallel and other suites are plain functional
tests, not additional instrumented peak measurements.
Ten corresponding regression assemblies: 38057843 ->
35895566 executed user instructions (-5.68%); not elapsed
runtime or cycle measurement. The V15/V16 symbol workload
DXR: 22616165 -> 22568041; DOBJ: 22640633 -> 22590191.

Final regular V17 source and stricter gate produce the exact
qualified native pair. Manual, README, TODO and STATUS
updated. No TSFS/DTFS test, kernel change, commit or install.

Evidence: /home/theseus/tmp/das-symbol-pack-20261206-v1.GZvFmn
candidate-v5/build-v5 (V16), candidate-v9/build-v9 (V17),
qualified-v16-v1.txt, qualified-v17-v1.txt,
stress-v16 (timeout), stress-v16-retry, stress-v17,
regression-v16/v17, startup-v16/v17 and other suite directories.
release-build-v17-v1, final-native-v17, final-build-v17.log,
gate-v16-negative-v1.log. Testkit:
tests/validation/das-symbol-pack-20261206-v1.

SHA256:
das.c: 01b7f4afd48a1a3838bcdf45945042db9b94590783bd15d943b6ba1f20531339
das_native_runtime.h: 1100aec451ad109d27d4a63566627b8d08d83d53d327c2da75cb8ae3fb1f9758
Makefile: 23c61cf2d990f7789ca25cd5dcfa330b1fa3e336ddf46b8baf14d7dd0991c50a
/home/theseus/tmp/das-symbol-pack-20261206-v1.GZvFmn/final-native-v17/das.dxr: 40ebce940ce9f8b83d30754cf13f81df3d15a8dc8f39170d434f413b4c54be90
/home/theseus/tmp/das-symbol-pack-20261206-v1.GZvFmn/final-native-v17/DOVL02: 2286bf543dda8a4c4ff82318c66cb18b7a76033c6bf874193d4a33a235095833

## Opcode family decoder

Historical record: DAS V18 native opcode family decoder.

2026-12-06. Representation and stage-lifetime optimization, not
an ISA extension. The host and legacy phase tables remain
unchanged. 390 main and 24 extra names share 157 descriptors
(151 short entries plus six six-letter exact exceptions).
75 complete families. Each short word combines right-aligned
five-bit alphabet key and eleven-bit descriptor. Bit 10 marks
a family; aligned base leaves low two bits for family class.
Bit 9 retains nonbase except for test families, where it holds
the low opcode bit. Nonrounded floating L/M/B is distinguished
from rounded I/M/B by the existing nonbase/opcode bits.
A 32-word suffix table provides three-bit offsets, zero for
invalid suffix. LE/GE are checked separately. Only complete,
disjoint family expansions are encoded; remaining names are
exact exceptions. No new names or relaxed syntax. Separate
fixed-AC aliases and I/O dispatch remain. Layout uses the
same five-bit key for ordinary names and I/O membership.

Native resident/prepare/setup no longer compile the old
opcode tables. V17 resident labels das_op_compact (364),
das_op_six (26), das_op_info_six (9) were unreferenced
in the resident stage. Explicit stage lifetime guards remove
399 words, without requiring an unproven linker optimization.

| Words | V17 | V18 |
| --- | ---: | ---: |
| Resident image | 2466 | 2067 |
| BSS incl window | 10830 | 10755 |
| Window | 10299 | 10224 |
| Protected tail | 273 | 273 |
| Layout | 10019 | 9948 |
| Cold | 9958 | 9887 |
| Emit | 10149 | 9960 |
| Bundle | 41672 | 40354 |
| Stack | 1024 | 1024 |
| Logical extent incl origin 16 | 14336 | 13862 |
| User VM | 14336 | 14336 |
| Direct peak incl U-area 328 | 14664 | 14664 |

Layout plus protected tail 10221, three words spare.
474 logical words saved, no new physical allocation step.
550 more to 13312 logical with unchanged stack.

### Qualification

Frozen V17 policy oracle, 414 names. Generator proves disjoint
exact expansion; actual C decoder 200495 key comparisons,
layout classifier 105144 case/near-miss comparisons incl
all 457 names. These are compatibility regressions, not a
hardware ISA oracle. Existing historical v1877 differences:
ADJBP 0133 -> 1133, ADJSP 0105 -> 1105, XMOVEI 1201 -> 1415
(10-bit descriptors; first two nonbase changes, last opcode
change). Predate V18; retain existing behavior. Independent
P3 policy reconciliation remains open.

SIMH/D6FS on clean DAIMOS 5ddb81d3 plus prior packaging;
all kernel maps and exact native pairs verified. 98/98 probes:
4 opcode, 21 standard, 10 startup, 63 stress. V17 baseline
opcode 4/4. The 439-word opcode fixture independently
encodes all ordinary/extra names, selected aliases/I/O,
invalid suffix symbols and relocation map. Both DXR/DOBJ
outputs match frozen host word for word. 17 observed V18
exits: opcode 2 max stack 634, standard 10 max 727,
startup 5 max 1011, all direct peak 14664 and bad=0.
Stress plain functional tests only. No universal peak bound.

| Workload | V17 user instructions | V18 user instructions |
| --- | ---: | ---: |
| Opcode DXR | 16107179 | 16012111 |
| Opcode DOBJ | 16116623 | 16021508 |
| Standard ten assemblies | 35895566 | 35553650 |

Instruction-boundary counts, not elapsed time/cycles.
Final regular source rebuild byte-identical to tested pair;
host binary unchanged, strict 14336 gate retained.
No commit, installation, ABI/KCORE or TSFS/DTFS tests.

Next audit: single-definition native memmove regions
(82 words in layout/cold/emit/finish), literal_operator
in emit (59 words). Verify closure and measure guarded
build before adopting. No section cutting.

Evidence: /home/theseus/tmp/das-op-family-20261206-v1.2B3qBJ
candidate-v1/v2/v3 and build-v1/v2/v3 (size experiments),
candidate-v4/build-v4, final-native-v18, qualified-v18-v1.txt,
opcode-v17/v18, regression-v18, startup-v18, stress-v18,
decoder-check-v2/v3, membership-check-v1, generated-table-v1.txt.
Testkit tests/validation/das-op-family-20261206-v1.

SHA256:
das.c: cc90b3ef3f7c098cb27bca18a5d5f6e3ab1057ac8d57617c3de1bd770ba0296a
Makefile: c924f2e852e19355aee2519e7148a7bae65a9635c12de557f093e60ce6c33338
/home/theseus/tmp/das-op-family-20261206-v1.2B3qBJ/final-native-v18/das.dxr: da69c9e795156fdf4fb13a791e33f7143312b414ceed37cd49ed9d86996a8c67
/home/theseus/tmp/das-op-family-20261206-v1.2B3qBJ/final-native-v18/DOVL02: 895f5f99cd88ddc00941dba24323fb31d66911eba47bc7e0682496e2a44956ea

## Shared key and stage private closure

Historical record: DAS V19 shared key and stage-private closure.

2026-12-06. Native staged implementation only. The only
memmove caller is legacy strip_brackets; exclude native
memmove from staged builds. Emit literal_operator has no
caller, and its membership wrapper likewise has no other
native emit caller. Keep the routines in required stages.
No linker section surgery.

Use a shared exact five-bit right-aligned mnemonic key.
The native directive table is sorted by the same numeric
key. Preserve the accepted six-letter abbreviations SECTIO
and WARNIN and seven-letter SECTION, WARNING, P2ALIGN.
Alias digit codes remain distinct; ordinary directive keys
contain letters only. Parse the instruction mnemonic once
and reuse that key for ordinary opcode, fixed-AC alias, I/O
and HALT dispatch. Host/legacy code and formats unchanged.

| Words | V18 | V19 |
| --- | ---: | ---: |
| Resident image | 2067 | 2067 |
| BSS incl window | 10755 | 10579 |
| Window | 10224 | 10048 |
| Protected tail | 273 | 273 |
| Layout | 9948 | 9770 |
| Cold | 9887 | 9709 |
| Emit | 9960 | 9678 |
| Bundle | 40354 | 39521 |
| Stack | 1024 | 1024 |
| Logical extent incl origin 16 | 13862 | 13686 |
| User VM | 14336 | 14336 |
| Direct peak incl U-area 328 | 14664 | 14664 |

Layout plus protected tail 10043; five words spare.
176 logical words saved, no further allocation step yet.
374 words to 13312 logical with unchanged stack.

### Qualification

161784 original/candidate C classifier and key comparisons
pass. SIMH/D6FS 112/112: regression 21, opcode 4, stress 63,
lexer 4, startup 10, strict policy 10. Exact matched pairs
and kernel maps verified. Strict policy tests independently
encode base/kernel images, reject nonbase ADJSP and PORTAL,
noncanonical XCT/IBP and forbidden I/O, and check cleanup.
Twelve observed V19 exits (regression ten, opcode two),
VM 14336, direct peak 14664, bad=0, max stack 727.
Startup and stress functional only, not additional peak proofs.

| Workload | V18 user instructions | V19 user instructions |
| --- | ---: | ---: |
| Standard ten assemblies | 35553650 | 35008048 |
| Opcode DXR/DOBJ pair | 32033619 | 31531252 |

Instruction counts, not elapsed time. Host binary unchanged.
Final native pair equals the qualified candidate, including
the build with corrected KCC TLZ emission. Strict 14K gate
retained. No kernel/ABI changes, commit or installation.

Evidence: /home/theseus/tmp/das-key-share-20261206-v1.Mw15N8
reference-v18, candidate-v1/v2/v3, build-v1/v2/v3,
candidate-v4/build-v4, classifier-v1, policy-fixtures-v1,
regression-v19, opcode-v19, stress-v19, lexer-v19,
startup-v19, policy-v19, build-fixed-kcc-v1, final-native-v19.
Testkit: tests/validation/das-key-share-20261206-v1.

SHA256:
das.c: 91d53e2fbecb1b3a4dff0bea929fb6233700751915d8fe61a6a6cea41076d39b
das_native_runtime.h: 7106850d77f1552739d1f81dd4d4a1c2295d38738666622702202a5f55b72dea
Makefile: c81f40efd0fe92d61c0c28f62fed4a98d9c9f7fdd70516228a38120bba90b752
/home/theseus/tmp/das-key-share-20261206-v1.Mw15N8/final-native-v19/das.dxr: 308bda7453418299d4b53c5a7183a85bab20dad9278174cab61e099112b09443
/home/theseus/tmp/das-key-share-20261206-v1.Mw15N8/final-native-v19/DOVL02: 1cfd0b64c816e0784e9f07eb2393971abe4169699b151debd2f2112d83161fd6
