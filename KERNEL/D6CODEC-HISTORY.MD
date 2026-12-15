# D6 codec historical development

These records preserve distinct complete-buffer and grouped-stream development states. They do not describe current production format admission. See D6CODEC-PRODUCTION.MD.

## Complete-buffer source staging

Original report: D6 codec v053 — source staging only

**2026-11-09 v1375 note:** The old intention to wire compression of
process **disk-swap records** into the grouped-codec cutover is
cancelled. A separate swapless-only mutable-RAM codec experiment
exists (v1376), but it is not a dependency for executable format
conversion. The following v053 text is preserved as historical
staging evidence, not current production integration requirements.

This checkpoint brings both native PDP-6 routines into the DAIMOS source
repository **without linking or activating them**. The integration workspace
will perform the actual codec format cutover, replacing D6LZ36 producers,
consumers, boot loaders and packed-process codec wiring together.

- `d6codec_encode_v053.s`: grouped control/paired-descriptor encoder,
  128-word backward match search, two-word matches and zero runs.
- `d6codec_decode_v053.s`: complete-buffer decoder for 36-bit word-copy,
  zero-run and *even-aligned* halfword-copy descriptors.
- Source lineage: validated `daimos-testkit` v051, based on v045 algorithm.
  Reference native regressions: v045, v047, v048, v049 and v051.

Experimental assembly calling convention for both: AC1 source address,
AC2 compressed/input word count, AC3 destination, AC4 output capacity
(encoder) or exact decoded word count (decoder); AC17 pushdown stack.
Encoder returns AC1 = compressed word count or -1. Decoder returns AC1=0
or -1. AC0..AC16 may be overwritten. **These are NOT yet kernel ABI-safe**;
in particular AC10..AC15 need preservation through the final wrappers.
Caller buffers must not overlap. Bounds/address-wrap validation, ABI and
stack measurement with wrapper remain required before integration.

No changes to `system/kernel/Makefile`, stage-1 loaders, KCORE link,
D6LZ36, any host image compressor or existing runtime call site occur in
this staging commit. No dual-format support is intended: the old codec
is retained solely until an atomic format migration in the next workspace.

The baseline measured code is 129 encoder + 99 decoder = 228 36-bit words,
static data/BSS zero. The last standalone v051 PDP-6 canary measurement
recorded six stack words for a full `darc.dxr` round trip, inclusive of
its test CRT call depth (not yet a proven worst case).

## Staged kernel ABI

Original report: D6 codec v055 — native kernel ABI staging

The production-format D6 codec v053 source was imported unchanged from
`de85d60`. The staged `d6codec_kcore_abi_v055.s` preserves AC10..AC16
around the complete-buffer native encoder and decoder. Its entry points
are **not** linked into the live kernel, and it deliberately does not
replace the resumable 000060 decoder or the identity kpack implementation.

The testkit regression `tests/validation/d6codec-kcore-abi-v055` reuses
the v051 full native `darc.dxr` golden corpus and verifies bit-exact
output, exact decode, and callee-save preservation for both entry points.
Run with `DAIMOS_REPO="$PWD" ../daimos-testkit/tests/validation/d6codec-kcore-abi-v055/run-v055.sh`.

**Blocking format migration work:** The v053 decoder consumes a complete
buffer and cannot implement the old 000060 core's resumable NEED_INPUT
interface as a straight binary replacement. Its complete stream format
also differs from D6LZ36. Thus stage-1 bootloaders (all five devices),
KINIT compressed image production, VFS refill, DXR, PURE backing, TSFS
restart consumers and host producers must be migrated and tested as one
compatible image/artifact cutover. The v054 checklist records the complete
acceptance requirements. Until that succeeds, disk swap and the existing
bootable D6LZ36 path remain untouched; no production compression claim.

The wrapper currently has a seven-word saved-register frame in addition
to the native engine's temporary stack use. The v051 recorded six-word
canary stack measurement is not a worst-case nested KCORE-stack bound.
Full stack high-water and linked size must be remeasured at activation.

## Grouped codec archive

Original report: Grouped D6CODEC cutover archive (2026-11-03 v1028)

Historical branch evidence only. Production grouped D6CODEC cutover
was accepted at v1464; the old main/staging descriptions below refer
to the v1028/v1055 snapshots, not the current source or open work.

This branch retains the original October 2026 grouped-codec cutover
history from v075, v078, v089 and v092. The extra parents were merged
with the `ours` strategy specifically to preserve their commits and
branch-specific test results, not to silently combine incompatible
kernel implementations. See each parent commit for the exact source.

Do not merge this branch directly into DAIMOS `main`. The current main
stages `d6codec_encode_v053.s`, `d6codec_decode_v053.s` and the v055
ABI wrapper without activating the grouped format. Its production boot,
EXEC, VFS, TSFS and swap paths still use D6LZ36. The archive branch's
experiments altered those paths together and cannot be independently
cherry-picked into the newer KCORE process-lifetime implementation.

The related six historical testkit branches have been consolidated at
`daimos-testkit` branch
`archive/d6codec-grouped-tests-v1027-20261103`. A current native PDP-6
v055 ABI test passed during this consolidation; the historical v091
PURE swap harness did not link against the present process and backing
store ABI. No old grouped-format full boot or 32K tests were executed.

Before a future cutover, follow the staged
`D6CODEC-PRODUCTION.MD#residual-production-qualification` and revalidate stream geometry,
ABI register preservation, stack, all producers and all consumers
together. Never ship mixed old/new codec images.

### v1055: recover original staged-codec branch ancestry

The remote-only v053/v054 branches from 2026-10-13 are now retained
as ancestry of this experimental archive:

- `d6codec-staging-v053-20261013`
- `d6codec-integration-todo-v054-20261013`

Current DAIMOS main already carries the v053 decoder and staging note
unchanged. Its v053 encoder and v054 integration checklist have been
revised since the original branch tips. The older source and docs are
preserved for reference, not substituted for the current staged codec.
No production cutover, KCORE optimization or 32K acceptance was run.

## Semantic archive names and shared test drivers

2026-12-14: The historical files are under
`daimos-testkit/tests/fixtures/retired-daimos/system/kernel/core`.
All 24 renamed sources retain their original bytes and historical
assembler symbols. The names describe the actual incremental choices,
not an assertion that all variants remain production candidates.

| Historical identity | Archive role | Distinguishing implementation |
| --- | --- | --- |
| v1421 | block_vfs_state | Caller-owned block continuation state |
| v1424 | register | Register-resident refill state |
| v1435 | cursor_blt | Output cursor as BLT end |
| v1436 | shared_blt | Common zero and match BLT path |
| v1437 | single_zero | Single-word zero-run AOJA and LH count check |
| v1438 | halfword_blt | Halfword pointer setup |
| v1439 | five_saved_ac | Remove untouched AC10 save |
| v1440 | compact_frame | Shorter frame-address setup |
| v1441 | trusted_geometry | MM/caller owns physical geometry and overlap |
| v1361 | stream_bounded | Exact bounded grouped stream |
| v1366 | trusted | Grouped stream immutable-backing sentinel |
| v1367 | compact | 25-word grouped state and 67-word VFS frame |
| v1420 | fastpath | Grouped BLT fast paths and cached token state |

The optimized block source pairs use d6codec_block_core_ROLE.s and
d6codec_block_vfs_ROLE.s; grouped pairs use d6codec_stream_ROLE.s and
d6codec_vfs_ROLE.s. Some adjacent variants differ only in original
assembler symbol identities or in the paired adapter. They remain
separate archived evidence, not linked alternative production codecs.

The seven acceptance/full-DXR and two speed runner generations now
share `tests/validation/d6codec-block-opt/{run,speed,variants}.py`.
The full acceptance CLI requires all five original DXR representatives,
with `--boot`, `--work`, `--prefix` and optional repeatable `--variant`.
The speed CLI uses the same archived source selector, and the specified
toolchain prefix rather than a retired production source tree. No old
runner aliases. The existing generators, stack CRT and original
trusted-geometry exception for overlap remain in use.

The available real PDP-6 build from 2026-12-11 contains 26 DXRs; the
unchanged generator uses 2112 sample words. All seven optimized variants
pass 8 valid cases, 10 malformed/contract cases (9 for trusted geometry),
and one stack test each: 132 native component runs. Exact full KCORE
(11289 words) and MONITORFS (1574 words) comparisons pass for all seven.
The other three original representatives are not present in this build;
full five-DXR acceptance is not claimed. Grouped bounded stream and
the independent grouped/block malformed suite (22 cases) also pass.
No new production code, wire format, guest boot or release decision.

The shared STEP runner also completed all nine comparisons on the same
build and private prefix. The mixed sample retains the original sample
label in the runner but contains 26 actual DXRs, not 29.

| Sample | five_saved_ac | compact_frame | trusted_geometry |
| --- | ---: | ---: | ---: |
| Mixed, 2112 words | 1469 | 1467 | 1451 |
| DSH, first 2048 | 2280 | 2278 | 2262 |
| KCORE, first 2048 | 2164 | 2162 | 2146 |

Counts are SIMH instructions, not PDP-6 elapsed hardware time.

## Complete-buffer codec shared regression

2026-12-14: The historical complete-buffer codec runs through
`make test-d6codec-buffer` in daimos-testkit. Four independently
written assembly fixtures retain exact bytes. The earlier standalone
ABI and full-DARC stack tests generate identical assembly; the combined
case retains AC10..AC16 checks and the stricter exact stack-canary
assertion of octal 016 (14 decimal words). The failure-path stack case
retains the same bound. The three independent v045 host-golden parity
inputs retain their compressed-word and decoded-word assertions.
All eight PDP-6 native runs pass using the matched private toolchain.
Seven obsolete driver directories have been replaced by one runner
and four fixtures in tests/validation/d6codec-buffer. The test only
links the archived complete-buffer implementation, not production KCORE.

The six original test descriptions follow for evidence. Statements about
the then-active D6LZ36 production format are historical and superseded by
D6CODEC-PRODUCTION.MD. The original invocation paths in these descriptions
are replaced by the shared Make target above.

### Decoder geometry and malformed input

Original report: D6 codec native bounded decoder regression v1353

This test exercises the staged DAIMOS `d6codec_decode.s` through its
v055 saved-register adapter on the actual PDP-6 simulator, not through a
host-only reference implementation. It does not enable grouped compressed
images or replace the production D6LZ36 decoder.

Run from the `daimos-testkit` checkout with:

```
make test-d6codec-buffer
```

The fixture checks that the decoder rejects:

- nonzero control bits outside the declared one-token group;
- a nonzero unused right descriptor halfword;
- source end address beyond physical 18-bit address space;
- destination end address beyond physical 18-bit address space;
- source addresses with nonzero bits beyond bit 17;
- nonempty source/output overlap.

It also verifies that an invalid source endpoint does not modify the
output sentinel and that a canonical, non-overlapping literal succeeds
without modifying the compressed source. Failure codes 1 through 4
identify the negative-test stage; 5 through 7 identify the valid
decode, decoded value, or input preservation stage respectively.

Witness: this fixture fails with code 1 against the unmodified DAIMOS
v1351 staged decoder, which accepted a nonzero unused control flag.
The same fixture passes against the v1353 hardened staged decoder.

The separate v055 native full-DXR ABI/roundtrip test must continue to
pass. Further fuzz, precise stack-high-water, and full linked KCORE
consumer integration remain separate acceptance gates.

### Encoder geometry

Original report: D6 codec staged encoder geometry regression v1354

This native PDP-6 fixture verifies that the staged grouped encoder
rejects source and destination pointers or extents outside physical
18-bit word-address space, and refuses overlapping nonempty buffers
before reserving or writing a compressed group header. It also checks
zero-capacity rejection for nonempty input, valid empty output for zero
input, and a normal one-word literal encoding with source preservation.

Run with:

```
make test-d6codec-buffer
```

The suite passes on the v1354 hardened staged encoder. The unchanged
v1353 encoder fails its source-overflow witness with code 1. The
existing v055 full-DXR native ABI/roundtrip fixture also passes.

This milestone does not enable the grouped codec in a production image.
An encoder max-output sizing contract, host-format parity, all boot
loaders and kernel consumers, and stack/physical-RAM acceptance remain
separate integration gates.

### Encoded capacity

Original report: v1355 native PDP-6 staged grouped-codec output bound

Run with `make test-d6codec-buffer`.

The staged encoder's optional allocation-free entry
`d6codec_v053_max_encoded_words` takes the input word count in AC1 and
returns a safe encoded output capacity in AC1, or a full-word -1 for
an invalid count or a bound exceeding 18-bit physical address space.
It clobbers AC0, AC2 and AC3, and uses no stack or static storage.

For N input words the safe bound is zero if N=0, otherwise
`N + ceil(N/30)`. Every nonfinal group has 30 tokens; every token
consumes at least one input word; a group with L literals and M match
tokens occupies `1 + L + ceil(M/2)` output words. As
`ceil(M/2) <= M`, payload storage does not exceed the input words
consumed. Consequently group overhead cannot exceed `ceil(N/30)`.
This is a conservative maximum, not an exact compressed size.

Native cases cover helper N=0, 1, 30, 31; the maximum legal
calculated bound (octal input 0757367, output 01000000), the next
input count (0757370) which must fail, negative and over-18-bit
counts, plus an all-maximum-count rejection.

Encoder cases cover:

- Thirty different literal words: capacity 30 fails, capacity 31
  succeeds; exact roundtrip confirms the input.
- Thirty-one different literal words: capacity 32 fails, capacity 33
  succeeds; exact roundtrip confirms the input.
- One zero word: capacity one fails, capacity two succeeds and the
  decoder restores zero.

The short-capacity tests check a sentinel immediately beyond the
declared output region. Encoder failure can modify an output prefix;
callers must not publish that buffer on error.

This does not claim production KCORE linkage, buffer allocation,
stack-high-water bounds, host/native producer parity or boot cutover.
The currently installed D6LZ36 boot and runtime ABI remain unchanged.

### Full DXR ABI and stack

Original report: v1356 full-DXR native staged codec stack measurement

The v055 staged ABI adapter saves AC10 through AC16. Its saved-register
frame must be included when calculating permanent KCORE stack usage.
This test reuses the original v051 complete darc DXR source/golden
stream, adds the v055 saved-register ABI checks, and scans a 512-word
canary stack after both staged engine calls return.

Run:

```
make test-d6codec-buffer
```

Observed on native PDP-6 with the v1355 staged sources:
`__test_exit=0`, `__v051_first_changed=016` octal, i.e. **14 decimal
stack words** measured from the CRT's stack origin. This total includes
the CRT's `PUSHJ main`, wrapper save/restore, engine calls and the
encoder's internal match-probe calls. It does not imply a production
worst-case bound, or describe the additional stack of a real EXEC,
VFS, TSFS or boot consumer. The test asserts exactly 016 for regression
reproducibility; any deliberate call-depth change requires a new size
measurement and explicit test revision.

The active DAIMOS production decoder is still D6LZ36. This test
modifies no production KCORE or persistent data.

### Failure path stack

Original report: Staged PDP-6 D6CODEC failure-path stack regression v1357

The native test executes multiple failing calls through the staged
v055 register-preserving decoder and encoder wrappers using the
512-word canary CRT from the older v051 complete-DXR test.

Cases cover malformed or truncated decoder control data; address-wrap
rejection before input access; encoder literal-capacity failure after
a group header; zero-run capacity failure; and insufficient capacity
after the encoder enters its repeated-word match-search path.

The test checks that each call returns the full-word -1 failure
result. The final CRT canary assertion is 016 octal (14 decimal)
stack words, including the CRT main call, v055 register saves and
the codec call chain. This matches the full-DXR v1356 stack observation
but is **not** a proof for every malformed input, maximal call depth,
or a nested VFS/EXEC/TSFS production stack.

Run:

```
make test-d6codec-buffer
```

The production system still uses D6LZ36; this test changes no
production code or stored media format.

### Independent golden parity

Original report: Staged grouped codec: independent host golden stream parity v1358

Uses the existing three 128-word real DXR payload fixtures from v045.
Their expected compressed streams were generated by the independent
host-side Python reference in `d6codec-native-v045/make-stream-fixtures-v045.py`.
The v1358 runner adapts **only entry symbol names**, preserving the
existing source and expected streams, then runs the staged DAIMOS v053
encoder and decoder through the v055 ABI wrapper on a PDP-6 simulator.
The native test compares compressed words bit-for-bit and performs a
complete decoded roundtrip for configctl, darc and d6lz.

Run:

```
make test-d6codec-buffer
```

These are three small independent host-golden samples. They do not
establish parity for all 81 DXR executables or replace actual native
boot, PURE/EXEC/VFS/TSFS and error-handling acceptance. No production
codec selection or permanent memory changes are made.
