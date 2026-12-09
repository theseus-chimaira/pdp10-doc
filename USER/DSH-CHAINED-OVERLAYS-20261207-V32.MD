# DSH: single sequential bundle with optional pinned segment (v32)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## Build and loading contract

Experimental opt-in GCC minimal profile, DSH_DYNAMIC_INTERACTIVE=2,
make -C userland dsh-overlay-v8 with a fresh BUILD_ROOT and matched
GCC v248 driver. Output dsh-overlay-v32 contains dsh.dxr and DSHOVL02.
The latter concatenates the independently linked and verified DOVL02
segments, primary INIT/parser first and optional interactive second.
Each retains its own header, trusted manifest, record offsets relative
to the segment and payload checksum. No new on-disk segment format.
The combined length is checked at open. Script processes close after
the primary segment, without reading the second header or payload.
Interactive/login processes reserve their optional BRK region before
ENV import as in v31; transition on the same descriptor only at the
end of the primary segment with no live overlay frame. The next header
is checked and the second payload loaded into its distinct window.
Segment origin is used for any later relative seek. Neither window is
replaced during execution; RAW entry remains after successful startup
and descriptor close. No normal heap allocation precedes reservation.
The caller guarantees distinct live windows (verified for this pair
by static BSS and post-EXEC BRK layout). No generic overlap rejection
in the chain transition itself. Optional entry stored after verified
load, used only after successful close. Failure exits startup.

Capacity is 426 words, the measured exact TEXT payload (was 512).
Build rejects larger payloads; a future changed interactive module
requires a fresh measured capacity. No change to standard/editor/
history/completion profile. No production boot packaging change.
The non-chain loader path remains source-compatible and the rebuilt
v31 DXR plus both bundles compare byte-identical with original v31.

## Matched measurement

GCC v248, prebuilt 96K diagnostic kernel, DAS V14 artifacts, private
SIMH observer and matched expansion suite. No new KCC compilation.
V31 image 021620, BSS 004750; v32 image 021733, BSS 004750 (octal).
Primary payloads 405 and 2016, primary window 2020; primary segment
2433 words, optional 434 words including both four-word headers/records,
total file 2867 words. Dynamic base 032000 octal = 13312 decimal.

| Quantity | V31 | V32 |
|---|---:|---:|
| Initial logical words before rounding | 12680 | 12755 |
| Initial rounded VM | 13312 | 13312 |
| Optional reservation | 512 | 426 |
| Parent ordinary heap increment | 321 | 321 |
| Parent exact BRK peak | 14145 | 14059 |
| Parent peak logical VM | 14336 | 14336 |
| Parent maximum SP | 12805 | 12805 |
| Worker max ordinary heap | 210 | 210 |
| Worker peak logical VM | 14336 | 14336 |

Additional resident chain code costs 75 words; exact optional capacity
saves 86, net -11 for sum of unrounded initial and optional capacity.
Rounded VM unchanged. Script process initial deficit to 12K is 467
words; interactive and worker observed peak remain 14K.

The new private SIMH observer matches the resident manifest identity,
tracks syscall entry/return by process slot and return PC, counts
actual returned words and records BRK/stack high water. It follows
normal standard streams; relocated low overlay FDs are flagged, not
fully tracked. No low FD/invalid BRK/stack range reports in these runs.

| Parent overlay calls | V31 | V32 |
|---|---:|---:|
| OPEN | 2 | 1 |
| SEEK | 4 | 2 |
| READ | 29 | 29 |
| CLOSE | 2 | 1 |
| returned words | 2867 | 2867 |
| total calls | 37 | 33 |

All four script worker lifetimes in each run: 1 OPEN, 2 SEEK, 23 READ,
1 CLOSE, 2433 returned words; heap maxima 73/73/73/210. No read into
optional segment for script workers, no repeat overlay calls after
startup in the measured workload. One SEEK_END still validates the
full combined length even for scripts. Whether it causes physical
motion on sequential media depends on provider implementation. Logical
syscall counts are not physical tape movement or elapsed time. Do not
claim TSFS/DTFS speedup until observed. Combined file has same total
word count as the two old files. Both v31 and v32 modes retained.

## Validation

33/33 ordinary v32 DCS, 33/33 each matched v31/v32, 99 total probes,
all D6FS CLEAN. Host chained loader tests script skip, sequential
transition without seeks, absolute offset reload, busy/bounds,
truncation, corrupted second header/payload and retained first window.
Existing non-chain host loader regression PASS; startup, AST, expansion
and fixed resource contracts PASS. Existing pipeline PID warning
remains. Rebuilt v31 artifacts byte-identical, rebuilt v32 manifests
and extents identical to measured version. No new compiler/assembler
fault. Actual tape, physical and worst-case VM, standard optional state,
full-GCC boot, pipeline and production packaging still open.
No install or commit.

Tests in daimos-testkit:

    tests/validation/das-chain-20261207-v32.sh
    tests/validation/daimos-dsh-io-observer-20261207-v32.py
    tests/validation/daimos-dsh-expand-live-20261206-v17.sh

Evidence under HOME/tmp:

    dsh-chain-v32.lA4CtC
    das-chain-host-20261207-v32.lWeBw7
    das-overlay-host-20261206-v1.9GoAzm
    edcore-dsh-live-v4-kcc-off.PaWkpF (v32 uninstrumented)
    edcore-dsh-live-v4-kcc-off.QUDADN (v31 measured)
    edcore-dsh-live-v4-kcc-off.XbpYVc (v32 measured)
