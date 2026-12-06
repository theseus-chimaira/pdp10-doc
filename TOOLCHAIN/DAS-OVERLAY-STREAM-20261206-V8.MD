# DAS V8: sequential overlay streaming

2026-12-06. Native PDP-6, SIMH/D6FS qualification only.
User requirement: prefer sequential overlay processing and fewer
backing accesses for both sequential-media suitability and D6FS.
No TSFS/DTFS tests.

## Format and loader

DOVL02 (magic 0445766542022 octal) has a four-word header followed
by inline four-word records and contiguous payloads. Logical IDs
and resident manifest layout are unchanged. Manifest records give
payload offset, length, entry offset and checksum; disk record
starts at payload offset minus four. Physical order is 5,0,1,2,3,4
(setup, layout, prepare, emit, finish, optional cold).
The packer verifies a permutation of all IDs, exact contiguous
extents, checksums, protected live tails and unchanged resident
addresses. Logical manifest is reconstructed in ID order.
DOVL01 remains the default legacy packer/loader reference mode.

Open checks the exact header and file length with SEEK_END.
Cursor is tracked per process; seek only when it is not at the
inline record. Recheck every loaded record against the trusted
manifest, including repeated loads. Invalidate cursor knowledge
before I/O; after full checked read set it to payload end.
A pre-payload failure retains the old valid image; a destructive
failure invalidates it. Failed parent restoration exits 126.
Short reads and full-window boundary retained. No cache or second
window. No claim of hostile authentication. The two initial seeks
retain exact length checking; do not remove without equivalent
safe descriptor-based validation.

## Actual overlay I/O

Read-only private SIMH observer matches resident manifest identity,
tracks the actual overlay descriptor per process slot, syscall
arguments and results. Handles both DLINK-relaxed inline UUOs and
the SEEK wrapper; records user instruction boundaries and actual
returned counts. Does not modify guest or installed simulator.
Only overlay file operations counted, not source/scratch/output.
Same frozen kernel maps, identical reference outputs.

| Workload | Loads | Cold calls | V7 seeks | V8 seeks | Read words (both) |
| --- | ---: | ---: | ---: | ---: | ---: |
| SIMPLE DXR | 5 | 0 | 11 | 2 | 32124 |
| MACROS DXR | 39 | 17 | 79 | 36 | 374368 |
| SETMIX DXR | 31 | 13 | 63 | 28 | 295653 |
| PUBLIC DXR | 5 | 0 | 11 | 2 | 32124 |
| PACKMIX DXR | 69 | 32 | 139 | 66 | 676348 |
| PACKMIX DOBJ | 69 | 32 | 139 | 66 | 676348 |
| Total | 218 | 94 | 442 | 200 | 2086965 |

Backward seeks 218 -> 100; summed backward logical file distance
5664398 -> 4021597 words. Read calls unchanged at 16702, all
per-load metadata checks retained. Simple execution after initial
positioning reads the five required payloads sequentially with
no further seek. No measured hardware tape motion or elapsed
speedup claim. Repeated cold calls dominate transfer volume.

## Size and qualification

V8 image 2483, BSS 11201, reserved stack 1024, origin 16:
14724 logical words, +7 vs V7. Window 10400, protected tail 272.
Rounded user VM 15360 + U-area 328 = 15688 directly owned words.
Max observed stack 778, no bad observation. 388 more logical
words required for next 14336-word VM boundary. Physical RAM
unchanged; accepted small logical increase for fewer seeks.
Bundle length unchanged 42132 words; base 005345 octal,
identity 564113037057 octal. All payload sizes unchanged.

V8 SIMH 63/63 plain stress (parallel, 8+8+8 mixed depth,
iterators, conditional/depth failures, cleanup), 21/21 installed
regression, 13/13 traced probes. V7 comparison 21/21 and 13/13.
Eight actual target SIMH loader CPU fault cases including
short reads, bad payload/header/record, truncation, full-window
boundary, and failed parent payload/record restoration.
Four host packer negative checks reject wrong permutation and
overlapping live tails. Legacy DOVL01 verification still passes.
Ten V8 exits in standard observed regression and six in traced
suite: peak 15688, max stack 778, bad=0. Final native pair exactly
matches tested V8 bytes. D6FS boot packaging changed to DOVL02;
manual validation passes. No changes to kernel code.
Clean 5ddb81d3 plus packaging; concurrent current DSH/GCC work
not qualified here. No commit or shared-prefix install.

Initial attempt to reboot already-used test media failed ?RT
before DAS; fresh images used. Initial I/O observer missed
relaxed UUOs; corrected observer used for all reported I/O.
Two prepared images initially lacked finished observer executables;
then booted fresh with completed observers. These attempts do
not contribute to qualification. Host and historical loader mode
retained; historical DOVL01 runners require frozen matching build.

## Next

Trace cold operation IDs, reduce reloads with compact shared
routines, phase fusion or bounded batching where semantics permit.
Maintain RAM priority and actual 16K bound, no extra cache.
Evaluate larger direct read requests against provider semantics
and concurrency only with SIMH/D6FS measurements.

## Evidence

/home/theseus/tmp/das-stream-20261206-v1.CsOHGN
io-comparison-v1.tsv; trace-v7, trace-v8 logs and results
baseline-guest-v1, candidate-guest-v1, stress-v8 guest results
loader-v2.log; order-negative and tail-negative logs
final-build-v8.log, final-native-v8
Testkit tests/validation/das-stream-20261206-v1:
io-observer-v2.py, measure-v1.py, guest-run-v1.sh,
guest-io-v2.sh, stress-v1.sh, loader-v2/
SHA256:
das.c: 174dec1890bb0124a7623a6f0b2f05cc354666a4daca3668d02a491306888fa6
das_overlay_v1.c: 125a581689613fc2d8633122bfcf6d3acd11aedc90f6a501e60498a33dc471f4
das_overlay_v1.h: f4b1dae579fd8195f3d661ad7ef237a580c3d273001cb81615595c160a1daa2d
das_overlay_pack_v1.py: 04b07fc24995fb7a7737e141a679ad10b63e9a158a0d6615611c078b60d25233
Makefile: 8660ebe8dc32d8787ac274756154ee00f13182c3e0e3ecc3f952e258531d040b
das.dxr: 2cd6ffad77a61906754969fb23df79db7ba2d62307e994e4b14e4e369326c0f0
DOVL02: a4252708ac88e82f00b73b42b0e13c5e5d035b8f3e1fe3770ce3701e4324ad13
