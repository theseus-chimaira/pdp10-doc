# DSH: scoped arena experiment v35 and shared packed reader v36

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

P1.4 lifetime allocation experiment, following the small-shell research.
V35 grows the token allocation in place to append AST nodes if possible;
fragmented heaps retain separate allocations. After parsing, compact live
records, move nodes down by words and trim the joined allocation. Child
links remain indices and record pointers retain their compacted targets.
Host tests exercise both layouts, refused allocation, redirect ownership
and function clone preflight. All pass. The extended nested SOURCE
session passes 25/25 both uninstrumented and instrumented, D6FS CLEAN.

| Chained minimal profile | V34 | V35 trial |
|---|---:|---:|
| Initial logical words | 12697 | 12773 |
| Exact parent BRK peak | 14038 | 14023 |
| Logical VM peak | 14336 | 14336 |
| Parent stack words | 819 | 822 |

Same workload and GCC v248, private matched-image observers, prebuilt
96K diagnostic kernel. BRK floor 13312 and optional window 426 in both.
V35 ordinary heap peak 285 vs 300 words; no range failures or overlay
reload, automated checker PASS. The extra 76 initial words outweigh the
15-word measured BRK gain. Reject the joined implementation for now;
retain source and fixture in private evidence directory. P1.4 remains
open; no claim that all lifetime allocation approaches are exhausted.

V36 independently unifies packed input in dsh_read_line: noninteractive
stdin and SOURCE read directly into the shared transient line, which is
consumed into owned tokens before execution. Preserve U_TEXT_EOF and
U_TEXT_ERROR; success is zero, length in the shared line. No additional
allocation, no language or limit change. V35 joined+reader comparison
build initial 12717, not retained. Final reader-only build restores V34
arena policy and saves 40 initial words in all profiles:

| Profile | V34 | V36 |
|---|---:|---:|
| Monolithic minimal | 12680 | 12640 |
| Chained minimal | 12697 | 12657 |
| Standard all features | 14078 | 14038 |

Parser payload 1977, primary window 1980, optional window 426, combined
bundle 2828 words unchanged. Rounded initial VM 13312. V36 initial
12K deficit 369 words. Extended session 25/25 and dedicated stdin/
SOURCE/file-script suite 12/12 PASS, including empty records and loops;
both CLEAN. Host startup/input 22/22 (max, short, empty, EOF and error
reader contract), compact AST PASS. Standard GCC link PASS. V36 PS
sample 14336; no new instrumented peak or startup-only I/O trace for
this exact build, so do not equate PS with peak. V35 trace verifies the
rejected trial only. No new compiler/assembler defect demonstrated.
No new KCC compilation, installation or commit. Keep 1K stack reserve.
Full pressure, pipeline, full GCC boot, standard optional overlays and
DTFS/TSFS integration remain open. No tape motion measurement required.

Tests in daimos-testkit:

    tests/host/daimos-dsh-minimal-start-20261206-v7.sh
    tests/host/daimos-dsh-compact-ast-20261206-v11.sh
    tests/validation/daimos-dsh-reader-live-20261207-v36.sh
    tests/validation/daimos-dsh-no-reload-20261207-v33.sh
    tests/validation/daimos-dsh-no-reload-check-20261207-v34.py

Evidence under HOME/tmp:

    dsh-scope-arena-v35.kRUxli (v34 backup, v35 joined source/test, observer)
    dsh-shared-reader-v36.08rBZ4 (combined trial and final reader-only build)
    edcore-dsh-live-v4-kcc-off.flJ3QV (v34 reference)
    edcore-dsh-live-v4-kcc-off.GvYy5L (v35 25/25)
    edcore-dsh-live-v4-kcc-off.MBgwHi (v35 instrumented 25/25)
    edcore-dsh-live-v4-kcc-off.Injogt (v36 25/25)
    edcore-dsh-live-v4-kcc-off.f4xUsb (v36 reader 12/12)
