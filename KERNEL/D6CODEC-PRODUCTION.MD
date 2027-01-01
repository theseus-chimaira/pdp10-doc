# D6 block codec production contract and qualification

Production uses a single block LZ/RLE format, not a grouped D6LZ36 fallback. Current low-core placement and KCORE scope are specified in DAIMOD-LAYOUT.MD and DAIMOS KCORE.MD; older measurements below retain their original release context. Active work remains in DAIMOS TODO.MD.

## Fixed low-core decoder

Original report: Block decoder v1458: 53-word low-core PDP-6 component acceptance

Current address update (v1961): the shared 53-word decoder and KCORE
now begin at octal 000062, reserving 000060/000061. The original
measurements and addresses below describe the historical release. See
`KERNEL/DAIMOD-LAYOUT.MD` for the current layout.

Date: 2026-11-10. **Component validated and committed as an isolated
candidate, not production boot-integrated.** The D6LZ36-free block
cutover baseline is v1452. This experiment preserves the v1421 block
wire format and retains the decoder at executive address 000060.

### Exact installed size

| Component | Native 36-bit TEXT words | Static DATA/BSS |
|---|---:|---:|
| v1452 fixed-low-core decoder | 61 | 0 |
| v1458 fixed-low-core decoder | **53** | **0** |
| v1458 VFS/direct-buffer adapter | **58** | **0** |

The fixed decoder has **52 executable instructions and one inline
LDB byte-pointer word**. DAS/DOBJ confirms 53 total TEXT words,
no static DATA/BSS and zero relocations. It includes the byte
pointer in the copied image. A separate fixed copy is not kept
in KCORE: Stage-1 copies its embedded decoder to 000060 and the
runtime adapter calls the same fixed address. The source is
`system/stand/pdp6/common/block_decompressor_v1458.inc`;
its standalone VFS adapter is
`system/kernel/core/d6block_vfs_fixed_v1458.s`.

The adapter reserves a 39-word temporary VFS frame (32 compressed
input words, five saved ACs and two state words), restored on exit.
The potential standalone fixed-code total is therefore **111 words**
(53 + 58), excluding MM/VFS/EXEC call chains and linked/folded size.

### Instruction changes compared with v1452

The format remains: 36-bit command headers with a two-bit opcode,
seven-bit count-minus-one, nine-bit distance-minus-one and 18
reserved zero bits. Opcodes are literal, zero-run and match;
opcode three is invalid. Zero-run and literal must have zero
distance. Overlapping back-references are copied with BLT.

The v1458 fixed decoder reduces the earlier 61-instruction
v1452 implementation using these substitutions:

- `SOJL` combines available-input decrement and the need-input
  branch; the adapter must refill after +1 rather than assume AC4
  remains zero.
- `LDB` extracts the seven length bits using one inline byte
  pointer, and that pointer is relocated with the fixed image.
- `CAIN` plus `AOJA` handles a single-word zero run without an
  extra unconditional branch.
- `MOVNI` plus `ADD` computes a negative backward distance in
  two instructions instead of three.
- The literal, match and zero-copy paths share BLT pointer
  completion and fall through to a common status return.

No malformed-stream checks are intentionally removed: reserved
bits, opcode, distance, history origin, output length and bounded
stream consumption remain checked by the core/adapter pair.

### Native PDP-6 acceptance, completed

Tests run the actual PDP-6 SIMH simulator through `p10run`.
The fixed-image harness copies v1458 with BLT to 000060 before
calling it, with **source and length labels in one assembly
unit** to avoid the separately relocated symbol-difference
assembler issue identified during the initial v1452 test.

| Test class | Passed |
|---|---:|
| Relocated low-core valid streams including real DSH and mixed DXRs | 6 |
| Direct low-core malformed stream and NEED_INPUT controls | 5 |
| VFS/direct-buffer/refill valid streams | 8 |
| VFS malformed-stream rejection | 9 |
| Whole KCORE, D6FS, MonitorFS, SWAP and Tape DXRs | 5 |
| VFS stack-canary | 1 |
| **Total native executions** | **34** |

All five Stage-1 sources also assemble with v1458. Measured
read-in sizes in 36-bit words, with the v1452 baseline for
comparison:

| Stage-1 | v1452 | v1458 | Savings |
|---|---:|---:|---:|
| DSK | 384 | **376** | 8 |
| DRM | 376 | **367** | 9 |
| DTC | 168 | **160** | 8 |
| MTC | 133 | **125** | 8 |
| PTR | 167 | **159** | 8 |

Assembly/layout checks are **not real cold boots**. The five
native Stage-1 source assemblies were performed on temporary
copies, preserving the actual relative `.include` structure.
The selected build is deliberately unchanged in this commit.

### Native speed caution

Prior native STEP measurements comparing the earlier v1457
decoder with v1458, on identical decoded words:

| Sample | v1457 instructions | v1458 instructions |
|---|---:|---:|
| One literal word | 58 | 59 |
| 415-word overlap | 2,224 | 2,225 |
| 4,096 zero words | 21,243 | 21,243 |
| 3,072 DSH words | 21,205 | 21,318 |

The smaller version is not always the fastest. These are SIMH
retired instruction counts, **not cycle-accurate PDP-6 wall time**;
one BLT may transfer many words. The memory-first priority still
favors saving eight resident words without losing validation.

### Historical remaining work at v1458

This stage establishes the validity of the optimized decoder
as a component. It does **not** assert a complete block-only boot,
KINIT/TSFS/EXEC/PURE linkage, cold DECtape restore, runtime
module installation, or 32K/48K integrated MM validation.
Those gates must pass before the selected KCORE and Stage-1
build rules are switched to v1458 and the cutover accepted.

Tests, native fixture generation and Stage-1 size comparison
are in `daimos-testkit/tests/validation/d6codec-fixed-v1458/`.

## Block format production cutover

Original report: v1464: single-format block LZ/RLE production cutover

Current address update (v1961): the shared 53-word decoder and KCORE
now begin at octal 000062, reserving 000060/000061. The original
measurements and addresses below describe the historical release. See
`KERNEL/DAIMOD-LAYOUT.MD` for the current layout.

Date: 2026-11-10.

The explicit production decision supersedes the earlier v1395/v1462
deferral: **D6LZ36 has been removed**, not retained behind a runtime
compatibility branch. Production compressed boots, user executables,
PURE backing and TSFS restart extents now use the existing canonical
v1421 block format. Disk and drum swap records remain raw and
uncompressed. The historical development branches, experiments and
design documents remain available in Git; they are not linked fallbacks.

### Decoder and execution ABI

- One 53-word v1458 fixed low-core decoder, located at octal 000060,
  starts each KCORE TEXT image and is embedded byte-for-byte in all five
  Stage-1 loaders (DSK, DRM, DTC, MTC, PTR). The inline `LDB` byte
  pointer is included in the exact 53-word identity check.
- One 58-word resident VFS/direct-buffer frontend,
  `d6codec_decode_vfs_v1458` / `d6codec_decode_buffer_v1458`, handles
  bounded compressed extents and window refill. The core uses zero
  additional static DATA/BSS; the frontend's temporary call frame is
  39 words, including the 32-word refill window.
- `exec_load.s`, the optional bounded FULL parser, SWAP/PURE reload and
  the TSFS restart reader use the block decode entry points. The later
  checked BACKSTORE and MEMFS ownership corrections remain intact.
- The source-matched `d6block-v1464` host build uses the v1452 encoder
  and is the default boot compressor. The current `mktsfs-v1461` and
  `tsfscheck-v1461` build from the same block-codec sources and validate
  actual regular-file extents; stale installed tools are not trusted.

The obsolete `system/kernel/core/d6lz_pdp6.s`, `d6lz.h`, Stage-1
`decompressor.inc`, host `d6lz.c` and `d6lz-codec.[ch]`, and the
userland D6LZ command/manual were removed. The host tools installation
also uninstalls an older `d6lz` executable and installs the block
encoder and TSFS producer/checker in `$PDP10_PREFIX`.

### Verified acceptance

1. Native PDP-6 v1458 fixed-core valid streams, corrupted inputs, VFS
   refill and direct-buffer paths, and stack-canary checks pass.
2. All five Stage-1 images assemble and include the same exact 53-word
   KCORE decoder. Relative to the earlier v1452 block implementation,
   the read-in sizes drop by 8-9 words per device.
3. A fresh complete 256K KCC DSK/D6FS image builds with block-only
   KINIT and compressed executables. Isolated real SIMH cold boot
   reaches ROOT LOGIN, DSH and an external compressed ECHO command:
   **PASS**.
4. Source-matched TSFS media validates **53 files and 401 extents**.
   Independent block decoding reproduces LOGIN (3221 words, 13 extents),
   DSH (15760 words, 62 extents) and ECHO (1035 words, 5 extents) exactly
   against their linked DXRs. The native PDP-6 decodes the actual final
   LOGIN restart of 149 words from a 64-word compressed stream: **PASS**.
5. The existing source-linked v1405 checked swap-in refusal, MM rollback,
   retry and ignored-result negative-control tests pass with the new
   decoder selected.

6. An independent, isolated **256K TSFS-root cold boot also PASS**:
   ROOT LOGIN, DSH and a real external compressed ECHO returned to
   the shell prompt with the expected output. A first run timed out
   after a 240-second command allowance while the sampled PC was octal
   030775, in `dtc_search_wait` inside the DECtape block-search driver,
   not inside the block decoder. A second, otherwise identical run
   completed with a 480-second command allowance. This bound tolerates
   the observed physical DECtape seek latency, but the test still
   requires the completed external command and returned DSH prompt;
   no decoder or kernel source was modified between the two runs.

The testkit's `inspect-exec-v1465.py` provides an isolated-media SIMH
register and history probe for the slow tape-read path. The first
snapshot demonstrates where the processor was executing at that instant,
not proof that the entire delay was exclusively caused by tape motion.

### Historical measured RAM cost and outstanding gates at v1464

The matched GCC lowmem disk-root KCORE changes from **9687 to 9701
resident 36-bit words**, +14. The movable SWAP MRES remains **1762
words**, and full linked KCORE+MRES inventory changes from **16367
to 16381**. The strict 32K single-root permanent-address test still
fails by 45 words; there is no new static codec BSS. Optimization must
preserve bounded decoding and the source-linked ownership invariants.

Real DTC/MTC *Stage-1* cold boots, an accepted 48K runtime, strict 32K
placement, and a fresh 256K F07 physical swap/OOM postflight with block-only
executables are separate remaining acceptance requirements. The older
v1406 full-guest result predates this incompatible format cutover and
must not be reported as a new v1464 test.

## Historical post-cutover F07 acceptance (2026-11-10)

Recovered from the November DAIMOS project-state stash `2938bde3`.
The historical report records a successful original strict v1349 F07
full-guest run on a fresh 256K KCC PDP-6 DSK/D6FS image after the
block-codec cutover (v1466). It reports 32 swap-outs, 32 successful
swap-ins, one MM allocation failure, one no-partner cooldown, zero
exchanges and zero outstanding swap and BACKSTORE blocks at HALT.
All six invalid MM-owner evidence mutations were rejected. Four
prepared 8K-word extents were released after cooldown; the report
records 24 admitted user processes and eight resident extents at OOM.

The reported evidence archive is
`daimos-block-v1466-acceptance-evidence-r1.tar.gz`, SHA256
`0b99227ea11ffa1101876449251c290c56c6eae03d9fe43a37d0228ed8760369`.
The archive was not found on devspace2 during consolidation, so these
are recovered historical claims, not independently revalidated results
or current-source acceptance. The earlier RAM measurements above
remain unchanged. The separate 48K and Stage-1 tape gates are not
closed by this report.

## Residual production qualification

Original report: D6 block codec: residual qualification

The v1464 production decision supersedes the historical v054 staging
plan. The canonical v1421 block codec is production-integrated in
Stage-1, KCORE, EXEC/PURE, TSFS and host executable producers. D6LZ36
has been removed; no mixed-format fallback. See KCORE.MD,
PROJECT-STATE.MD (v1464/v1488), and the versioned codec design reports.
The obsolete migration checklist is in Git history, not active work.

- [ ] Requalify current source-matched linked codec consumers where
  required by the remaining boot/profile and fault-pressure matrices
  in TODO.MD. Include exact decoded length, malformed input, overflow,
  partial-output refusal, source/pointer bounds and failure-atomic
  publication; preserve original ABI and fixed low-core layout.
- [ ] Measure wrapper-inclusive stack and transient MM high-water for
  current decoder/producer paths under relevant worst-case input,
  refill, malformed-stream and resource-pressure tests; include
  alignment and stack reservations. No additional permanent RAM
  without measured net benefit. Retain the 32K kernel-only regression;
  full 32K userspace is a separate deferred size goal.
- [ ] Keep all current host producers and native readers source-matched;
  test bit-exact round trips and linked ABI preservation in the
  remaining toolchain/host-image regression gates. Do not revive
  obsolete v053/v054 routines or D6LZ36.
