# DAS V14 SIXBIT path and phase buffer lifetimes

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

## SIMH/D6FS qualification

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

## Startup capacity finding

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

## Release selection (2026-12-06)

User approved V14 and corrected host KCC for commit, push and
installation. Main source rebuilds are byte-identical to the
qualified compiler and native pair. V14 is the standard native
build; the 1024-word reservation remains in force. Historical
candidate-only statements above describe the qualification date.
Native KCC bootstrap and shared runtime libraries are unchanged.

## Verified installation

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
